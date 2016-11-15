 A commonly used pattern for a service implementation is to create and run a new Thread in the service to perform the processing in the background and then to terminate the service once it has finished the processing.

所以我们的目标是只是知道病人的药瓶名称，Service负责链接获取信息断开 然后一个小时后重新链接这一系列 事情。而知道是否获取正确的信息我们需要接受BLE 的callback,但是很麻烦的是我们需要在这个service本身接受callback信息，也就是说它要接收自己的信息。我不知道这里是用全局变量好还是什么别的好

Start a service: 
- startService(intent) 
- Or bindService()

