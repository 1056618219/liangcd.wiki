<?xml version="1.0" encoding="UTF-8"?>
<ehcache xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:noNamespaceSchemaLocation="http://ehcache.org/ehcache.xsd">
 
    <cache name="sa_code_name_t"     缓存的名称，可以通过指定名称获取指定的某个Cache对象
           maxElementsInMemory="10000"   内存中允许存储的最大的元素个数，0代表无限个
           eternal="false" 设置缓存中对象是否为永久的，如果是，超时设置将被忽略，对象从不过期。根据存储数据的不同，例如一些静态不变的数据如省市区等可以设置为永不过时
           timeToIdleSeconds="120"  设置对象在失效前的允许闲置时间（单位：秒）。仅当eternal=false对象不是永久有效时使用，可选属性，默认值是0，也就是可闲置时间无穷大。
           timeToLiveSeconds="120"  缓存数据的生存时间（TTL），也就是一个元素从构建到消亡的最大时间间隔值，这只能在元素不是永久驻留时有效，如果该值是0就意味着元素可以停顿无穷长的时间。
           overflowToDisk="false"  内存不足时，是否启用磁盘缓存。
           diskPersistent="false" 是否在VM重启时存储硬盘的缓存数据。默认值是false。
           diskExpiryThreadIntervalSeconds="120" 磁盘失效线程运行时间间隔，默认是120秒。
           memoryStoreEvictionPolicy="LRU">
    </cache>
 
</ehcache>


cache ：自定的缓存，当自定的配置不满足实际情况时可以通过自定义（可以包含多个cache节点）
clearOnFlush：内存数量最大时是否清除。
maxEntriesLocalDisk：当内存中对象数量达到maxElementsInMemory时，Ehcache将会对象写到磁盘中。
maxElementsOnDisk：硬盘最大缓存个数。
diskSpoolBufferSizeMB：这个参数设置DiskStore（磁盘缓存）的缓存区大小。默认是30MB。每个Cache都应该有自己的一个缓冲区。


在application.yml中配置使用Ehcache
spring:
 #缓存配置
 cache:
   ehcache:
     config: classpath:config/ehcache.xml



项目使用的缓存为springboot的默认缓存
 springboot启动类，配置
@EnableCaching
@EnableEurekaClient
这两个缓存注解

@EnableEurekaClient
@EnableCaching

@EnableTransactionManagement

public class MaintainApplication {

    public static void main(String[] args) {

        SpringApplication.run(MaintainApplication.class, args);

    }



}
}

3.对应使用缓存类添加
@CacheConfig()启用注解
cacheNames = {"sa_code_name_t_cache"} 这个参数说明缓存名称
对应方法添加
@Cacheable说明这个方法使用注解
(key = "targetClass + methodName + #p0 + #p1")说明通过方法名和参数找到唯一序列
@CacheEvict(value="sa_code_name_t_cache",allEntries=true) 说明清除缓存
value="sa_code_name_t_cache"说明清除缓存名称
allEntries=true说明清除全部缓存

@CachePut更新缓存
@CachePut
p
public int updateValueByKey(String configKey, String configValue) {

    return saSystemConfigMapper.updateByConfigKey(configKey,configValue);

}