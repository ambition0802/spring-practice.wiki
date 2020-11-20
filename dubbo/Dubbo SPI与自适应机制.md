在debug Dubbo的源码过程中要注意Dubbo基于URL的自适应扩展机制（<font color="red">TODO  单独写一篇关于Dubbo的SPI的笔记，以及Dubbo自适应扩展的笔记</font>）。因为这个机制的存在，dubbo十分灵活，可能在一个方法中有个对象A，一开始是a1实现，随后执行下去又变成了a2实现。

比如ServiceConfig.doExportUrlsFor1Protocol中的这一段,protocol因为wrapperInvoker中的URL的protocol的值的不同，而使用不同的Protocol实现类（基于SPI+@Adaptive自适应扩展机制实现）

![image-20201116161253955](D:\programmer\projects\my-article-images\image-20201116161253955.png)

# 简介

# 参考

[Dubbo SPI](https://dubbo.apache.org/zh/docs/v2.7/dev/source/dubbo-spi/)

[SPI 自适应拓展](https://dubbo.apache.org/zh/docs/v2.7/dev/source/adaptive-extension/)

