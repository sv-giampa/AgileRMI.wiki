The Agile RMI framework provides the necessary classes and interfaces to set up authentication and authorizaton to access remote objects.

Authentication and authorization are supported at the level of the RMI protocol. In this way we can set authentication and authorization policies directly on the remote objects that we publish in the registry. To deal with authorization and authentication we simply need to implement the Authenticator interface in the agilermi.authentication package:

```
public interface Authenticator {

	boolean authenticate(InetSocketAddress remoteAddress, String authId, String passphrase);

	boolean authorize(String authId, Object object, Method method);

}
```

The `authenticate()` method is used to authenticate a remote client/peer when a new connection with that machine starts. It must return true if the incoming client has been authenticated, false otherwise. The remote machine sends its authentication details (authentication identifier and authentication passphrase) to us and the RmiHandler provides them and the remote address (InetSocketAddress) to our Authenticator implementation. So that we can implement our new authentication mechanism or we can query an existing authentication system or a database, giving to our authenticator implementation the role of adapter between the Agile RMI runtime and the existing authentication system. Receiving the remote address, allows us to track the currently authenticated users because we can add a failure observer to our Authenticator (a failure observer that we attach to the RmiRegistry) to catch the logout of the remote machines (when the connection is closed).

The `authorize()` method is used to establish authorization policies. The RmiHandler uses it to query our Authenticator implementation for the authorization of the invocation of the given method on the given object by the given authentication identifier. It must return true if the invocation is authorized, false otherwise.

The Agile RMI framework includes a standard, non-scalable, in-RAM implementation of the Authenticator interface: the StandardAuthenticator class. In the next paragraph, the specifics of the StandardAuthenticator class will be shown.

## The StandardAuthenticator class
This class provides a basic implementation of the Authenticator interface. An instance of this class is a serializable data structure that stores authentication and authorization information. It allows to register new users, new user roles, and allows to specify authorization policies basing on registered user roles or on sigle users. This class does not automatically persists data. It is responsibility of the invoker to persist this structure writing it in an ObjectOutputStream. So that also for data loading. This class might be useful for applications that do not need a very large authentication and authorization system.

## Server authentication example
Here we can see how to set authentication in our Agile RMI appllication. On the server side we must build the RMI registry and set our authenticator at building time (in the example we use the StandardAuthenticator implementation):
```
StandardAuthenticator authenticator = new StandardAuthenticator();

// register some user-passphrase couple
// the 'register()' method is exported by the StandardAuthenticator implementation
authenticator.register("userId", "passphrase");
// ...register how many users you want...

// attach the authenticator to the registry at construction time
RmiRegistry registry = RmiRegistry.builder().setAuthenticator(authenticator).build();
registry.enableListener(3031);
```

## Set authentication on client side
On client side we need to provide authentication data for new outcoming connections. The RmiRegistry class exports the setAuthentication() method that allows to assign an authentication identifier and a passphrase to a specific host name and port. So, Each host name/port couple is mapped to its authentication information. In fact, the local machine, in the most general case, is a node or a peer of a RMI network where each node has different credentials to access remote objects that are located on different machines.
To connect our sample client to the sample server above we need to associate credentials to the server host name/port:

```
// set authentication to access remote machine
RmiRegistry registry = RmiRegistry.builder().build();
registry.setAuthentication("192.168.1.2", 3031, "userId", "passphrase");

// get a stub for a remote object
MyInterface stub = (MyInterface) registry.getStub("192.168.1.2", 3031, "myRemoteObject");

```
In the above example, the registry tries to solve the host name of the specified address when invoking the setAuthenticaton() method, then associates the authentication information to that remote machine. If the host name cannot be resolved, it uses the given address or host name.