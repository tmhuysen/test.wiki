Greetings,

I am currently writing a project in C++11. While studying the language I've read numerous times that regular old pointers "Object\*" are essentially obsolete. There are smart pointers, preventing us programmers to mess up in terms of memory leaks, or early deletions. However I've come across an instance where a regular pointer not only does the job as good, it feels like the best solution to my problem. Of course I might be "wrong" (wrong as in there is a C++11 or std implementation which is technically more correct). So I turn to you to ask if there is a more "correct" solution.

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

Now I don't use `shared_ptr` because I don't dynamically allocate my class, because I know my class at compile time, I don't use a reference because I don't want to prevent the ability to create a `ClassC` member variable in a different class. 

If I were to write a driver:
```cpp
int main(){
    shared_ptr<BaseClass> class_instance_ptr;
    if (x) {
        class_instance_ptr = share_ptr<BaseClass>(new DerivedClassA())
    } else {
        class_instance_ptr = share_ptr<BaseClass>(new DerivedClassB())
    ClassC class_C_instance (class_instance);
    DO STUFF
}
```
Here I see the use for shared_ptr for the driver, but I still don't really see an issue with a regular pointer in my `ClassC` and If I were to use a shared_ptr in `ClassC` then I would not be able to assign an non-dynamically instantiated derived object.

P.S. this is all macro scale (performance is not of the essence at this stage).
&#x200B;