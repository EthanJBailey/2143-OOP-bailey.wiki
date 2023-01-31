### Definition
Objects are instances of a class created with specific data. Class templates are used as a blueprint to create individual objects. These represent specific examples of the abstract class. Each object can have unique values to the properties defined in the class.

### Coded Example
 
In C++, an object is created from a class. We have already created the class named MyClass, so now we can use this to create objects.

To access the class attributes (myNum and myString), use the dot syntax (.) on the object:
````c++
class MyClass {       // The class
  public:             // Access specifier
    int myNum;        // Attribute (int variable)
    string myString;  // Attribute (string variable)
};

int main() {
  MyClass myObj;  // Create an object of MyClass

  // Access attributes and set values
  myObj.myNum = 15; 
  myObj.myString = "Some text";

  // Print attribute values
  cout << myObj.myNum << "\n";
  cout << myObj.myString;
  return 0;
}
````