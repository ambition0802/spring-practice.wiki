# 资料

[官方文档](http://dubbo.apache.org/en-us/docs/2.7/user/preface/background/)

# 深入研究的点

### SPI

JDK的ServiceLoader的源码比较简单，debug下，然后看看[这篇关于ServiceLoader的文章](https://juejin.im/post/6844903891746684941#heading-3)。

<font color="red">Dubbo的SPI用起来更加酷炫，使用了注解来注册接口对应的实现类服务，具体是怎么实现的呢？看看源码。</font>

<font color="red">SPI指定了扩展之后，dubbo的代码中是如何生效去使用扩展的呢？</font>

@Adaptive指定扩展点的key，去URL找对应key的value，该value即是要被使用的具体扩展点。（扩展点自适应）

@Activate 扩展点按@Activate上配置的条件被激活。（扩展点自动激活）

[Oracle官方的SPI文档](https://docs.oracle.com/javase/tutorial/sound/SPI-intro.html)



### 服务导出

Dubbo通过ServiceBean和Spring桥接起来，让Spring容器启动之后，能够将Dubbo的服务暴露出去。

<font color="red">所以Sring容器整个启动的过程也要好好研究下，Spring提供的一些接口比如ApplicationContextWare、BeanPostProcessor等都要熟悉了解，方便我们之后和Spring容器进行一些操作，而且由此也能举一反三知道其他第三方组件和Spring时如何进行整合的</font>

2020-11-13 09:30 今天早上想搞清楚，Dubbo是怎么通过ServiceBean把Spring容器中的Service代理包装成自己的Dubbo对象。Debug了下源码，发现这个过程涉及了Spring加载Bean过程中的：NamespaceHandler、BeanDefinitionParser、BeanDefinitionDecorator、BeanDefinition、BeanDefinitionRegistry等。总之想搞清楚ServiceBean如何桥接Dubbo和Spring，必须要先搞清楚Spring加载Bean的过程。要搞清Spring加载Bean的过程，不借助文档直接看源码确实不容易，Spring这个量级的项目，Debug起来，太容易晕了。<font color="red">解决方案：找Spring关于加载Bean的文档 或 看视频教程，搞清楚Bean加载的细节，最后搞清楚ServiceBean是如何桥接Dubbo和Spring来的。</font>



### 异步调用

[dubbo异步调用功能](http://dubbo.apache.org/zh-cn/docs/2.7/user/demos/async-call/)

dubbo异步调用功能基于JDK8的CompletableFutrue，CompletableFutrue的相关资料查看JDK源码，还有这篇文章[通过实例理解 JDK8 的 CompletableFuture](https://developer.ibm.com/zh/articles/j-cf-of-jdk8/#)。

CompletableFutrue中还用到了Treiber Stack（WaitorNode, 本质上是一个使用CAS的一个并发无锁线程安全栈。）

CompletableFutrue的whenComplete是如何实现线程安全的（用的CAS，但是具体的细节没看明白）。

### 参数回调

http://dubbo.apache.org/zh-cn/docs/2.7/user/demos/callback-parameter/

### 线程栈自动dump

dubbo可以配置dubbo线程池满时自动dump，可以指定dump的 目录，方便排查问题。

### 简化注册中心URL（dubbo优化）

### Dubbo默认协议

dubbo默认传输协议为dubbo，消费者与提供者之间使用单一长连接。

> ## 常见问题
>
> #### 为什么要消费者比提供者个数多?
>
> 因 dubbo 协议采用单一长连接，假设网络为千兆网卡 [3](http://dubbo.apache.org/zh-cn/docs/2.7/user/references/protocol/dubbo/#fn:3)，根据测试经验数据每条连接最多只能压满 7MByte(不同的环境可能不一样，供参考)，理论上 1 个服务提供者需要 20 个服务消费者才能压满网卡。
>
> #### 为什么不能传大包?
>
> 因 dubbo 协议采用单一长连接，如果每次请求的数据包大小为 500KByte，假设网络为千兆网卡 [3](http://dubbo.apache.org/zh-cn/docs/2.7/user/references/protocol/dubbo/#fn:3)，每条连接最大 7MByte(不同的环境可能不一样，供参考)，单个服务提供者的 TPS(每秒处理事务数)最大为：128MByte / 500KByte = 262。单个消费者调用单个服务提供者的 TPS(每秒处理事务数)最大为：7MByte / 500KByte = 14。如果能接受，可以考虑使用，否则网络将成为瓶颈。
>
> #### 为什么采用异步单一长连接?
>
> 因为服务的现状大都是服务提供者少，通常只有几台机器，而服务的消费者多，可能整个网站都在访问该服务，比如 Morgan 的提供者只有 6 台提供者，却有上百台消费者，每天有 1.5 亿次调用，如果采用常规的 hessian 服务，服务提供者很容易就被压跨，通过单一连接，保证单一消费者不会压死提供者，长连接，减少连接握手验证等，并使用异步 IO，复用线程池，防止 C10K 问题。

[什么是C10K问题](https://blog.csdn.net/chenrui310/article/details/101685827)



### 本地存根

本地存根和代理模式很相似，为什么要在consumer端使用本地存根？下面这种场景可能是原因之一：

> Provider要对参数进行校验，如果校验有性能压力，可以给Provider设置stub并在Api包中添加对应的stub类，让Consumer端在调用的时候执行指定Stub中的校验逻辑。



# 运维相关

### dubbo telnet命令运维

http://dubbo.apache.org/zh-cn/docs/2.7/user/references/telnet/

http://dubbo.apache.org/zh-cn/docs/2.7/user/references/qos/（有online和offline命令可以下线上线指定服务）



# 扩展

### Spring的 META-INF/spring.handlers

