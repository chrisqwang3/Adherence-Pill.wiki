 A commonly used pattern for a service implementation is to create and run a new Thread in the service to perform the processing in the background and then to terminate the service once it has finished the processing.

所以我们的目标是只是知道病人的药瓶名称，Service负责链接获取信息断开 然后一个小时后重新链接这一系列 事情。而知道是否获取正确的信息我们需要接受BLE 的callback,但是很麻烦的是我们需要在这个service本身接受callback信息，也就是说它要接收自己的信息。我不知道这里是用全局变量好还是什么别的好

Start a service: 
- startService(intent) 
- Or bindService()

 Therefore your service needs to be prepared that onStartCommand() can be called several times. In its onStartCommand() method call, the service returns an int which defines its restart behavior in case the service gets terminated by the Android platform. You can use the constants, the most common options are described by the following table.

Stop a service:

You stop a service via the stopService() method. No matter how frequently you called the startService(intent) method, one call to the stopService() method stops the service.

Run in its own  Process:

Running a service in its own process will not block the application in case the service performs long running operations in its main thread. But as the services runs in its own process, you need to use some interprocess communication (IPC) to communicate to your service from other parts.Even if the service runs in its own process, you need to use asynchronous processing to perform network access, because Android does not allow network access in the main thread of a process.Running a service in its own process gives it its own memory address space and a garbage collector of the virtual machine in this process does not affect the application process. Application **rarely** need to run a service in its own process. Running services in its own process makes the communication with other Android components and the service harder to implement.

Scheduling Service：
- See http://www.vogella.com/tutorials/AndroidTaskScheduling/article.html - Android task scheduling to learn how to schedule service periodically.