多线程是并发编程模式   
在Python中，多线程是threading模块实现    
## 如何使用多线程编程       
创建线程: thread = threading.Thread(target=func, args=(..))    
设置线程为守护线程：thread.setDameon(True)  #必须在start之前设置    
如果不把线程设置为守护线程，那么程序将被无限挂起，子线程启动后，父线程也继续执行下去，当父线程执行完成后，将不会等待子线程执行完毕，父线程结束，子线程也将被终止。    
启动线程：thread.start()    
阻塞线程：thread.join()，join的作用是等待该线程运行结束；如果线程A中调用线程B.join()，那么线程A必须等到线程B运行结束后再执行后续动作    
    
## 线程同步机制    
### 1.锁机制         
锁是为了解决资源竞争问题，是最简单的线程同步机制    
![](http://images2015.cnblogs.com/blog/1053682/201701/1053682-20170115191919322-2003617865.png)
**threading.Lock（互斥锁）**       
互斥锁只能被acquire一次，使用方式如下：    
`lock=threading.Lock()`    
`lock.acquire()`    
`#do something`    
`lock.release()`    
    
**threading.RLock(可重入锁)**   
RLock是为了解决在同一线程中可以多次请求同一资源而引入的概念，RLock允许在同一线程中，锁可以被多次获得(acquire)，RLock中acquire和release必须成对出现；其内部维护了一个Lock和counter，counter记录了资源被acquire的次数，当所有的Lock都被释放后，其他线程才可以使用该资源，否则会发生死锁。其使用方式同Lock        
    
### 2. 信号量（Semaphore）    
信号量是一种线程同步机制    
信号量提供了如下方法    
初始化信号量：sem=threading.Semaphore(value=n)，其中n表示信号量的大小，即最多允许n个线程同时访问资源    
获得资源：sem.acquire(),每调用一次acquire，内部计数器就-1，初始内部计数器=n，当内部计数器=0时，线程将被阻塞    
释放资源：sem.release()，每调用一次release，内部计数器就+1    
    
### 3. 条件变量（Condition）    
条件变量也是一种线程同步机制，其封装了锁；这种机制是指只有满足了某种条件以后，线程才可以访问资源    
条件变量提供了如下方法：    
初始化条件变量：con=threading.Condition()    
获得锁：con.acquire()    
释放锁：con.release()    
通知线程：con.notify()    
通知所有线程：con.notifyAll()    
等待：con.wait()    
    
### 4. 同步队列（Queue）    
同步队列实现了一个生产者-消费者模式的FIFO，生产者从往同步队列中写数据，消费者从同步队列中取数据，当共享信息需要在安全的多线程之间传递时，Queue就非常有用，其主要提供了如下方法：    
初始化队列：queue=Queue(n),n表示队列长度，当n小于等于0时，表示队列长度是无限的    
往队列中写数据：queue.put(i)    
从队列中取数据: queue.get(i)    

## 多线程的性能    
介绍多线程的性能之前不得不说说Python中的GIL    
### GIL（全局解释器锁）    
Python代码是由Python虚拟机（也叫解释器主循环）来控制，在任意时刻，Python虚拟机中只有一线程在运行，对Python虚拟机的访问控制就是由GIL来控制，在多线程场景下，某一线程在解释器中的运行方式：    
1. 设置GIL    
2. 切换到线程A中去运行    
3. 线程A运行，最后主动让出CPU的控制权    
4. 设置线程状态为睡眠状态    
5. 释放GIL    
对于IO密集型任务来讲，GIL总是在这个IO被调用之前释放，这样使得该线程在等待IO时，允许其他线程运行；    
而对于计算密集型任务来讲，解释器会每隔100次操作就释放GIL，让别的线程有机会执行    
由于GIL的存在，很大程度的限制了多线程在多核CPU上的性能    
更多关于GIL请参考[这里](http://www.dabeaz.com/python/UnderstandingGIL.pdf)   
   
**总结**：    
对于IO密集型的任务来讲，用多线程可以明显提高效率；但是对于CPU密集型任务来讲，多线程多半是串行执行的，尤其是在多核CPU情况下，多线程的效率可能表现的更差，因此在该类型的任务，可以使用多进程来提高效率，因为多进程不会受到GIL的限制，每个进程都会有自己的GIL。
