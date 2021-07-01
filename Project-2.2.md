# Implementing Basic Operations for LWP in xv6 Operating System

## 1. Introduction

For this project, we are tasked to implement the thread functionality into our current xv6 version. Our xv6 will need to support the usage of threads, or light-weight processes (LWP) which mimics the pthreads functions in Linux. In summary, LWP and process may have some similarities and some differences but technically, both are still processes in our implementation. 

Hence, this time we will implement 3 basic operations for LWP, namely `thread_create()`, `thread_exit()` and `thread_join()` and we will try to mimic these function to works similarly as the same pthread API in Linux library. For ease of this project, we will look more into some few already-defined system calls in xv6 that bears the same functionality as the function that we are about to define. Throughout this project, we can see the similarity between our new thread functions and the predefined system calls in xv6. 

## 2. Implementation

For this project, there are a few specific tasks that has to be done before successfully adding the LWP functions:

* Updating `proc` structure with extra attributes for LWP and `thread_t` type.
* Inspecting `fork()`, `exit()` and `wait()` system calls.
* Defining the thread system calls in `proc.c` file.
* Add the system call to the xv6

### Updating `proc` structure and `thread_t` type 

First, we will update the predefined `proc` structure inside the `proc.h` file so that it can holds the attributes for LWPs.

```c
// Per-process state
struct proc {
  //...
  
  int lwpid;		//LWP ID
  int lwpmid;		//LWP Manager process ID
  int stack_base;	//LWP stack base
  int stack_idx;	//LWP stack index in stack_table
  void* retval;		//LWP return value
};
```
Then we will define a new type `thread_t` in `types.h` file.

```c
//...
typedef uint thread_t;
```

## 3. Defining the thread system calls.

Now, we will move over to `proc.c` file to define the new thread system calls according to the project specification.

* Before defining the system calls we need to define few variables to keep track of the LWP processes.

```c
int lwp_count = 0; //number of current LWPs

struct st{
	int use;
};

//stack table which stores the position of different stacks.
//Used when we want to find a free stack to assign for new LWP.
//Is defined at userinit() function
struct {
	struct st st[NPROC*50];
} stack_table;

int nextpid = 1;
int nextlwpid = 1; //same as nextpid above
```

* `find_sbase()` : Finds a free stack base for the new LWP. Returns the value of the stack base address, panics if all stacks are used (no free stack).

```c
uint 
find_sbase(struct proc* p) 
{    
  //find stack base that is unused
  for(uint i=0; i<NPROC*50; i++) {
    if(stack_table.st[i].use != 0){
      continue;
    }
      
    //if found, set to used
    stack_table.st[i].use = 1;
    //by the requesting proc
    p->stack_idx = i;
	  //and return the stack base
    return i;
  }
  panic("stack full.");
}
```

* `thread_create()` : Creates a new LWP. Can be called by either normal process or another LWP. Shares the same resources as the caller function except stack. Resembles `fork()` system call since technically creating LWP is same as forking to a LWP. Returns 0 upon succession, or non zero if fails.

```c
//create LWP.
//Similar to fork() system call, but instead of copying the resources
//of manager process, the child (LWP) will share those resources.
//Need to find a new stack position for the new LWP
//which is different from any other proccess or LWP.
int 
thread_create(thread_t* thread, void* (*start_routine)(void*), void* arg) 
{
    
  struct proc *np; //new LWP
  struct proc *curproc = myproc(); //caller proc

  //alloc proc for LWP
  if((np = allocproc()) == 0) {
      return -1;
  }
  lwp_count++;
    
  
  acquire(&ptable.lock);
  
  //if LWP created by normal process
  if(curproc->lwpid == 0){ 
      np->lwpmid = curproc->pid; //the caller process will become the manager of the LWP
      np->parent = curproc;  

  //if LWP created by other LWP
  }else if(curproc->lwpid > 0) { 
      np->lwpmid = curproc->lwpmid; //the new LWP will have the same manager proc as the caller LWP
      np->parent = curproc->parent; //and same parent proc
      
  //else invalid caller,return non zero
  } else {
      cprintf("invalid caller process.\n");
      return -1;
  }
    
  //assign the LWP ID and resources (shares the same resc as manager proc)
  np->lwpid = nextlwpid++;
  *thread = np->lwpid;
  np->pgdir = curproc->pgdir; //share page dir
  *np->tf = *curproc->tf; 	  //share trap frame
  np->cwd = idup(curproc->cwd);
  safestrcpy(np->name, curproc->name, sizeof(curproc->name)); //share name (debug)

  //set LWP stack 
  //2 page for stack and guard
  np->stack_base = curproc->sz + (uint)(2*PGSIZE*(find_sbase(np)+1));

  if((np->sz = allocuvm(np->pgdir, np->stack_base, np->stack_base + 2*PGSIZE)) == 0) {
      np->state = UNUSED;
      return -1;
  } 
    
  //set instruction pointer to start_routine function
  np->tf->eip = (uint)start_routine;
  
  //save the arg pointer into stack
  np->tf->esp = np->sz - 4;
  *((uint*)(np->tf->esp)) = (uint)arg;
  
  //and set the stack pointer
  np->tf->esp = np->sz - 8;
  *((uint*)(np->tf->esp)) = 0xffffffff;
    
  //same procedure as fork()
  for(int i=0; i<NOFILE; i++)
      if(curproc->ofile[i])
          np->ofile[i] = filedup(curproc->ofile[i]);

  np->state = RUNNABLE;
  release(&ptable.lock);
  
  return 0;
}
```

* `thread_exit()` : As how `exit()` changes the caller process to a zombie process, this function will change the caller LWP into a zombie process. Very similar to `exit()` function, but added few modification so that LWP `retval` is returned properly.

```c
//thread_exit to change the caller LWP to zombie. 
//Very similar to exit() function with little modification
void
thread_exit(void* retval)
{
  struct proc *curproc = myproc();
  //struct proc *p;
  int fd;

  if(curproc == initemp_proc)
    panic("init exiting");

  // Close all open files.
  for(fd = 0; fd < NOFILE; fd++){
    if(curproc->ofile[fd]){
      fileclose(curproc->ofile[fd]);
      curproc->ofile[fd] = 0;
    }
  }

  begin_op();
  iput(curproc->cwd);
  end_op();
  curproc->cwd = 0;

  acquire(&ptable.lock);
  
  //set retval pointer to LWP retval
  curproc->retval = retval;

  // Manager proc might be sleeping in wait().
  wakeup1(curproc->parent);

  // Jump into the scheduler, never to return.
  curproc->state = ZOMBIE;
  lwp_count--;
  sched();
  panic("zombie exit");
}
```

* `thread_join()` : Can only be called by the manager process. Essentially, when this function is called by the manager process, the manager waits for the LWP to be done and restore the resources used by that LWP. Hence, this function will resembles the `wait()` system call where the manager is the parent and the LWP is the child. Some modification are added to update the attributes for LWP and pass the return value `retval` properly. Return 0 upon succession, or non zero if fails.

```c
//Called only by the LWP manager proc
//to return the resources to the
//joining LWP into manager's LWP list.
//Similar to wait() function.
int 
thread_join(thread_t thread, void** retval)
{
  struct proc *p;
  struct proc *curproc = myproc();
  
  //this function can only be called by the manager proc
  if(curproc->lwpid > 0) {
  	cprintf("Not a manager proc.\n");
  	return -1;
  }
  
  acquire(&ptable.lock);
  for(;;){
    // Scan through table looking for to-be-joined thread
    for(p = ptable.proc; p < &ptable.proc[NPROC]; p++){
      //if(p->parent != curproc)
        //continue;
      //havekids = 1;
      if(p->lwpid != thread)
        continue;  
      if(p->lwpmid != curproc->pid)
        continue;
        
      if(p->state == ZOMBIE){
        // Found one.
        *retval = p->retval; //set retval
        //pid = p->pid;
        kfree(p->kstack); //free the LWP stack
        p->kstack = 0;  
        /*instead of freevm, we only dealloc vm of the LWP since it is a shared resource*/
        //freevm(p->pgdir);
        deallocuvm(p->pgdir, p->stack_base+2*PGSIZE, p->stack_base); 
        stack_table.st[p->stack_idx].use = 0;
        p->pid = 0;
        p->parent = 0;
        p->name[0] = 0;
        p->killed = 0;
        p->state = UNUSED;
        p->lwpid = 0;
        p->lwpmid = 0;
        p->stack_base = 0;
        p->stack_idx = 0;
        p->retval = 0;
        
        release(&ptable.lock);
        return 0;
      }
    }

    // No point joining if we don't have any manager proc
    if(curproc->killed){
      release(&ptable.lock);
      return -1;
    }

    // Wait for LWP to finish.  
    sleep(curproc, &ptable.lock);  //DOC: wait-sleep
  }

}
```
## 4. Adding the system calls into xv6

Finally, to register both functions as system calls, we will update the necessary files:

* Makefile
* defs.h
* syscall.c
* syscall.h
* sysproc.c (*Wrapper function defined here*)
* user.h
* usys.S

Wrapper functions for the system calls :

```c
int 
sys_thread_create(void)
{
	  int thread, routine, arg;

    if((argint(0, &thread) < 0) || (argint(1, &routine) < 0) || (argint(2, &arg) < 0))
        return -1;
        
    return thread_create((thread_t*)thread, (void*)routine, (void*)arg);
}

int sys_thread_exit(void)
{
	int retval;
  if(argint(0, &retval) < 0)
      return -1;
    
  thread_exit((void*)retval);
  return 0;
}

int sys_thread_join(void)
{
  int thread, retval;

  if((argint(0, &thread) < 0) || (argint(1, &retval) < 0))
      return -1;
  return thread_join((thread_t)thread, (void**)retval);
  
}
```

## 5. `test_thread.c` Result

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/8.png)