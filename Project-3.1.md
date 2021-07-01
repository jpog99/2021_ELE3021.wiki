# Implementing Sync System Call in xv6 Filesystem

## 1. Introduction

For this project, we will mainly inspect the filesystem of the xv6. The current xv6 filesystem will write any data that is contained in the log buffer when the commit function is called. In my opinion, this probably will increase the workload of the disk I/O if we just write the data in log into disk everytime the commit function is called (bad utilization of the log buffer space). 

Hence, in this milestone, we are required to create a system call `sync()` that will flush everything in the log buffer once called. The current xv6 `write()` function will always attempt to write directly to disk which incurs heavy I/O and degrade the performance of the system. This commit process are handled by the functions in the `log.c` hence we will be looking at these function in depth for the implementation.

## 2. Design

The goal for this milestone is fairly simple. We will need to implement `sync()` which flush everything once called and `get_log_num()` which returns the current log number that occupies the log space excluding the header. My design is instead of the default "flushing everything for every time `commit()` is called", this time we will use the log buffer to act as our buffer cache too, and only flush the writes when the buffer (log space) is full. In addition, we will assume that only single thread are used.

## 3. Implementing the System Calls

The system calls are very simple to implement.

```c
int
get_log_num(void)
{
  return log.lh.n;
}

int
sync(void)
{
  //negative block size or excessive block size are invalid
  if(log.lh.n < (LOGSIZE-1) || log.lh.n > (LOGSIZE-1))
    return -1;
    
  install_trans(); //flush to disk
  log.lh.n = 0;  //reset log number
  write_head();    
  return 0;	
}
```
After implementing the system calls, we write the changes to the following files to register the system calls.

* Makefile
* defs.h
* syscall.c
* syscall.h
* sysfile.c (*Wrapper function defined here*)
* user.h
* usys.S

## 4. Modifying Other Functions

* `struct log` : The struct will have an additional flag to check if the log buffer is full or not

```c
struct log {
  ...
  int full; //flag 1 if log is full
};
```

* `begin_op()` : As mentioned earlier, we will ignore the multi thread cases

```c
void
begin_op(void)
{
  acquire(&log.lock);
  while(1){
    if(log.committing){
      sleep(&log, &log.lock);
    //} else if(log.lh.n + (log.outstanding+1)*MAXOPBLOCKS > LOGSIZE){
    } else if(log.lh.n > (LOGSIZE-1)){ //sleep when log buffer is full, wait until it commited
      // this op might exhaust log space; wait for commit.
      sleep(&log, &log.lock);
    } else {
      log.outstanding += 1;
      release(&log.lock);
      break;
    }
  }
}
```
* `end_op()` : In default, when the filewrite() function ends, this function will be called to commit all the changes to disk. But in our implementation, this function does full commit (by calling `sync()`) only when the log buffer is full.

```c
void
end_op(void)
{
  ...
  if(do_commit){
    // call commit w/o holding locks, since not allowed
    // to sleep with locks.
    commit(); /*this is half commit*/
    
    //only flush if log full
    if(log.full)
    	sync();    	
   ...
}
```

* `commit()` : The lines starting from installing the writes are commented as we don't want this function to do full commit. The commented lines are executed through `sync()`.

```c
static void
commit()
{
  if (log.lh.n > 0) {
    write_log();     // Write modified blocks from cache to log
    write_head();    // Write header to disk -- the real commit
    
    /*these are executed in sync()*/
    //install_trans(); // Now install writes to home locations
    //log.lh.n = 0;
    //write_head();    // Erase the transaction from the log
  }
}
```
* `log_write()` : Since this function writes the block to the log buffer, we will trigger the flag for the `log.full` here when the number of block equals the LOGSIZE minus the header.

```c
void
log_write(struct buf *b)
{
  ...
  if (i == log.lh.n){
    log.lh.n++;
    
    //set flag if all log blocks (except header) are occupied
    if(log.lh.n == (LOGSIZE-1))
    	log.full = 1;
  }
  ...
}
```

## 5. Result

1. Buffered log check

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/12.png)

2. Sync check

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/13.png)

We passed the buffered log check. Unfortunately, we failed the sync check. 
