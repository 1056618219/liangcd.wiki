ehcache直接在jvm虚拟机中缓存，速度快，效率高；但是缓存共享麻烦，集群分布式应用不方便。
redis是通过socket访问到缓存服务，效率比ecache低，比数据库要快很多，处理集群和分布式缓存方便，有成熟的方案。
如果是单个应用或者对缓存访问要求很高的应用，用ehcache。
如果是大型系统，存在缓存共享、分布式部署、缓存内容很大的，建议用redis。

`<cache name="FunctionCache" //缓存的名称`  
    `eternal="false"  //是否永驻内存`  
    `maxElementsInMemory="500" //内存缓存中最多可以存放的元素`  
    `overflowToDisk="false" //内存不足时是否缓存到磁盘`  
    `diskPersistent="false" //是否持久化磁盘缓存`  
    `timeToIdleSeconds="3600" //失效前允许闲置时间，单位秒`  
    `timeToLiveSeconds="3600" //失效前允许存在时间，单位秒`  
    `memoryStoreEvictionPolicy="LRU" //达到 maxElementsInMemory后的清理策略>`  
`</cache>`

内存存储与释放策略,即达到maxElementsInMemory限制时,Ehcache会根据指定策略清理内存，共有三种策略,分别为LRU(最近最少使用)、LFU(最常用的)、FIFO(先进先出)。