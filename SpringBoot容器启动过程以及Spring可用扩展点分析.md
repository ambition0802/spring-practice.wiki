# 扩展点

### 扩展点配置加载

Spring支持SPI扩展，使用SpringFacoriesLoader，默认目录是 “META-INF/spring.factories”

### 可用扩展点

##### SpringApplicationRunListener

##### ApplicationContextInitializer

用户可以通过SPI（META-INF/spring.factories）进行扩展

##### DelegatingApplicationInitializer

从environment中取出context.intializer.classes对应的initializer的list

##### ApplicationListener

##### SingletonBeanRegistry

##### BeanDefinition (RootBeanDefinition)

##### BeanFactory

BeanFactory.registerResolvableDependency();当一个接口在容器中有多个实现时，指定在自动装配时要注入的实现。否则容器中一个接口有多个实现，在自动装配时会报错。

##### BeanFactoryPostProcessor

##### BeanPostProcessor

MergedBeanDefinitionPostProcessor是BeanPostProcessor的一个subinterface

Spring还提供了以下接口来定义BeanPostProcessor的优先级：PriorityOrdered和Ordered

##### ApplicationContextAwareProcessor

注册在BeanFactory上面的BeanPostProcessor。ApplicationContextAware就是通过它调用实现的。

##### FactoryBean

##### ApplicationRunner & CommandLineRunner

SpringContext在refresh之后，会获取context中的ApplicationRunner和CommandLineRunner类型的bean并去执行他们的run方法。这两个接口就等于是SpringContext refresh完毕之后的回调钩子，提供了使用者扩展入口。

##### BootStrapApplicationListener(内部类AncestorInitiallizer)

ApplicationContext的environment prepare好的时候，会发送ApplicationEnviromentPreparedEvent出来，BootStrapApplicationListener订阅了这个事件，监听到这个事件之后，它会去创建BootStrapContext。BootStrapContext的创建方式有两种，一种是Springboot的代码去创建，都走Spring的默认逻辑，其中会将创建好的BootStrapContext保存到AncestorInitializer中，并将AncestorInitializer注册到ApplicationContext上，在ApplicationContext apply ApplicationInitializer的时候，将BootStrapContext设置为自己的parent context。另一种就是用户自定义创建，用户通过给ApplicationContext添加继承自ParentContextApplicationContextInitializer的实现类（SPI扩展），在实现类中自定义自己的BootStrapContext的创建过程，并将ParentContextApplicationContextInitializer的parent字段赋值。BootStrapApplicationListener从ParentContextApplicationContextInitializer实现类中通过反射拿到（parent字段上设置的）BootStrapContext之后，会处理这个context（方式1，Springboot默认创建的BootStrapContext也会走相同的处理逻辑），最后在ApplicationContext apply ApplicationInitializer的时候，将BootStrapContext设置为自己的parent context。

BootStrapApplication有什么用可以看BootStrapApplicationListener上面的注释：大概作用就是在应用的上下创建之前，先做一些准备工作，这些准备工作被ApplicationContext所依赖。最后通过将BootStrapApplication设置为ApplicationContext的parent之后，ApplicationContext中就可以获取使用上文所说的“准备工作”的产出结果。（例子：cc：配置中心）