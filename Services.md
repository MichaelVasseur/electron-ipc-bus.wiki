Services ease RPC implementation in an Electron-based application.

The ***Service*** object is a server-side object that is associated to an ***implementation instance***.  
All methods from this instance will be invokable from anywhere in the application via the bus.  
Moreover, if this instance inherits from  ***EventEmitter***, the service will publish any emitted event.  
A service is identified by its name. ***NOTE : There should be only one service with a given name***.

For example, we would like to expose the following object to the bus.
```js
function TimeServiceImpl() {
    EventEmitter.call(this);
    this.getCurrent = function(source) {
        console.log(`<MAIN> Service time is serving '${source}' with the current time !`);
        const currentTime = new Date().getTime();
        this.emit('currentTime', currentTime);
        return currentTime;
    };
}
const timeServiceImpl = new TimeServiceImpl();
```
See below how to create nd start the related service :
```js
const timeService = ipcBusApi.CreateIpcBusService(ipcBusClient, 'time', timeServiceImpl);
timeService.start();
```

# Client-sides
To access a service, the client creates a proxy with the desired service's name.