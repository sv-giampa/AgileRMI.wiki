# CoarseRMI Wiki
CoarseRMI is a java library that implements Remote Method Invocation in a simple and lightweight way, without facing up with the Java RMI specification and code mobility.

## Goals
The main goal of the library is to separate interests of connection management and business services implementation, that is, after the creation of the connection and the opportune configuration, the client must not worry about the communication details, must not catch connection exceptions (like RemoteException in standard Java RMI), and the code that manages failures is substantially isolated from the business operations of the client. So that, just use remote objects like they are on local machine, and write apart the code that manages failures, without constraints on the business interfaces (like  the implementation or extension of the 'Remote' interface in Java RMI).

Another important goal is to use a lightweight communication over a single TCP connection, allowing, when necessary, also the creation of more connections between two machines.

## The main components of the library
The library exposes two main components: 
- ObjectPeer: manages the connection between the local machine and the remote one;
- ObjectRegistry: is used to publish objects, to set which interfaces must be automatically referenced and to attach failure observers;
- FailureObserver: is the interface to implement to create the object that deals with communication failures.

### The ObjectPeer class
The ObjectPeer is the component that manages the connection beetween two machines over a TCP socket. On creation, it starts a sender thread and a receiver thread. The first send invocation requests and responses. The second receives the same invocation requests and responses and invokes the requested methods. The sender serialize argument and return objects, and automatically creates remote references for remote objects both on client and server, when it is necessary. The receiver deserialize argument and return objects, and creates new stubs for the received references to remote objects.

An ObjectPeer can be created through its constructor ObjectPeer(Socket, ObjectRegistry), that receives the TCP socket of the connection, and the registry where remote object must be published, or it can be created through the following static methods of the class ObjectPeer:
- `connect(String address, int port)`
- `connect(String address, int port, ObjectRegistry registry)`

Both create a new TCP socket and pass it to the constructor of ObjectPeer. The first assigns to the ObjectPeer a new empty ObjectRegistry, the seconds assigns the passed registry to it.

The ObjectPeer exposes the following instance methods:
- `<T> T getStub(String objectId, Class<T> stubInterface)`:
this method is called on a connected ObjectPeer. It is a factory method used to create new stubs representing remote objects. To identify a remote object a stub needs the remote object identifier (first parameter). The fatory methods must know the Java interface (second parameter) whose methods represent the remotely exported methods on the server for the remote object. The method returns an object of that interface that is ready to be used. All the stubs returned by this method are directly backed by the ObjectPeer which created them. The ObjectPeer worries about collecting invocations from its stubs and about sending them the responses by the remote objects they represent.

- `void dispose()`:
Destroys the ObjectPeer and frees all the resources used by it. After a call to this method the ObjectPeer is no longer usable to get new stubs. The stubs backed by a disposed ObjectPeer becomes unusable and any call to a method of these stubs returns default value of its return type: _null_ for non primitive types, _0_ for all primitive types, that is _false_ for boolean types. A call to this method does signals a failure with PeerDispositionException to the attached failure observers.

- `boolean isDisposed()`:
returns true if the ObjectPeer has been disposed and it is no longer usable, due to a call to the `dispose()` method or to a communication failure. It returns false if the ObjectPeer is up.

TO BE CONTINUED
