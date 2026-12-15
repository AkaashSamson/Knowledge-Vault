
### Questions
- using async def and await, is used to do asynchronous processing. async basically means if a process when being executed needs to use I/O or other devices and doesn't need CPU threads at that instant, then you can actually let CPU work on some other thread while the process I/O keeps running, and later come back to it. 
	- that's the reason we call it Async I/O

- in python we have event loops, coroutines and stuff, but these same components are there in frameworks and library?

- OS by itself doesn't handle this process scheduling and mgmt? I thought OS has these things in built.