Pub/Sub is the primary feature offered by electron-ipc-bus. Like any other Pub/Sub,  
the clients can :  
- ***Subscribe*** to channels
- ***Publish*** messages to channels
- ***Unsubcribe*** from channels

Given the following applications that runs 3 processes : Main, Renderer and Node.  
NOTE : The Broker is not shown as it doesn't execute application specific code.  



The channels are nammed with a text string. ***Despite there is no constraint on channel's name it should  
be choosen wisely to help troubleshoot the application***.

Remarks