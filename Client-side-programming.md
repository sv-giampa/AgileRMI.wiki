In this article the example application will be shown. The example code can be found at:

https://github.com/sv-giampa/CoarseRMI/tree/master/examples

On the client side, the application needs to get remote object stubs, to instruct the library which objects are exposed to the server, to setup failure observers which manage the networking nature of the application (for example, the observers can block some functionality of the client, to start a procedure to retry the connection, etc.) and some other network/RMI stuff. This configuration can be done only once at application startup, then the developer should not worry about the networking, but only about business implementation.

In this article, client functionalities are practically shown.

## 1. Let define the application business
At first, define the classes of the application, possibly using the Software Engineering principles (eg. create interfaces that define the operations and requirements of the relative implementations).

The next interface define the business operations exposed by the server:
```
public interface Service {

	int square(int x);
	
	double add(double x, double y);
	
	void printlnOnServer(String message);
	
	void startObserversCalls();

	void attachObserver(ServiceObserver o);
	
	void detachObserver(ServiceObserver o);
	
}
```

The following interface define the operations for the observers used by the previous one:
```
public interface ServiceObserver {
	void update(Service service);
}
```
On client, the goal is to get the stub of a server side implementation of the `Service` interface and execute its methods remotely on the server, obtaining the result value back to the client. A particular goal is to attach a remote observer to the remote `Service` implementation, getting the code of that observer executed on the client, not on the server.

## 2. Get the object registry on client side
To get an ObjectRegistry instance on client side, there are more ways:
#### 2.1. Using the UnifiedClient class
Using the UnifiedClient class is the simplest way:
```
ObjectRegistry registry = UnifiedClient.getRegistry();
```
All the stubs created by UnifiedClient use this registry.

See the [2. Simplest Server and Client configurations](https://github.com/sv-giampa/CoarseRMI/wiki/2.-Simplest-Server-and-Client-configurations) article.

#### 2.2. Creating a new ObjectPeer
Create a new object peer and get its new empty registry:
```
ObjectPeer peer = ObjectPeer.connect(address, port);
ObjectRegistry registry = peer.getRegistry();
```
or create a registry manually then the ObjectPeer instance:
```
ObjectRegistry registry = new ObjectRegistry();
ObjectPeer peer = ObjectPeer.connect(address, port, registry);
```

## 3. Attach failure observers
To manage the communication problem, write a separeted code, by impelmenting a failure observer and attaching it to the registry:
```
// attach failure observer to manage connection and I/O errors
registry.attachFailureObserver(new FailureObserver() {
	@Override
	public void failure(ObjectPeer objectPeer, Exception exception) {
		System.out.println("[FailureObserver] The object peer generated an error:\n" + exception);
	}
});
```

## 4. Publish the observer
Now, possessing the ObjectRegistry instance, to expose the client implementation of the observer, the client must register the observer on its registry. Before all, let's define the observer implementation:
```
ServiceObserver o = new ServiceObserver() {
	int counter = 0;

	@Override
	public void update(Service test) {
		counter++;
		System.out.println("TestObserver callback #" + counter);
	}
};
```
There are three ways to register the observer on the registry:
- Publish `o` respect to the `ServiceObserver` interface, binding it to a name:
```
registry.publish("myObserver", o, ServiceObserver.class);
```
- Publish `o` respect to the `ServiceObserver` interface, without a name (it will be bound to a generated identifier):
```
registry.publish(o, ServiceObserver.class);
```
- Simply set the automatic referencing for the `ServiceObserver` interface:
```
registry.setAutoReferenced(ServiceObserver.class);
```
Notably the third method won't know the actual observer implementation, because it is saying that the observer will be automatically remotely referenced at the sending time, if and only if its formal invocation type is `ServiceObserver`. This mechanism should be preferred on client side, because the configurator code does not need to know the actual objects used by application. The third method is a conceptual assert: the `ServiceObserver` instances are observers and this imply that all these instances must be remotely referenced. In standard Java RMI, this is achieved by extending the interface `Remote`. But this is a static registration method that won't join the goal of this library to expose any interface, without implementing a specific one (as `Remote`) and without forcing its methods to declare the throwing of specific exceptions (as `RemoteException`).

## 5. Get the stub of the remote object
To get the stub of the remote object there two ways, according to the method you used to obtain the registry:
- Get the stub from UnifiedClient (the simplest way):
```
Service service = UnifiedClient.getStub(address, port, "serviceName", Service.class);
```
- Get the stub from ObjectPeer instance (if you created ObjectPeer manually):
```
Service service = peer.getStub("serviceName", Service.class);
```

## 6. Forget networking and RMI configuration
Now, the client has been configured. The developer can concentrate on the application business implementation without woorying about network or RMI. For this example simply start to use the remote service.
```
		// attach observer
		service.attachObserver(o);
		
		System.out.println("square(5) = " + service.square(5));
		
		System.out.println("5+8 = " + service.add(5, 8));

		//... other business jobs ...
```
Note that if the observer has been published thorugh the automatic referencing mechanism, the creation of its instance can be done (and should be done) after client configuration.

## Notes
Let's go see the complete example code at:

https://github.com/sv-giampa/CoarseRMI/tree/master/examples

See, in the client code, the clean division beetween the configuration code and the business code.

... TO BE CONTINUED ...