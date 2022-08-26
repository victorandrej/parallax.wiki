Welcome to the parallax wiki!
 
Loops are the biggest cause of slow application because the same execution is done many times in the same thread, not enjoying the other threads. The Parallax framework is designed to resolve it, creating parallel applications, and make a single thread application in a multithreaded application.

In the Parallax application,  executors are a class that represents a single context of execution and does not save state. When all executions in this context are done this context is not more valid and never will be called again, the methods just are called if all requirements are populated,  it prevents a complex code and null exceptions if has no required field in the class but has triggered method, every time when the framework check that class, it will be triggered. All values triggered in execution are destined to another context how required or for a specific context, by default those values are deep cloned before going to context.

The entry point of the application is the entry classes, that’s contexts are triggered when the application starts, and all execution inside the context will be triggered, the only thing that this class contains is the methods to be triggered.

The field value of context can be received by any or specified context. The field does not receive a specific instance of the required class but an instance of that class. if the context triggers an inherited class, fields that wait for a super will receive it too. When a Parallax instance is requested the framework will give to context the singleton Parallax instance, that instance contains a method to trigger an instance for other contexts.

The recommended way to save a value is using an instance of a singleton class, the instance of singleton classes are unique for one class. Another class can not get the same instance, with this, the context is separated from other contexts and minimize future bugs and inconsistency values. 
