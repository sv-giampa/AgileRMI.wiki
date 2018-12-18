The server side programming must consider some aspect more than the client side, because in the server environmet the application is explicitly engineered to be a network application. For example, if we register a remote observer on the implementation of our business service, we must consider that the connection to the remote client can fall and that the observer must be manually removed from the internal data structure of the service. In these context, the failure observers attachable to the RmiRegistry and the utility methods exposed by the Rmihandler class are very helpful to deal with network errors or similar failures. In the next paragraphs, are shown the simplest steps to configure the server side by using Agile RMI.

# 1-2-3. Define business interfaces, build the registry and attach failure observers.
These initial steps are totally equal to their counter part on the client side. So that, see the initial three paragraphs on the previous ariticle [Client side programming](https://github.com/sv-giampa/AgileRMI/wiki/2.-Client-side-programming).

# 4. Publish the remote object
To publish our remote object on the server, we must assign it to a well known object identifier that the remote client applications can use to get their stubs for it. To do this we are obliged to publish the service in the following way, only:
```
// create the local instance of the remote object
Service service = new ServiceImpl();
// bind the object to a well known object identifier
registry.publish("service", service);
```

# 5. Enable the connection listener of the registry
This is the last step to get our server working. We must now start the TCP listener of the RmiRegistry instance to accept new incoming connections. To do this, on the registry instance we call the `enableListener()` method:
```
registry.enableListener(3031, false);
```
The first argument of the above method call is the TCP port on which we want to listen for incoming connection, and the second one set the daemon flag on the listener thread. In this example, we want to leave the `main()` method and let the listener thread to be the only one thread that keep alive our application. All the application logic on server side is in the objects that have been published in the registry at the server start.

# Conclusions
As you can see, the configuration of the server is very simple, but in many cases we must write some code in our FailureObserver instances that is just a little bit more complex than a simple println(), to deal with network errors that can cause inconsistent states of the internal data structures of our application. This is a little more advanced argument that anyone who really used Java RMI in past knows how to deal with. It will be argued in the next pages of this wiki.