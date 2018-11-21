### Inversion of control (IoC) [1]
- Is about separating concerns and giving classes more freedom
- Basically decoupling, making sure that classes don't have very close relationships
- encourages independency among classes
- benefits: makes getting rid of classes you don't need easier. makes testing easier

---

### Dependency Injection
- Passing and object to which a class depends on
- means you don't depend on a particular implementation, dependencies can be swapped out

---

### SOLID [2]

- SOLID is a methodology for creating maintainable testable code.
- It's an acronym coined by the author Robert Martin (uncle Bob)

S - `Single responsibility principle` 
- A class should only have one job
- makes code easier to implement
- class should implement strongly related logic
- Makes code more re-usable

O - `Open-closed principle` 
- code is open for extension but closed for modification
- design class that you should be able to extend without modifying
- behavior can be extended, behavior in new different way
- achieved through abstraction 
- use interfaces, pass interfaces to a class instead of the class which implements the interface
- using interfaces allows you to extend code and stops you from changing code that is set in stone 

L - `Liskov substitution principle` 
- A derived class should be substitutable for it's base class
- e.g. If Dog is a subtype of Animal, Dog may be replaced with Animal without resulting in unexpected behavior 
- square example:
   - in mathematics a square is a type of rectangle, but in programming it's not
   - you can set the width and height of a rectangle but a square needs to have equal sides
   - squares can not then be extended from a rectangle
   - solution, make sure square does not inherit from 

I - `Interface segregation principle` 
- Interfaces should be kept small
- classes shouldn't implement interfaces they don't need
- defining functions that you don't need is interface pollution
- fat interfaces should be broken down in to role interfaces
- role interfaces are behavior specific interfaces

D - `Dependency inversion principle`
- Depend on abstractions rather than concretions 
- Inject interfaces instead of classes

---

### Clean code

---

### Design patterns

#### Creational

`Singleton`
- ensure class only has one instance
- can be achieved by disabling a constructor and creating a static function
- instantiated once

#### Structural

`Adaptor`
- converts one object in to another
- e.g. `adaptToOb2(object1) = object2`


#### Behavioral 

`Null Object`
- acts as a default value for an object
- instead of returning null you return null object
- removes need for null checks
- this means defining a null class and defining the functions of null to do nothing
- e.g. `class NullAnimal{ func makeSound(){//do nothing} }`

---

### Business logic

---

### OOP what is it

---

### 4 pillars of OOP (A PIE)

`Abstraction` 
- exposing essential features while hiding irrelevant data
- reduces code complexity
- more aesthetically pleasing

`Polymorphism`
- poly - many, morphism = change
- something that comes in many forms
- essentially a class that can come in different forms e.g. Animal can be Dog or Cat `Animal an = new Cat();`
- allows you to implement the same function in different classes that return different results, essentially overriding behavior

`Inheritance`
- The ability for a class to pass down code to it's extended classes

`Encapsulation`
- Putting things together, putting them in to a package
- keeping related properties into a function

### References

[1] https://stackoverflow.com/questions/3058/what-is-inversion-of-control#15209603

[2] https://hackernoon.com/solid-principles-made-easy-67b1246bcdf