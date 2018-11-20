### Inversion of control (IoC) [1]
- Is about separating concerns and giving classes more freedom
- Basically decoupling, making sure that classes don't have very close relationships
- encourages independency among classes
- benefits: makes getting rid of classes you don't need easier. makes testing easier

### Dependency Injection
- Passing and object to which a class depends on
- means you don't depend on a particular implementation, dependencies can be swapped out

### SOLID [2]

- SOLID is a methodology for creating maintainable testable code.
- It's an acronym coined by the author Robert Martin (uncle Bob)

#### SOLID stands for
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
- TODO

I - `Interface segregation principle` 
- Interfaces should be kept small
- classes shouldn't implement functions they don't need
- TODO

D - `Dependency inversion principle`
- TODO

CLEAN CODE

DESIGN PATTERNS

busines logic

OOP what is it
4 pillars of OOP


### References

[1] https://stackoverflow.com/questions/3058/what-is-inversion-of-control#15209603
[2] https://hackernoon.com/solid-principles-made-easy-67b1246bcdf