### Creational

`Singleton`
- ensure class only has one instance
- can be achieved by disabling a constructor and creating a static function
- instantiated once

`Factory`
- creates an object and deals with injecting dependencies 
- does not expose the instantiation logic

`Factor method`
`Abstract Factory`

---

### Structural

`Adaptor`
- converts one object in to another
- e.g. `adaptToOb2(object1) = object2`

---

### Behavioral 

`Null Object`
- acts as a default value for an object
- instead of returning null you return null object
- removes need for null checks
- this means defining a null class and defining the functions of null to do nothing
- e.g. `class NullAnimal{ func makeSound(){//do nothing} }`