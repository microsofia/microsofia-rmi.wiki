The aim of this project is to be a super set of Java RMI features without the restrictions that Java RMI has.

Here is a non exhaustive list of features:
* Export an object and remotly call it using its interface
* The remote object can be exchanged easily in the object parameters
* Customize the classloader used while unmarshalling
* Customize sockets and server sockets creation
* Have a distributed GC in order to free resources and exported objects

Here is a non exhaustive list of restrictions that microsofia-rmi doesn't have:
* No restriction on the interface, or the exception that the interface throw
* Total mastery of the object lifecycle, its id, and when its clients died
* Thanks to Netty NIO is used at socket layer which leads to much better performance
