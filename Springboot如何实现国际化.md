IDEA可以很方便的编辑国际化的文件。[SpringBoot日记——国际化篇](https://www.cnblogs.com/iceb/p/9225678.html)

通过Auto-configuration机制，使用MessageSourceAutoConfiguration创建默认国际化源





[Spring源码之BeanFactory后置处理器BeanDefinitionRegistryPostProcessor和ImportBeanDefinitionRegistrar](https://blog.csdn.net/qq_36446085/article/details/89923452)

[springboot 使用i18n进行国际化乱码解决](https://www.cnblogs.com/kingsonfu/p/10395522.html) 设置完之后，要重新修改下目标文件内的内容，这个时候输入的内容才是UTF8编码的中文。

@Bean的实现方式



BeanDefinitionRegistryPostProcessor执行时@Configuration中的@Bean还没有开始解析，对应的BeanDefinition也还不存在，bean就更不用说了，也不存在（其他用户自定义的Bean也还不存在，但是存在一些Spring自己的bean，比如ConfigurationClassPostProcessor）。

BeanFactoryPostProcessor执行时，@Configuration中的@Bean已经被解析了，对应的BeanDefinition和bean都已经存在了。

