### ServerAddress
Any server is uniquely identified by its address composed of a host and a port.

### ObjectAddress
Once an object is exported it is uniquely identified by:

* the sever address where it is exported
* a unique object id in that server. The object id can be provided by the caller to the export method

### Server object
It abstracts a server and is the entry point of the local or the remote server. It contains and handles all the resources, the Netty channels, threads, object references needed to export objects to other remote servers that will behave like cliens.

### Registry object
It abstracts the registry of the exported objects. Any server has one registry associated that can be remotly queried to get remote proxies of object.

### ClientGC
When a server that is behaving like a client receives a remote proxy from a server, it keeps locally a reference to the remote object id. It has locally all the ids of remote proxies it had.
The client GC periodically pings the remote server GC with the local ids in order to inform the remote server that the client has interests in them.

### ServerGC
Server GC is the counterpart of the client GC. It keeps locally all the ids of the exported objects that it sent to clients. And when the clients dies or stop showing interest in these ids, it notifies a ClientInterestListener.

### Netty handlers
Netty handlers are the bridge between Netty and **microsofia-rmi**. They implements the following functionnalities:

* Close a channel when there is an error and notify the client or the server
* Marshal an object using ObjectOutputStream
* Unmarshal an object using ObjectInputStream

### InvocationRequest and InvocationResult
Only these objects are marshalled from the client to the server, and back from the server to the client. They contain the request and a unique id used to be returned with the result.

### ClientInvoker and ClientConnections
When a proxy to a remote object is called, ClientInvoker handles the call and does the following:

1. Take from the pool of channel a free channel
2. Generates a unique request id and sends it through the channel
3. Waits for a result with the same id to return
4. Free the channel and returns it in the pool
5. Throw the returned exception or return a result object