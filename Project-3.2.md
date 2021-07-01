# Expanding The Maximum Size of a File in xv6
## Introduction

In this milestone, we are required to increase the maximum file size that can be held by the xv6. In the default xv6. the maximum filesize that can be held by xv6 was **71,680 bytes**. This number was calculated by adding the total number of direct pointers (12) and indirect pointers (128) of an inode. While each pointers points to **512 bytes** data block, hence the total maximum file size referred by an inode is **(12+128)*\512 = 71680**

The default only uses single indirect pointers to push the maximum file size. Hence, to increase the current maximum size farther, all we need is implementing additional double indirect and triple indirect pointers.

![image](uploads/9b3c960bc4a523fccf198cd14eef3de4/image.png)

## Design
* `inode` and `dinode` struct

To implement the double and triple indirect pointers, first we will need to see the structure of the default inode. It has 12 direct pointers and 1 for indirect pointers. All we need to do is **reducing the number of direct pointers by 2** (which now equals 10) to allocate the double and triple indirect pointers respectively. Since we still need 13 `addrs` and the `NDIRECT` has changed to 10, hence to support this change, the data block that holds the address in the struct of `inode` and `dinode` need to be increased by 2 (`addrs[NDIRECT+1]` to `addrs[NDIRECT+3]`). 

![image](uploads/73aaec958fb77644a7bab8108428ba82/image.png)

* `FSSIZE`

The size of file system in blocks will be increased from the default 100 to 40000 as per project specification.

* Constants in `fs.h`

As explained before, we will change the constant for direct pointers number from 12 to 10 to support double and triple indirect pointers. Then we will define new constants for double and triple indirect, `NDINDIRECT` and `NTINDIRECT` respectively. `NDINDIRECT` will have a value of 128\*128 since it contains 128 pointers each for every 128 indirect pointers. Same goes to `NTINDIRECT` which have a value of 128\*128\*128. Finally, our new maximum file size will be the sum of all pointers multiplied by 512 bytes each, which brings us to a total of:

![image](uploads/8d7f9dd5aba0f190976b0d79d2fe6e43/image.png) 

* `bmap()` 

Originally, this function was used to map data block number to disk block number and allocate the data. We will need to modify this function so that it supports the double and triple indirect pointers.

For double indirect pointers, we will separate the address into 2 parts to find the index of the block number. To find the first index, we use the division (`/`) operation and for the second index, we will use mod (`%`) operation to the `NINDIRECT`. 

For example, say our `bn` (block number) was 150 which will have to use the double indirect pointers. The first index will be **150\128 = 1** and the second index will be **150%128 = 22**. 

![image](uploads/eb25d641e8cb08e694927f08de07acfa/image.png)

For triple indirect pointers, we will have to calculate for 3 indexes that leads us to the data block. We will use `bn/NDINDIRECT`, `(bn % NDINDIRECT)/NINDIRECT` and `bn % NINDIRECT` for first, second, and third indexes respectively. 

For example, say the `bn` is 1,000,000. To find the data block, our first index will be **1,000,000/(128*128) = 61**. The second index will be **[1,000,000 % (128*128)]/128 = 4** and finally the third index is **1,000,000 % 128 = 64**.

![image](uploads/311e5d063e86cb24ffd99254f7e9bd33/image.png)

* `itrunc()`

This function is used to truncate the pointers, in other words, free the inode when it has no links to it and has no in-memory reference to it. Once again, we will need this function to support the double and triple indirect pointers. It will be done by freeing every pointers in the path to reach the data block one by one.

![image](uploads/c823b906a662049e6f91597398388060/image.png)

## Implementation

* `inode` and `dinode` struct : The `addrs` is changed to support double and triple indirect pointer addresses. 

```c
struct inode {
  ...
  uint addrs[NDIRECT+3];
};
```

```c
struct dinode {
  ...
  uint addrs[NDIRECT+3];   // Data block addresses
};
```

* `FSSIZE` : Changed from 100 to 40000 as per project specification.

```c
#define FSSIZE 40000 // size of file system in blocks
```

* Constants in `fs.h` : Added `NDINDIRECT` and `NTINDIRECT` for the number of data blocks referenced by double indirect and triple indirect pointers respectively. Reduced the original number of direct pointers `NDIRECT` by 2. Increased `MAXFILE` to the new total of data block available.

 ```c
#define NDIRECT 10
#define NINDIRECT (BSIZE / sizeof(uint))    //128
#define NDINDIRECT (NINDIRECT * NINDIRECT)  //128*128
#define NTINDIRECT (NINDIRECT * NDINDIRECT) //128*128*128
#define MAXFILE (NDIRECT + NINDIRECT + NDINDIRECT + NTINDIRECT)
```

* `bmap()` : Added cases where block number `bn` using either double indirect or triple indirect to reach the data block by using the index calculation that was explained in Design section.

For double indirect pointers: 

```c
  //double-indirect address parsing
  if(bn < NDINDIRECT){
    // Load DOUBLE indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+2]) == 0)
      ip->addrs[NDIRECT+2] = addr = balloc(ip->dev);
    
    //FIRST PART
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    
    if((addr = a[bn/NDINDIRECT]) == 0){
      a[bn/NDINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    
    //SECOND PART
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    
    if((addr = a[bn % NINDIRECT]) == 0){
      a[bn % NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    
    return addr;
  }
```

For triple indirect pointers:

```c
  //triple-indirect address parsing
  if(bn < NTINDIRECT){
    // Load TRIPLE indirect block, allocating if necessary.
    if((addr = ip->addrs[NDIRECT+1]) == 0)
      ip->addrs[NDIRECT+1] = addr = balloc(ip->dev);
    
    //FIRST PART
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    
    if((addr = a[bn/NINDIRECT]) == 0){
      a[bn/NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    
    //SECOND PART
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    
    if((addr = a[(bn % NDINDIRECT)/NINDIRECT]) == 0){
      a[(bn % NDINDIRECT)/NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
    
    //THIRD PART
    bp = bread(ip->dev, addr);
    a = (uint*)bp->data;
    
    if((addr = a[bn % NINDIRECT]) == 0){
      a[bn % NINDIRECT] = addr = balloc(ip->dev);
      log_write(bp);
    }
    brelse(bp);
     
    return addr;
  }
```

* `itrunc()` : Added cases for freeing double and triple indirect pointers by freeing every pointers in the path to reach the data block one by one. Explained in detail in Design section.

For double indirect pointers:

```c
  //====free double indirect inode if being used by ip====
  if(ip->addrs[NDIRECT+1]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+1]);
    a = (uint*)bp->data;
    
    //fetch first part
    for(i = 0; i < NINDIRECT; i++){      
      if(a[i]){
      	bp2 = bread(ip->dev, a[i]);
        a2 = (uint*)bp2->data;
        
        //fetch second part
        for(j = 0; j < NINDIRECT; j++){
          if(a2[j]){
      	    bfree(ip->dev, a2[j]); //free second part
      	    a2[j] = 0;        
          }
        }
        brelse(bp2);
        bfree(ip->dev, a[i]); //free first part
        a[i] = 0;
      }
    }
    brelse(bp);
    bp = 0;
    bfree(ip->dev, ip->addrs[NDIRECT+1]);
    ip->addrs[NDIRECT+1] = 0;
  }
```

For triple indirect pointers:

```c
  //====free triple indirect inode if being used by ip====
  if(ip->addrs[NDIRECT+2]){
    bp = bread(ip->dev, ip->addrs[NDIRECT+2]);
    a = (uint*)bp->data;
    
    //fetch first part
    for(i = 0; i < NINDIRECT; i++){      
      if(a[i]){
      	bp2 = bread(ip->dev, a[i]);
        a2 = (uint*)bp2->data;
        
        //fetch second part
        for(j = 0; j < NINDIRECT; j++){
          if(a2[j]){
      	    bp3 = bread(ip->dev, a2[j]);
            a3 = (uint*)bp3->data; 
            
            //fetch third part
            for(k = 0; k < NINDIRECT; k++){
              if(a3[k]){
      	        bfree(ip->dev, a3[k]); //free third part
      	        a3[k] = 0;        
              }     
            }
            brelse(bp3);
            bfree(ip->dev, a2[j]); //free second part
            a2[j] = 0;
          }
        }
        brelse(bp2);
        bfree(ip->dev, a[i]); //free first part
        a[i] = 0;
      }
    }
    brelse(bp);
    bfree(ip->dev, ip->addrs[NDIRECT+2]);
    ip->addrs[NDIRECT+2] = 0;
  }
```

## Result

### 1. Create test

![image](uploads/e9f6c6b871d086523754a9c843c1ae15/image.png)

### 2. Read test

![image](uploads/f864cd08aa6a32a22c8819f4cceef073/image.png)

## 3. Stress test

![image](uploads/567fc22ea824cf66fd9f14dc83b6e42a/image.png)

We passed the create test and read test. Unfortunately, we encountered a panic during stress test.