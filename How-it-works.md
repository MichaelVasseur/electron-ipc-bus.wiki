The bus created by ***electron-ipc-bus*** must be accessible by all processes (even sandboxed Renderer processes).  
However, the following constraints must be taken into account :
- The sandboxed Renderer processes can only communicate with the Main process by the Electron's IPC
- The Node instances can't access the Electron IPC
- The Main process must not be overloaded by the bus activity

qsqsqsqss
qsqsqsqsq
qSQSQSQS
qsqS
QS


QSsq

Qsqsqs
sdsddsd

sdsd