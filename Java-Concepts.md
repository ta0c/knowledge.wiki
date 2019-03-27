# Java Object Oriented Programming Concepts

### Abstraction

- The observable behavior of an object. 
- Separates interface from implementation. 
- The object externally. 
- You can hide internal implementation details by using **abstract classes** or **interfaces**. 

### Encapsulation

- Access Control 
- The ability to **hide** the implementation and the data stored in an object. This protects programs from the “side-effects” of unwanted changes. 
- The “data” associated with an object should (mostly) only be available via functions, and (possibly) that much of the data associated with an object will never be “visible” to the outside world. 
- The object internally. 
- You can implement encapsulation in Java by keeping the fields (class variables) private and providing public getter and setter methods to each of them. 

### Inheritance

- Mechanism for sharing common features amongst classes. 
- Enables reuse 

### Polymorphism

- Mechanism for designating unique features for each class (allows subclasses to distinguish themselves from one another). 
- **Many forms** 
- Allows us to have the same method take on different meanings depending on which class is instantiated. 
- method overloading (static poly) and method overriding (dynamic poly)


# Java Memory

### 

- Stack = StackOverflowError 
- Heap = OutOfMemoryError 
- Non-Heap = Static Methods and Data, interned Strings, runtime constant pool, string constants 

## String Interning

### 

Basically doing myString.intern() on a series of strings will ensure that all strings having same contents share same memory. So if you have list of names where 'john' appears 1000 times, by interning you ensure only one 'john' is actually allocated memory.

This can be useful to reduce memory requirements of your program. But be aware that the cache is maintained by JVM in permanent memory pool which is usually limited in size compared to heap so you should not use intern if you don't have too many duplicate values.

On one hand, it is true that you can remove String duplicates by internalizing them. The problem is that the internalized strings go to the Permanent Generation, which is an area of the JVM that is reserved for non-user objects, like Classes, Methods and other internal JVM objects. The size of this area is limited, and is usually much smaller than the heap. Calling intern() on a String has the effect of moving it out from the heap into the permanent generation, and you risk running out of PermGen space.

## Memory Leak Examples

### 

- **Static Field Holding On to the Object Reference** - The first scenario that can cause a potential memory leak is heavy use of static variables. In Java, static fields have a life that usually matches the entire lifetime of the running application (unless ClassLoader becomes eligible for garbage collection). 

- **Calling String.intern() on long String** 

- **Unclosed Streams** - Whenever we make a new connection or open a stream, the JVM allocates memory for these resources. A few examples include database connections, input streams, and session objects. Forgetting to close these resources can block the memory, thus keeping them out of the reach of GC 

- **Unclosed Connections** 

## Garbage Collection

### 

Garbage collection is automatic process and can’t be forced. You could request it by calling **System.gc()**. JVM does not guarantee that GC will be started immediately.

* * *

#### Page Tools

### 

- [Edit this page](http://wiki.redvillage.net/doku.php?id=javamemory&do=edit)
- [Old revisions](http://wiki.redvillage.net/doku.php?id=javamemory&do=revisions)
- [Backlinks](http://wiki.redvillage.net/doku.php?id=javamemory&do=backlink)
- [Back to top](http://wiki.redvillage.net/doku.php?id=javamemory#dokuwiki__top)