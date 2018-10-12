Greetings,

I am currently writing a project in C++11. While studying the language I've read numerous times that regular old pointers "object\*" are essentially obsolete. There are smart pointer, preventing us programmers to mess up in terms of memory leaks, or early deletions. However I've come across an instance where a regular pointer not only does the job as good, it feels like the best solution to my problem. Of course I might be "wrong" (wrong as in there is a C++11 or std implementation which is technically more correct). So I turn to you to ask what would be more correct.

Let's say I have the following two entities.
```cpp 
class BaseClass = virtual;
class DerivedClassA : public BaseClass;
class DerivedClassB : public BaseClass;
```
Followed by :
```cpp
class ClassC {
public:
     BaseClass* class_instance;
     ClassC(BaseClass& class_instance); 
}
```
With the following two drivers:
```cpp
int main(){
    DerivedClassA class_instance;
    ClassC class_C_instance (class_instance);
    DO STUFF
}
```
```cpp
int main(){
    DerivedClassB class_instance;
    ClassC class_C_instance (class_instance);
    DO STUFF
}
```

Now I don't use `shared_ptrs` because I don't dynamically allocate my class, because I know my class at compile times, however `ClassC`on

&#x200B;