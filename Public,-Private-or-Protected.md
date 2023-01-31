### Definition
These are access modifiers and help us implement Encapsulation (or information hiding). They tell the compiler which other classes should have access to the field or method being defined.
 
In object-oriented languages, access modifiers (or access specifiers) are keywords that control the accessibility of classes, methods, and other members. Access modifiers are a type of programming language syntax that makes it easier to encapsulate components.

There are just three access modifiers in C++. The number of them is increased to six in C#, whereas Java has four access modifiers but only three keywords for this purpose. The package-private modifier is used by default in Java when there is no keyword preceding it.

- private - Only the current class will have access to the field or method.
- protected - Only the current class and subclasses (and sometimes also same-package classes) of this class will have access to the field or method.
- public - Any class can refer to the field or call the method.
- default (for java) - A default modifier's access level is limited to the package. It's not possible to get to it from outside the package. If you don't indicate an access level, the default will be used. 

This assumes these keywords are used as part of a field or method declaration within a class definition.

<img src="https://github.com/EthanJBailey/2143-OOP-bailey/blob/main/Assignments/OOP_Primer/images/Access_Modifier.png" width=400>