### 背景知识：
在Python中，实现程序并发与并行的方式有多线程、多进程、协程
1. 并发与并行   
并发：同一个系统中多个任务同时存在，多个任务交替使用CPU   
并行：同一个系统中多个任务同时运行   

2. 线程与进程   
线程是比进程更小的单元，1个进程下会有多个线程，同一个进程下的多个线程共享一个进程号，共享该进程的内存区域
进程可以理解成每个允许的程序，进程之间是相互独立的

3. 线程同步    
多线程程序运行中，对线程的调度是随机的，当多个线程对同一个数据进行修改时，为了保证数据的一致性，需要对线程进行同步，因此线程同步就是为了保证线程间数据的同步    
线程同步常用到的方法：锁、条件变量、信号量、同步队列，使用方式详见[这里](https://github.com/ThinkMoree/knowledge/wiki/multithread)    

4. 进程间通信
* socket通信
* rpc
* 共享内存

5. [多线程](https://github.com/ThinkMoree/knowledge/wiki/multithread)

6. [多进程](https://github.com/ThinkMoree/knowledge/wiki/multiprocess)

7. [协程](https://github.com/ThinkMoree/knowledge/wiki/greenthread)

8. 异步

9. Q&A