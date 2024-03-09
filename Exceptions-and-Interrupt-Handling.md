**Exceptions** are divided into 2 types: Synchronous(Illegal instruction, system calls, data aborts) and Asynchronous(Interrupts, SystemError), When an exception occurs, the exception level can switch to higher exception level or stay the same

**An interrupt **is a signal sent from a device to CPU and if CPU accept the interrupt, it will stop the current task and process the interrupt event.

To handle the exceptions, we need to prepare a dedicate handler for each exception. The handler or interrupt service routine is used so that cpu will call the handler to do the specific task then an exception occurs.

Once it’s done, it will return to the previous task before the interrupt occurs. And pick up where it left off.

**Vector table**

When a certain exception occurs, the processor will find the specific handler in this table.

