今天看了Reactor模型相关的文章，[Reactor模式详解](http://cnblogs.com/winner-0715/p/8733787.html)、[Java NIO深入理解ServerSocketChannel](http://segmentfault.com/a/1190000019636625)

想着对Reactor模型的实现更熟悉点，就自己用JAVA NIO写了下单master多worker线程的Reactor模型的代码。在调试的过程遇到两个坑，折腾了下。这里记录下：

### 问题1：

java.nio.channels.Selector#selectedKeys

这个方法会获取到对I/O操作已经就绪的Channel的SelectionKey，但是不能单独使用，

必须先调用java.nio.channels.Selector#select()或java.nio.channels.Selector#selectNow()（PS:前者阻塞，后者不阻塞），然后再调用selectedKeys方法之后，才有可能获取到已经就绪的Channel的SelectionKey

### 问题2：

java.nio.channels.SelectableChannel#register(java.nio.channels.Selector, int)执行时需要拿到Selector的排他锁，而Selector在执行它的select等方法时也需要锁。

假设还没有SocketChannel注册到某个Selector上，然后在线程A中这个Selector执行阻塞在select方法上，接着在线程B中，某个SocketChannel想通过register方法注册到这个Selector上，此时就会产生死锁的现象，要注意。非必须时不要用select方法，可以用不会死锁的selectNow，再或者不通过Selector的select方法来而是通过JAVA NIO的响应式Reactor来实现对网络I/O事件的响应。