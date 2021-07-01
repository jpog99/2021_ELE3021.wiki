#  Designing Basic LWP Operations in xv6 Operating System

## 1. Definition of Process and Threads

Process: In a short term, process is a running program in a computer. Every processes has their own address space, stack, registers and others. A process can be created, destroyed by calling kill() system call, wait for another process (typically child process) to stop running and others. 

Threads: Meanwhile for threads, it is defined as a parallel working flows that executes inside a single process. A thread may have its own program counter, registers, and it's own stack which is separate from the main process. 

The main difference between a process and a thread is, a process can have its own address space, but a thread has to share the address space and other resources with the main process. On contrary with the stack, since a thread can have its own stack different from the main process, hence the thread needs to build its own stack after creation. A process also takes more time to terminate than a thread. The context switching between threads are typically faster than process since no context switching between the thread and scheduler is required. 

For context switching between process, first the process A has to context switch with the scheduler. Then, the scheduler will run and undergo the loop execution to find the next process to be executed. After found the next process, The scheduler has to context switch with that process. Hence, we can see that the context switching between 2 process is actually not directly switched with each other, since the first process has to be context switched with the scheduler first in the middle. Different from context switching between threads, they can be context switched directly with each other hence taking less time than process.

* Context Switching between process:

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/5.png)

* Context Switching between threads:

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/6.png)

## 2. POSIX Thread

By definition, POSIX threads is an execution model that allows a program to run and control multiple functions at a time. Which means, the program will execute 2 or more function at a single time frame in a parallel mannerism. The difference between the standard serial program execution, where program executes the program line by line and threaded execution can be visualized as below.

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/7.png)

There are some API provided to handle the pthreads:

* `int pthread_create(pthread_t *thread, const pthread_attr_t *attr, void *(*start_routine)(void *),void *arg);`

This function allows the creation of working thread with specified attributes such as which function to execute (*start_routine* argument) and what arguments to pass to that function (passed to * *void arg* argument. If there are multiple arguments, pass a pointer that points to the structure of arguments). THe **attr* argument takes the additional attributes for the thread such as the stack size for the thread (If no attributes for the new thread, pass a NULL pointer). If the thread is successfully created, this function will return 0, else return a non zero. 

* `int pthread_join(pthread_t thread, void **ret_val);`

This function waits for a thread to terminate, detaches the thread, then returns the threads exit status. This function takes 2 arguments. First one is the thread ID of the target thread to be terminated and the other one is the return value of the to-be-terminated thread. Upon success, this function should return 0 or non zero if failed.

* `void pthread_exit(void *ret_val);`

This function terminates the calling thread and has no return value. This function acts similar as the exit() system call, except this is for per-thread basis. The function only takes 1 argument, which is the return value of the terminating thread.

## 3. Design Basic LWP Operations for xv6

* ### Understanding the project specifications

From what we understand from the project documents, the goal of this project is to build a light weight process (LWP, which is another name for thread) so that our current xv6 version can simulate the Linux pthread library functions. A few key points that we learned from the specifications is that a LWP must share the resources of the main process such as address space, registers and others except stack. Hence, we need to give every LWP their own stack upon creation. Furthermore, we also must pay attention to how context switching is done between LWPs which is different than normal context switching between processes. Another important note is that, while we are simulating the pthread library, what we are creating is actually not a thread, but a process which is different from other normal processes in xv6. So, essentially creating a thread from a process is simply a fork but with extra steps. Hence we need to properly define the struct of the process so that it can support LWP too, implement system calls for LWP creation, termination and join, and finally the LWP should cooperate with the already defined scheduler and other system calls in xv6.

* ### Rough design for LWP Operations.

* `thread_create()`

When a normal process calls this function, it will creates a new child process using `fork()` and that child process will act as the manager of the LWPs that are created by the main process. If there are multiple threads to be created at once, the number of threads to be created will be passed to the child (LWP manager process) and that child itself will create the multiple threads for the main process. In addition, not only normal processes, but even LWP can call this function to create a LWP within a LWP. But note that the LWP that is generated from another LWP should have the same manager process (ie. the manager of the caller LWP). After creating a LWP from a manager process (child process of main process), the process should be similar as `fork()` system call to copy the resources of the main process, excluding the stack. The stack will be built separately. We also should add a global counter which keeps track the total number of created LWPs. For `proc` struct, we should modify it so that it can be used by LWP too. Hence, we should add:

1. `lwpid` : ID of LWP, similar to ID of threads in pthread.
2. `lwpmid`: ID of the manager process of the LWP
3. `isLWP`: 0 if the process is normal process, 1 if the process is LWP

All LWP and manager process will share the same address space. On success, this function will return 0.

* `thread_exit()`

Similar to the normal `exit()` system call in xv6, the calling LWP will change its status to zombie, and its return value is passed to this function argument. Moreover, this return value can be used by other LWP that is soon-to-be-joined. This function can only be called by LWP, and not by normal process since `exit()` are used for them instead.

* `thread_join()`

This function can only be called by the manager process to join a LWP into its LWP list. Upon calling this function, the manager will return all the resources of the soon-to-be-joined LWP first and appends it into its LWP list. This function will return 0 upon success and a non zero if fails.

* ### Interaction with other services in xv6

`exit()` : When a normal process calls this function, first checks if that terminating process has any LWP created beforehand. If there is, the LWP and the manager process should be killed first. IF the LWP is currently working, then the process should wait for the work to be completed before being terminated. If `exit()` is called by a LWP, then it should be removed from the LWP list of the manager process and give up the resources to manager process.

`fork()` : Fork function should be similar either is it forked by a normal process or forked by a LWP. IF it is forked from a LWP, then the child process should copy the same resource of that LWP (essentially, a child process that was forked by a LWP is a LWP too). Finally, we add an indicator to the child process to mark it whether is was forked from a normal process or a LWP.

`exec()` : Any LWP that called the exec function will become a normal process, while other LWP that are in the same LWP list (if any) will be terminated and all resources will be returned by the manager process to the main process.

`sbrk()` : Recall that multiple LWPs shares the same address space. So when this function is called simultaneously by multiple LWPs, we need to take care of the concurrency and implement the `ptable` lock to prevent the race conditions between the LWPs. Finally, the extended area of memory will be shared by all the LWPs under the same manager process. 

`kill()` , `pipe()` and `sleep` should be implemented as it is because there are not much different from calling these system calls from a normal process and LWP.

* ### Interaction with schedulers

For our scheduler to works correctly with the LWPs, we will need to reimplement our MLFQ + Stride scheduler accordingly to the project specification. Hence, we will have another MLFQ + Stride scheduler for every group of LWPs (having the same manager process). Also, since context switching between LWP does not require context switching with CPU scheduler, it will have faster context switching than normal processes. We will think that under the same manager process, some LWP has longer finishing time than other LWP. Hence, another MLFQ + stride scheduling will be implemented only between LWPs. 

The highest priority will have time quanta of 5 ticks and time allotment of 20 ticks, middle priority will have time quanta of 10 ticks and time allotment of 40 ticks, and finally the lowest priority will have time quanta of 20 ticks. Each LWPs at the same level will run in Round Robin policy to switch with each other. Priority boosting will be every 200 ticks. For stride scheduling, it will be similar to the existing stride scheduler, with the exception handling for excessive CPU share request. The total ticks will be the same as the global total ticks.
 