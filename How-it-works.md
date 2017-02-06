The bus created by ***electron-ipc-bus*** must be accessible by all processes (even sandboxed Renderer processes).  
However, the following constraints must be taken into account :
- ***The sandboxed Renderer processes can only communicate with the Main process by the Electron's IPC***
- ***The Node instances can't access the Electron IPC***
- ***The Main process must not be overloaded by the bus activity***

![Bus Internals](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Bus_Internals.png)  
The bus itself relies on two components :  
- ***The Bridge***  
  As said earlier, the sandboxed ***Renderer*** processes cannot communicate with any other process than ***Main*** process. The ***Bridge*** solves this issue : it runs in the ***Main*** process and is  
responsible for ***Renderer*** message forwarding.

- ***The Broker***  
  The Broker is an object that should run in its own ***Node*** instance. It manages all connections  
  and subscriptions to the bus. At low level, connections are based on sockets. It should be  
  started at soon as possible by the application to make the bus available early.