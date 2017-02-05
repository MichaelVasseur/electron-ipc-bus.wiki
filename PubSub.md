Pub/Sub is the primary feature offered by electron-ipc-bus. Like any other Pub/Sub,  
the clients can :  
- ***Subscribe*** to a channel
- ***Publish*** messages to a channel
- ***Unsubcribe*** from a channel

# Sample Workflow
## Context
Let's consider the following application that runs 3 processes : Main, Renderer and Node.  
![PubSub 1](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/PubSub1.png)  
NOTE : The Broker is not shown as it doesn't execute application specific code.
## Subscribe
The Renderer process needs to get information on the time. To receive such information, it subscribes  
to the channel ***/time***.  
![PubSub 2](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/PubSub2.png)  
## Publish
The Node publishes information on the channel ***/time***. 
![PubSub 3](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/PubSub3.png)  
This message is sent to the Renderer process only as it is the only subscriber to this channel.  
![PubSub 4](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/PubSub4.png) 
## Unsubscribe
The Renderer process unsubscribes from the channel ***/time***. 
![PubSub 1](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/PubSub1.png)