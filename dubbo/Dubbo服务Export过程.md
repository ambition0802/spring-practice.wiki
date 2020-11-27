##### Dubbo服务方配置信息（比如注册中心地址，dubbo应用名）

Dubbo服务暴露时通过ServiceBean。ServiceBean实现InitializingBean+ApplicationAware，来获取Dubbo的ApplicationConfig、RegistryConfig等信息（通过DubboNamespaceHandler被解析放入Spring Context中）



<font color="red">ServiceBean的实例是如何和对应的实现类实例绑定的？即ServiceBeana的ref字段是如何设置的。</font>