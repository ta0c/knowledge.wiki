## Java Basics

### Access Modifiers

| | Class	| Package| Same Package Subclass | Diff Package Subclass | World |
| --- | --- | --- | --- | --- | --- |
| `public` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: |
| `protected` | :white_check_mark: | :white_check_mark: | :white_check_mark: | :white_check_mark: | |
| `no modifier` | :white_check_mark: | :white_check_mark: | :white_check_mark: | | |
| `private` | :white_check_mark: | |

### Main

```java
public static void main(String[] args)
{
}
```

### 8 Primitive Types and Sizes

| `boolean` | 1 byte |
| `byte`  | 1 byte (8 bits) |
| `char` | 2 bytes | 
| `int 4` | bytes |
| `float` | 4 bytes |
| `long` | 8 bytes | 
| `double` | 8 bytes | 
| `short` | 2 bytes | 

### Arrays

```java
int[] intArray = new int[3];
intArray.length
 
System.arraycopy(sourceArr, sourcePos, destArr, destPos, len);	
for (String element : array)
```

### Deque
A deque is short for “Double Ended Queue”. Thus, a deque is a queue which you can insert and take elements from, from both ends.

### Enumeration
```java
enum Color { RED, GREEN, BLUE; }
 
Color c1 = Color.RED;
```

### Final
```java
final int MAX_VAL = 10;
final String TEST = "myFinal";
```
- Class = cannot extend or subclass 
- Method = cannot be overriden 
- Variable = value of var cannot change 
- Variable Reference = reference variable can't point to another object 

### Interface
- Can implement multiple interfaces 
```java
interface Vehicle
{
  // public, static, final
  final int a = 10;
 
  // public and abstract
  public void changeGear(int gear);
```

### Iterator
```java
hasNext();
next();
remove();
 
ArrayList names = new ArrayList();
Iterator it = names.iterator();
 
while (it.hasNext())
{
  String obj = (String)it.next();
}
```

### Serialization
Serialization is the conversion of the state of an object into a byte stream; deserialization does the opposite. Stated differently, serialization is the conversion of a Java object into a static stream (sequence) of bytes which can then be saved to a database or transferred over a network.

- Persistence 
- Communication 
- Copying 
- Distribution 

```java
public class Person implements Serializable
```
```java
ObjectOutputStream is used to serialize an Object
ObjectInputStream is used to deserialize an Object
 
// When you require special handling, need to implement the following:
private void writeObject(java.io.ObjectOutputStream out) throws IOException
private void readObject(java.io.ObjectInputStream in) throws IOException, ClassNotFoundException
```
**readResolve()** can be used to change the data that is serialized through **readObject()** method. readResolve is used for replacing the object read from the stream (usually in enforcing singletons); when an object is read, replace it with the singleton instance. This ensures that nobody can create another instance by serializing and deserializing the singleton.

**static and transient data members are not saved**

### Strings
```java
String s
a.compareTo(b)
s.charAt(0)
s.length()
s.toCharArray()
```
### StringBuilder
```java
StringBuilder sb = new StringBuilder();
sb.append("SELECT");
sb.append(" FOO");
return sb.toString();
```
### StringBuffer (synchronized)
```java
StringBuffer sb = new StringBuffer("hello");
```
### Try/Catch/Finally
```java
try
{
}
catch (NullPointerException e)
{
}
finally
{
  // close connections, sockets
}
```