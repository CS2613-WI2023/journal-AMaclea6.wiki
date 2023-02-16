
## **Syntax and Semantics**
Stylistically JavaScript is very similar to Java.
##### Variables
Variables are declared with "let", "var", and "const" keywords

```
let x
var name
const KEY
```
All three keywords have different uses depending on the situation.
![](https://i.redd.it/w68utflmn1v71.png)
##### Operators
JavaScript uses the "=" to assign values to variables
```
let x = 6
var name = "Allister"
const KEY = 8888
```
JavaScript uses all the main arithmetic operators that you would expect
```
+ - * / % ==
```

##### Comments
Comments are used the same way as Java
```
//this is a comment

/*
this 
is a
multi-line
comment
*/
```

##### Naming Conventions
JavaScript uses camelCase

![](https://maximus136.gallerycdn.vsassets.io/extensions/maximus136/change-string-case/1.1.2/1571421328667/Microsoft.VisualStudio.Services.Icons.Default)

A JavaScript name must begin with: 
- A letter (A-Z or a-z)
- A dollar sign ($)
- An underscore (_)

##### Conditionals and loops
JavaScript has the following conditionals: 
- if
- else
- else if
- switch

Syntax

_if-else_
```
if(condition){
//do something
}

if(condition){
//do something
} else if(condition){
//do something else
} else{
//otherwise do this
}

```
_switch_
```
switch(expression) {
  case a:
    //do this
    break;
  case b:
    //do that
    break;
  default:
    //otherwise do this
} 
```
## **Data Structures and Libraries**

## **Supported Paradigms**
JavaScript supports Object Oriented Programming, Function Programming, and Procedural Programming.

##### Object Oriented Programming
Classes are very similar to how they are implemented in Java.
```
class Vehicle {
      constructor(name, maker, engine) {
        this.name = name;
        this.maker =  maker;
        this.engine = engine;
      }
}
```
Adding functions to a class is also very similar to Java.
```
class Vehicle {
      constructor(name, maker, engine) {
        this.name = name;
        this.maker =  maker;
        this.engine = engine;
      }
      getDetails(){
          return (`The name of the bike is ${this.name}.`)
      }
}
```
Objects can be instantiated similarly.
```
let bike1 = new Vehicle('Hayabusa', 'Suzuki', '1340cc');
```


## **Under the Hood**

***

### **References**
[Geeks for Geeks](https://www.geeksforgeeks.org/javascript/)

[W3 Schools](https://www.w3schools.com/js/)