AgileRMI is a java library that implements Remote Method Invocation in a complete and lightweight way.

## Main Components
Agile RMI allows to build secure and complex network applications by exporting its Remote Method Invocation protocol to the application domain. More precisely, Agile RMI places itself at the top of the protocolar stack. Moreover, the library allows to customize its underlying protocolar layers through a set of components and classes. In the following diagram, it is clear where the Agile RMI core is placed and what protocols and components it uses:

![](https://github.com/sv-giampa/AgileRMI/raw/master/diagrams/components.bmp)

All the boxes placed just under the RMI/RPC box, represent the underlying protocols, starting from the protocols provided by the TCP/IP stack, traversing cryptography protocols, ending with the top levels protocols that applyies generic data transformations. The last protocol, as anticipated, is the RMI or RPC protocol. The orange box on the right side, represents an authentication and authorization sub-system that the RMI/RPC protocol uses to identify, authenticate and authorize users to access the remote objects, methods and procedures. In the best case, the authentication/authorzation sub-system uses a database to store information about users and authorizations. Each colored box in the diagram (except the TCP/IP stack box) has some keyword in square brackets that indicates the components provided by Agile RMI to customize that stage. For example, for RMI/RPC box, Agile RMI uses its own core to provide the Remote Method Invocation directly to the application.
For other stages Agile RMI provides customization in the following manners:
- it uses its Protocol Endpoint Factories (see agilermi.communication.ProtocolEndpointFactory interface) to allow the developer to customize the data transformation stage or to provide its own underlying protocol;
- it uses implementation of the SocketFactory and ServerSocketFactory classes of the JDK to customize sockets creation, for example when a specific SSL configuration is needed;
- it uses custom implementations of its agilermi.authentication.Authenticator interface, provided by the developer, to authenticate and authorize users. In the best case, the developer provides an instance of Authenticator that is an adapter that accesses an existing authentication system (for example, the authentication system implemented for the specific application domain).

## Route
1. Continue to see the next articles first;
2. See the [examples](https://github.com/sv-giampa/AgileRMI/tree/master/examples) and, if interested, the [JUnit test project](https://github.com/sv-giampa/AgileRMI/tree/master/test/AgileRMI%20-%20Test) to know more about the library at the practical level;
3. See the [JavaDoc](https://sv-giampa.github.io/AgileRMI/) for more detailed descriptions on the implementation.



