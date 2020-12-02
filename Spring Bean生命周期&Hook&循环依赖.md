##### 集合的函数式编程支持

![image-20201130193908040](D:\programmer\projects\my-article-images\image-20201130193908040.png)



##### 实际上一般Context也同时是BeanDefinitionRegistry

AbstractApplicationContext implements BeanDefinitionRegistry



##### 如何告别烦人的手动校验参数防止NEP

javax.annotation.Nonnull

##### @Primary

自动注入接口A是，A存在多个实现类，则被@Primary注解的实现类的优先级最高

##### 内嵌Tomcat是如何启动的

##### 各种类型的BeanDefinition的区别

RootBeanDefinition ChildBeanDefinition ParentBeanDefinition

##### FactoryBean