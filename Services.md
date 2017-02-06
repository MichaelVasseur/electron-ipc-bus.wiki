Services ease [RPC](https://en.wikipedia.org/wiki/Remote_procedure_call) implementation in an Electron-based application.

The ***Service*** object is a server-side object that is associated to an ***exposed instance***.  
All methods from this instance will be invokable from anywhere in the application via the bus.  
Moreover, if this instance inherits from  ***EventEmitter***, the service will publish any emitted event.  
A service is identified by its name. ***NOTE : There should be only one service with a given name***.
# Internals
![Service's internals](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Service_Internals.png)  
## Making a remote call
- The service is created
- The service is started, it subscribes to its call channel (ex: ***/service/time/call*** for the service ***time***).
- The client sends a request on the service's call channel.
- The service decodes the request and executes the given method on the exposed instance.
- The service send sthe returned value to the request's reply channel.
- The client is notified via the promise

## Receiving remote events
- The service is started, it overloads the exposed instance's emit() method to intercept emitted events
- The proxy is created, it subscribes to the service's event channel (ex: ***/service/time/event*** for the service ***time***).
- The exposes instance emits event
- The service intercepts the emitted event and sends it on service's event channel
- The exposed instance emits the event : related server-side listeners are invoked
- The proxy receives the event and emits it : related client-side listeners are invoked.

# Example
For example, we would like to expose the following instance to the bus.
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
To make this instance exposed :
```js
const timeService = ipcBusApi.CreateIpcBusService(ipcBusClient, 'time', timeServiceImpl);
timeService.start();
```
To connect to this instance :
```js
const timeServiceProxy = ipcBusApi.CreateIpcBusServiceProxy(ipcBusClient, 'time', 500);
```
To call the ***getCurrent()*** method :
```js
timeServiceProxy
  .call('getCurrent', 'I am the Source !')
  .then(
     (currentTime) => console.log(`Current time = ${currentTime}`),
     (err) => console.error(`Time service returned error : ${err}`));
```
To listen to ***currentTime*** event :
```js
timeServiceProxy.on('currentTime', () => console.log(`<MAIN> Received 'currentTime' event from Time service`));
```