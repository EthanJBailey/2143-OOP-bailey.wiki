## Definition
A virtual function or virtual method in an OOP language is a function or method used to override the behavior of the function in an inherited class with the same signature to achieve the polymorphism.
 
When the programmers switch the technology from C++ to Java, they think about where is the virtual function in Java. In C++, the virtual function is defined using the virtual keyword, but in Java, it is achieved using different techniques. See Virtual function in C++.
 
Java is an object-oriented programming language; it supports OOPs features such as polymorphism, abstraction, inheritance, etc. These concepts are based on objects, classes, and member functions.
 
By default, all the instance methods in Java are considered as the Virtual function except final, static, and private methods as these methods can be used to achieve polymorphism.
 
A virtual function in C++ is a base class member function that you can redefine in a derived class to achieve polymorphism. You can declare the function in the base class using the virtual keyword. Once you declare the function in the base class, you can use a pointer or reference to call the virtual class and execute its virtual version in the derived class. Thus, it asks the compiler to determine the object’s type during run-time and create a function bind (late binding or dynamic linkage).
 
A virtual function in C++ helps ensure you call the correct function via a reference or pointer. The C++ programming language allows you only to use a single pointer to refer to all the derived class objects. Since the pointer refers to all the derived objects, calling it will consistently execute the function in the base class. You can overcome this challenge with a virtual function in C++ as it helps execute the virtual version of the derived class, which is done at the run-time.

**There are a few rules you need to follow to create a virtual function in C++. These rules are:**

- The functions cannot be static
- You derive them using the “virtual” keyword
- Virtual functions in C++ needs to be a member of some other class (base class)
- They can be a friend function of another class
- The prototype of these functions should be the same for both the base and derived class
- Virtual functions are accessible using object pointers
- Redefining the virtual function in the derived class is optional, but it needs to be defined in the base class
- The function call resolving is done at run-time
- You can create a virtual destructor but not a constructor

### Coded Example

````c++
#include <iostream>
using namespace std;

class Base{
  public:
  virtual void Output(){
  cout << "Output Base class" << endl;
  }
  
  void Display(){
  cout << "Display Base class" << endl;
  }
};

class Derived : public Base{
  public:
  void Output(){
  cout << "Output Derived class" << endl;
  }

 void Display(){ 
 cout << "Display Derived class" << endl;
 }
};

int main(){
Base* bpointr;
Derived dpointr;
bpointr = &dpointr;

// virtual function binding
bpointr->Output();

// Non-virtual function binding
bpointr->Display();

}
````
> **Output:**
````
Output Derived class
Display Base class
````