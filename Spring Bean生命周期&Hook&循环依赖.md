##### 集合的函数式编程支持

![image-20201130193908040](D:\programmer\projects\my-article-images\image-20201130193908040.png)



##### 实际上一般Context也同时是BeanDefinitionRegistry

AbstractApplicationContext implements BeanDefinitionRegistry



##### 如何告别烦人的手动校验参数防止NEP

javax.annotation.Nonnull

##### @Primary

自动注入接口A是，A存在存在多个实现类的实例，则被@Primary注解的实现类的优先级最高