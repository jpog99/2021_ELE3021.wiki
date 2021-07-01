# MLFQ and Stride Scheduling in xv6
The current xv6 operating system uses Round Robin (RR) scheduling algorithm to handle the schedule of multiple processes as its default scheduler. This algorithm interrupts every process for context switching for a fixed time of 10 ticks (10ms). Our goal here is to design a more systematic and fair scheduler by implementing MLFQ as default and combined with Stride Scheduling algorithm.
 
## First Step: MLFQ
### 1. What is MLFQ?
Multilevel Feedback Queue or MLFQ scheduling is based on multiple levels and each levels represents different priority of the processes (every processes has their own priority). The key idea is to let the processes moves between queues. In each level, there will be a queue of process which will have the same priority, and the CPU will always runs the processes in highest priority first and will not run any process of lower priority unless the highest priority queue is emptied (all high priority processes are finished). A refined MLFQ scheduler follows the following set of rules:

``• Rule 1: If Priority(A) > Priority(B), A runs (B doesn’t).``

``• Rule 2: If Priority(A) = Priority(B), A & B run in round-robin fashion using the time slice (quantum length) of the given queue.``

``• Rule 3: When a job enters the system, it is placed at the highest priority (the topmost queue).``

``• Rule 4: Once a job uses up its time allotment at a given level (regardless of how many times it has given up the CPU), its priority is reduced (i.e., it moves down one queue).``

``• Rule 5: After some time period S, move all the jobs in the system to the topmost queue to prevent starvation (priority boosting).``  

### 2. Design of MLFQ
For this project, our MLFQ scheduler consist of 3 levels which are top, middle, and low priority. For each level, they will be assigned with different time quanta (time limit until the process give up the CPU and for RR scheduling) and to prevent the gaming of our scheduler, time allotments (time limit until the process kicked down to lower priority) are also assigned. For top priority, we will give 1 tick and 5 ticks for time quanta and time allotment respectively. For middle priority, 2 ticks for time quanta and 10 ticks of time allotment and finally for lowest priority, 4 ticks of time quanta and no time allotment since no processes can be kicked down to lower priority in this level.

![image](https://github.com/jpog99/2021_ELE3021/blob/master/img/4.png) 

For the context switching between the processes of the same level, we will use the Round Robin scheduling to alternate the CPU usage between the process for better response time and amortize the the cost of switching. 

In our design, the structure of MLFQ schedule should include the ``total number of processes for each level``, ``ticks for each process`` and ``current total ticks`` to be used during priority demotion and priority boosting routine. In addition, we have to update the current ``struct proc`` so that it will store the priority and level of each process. 

### 3. Priority Boosting
To prevent starvation of lower priority processes, priority boosting is implemented. For every 100ms, all the process in the low and middle priority will get promoted to top priority. These lower priority processes will be executed first and the routine of counting the time quanta and demoting those processes down to lower level is repeated.

This should be done easily by just comparing the number of ``current total ticks`` to the fixed value of 100. If it is bigger than 100, then we loop around all the current runnable processes and set their ``priority->0`` and ``level->TOP`` and reset their current individual ticks. Finally, we set the ``number of processes`` in LOW and MID level queues to 0 while updating the TOP equals to the total processes scheduled in MLFQ. 

## Second Step: MLFQ + Stride Scheduling
### 1. What is Stride Scheduling?
In stride scheduling, every process has their own *stride* which is inversely proportional to the amount of tickets held by that process (i.e ``large num / # of tickets``). For every time a process is executed, we will increment a special counter called ``pass`` to their stride value. Hence, this scheduler works by choosing the process with the smallest pass value. Worth to note that if there are multiple process with lowest pass, it will be chosen by random. The abstraction of stride scheduling is as below: 
1. Choose process with the lowest pass.
2. Execute the process based on the quanta time.
3. When quanta time reached, ``pass += stride`` and process returned to schedule queue.
4. Next process with lowest pass is picked for execution.

### 2. Designing Stride Scheduling + MLFQ

In this project, the default scheduler is MLFQ, means all newly created process will be appended into MLFQ highest priority queue. Only when the process calls a special system call ``set_cpu_share()`` to request a specific percentage of CPU time, it will be added to the stride scheduling queue. Remember that the stride is calculated by dividing a large number with the total number of tickets that a process hold. Hence, we will declare that large number as a fixed value of ``10000`` (this will be our sum of CPU). After that, if a process calls ``set_cpu_share(int)``, we will calculate the ticket amount based on the integer value passed from the function argument. For example, if ``set_cpu_share(20)``, then that process will hold ``20`` tickets. 

For the initial pass value, the first few process to call the ``set_cpu_share()`` function will have initial pass value of 0. From here, whenever a new process added to the stride queue in the middle of stride scheduling, that new process will get an initial pass value **equals to the current lowest pass value** among all the process in stride queue. This will prevent the CPU hoarding by the new process if we assign every new process to have initial pass value of 0.

### 3. Exception handling for excessive CPU request

For stride scheduling, to keep track of the current total CPU share requested, we initialize a global variable ``int stride_tot_share`` in ``proc.c`` and every time ``set_cpu_share()`` is called, we will compare the ``stride_tot_share`` with fixed value 80. If it exceeds, first we will check if there is any processes in MLFQ scheduling queue. If there is, that requesting process only receive remaining available CPU share (80 - ``stride_tot_share`` divided by total processes in current stride queue. This will ensure that at least 20% of share are untouched and secured for MLFQ processes only.). If MLFQ queue is empty, then we can take 100 minus ``stride_tot_share`` divided by total processes in current stride queue.

## Implementing New System Calls

1. ``int sys_yield(void)``
This system call will simply cause the caller process to give up the CPU for the next process.

2. ``int sys_getlev(void)``
For MLFQ, a system call should be needed for every process to return their current level in MLFQ queue. This system call can be as simple as: 

```c
int 
sys_getlev(void)
{
    return myproc()->lvl;
}
```

3. ``set_cpu_share(int)``
This system call will be called by a process to request a specific amount of CPU share and will be appended to the stride schedule queue. A simple exception handler will be declared here to handles the situation of excessive CPU request.