Please follow the steps below to make the bus operational in your application.

# Create the Broker

```js
const ipcBusApi = require('electron-ipc-bus');
const ipcBroker = ipcBusApi.CreateIpcBusBroker();
ipcBroker
  .start()
  .then(() => connectBusClient(), (e) => handleBrokerError(e));
```
***NOTE : It is strongly recommended to create the Broker in a dedicated Node instance  
to avoid Main process overloading, please have a look at [this sample code](https://github.com/MichaelVasseur/electron-ipc-bus/blob/master/examples/test-app/Main.js#L482).***
# Create a client in all the processes
```js
const ipcBusApi = require('electron-ipc-bus');
const ipcBusClient = ipcBusApi.CreateIpcBusClient();
ipcBusClient
  .connect()
  .then(() => startMyApp(), (e) => handleBusError(e));
```