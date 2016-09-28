As stated in several places, when a client server receives a Proxy from a remote server the following happens:

1. the remote server remembers that this client is interested in the following exported object

2. the client remembers that he has an interest in the following remote object from that remote server


Starting that moment, a period check happens from both side.

* At client side, a ping is done to the server with the list of all object ids. If the ping fails or the objects were not exported any more, then the client stops pinging

* At server side, a verification is done to make sure that the client pinged since last period check. If not, then the client is considered as dead or stopped, and a listener is called in order to take the correct actions. An example can be to unexport the objects.
