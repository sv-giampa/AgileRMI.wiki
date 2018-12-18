AgileRMI is a java library that implements Remote Method Invocation in a simple and lightweight way, without facing up with the Java RMI specification and code mobility. The used RMI protocol does not adhere to the Java RMI specification.

## Goals
The main goal of the library is to separate interests of connection management and business services implementation, that is, after the creation of the connection and the opportune configuration, the client must not worry about the communication details, it does not need to catch connection exceptions (like RemoteException in standard Java RMI), and the code that manages failures is substantially isolated from the business operations of the client. So that, just use remote objects like they are on local machine, and write apart the code that manages failures, without constraints on the business interfaces (like  the implementation or extension of the 'Remote' interface in Java RMI). Reaching this goal allows us to have many other characteristics, such as the possibility to turn legacy non-remote applications in remote ones or to build RMI applications for systems that do not support the standard Java RMI runtime.

Another important goal is to use a lightweight communication over a single TCP connection, allowing, when necessary, also the creation of more connections between two machines.

## Route
1. Continue to see the next articles first;
2. See the [https://github.com/sv-giampa/AgileRMI/tree/master/examples](examples) and, if interested, the [JUnit test project](https://github.com/sv-giampa/AgileRMI/tree/master/test/AgileRMI%20-%20Test) to know more about the libray at the practical level;
3. See the [JavaDoc](https://sv-giampa.github.io/AgileRMI/) for more detailed descriptions on the implementation;



