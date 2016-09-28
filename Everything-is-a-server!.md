As you have understood now, everything is a server! 

* To export an object, a Server object should be created.
* To local a remote object, a local server object should be created, and used to locate the remote Server, then the remote object by its id

###Proxy
Java Proxy(s) are used when marshalling exported objects. That's why when we export an object, we need to provide the interfaces that will be used by the Proxy.

###Real object replacement
When unmarshalling a Proxy, there is a check to see if the proxy that we are pointing to is exported in the local server. And if it is the case, the real object is returned instead of the proxy. This is a performance enhancement!

