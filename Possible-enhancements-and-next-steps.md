###More listeners
We can have more listeners that will indicate more what's happening and the decisions took by the server.
Example:
* an object is un/exported
* a client request done, an answer received, an error happened
* an error happened when client pinging, or a ping was successful
* ...

###Use other marshalling than ObjectOutputStream/ObjectInputStream
Use Protobuf or Kyro. As Netty allows it, we can dynamically check the request type and use the correct Object un/marshaller. We will just have to replicate the same logic that we have in ObjectOutputStream/ObjectInputStream within these new Object un/mashallers. This will allow us to have RMI with Protobuff/Kyro and Netty ...

###Allow to customize more Netty 
We could be interested in different type of handlers, different protocol types, ...