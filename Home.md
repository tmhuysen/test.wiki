Greetings,

I am currently writing a project in C++11. While studying the language I've read numerous times that regular old pointers "object\*" are essentially obsolete. There are smart pointer, preventing us programmers to mess up in terms of memory leaks, or early deletions. However I've come across an instance where a regular pointer not only does the job as good, it feels like the best solution to my problem. Of course I might be "wrong" (wrong as in there is a C++11 or std implementation which is technically more correct). So I turn to you to ask what would be more correct.

Let's say I have the following two entities.
```cpp 
class BaseClass = virtual;
class DerivedClass : public BaseClass;
```
Followed by :
```cpp
class ClassA {
public:
     BaseClass* class_instance;
     ClassA(BaseClass& class_instance); 
}
```
With the following driver:
```cpp
int main(){
    DerivedClass class_instance;
    ClassA class_A_instance (class_instance);
    DO STUFF
}
```
&#x200B;