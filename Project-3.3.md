# Implementing pread and pwrite
## Introduction

• `int pwrite(int fd, void* addr, int n, int off);`

The `pread()` takes 4 parameter and reads up to count bytes from file descriptor `fd` at offset `off` from the start of the file.  The file offset `struct file->off` is not changed.

• int pread(int fd, void* addr, int n, int off);

The `pwrite()` takes 4 parameter and reads up to count bytes from file descriptor `fd` at offset `off` from the start of the file.  The file offset `struct file->off` is not changed.

For multi-threaded programs, pread() and pwrite() are better, because they don't affect the file offset so multiple threads can read from the same file descriptor without any locking and without race conditions between lseek() and read().

## Implementation

For this milestone, we will look closely into 2 predefined functions in xv6, namely `fileread()` and `filewrite()` in `file.c`. These 2 function are responsible for the current predefined `read()` and `write()` system calls. Hence, we will define 2 new functions that closely mimics the `fileread()` and `filewrite()` that have additional argument `int off` to indicate the offset. In addition, as mentioned earlier in Introduction section, the file offset `struct file->off` is not changed.

* `pfileread()`

```c
// Read from file f with offset off.
int
pfileread(struct file *f, char *addr, int n, int off)
{
  int r;

  if(f->readable == 0)
    return -1;
  if(f->type == FD_PIPE)
    return piperead(f->pipe, addr, n);
  if(f->type == FD_INODE){
    ilock(f->ip);
    r = readi(f->ip, addr, off, n); //return r with offset off without changing file offset (file->off)
    iunlock(f->ip);
    return r;
  }
  panic("pfileread");
}
```

* `pfilewrite()`

```c
// Write to file f with offset off.
int
pfilewrite(struct file *f, char *addr, int n, int off)
{
  int r;

  if(f->writable == 0)
    return -1;
  if(f->type == FD_PIPE)
    return pipewrite(f->pipe, addr, n);
  if(f->type == FD_INODE){
    // write a few blocks at a time to avoid exceeding
    // the maximum log transaction size, including
    // i-node, indirect block, allocation blocks,
    // and 2 blocks of slop for non-aligned writes.
    // this really belongs lower down, since writei()
    // might be writing a device like the console.
    int max = ((MAXOPBLOCKS-1-1-2) / 2) * 512;
    int i = 0;
    while(i < n){
      int n1 = n - i;
      if(n1 > max)
        n1 = max;

      begin_op();
      ilock(f->ip);
      r = writei(f->ip, addr + i, off, n1);  //no size checking.
      iunlock(f->ip);
      end_op();

      if(r < 0)
        break;
      if(r != n1)
        panic("short filewrite");
      i += r;
    }
    return i == n ? n : -1;
  }
  panic("filewrite");
}
```

Finally, we will register the `pread()` and `pwrite()` functions as system call by making changes to these files:

* Makefile
* defs.h
* syscall.c
* syscall.h
* sysfile.c (*Wrapper function defined here*)
* user.h
* usys.S

Wrapper function for `pread()` and `pwrite()`:

```c
int
sys_pread(void)
{
  struct file *f;
  int n;
  char *p;
  int off;
  
  if(argfd(0,0,&f) < 0 || argint(2,&n) < 0 || argint(3,&off) < 0 || argptr(1,&p,n) < 0)
    return -1;
    
  return pfileread(f,p,n,off);
}
  
int
sys_pwrite(void)
{
  struct file *f;
  int n;
  char *p;
  int off;
  
  if(argfd(0,0,&f) < 0 || argint(2,&n) < 0 || argint(3,&off) < 0 || argptr(1,&p,n) < 0)
    return -1;
    
  return pfilewrite(f,p,n,off);
}
```

## Result

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/23.png)