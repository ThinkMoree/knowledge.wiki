多线程是并发编程模式   
在Python中，多线程是threading模块实现    
**如何使用多线程编程**       
创建线程: thread = threading.Thread(target=func, args=(..))    
设置线程为守护线程：thread.setDameon(True)  #必须在start之前设置    
如果不把线程设置为守护线程，那么程序将被无限挂起，子线程启动后，父线程也继续执行下去，当父线程执行完成后，将不会等待子线程执行完毕，父线程结束，子线程也将被终止。    
启动线程：thread.start()    
阻塞线程：thread.join()，join的作用是等待该线程运行结束；如果线程A中调用线程B.join()，那么线程A必须等到线程B运行结束后再执行后续动作    

**多线程中的锁**     
锁是为了解决资源竞争问题    
![](http://images2015.cnblogs.com/blog/1053682/201701/1053682-20170115191919322-2003617865.png)
threading.RLock(可重入锁)   
RLock允许在同一线程中，锁可以被多次获得(acquire)，RLock中acquire和release必须成对出现    
threading.Lock（互斥锁）       
GIL    

**线程锁与GIL**    
