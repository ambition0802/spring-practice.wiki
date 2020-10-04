# RowBound

分页信息  offsey limit

# 基础支持

TypeHandlerRegistry,处理javaType和jdbcType之间的转换，考虑了子类没有TypeHandler就继承父类的TypeHandler集合（为什么是集合呢，因为一个java类型，可能对应多个jdbc类型，比如String对应char、varchar）

# Mybatis一次查询过程的流程

# 设计模式

### 策略模式

![image-20200812165453236](D:\开发工具\Typora\local_user_images\image-20200812165453236.png)

还有RoutingStatementHandler

还有DefaultSqlSession（[MyBatis中的策略模式](https://cxis.me/2019/07/08/MyBatis中的策略模式/)）

### 建造者模式

BaseBuilder，CacheBuilder(这个实现，建造者模式的味儿很重，挺好的。)

### 门面设计模式

SqlSession

### 装饰者模式

CachingExecutor

### 模板方法模式

BaseExecutor

### 责任链模式

mybatis插件（拦截器，interceptor。interceptor-chain）



### 模板方法模式

![image-20200813154742277](D:\开发工具\Typora\local_user_images\image-20200813154742277.png)

### 适配器模式

日志模块

### 代理模式

BaseJdbcLogger---> ConnectionLogger---->PreparedStatementLogger

通过代理模式，实现AOP，给原有的逻辑增加日志打印的功能。

### 单例模式

VFS（virtual file system 虚拟文件系统）

饿汉单例和懒汉单例

懒汉单例除了 double check + volatile的写法之外，还有这种写法👇

![image-20200814110341828](D:\开发工具\Typora\local_user_images\image-20200814110341828.png)

### 工厂模式

DataSourceFactory

### 组合模式

SqlNode（各种SqlNode的实现）

组合模式----->树形结构------>递归



# 缓存

##### 自定义缓存实现

![image-20200816111043020](D:\开发工具\Typora\local_user_images\image-20200816111043020.png)



### 1级缓存与辅助嵌套查询的结果集设置

```java
 public <E> List<E> query(MappedStatement ms, Object parameter, RowBounds rowBounds, ResultHandler resultHandler, CacheKey key, BoundSql boundSql) throws SQLException {
    ErrorContext.instance().resource(ms.getResource()).activity("executing a query").object(ms.getId());
    if (closed) {
      throw new ExecutorException("Executor was closed.");
    }
    if (queryStack == 0 && ms.isFlushCacheRequired()) {
      clearLocalCache();
    }
    List<E> list;
    try {
      queryStack++;
      list = resultHandler == null ? (List<E>) localCache.getObject(key) : null;
      if (list != null) {
        handleLocallyCachedOutputParameters(ms, key, parameter, boundSql);
      } else {
        list = queryFromDatabase(ms, parameter, rowBounds, resultHandler, key, boundSql);
      }
    } finally {
      queryStack--;
    }
    if (queryStack == 0) {
      for (DeferredLoad deferredLoad : deferredLoads) {
        deferredLoad.load();
      }
      // issue #601
      deferredLoads.clear();
      if (configuration.getLocalCacheScope() == LocalCacheScope.STATEMENT) {
        // issue #482
        clearLocalCache();
      }
    }
    return list;
  }
```



### 一级缓存

BlockingCache(减少并发情况下查询同一条数据时对数据库的访问)

### 二级缓存

CachingExecutor通过TransactionalCacheManager、TransactionalCache（其中的entriesMissedInCache是为BlockingCache释放锁设计的。BlockingCache保证了一个缓存同时只能有一个事务在读，达到了数据库事务 不可重复读的效果）来兼容事务，保证事务之间相互隔离，防止脏读的出现。<b>PDF 355页码</b>。

关于数据库事务隔离级别以及脏读、幻读、不可重复读的问题，可以结合这篇blog看看[数据库事务隔离级别](https://juejin.im/post/6844903670916579336)

### 直接调用，与集成在Spring容器中调用的过程有什么区别，在一级缓存的生效上有什么区别

### SqlSession会话外更新数据库，如何保证数据一致性

![image-20200805203251622](D:\开发工具\Typora\local_user_images\image-20200805203251622.png)

### Mybatis Sql执行过程的事务

### 有1，2级缓存如何保证事务一致性



### 数据库事务



# Mybatis插件Plugin

PgHelper，国人实现的一个Mybatis查询分页插件。（在VT2的使用中遇到过一个bug，是在查询流水线可用的模块的接口中，明天去公司看看，记录下，不然凶案在已经不知道忘记到哪里去了。）

# 结构设计 & 执行流程

参数的绑定最终也是通过TypeHandler（DefaultParameterHandler作为入口）来完成的，mybatis中内置了一大堆TypeHandler，连LocalDateTimeTypeHandler都有，一开始我还想着要不要自己先把LocalDataTime转成字符串。

# mybatis知识点框架

https://www.processon.com/view/link/5ec733afe0b34d5f2622a684#map



### JAVA中的四种引用类型

Mybatis中的SoftCache中就用到软引用。



# 结果集属性懒加载

动态代理（使用的是cglib或javassist）

# Mybatis与Spring集成

Springboot的autoConfig包机制

