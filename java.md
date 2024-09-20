# Can you tell me the difference between JVM,JRE and JDK?
> The JVM is the engine that runs java bytecode and making java platform-independent.
The JRE contains JVM and standard libraries that java programs need to run.
The JDK is development kit for developers that contains everything in the JRE plus toos like compliers and debuggers to create java applications.
### what are the key components of JVM Architecture?
> JVM has three key components,the ClassLoader ,the runtime data areas and the execution engine.
The ClassLoader load class into the JVM.The runtime data areas store data needed while program runs,like memory for variables and code.the execution engine actually runs the instructions in the class files.
### Can a java application be run without install JRE?
> We can't run the application without having the JRE(java runtime environment)because it has the essential tools and libraries that the application needs to work.but these is a cool tool jlink in JDK1.9 that let us bundle our java application whih its own little version of the JRE.
### Is it possible to have the JDK installed without having the JRE?
> No the JDK contains the JRE,it's not possible to have a JDK without a JRE,as the JRE is essential for running java applications which the JDK also uses for development.
### what are memory storages avaliable with JVM?
