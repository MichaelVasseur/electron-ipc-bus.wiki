Services ease RPC implementation in an Electron-based application.
# Server-side
The ***Service*** object is a server-side object that is associated to an ***implementation instance***.  
All methods from this instance will be invokable from anywhere in the application via the bus.  
Moreover, if this instance inherits from  ***EventEmitter***, the service will publish any emitted event.  
A service is identified by its name. ***NOTE : There should be only one service with a given name***.
# Client-side
To access a service, the client creates a proxy with the desired service's name.