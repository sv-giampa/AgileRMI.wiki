# Addition of custom communication layers in Agile Rmi

To customize network communication at the underlying levels of Agile RMI there are two options:
- implement your own socket factory (or use an existing one);
- implement a protocol endpoint.

In both cases you need to attach an implementation to the RMI registry at construction.

## Implementing and attaching a custom socket factories
The standard Java Development Kit provides a useful network framework (java.net package) that uses the Abstract Factory design pattern enabling creation of new socket implementations. The JDK itself uses this pattern to provide an abstract factory for SSL sockets, which allow to implement the policies of the Secure Socket Layer (SSL) protocol on top of the TCP protocol. So, any external library that supports the socket abstract factories enables easy customization of underlying protocols. Of course, Agile RMI is not lacking in this.

Agile RMI comes with a default implementation of SSL socket factory, based on the abstract classes of the JDK. The two factories for client and server sockets are placed in the 'agilermi.communication' package. They are:
- the DefaultSslSocketFactory class for client sockets.
- the DefaultSslServerSocketFactory class for server sockets.
This implementation enables the use of all supported secure protocols provided by the current runtime, and uses the certificates that the current Java environment comes with. The use of these class can create a good deterrent effect against man-in-the-middle attacks, but it is not 100% secure, due to the used certificates and it does not allow to set particular security levels. So, these implementations can be useful for small applications, but for larger applications that serve many many users, it is better to use custom SSL certificates and custom SSL factory implementations. Read something other about SSL socket factories on the Oracle sites.
For the following example, we use the default SSL implementation in Agile RMI, but any socket factory can be used:
'''
SocketFactory socketFactory = new DefaultSslSocketFactory();
ServerSocketFactory serverSocketFactory = new DefaultSslServerSocketFactory();

RmiRegistry registry = RmiRegistry.builder().setSocketFactories(socketFactory, serverSocketFactory).build();
'''
In the example above, we create instances of our socket factories and attach them to the registry at construction time.

## Implementing and attaching a protocol endpoint
The agilermi.communicaton package exports the concept of protocol endpoint. A protocol endpoint represents an implementation of a protocol layer such as TCP. The role of a protocol endpoint is to communicate with the other machine by using the implemented protocol, exchanging metadata, information regarding the particular state in which the protocol actually is and adding header to the application data ot to the data stream. Sometimes, it is enough to create the input and the output stream objects that transform application data according to the protocol specifics or add some header byte to them. In other cases, it is necessary to make a real communication with the remote endpoint to exchange protocol state and other information, as it happeans in the IPv4 protocol, for instance. In these cases, the endpoint needs to know both the output and the input streams. An endpoint knows both of them and it can implement the communication procedures.



'''