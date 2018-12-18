In this article, it will be shown the example application that can be found at:

https://github.com/sv-giampa/AgileRMI/tree/master/examples

On the client side, the application needs to get remote object stubs, to instruct the library which objects are exposed to the server, to setup failure observers which manage the networking nature of the application (for example, the failure observers can block some functionality of the client, to start a procedure to retry the connection, etc.) and some other network/RMI stuff. This configuration can be done only once at application startup, then the developer should not worry about the networking, but only about business implementation.

In this article, client functionalities are practically shown.

## 1. Let define the application business
At first, define the classes of the application, according to the Software Engineering principles (eg. create interfaces that define the operations and requirements of the relative implementations, using patterns, and so on).

The next interface defines the business operations exposed by the server:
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
On client, the goal is to get the stub of a server side implementation of the `Service` interface and to execute its methods remotely on the server, obtaining the result values back to the client. A particular goal is to attach a remote observer to the remote `Service` implementation, getting the code of that observer executed on the client, not on the server.

## 2. Get the RMI registry on client side
To get an RmiRegistry instance on client side, there is one single way: get a builder for the registry and build it. See the code below:
```
RmiRegistry registry = RmiRegistry.builder().build();
```
Now a registry with the simplest default configuration has been constructed and it is usable.

## 3. Attach failure observers
To manage the communication problem, write a separeted code, by impelmenting a failure observer and attaching it to the registry:
```
// attach failure observer to manage connection and I/O errors
registry.attachFailureObserver(new FailureObserver() {
	@Override
	public void failure(RmiHandler rmiHandler, Exception exception) {
		System.out.println("[FailureObserver] The object peer generated an error:\n" + exception);

		// retry the connection or do any other handling operation
	}
});
```

## 4. Publish the observer
Now, possessing the RmiRegistry instance, to expose the client implementation of the observer, the client must register the observer on its registry. Before all, let's define the observer implementation:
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
- Publish `o` explicitly in the RmiRegistry instance, binding it to a name:
```
registry.publish("myObserver", o, ServiceObserver.class);
```
- Publish `o`  explicitly in the RmiRegistry instance, without a name. It will be bound to a generated identifier (implicit binding):
```
registry.publish(o, ServiceObserver.class);
```
- Simply export the `ServiceObserver` interface at run-time (dynamic export):
```
registry.exportInterface(ServiceObserver.class);
```
- Mark the `ServiceObserver` interface as remote (static exporting):
```
import agilermi.configuration.Remote;
public interface ServiceObserver extends Remote {
      ...
```

Notably the third method won't know the actual observer implementation, because it is saying that the observer will be automatically remotely referenced when it is sent on the TCP stream, if and only if its formal invocation type is `ServiceObserver`. The third and the fourth operations in the above list should be preferred on client side, because the configurator code will not need to know the actual remote instances used by the application (e.g. the client can instantiate many observers during its life cycle). The third and the fourth operations are a conceptual assert: the `ServiceObserver` instances are observers whose code must be executed locally on the client, and this implies that all these instances must be remotely referenced. In standard Java RMI, this is achieved by extending the interface `Remote`, only, without run-time export of interfaces. But this is a static registration method that won't join the goal of this library to expose any interface, without implementing a specific one (as `Remote`) and without forcing its methods to declare the throwing of specific exceptions (as `RemoteException`). Note that the fourth manner to export objects in the above list is similar to the Java RMI manner to mark remote interfaces. Moreover, Agile RMI does not strictly need remote interfaces to throw agilermi.exception.RemoteException, because this is an unchecked exception. This choice is useful when we want turn into remote applications these ones that were not though to be remote. 

## 5. Get the stub of the remote object
To get the stub of the remote object there two ways:
- If the client application defines the same remote interfaces in the same packages as the server do, just get the stub indicating the identifier of the remote object and the address of the remote process (IP address + TCP port):
```
Service service = (Service) registry.getStub("<IP address>", <TCP port>, "<object id>");
```
- If the client application defines its own remote interfaces with different names or in different packages respect to the server, get the stub indicating also the interfaces which the local dynamic proxy must implement:
```
import client.myremotes.MyService;
... // other java code
        MyService service = (MyService) registry.getStub("<IP address>", <TCP port>, "<object id>", MyService.class);
... // other java code
```


## 6. Forget networking and RMI configuration
Now, the client has been configured. The developer can concentrate on the application business implementation without worrying about network or RMI. For this example simply start to use the remote service.
```
		// attach observer
		service.attachObserver(o);
		
		System.out.println("square(5) = " + service.square(5));
		
		System.out.println("5+8 = " + service.add(5, 8));

		//... other business jobs ...
```
Note that if the observer has been published thorugh the dinamic or static exporting of its interface, the creation of its instance can be done (and should be done, for responsibility division) after client configuration, that is in the business code.

## Notes
Let's go see the complete example code at: https://github.com/sv-giampa/CoarseRMI/tree/master/examples

Look at the client code. It stands the clean division beetween the configuration code and the business code.
