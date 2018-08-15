# CoarseRMI Wiki
CoarseRMI is a java library that implements Remote Method Invocation in a simple and lightweight way, without facing up with the Java RMI specification and code mobility.

## Goals
The main goal of the library is to separate interests of connection management from business service implementation, that is, after the creation of the connection and the opportune configuration, the client must not worry about the communication details, must not catch connection exceptions (like RemoteException in standard Java RMI), and the code that manages failures is substantially isolated from the business operations of the client. So that, just use remote objects like they are on local machine, and write apart the code that manages failures, without constraints on the business interfaces (like  the implementation or extension of the 'Remote' interface in Java RMI).

Another important goal is to use a lightweight communication over a single TCP connection, allowing, when necessary, also the creation of more connections between two machines.

## The main components of the library
TO BE CONTINUED
