
Retain Cycle and Memory Leaks

Memory leaks are most likely occur in our code base if not handled properly. It’s just a garbage in our memory, which is collected by strong references and because of those references here occurs a concept of Retain cycle.So, Strong cycle are a cause of Retain cycle. By default, each reference, that points to an instance of a class, is a strong reference.In this chapter we will understand the concept of strong and weak references.

Strong References:- 
“ Whenever a strong object made points to another object it means it can not be deallocated by ARC… i.e.. its reference will always stays in the memory. This is because here occurs a strong reference between these two objects which caused a Retain cycle”.Strong references increase the retain count by one, So they protect the object from being deallocated by the ARC.

Weak References:- 
Weak references don’t increase the retain count by one. So they don’t protect the object from being deallocated by the ARC. On deallocation the weak reference will be automatically set to nil whereas, Defining a constant variable as weak is not possible. This is the reason why all weak references are mutating optional variables. So we have to use weak to remove the strong bond.

According to apple - A strong reference cycle is when there is a loop of ownership where objects end up owning each other here.

For details click this link:- 
https://medium.com/@smritigangele2010gmail.com/retain-cycle-and-memory-leaks-9bb2313bee21