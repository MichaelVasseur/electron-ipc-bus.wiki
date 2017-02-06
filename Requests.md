Request allows a client to asynchronously get a specific data from a 3rd party. Basically,  
the ***Request*** uses the ***PubSub*** to send the query and get its result. It is similar to a HTTP  
request that is done by a browser to a Web server to get an HTML page.
# Workflow
Again, let's consider the following application that runs 3 processes : Main, Renderer and Node.
![PubSub 1](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/PubSub1.png)
## Setup the server
In the previous example, the time is published by the Node instance on the channel ***/time***.  
The Renderer process needs to subscribe to this channel to get information related to the time.  
However, the Renderer process must wait the next publication to get time information. It would  
be great to be able to ask the Node instance to send back the time information when it is required.

To do so, the Node instance would need to listen for requests on a specified channel, ***/time*** for instance.
```js
const timeRequestListener = (event, ...args) => {
...
};
ipcBusClient.addListener('/time', timeRequestListener);
``` 
![Request 1](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Request1.png)
## Send the request
```js
ipcBusClient
  .request('/time', arg0, arg1, ..., argN)
  .then(...);
``` 
The client needs to get back the result from the server. To do so, it subscribes to a randomly  
generated channel (here ***/reply/4qsd654e***), this is the ***reply channel***.  
![Request 2](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Request2.png)  
The client publishes the request message on channel ***/time***. The message tells the server to publish  
the result on the given reply channel (***/reply/4qsd654e***).  
![Request 3](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Request3.png)  
The request's message is received by the server's process.  
![Request 4](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Request4.png)
## Send the result
The server processes the request and then publishes the result to the reply channel.
```js
const timeRequestListener = (event, ...args) => {
  try {
    // Do the processing here
    event.request.resolve(result);
  } catch(e) {
    event.request.reject(e);
  }
};
``` 
![Request 5](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Request5.png)  
The client receives the result on the reply channel.
```js
ipcBusClient
  .request(...)
  .then((result) => processTime(result), (e) => handleTimeError(e));
``` 
![Request 6](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Request6.png)  
## Clean-up
While the server keeps listening on ***/time***, the client unsubscribes from the reply channel.  
![Request 7](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Request7.png)  