###ServerGCTimeout
This is the period used by the server GC to check if the client has pinged and showed interested in his already received exported objects. The default value is 20mn.

###ClientGCPeriod
This is the period used by the client GC to ping the server GC and show interests in exported objects. The default value is 2mn.

###ClientGCExceptionThreshold
While client GC is pinging server GC, it might have a network error. It will retry as much as this threshold allows it before considering that the server is down and stops pinging.

###GenericObjectPoolConfiguration
When doing client calls, the server uses a pool of channel to the remote called server. This object is used to configure the pool which implementation is [Apache commons pool](https://commons.apache.org/proper/commons-pool/apidocs/org/apache/commons/pool2/impl/GenericObjectPoolConfig.html)
