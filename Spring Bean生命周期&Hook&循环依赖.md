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



##### ImportBeanDefinitionRegistrar



##### ⭐⭐⭐⭐⭐启动过程中的包扫描

springboot项目启动的时候，是如何将项目中用户自己设置的@component等自定义的bean扫瞄进容器的。

springboot, 如果没有配置scanner要扫描的包路径，默认是扫描springboot启动类所在的包，实现过程如下：

检查scanningPackages：

1. Spring SPI机制加载ApplicationContextInitializer，加载了ConfigurationWarningsApplicationInitializer.
2. ConfigurationWarningsApplicationInitializer执行initialize方法，在AbstractApplicationContext的beanFactoryPostProcessors（List）上放入了ConfigurationWarningsPostProcessor.
3. 在AbstractApplicationContext的invokeBeanFactoryPostProcessors方法中，执行ConfigurationWarningsPostProcessor的postProcessBeanDefinitionRegistry方法，在方法中，获取BeanFactory中已经存在的AnnotationBeanDefinition(启动类的BeanDefinition就是一个AnnotationBeanDefinition)，在AnnotationBeanDefinition上获取@ComponentScan注解的配置，从注解的配置中获取Scaner要扫描的packages，如果没有的话，将Springboot启动类的package添加到packages中。
4. 检查packages是否异常。

扫描指定的scanningPackages:

1. invokeBeanFactoryPostProcessors方法中执行BeanFactoryPostProcessor

2. 执行ConfigurationClassPostProcessor的postProcessBeanDefinitionRegistry方法。

3. 先从BeanDefinitionRegistry中获取所有的BeanDefinition,从这些BeanDefiniton中捞出来被@Configuration注解了的，下文以CBD代指。

4. 使用ConfigurationClassParser来解析所有的CBD.

5. ConfigurationClassParser的processConfigurationClass方法从CBD开始递归解析CBD以及被CBD引入的bean（引入方式由多种：@Component、@PropertySource、@ComponentScans、@ComponentScan、@Import、@ImportResource、@Bean）

   ```java
   protected void processConfigurationClass(ConfigurationClass configClass, Predicate<String> filter) throws IOException {
   		......
   		......
   		......
   		do {
   			sourceClass = doProcessConfigurationClass(configClass, sourceClass, filter);
   		}
   		while (sourceClass != null);
   
   		this.configurationClasses.put(configClass, configClass);
   	}
   ```

   

6. ConfigurationClassParser的doProcessConfigurationClass方法来解析每个CBD。解析CBD上面的以下注解：@Component、@PropertySource、@ComponentScans、@ComponentScan、@Import、@ImportResource、@Bean（方法、设置是interface中被@Bean注解的default方法，我直呼牛逼）

7. "Springboot启动过程中如何扫描指定的package并加载package下配置的bean"的答案已经在6中说的很清楚了，通过ConfigurationClassParser读取@Component配置，扫描basePackages包路径（如果没有配置，默认扫描Springboot启动类所在的package）下的配置的Spring bean（包括@Controller、@Service、@Configuration等等），扫描到这些bean之后，再调用ConfigurationClassParser的doProcessConfigurationClass方法进行递归扫描。

几个问题：

1. ConfigurationClassPostProcessor 单例 是在什么时候被放到BeanFactory中的？ -----> new AnnotationConfigServletWebServerApplicationContext()



##### ⭐⭐⭐⭐⭐获取bean时解决循环依赖：三级缓存

问题：

1. MergedBeanDefinition到底是什么鸡巴东西。。。
2. InstantiationAwareBeanPostProcessor
3. MergedBeanDefinitionPostProcessor
4. InstantiationAwareBeanPostProcessor
5. AutowiredAnnotationBeanPostProcessor
6. 

##### ⭐⭐⭐⭐⭐Bean的所有HOOK

不只postprocessor，还有ImportBeanDefinitionRegistrar、各种interface等。