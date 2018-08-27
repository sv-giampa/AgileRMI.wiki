In this article the example application will be shown. The example code can be found at:

https://github.com/sv-giampa/CoarseRMI/tree/master/examples

On the client side, the application needs to get remote object stubs, to instruct the library which objects are exposed to the server, to setup failure observers which manage the networking nature of the application (for example, the observers can block some functionality of the client, to start a procedure to retry the connection, etc.) and some other network/RMI stuff. This configuration can be done only once at application startup, then the developer should not worry about the networking, but only about business implementation.

In this article, client functionalities are practically shown.

## 1. Let define the application business
At first, define the classes of the application, possibly using the Software Engineering principles (eg. create interfaces that define the operations and requisites of the relative implementations).

... TO BE CONTINUED ...