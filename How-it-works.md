The bus created by ***electron-ipc-bus*** must be accessible by all processes (even sandboxed Renderer processes).  
However, the following constraints must be taken into account :
- ***The sandboxed Renderer processes can only communicate with the Main process by the Electron's IPC***
- ***The Node instances can't access the Electron IPC***
- ***The Main process must not be overloaded by the bus activity***

![Bus Internals](https://raw.githubusercontent.com/MichaelVasseur/electron-ipc-bus/master/doc/Bus_Internals.png)

As consequence, the bus archicture was 
As a consequence, a part of the bus miust run in the Main process to let the Renderer processMain process must be part obe involved in the bus operation of the bus
qsqsqsqss
qsqsqsqsq
qSQSQSQS
qsqS
QS


QSsq

Qsqsqs
sdsddsd

sdsd