
## **Syntax and Semantics**
Stylistically JavaScript is very similar to Java.
### Variables
Variables are declared with "let", "var", and "const" keywords

```
let x
var name
const KEY
```
All three keywords have different uses depending on the situation.
![](https://i.redd.it/w68utflmn1v71.png)
### Operators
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

### Comments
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

### Naming Conventions
JavaScript uses camelCase

![](https://maximus136.gallerycdn.vsassets.io/extensions/maximus136/change-string-case/1.1.2/1571421328667/Microsoft.VisualStudio.Services.Icons.Default)

A JavaScript name must begin with: 
- A letter (A-Z or a-z)
- A dollar sign ($)
- An underscore (_)

### Conditionals and loops

##### Conditionals

JavaScript has the following conditionals: 
- if
- else
- else if
- switch

##### Conditional Syntax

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
##### Loops
JavaScript has the following loops:
- for
- for/in
- for/of
- while
- do/while

##### Loop Syntax

_for_
```
for(let i = 0; i < n.length; i++){
//do something
}
```
_for/in_
```
for(proprety in object){
//do something
}
```
_for/of_
```
for(value of array){
//do something
}
```
_while_
```
while(condition){
//do something
}
```
_do/while_
```
do{
//do something
}
while(condition)
```

## **Data Structures and Libraries**

### Data Structures
JavaScript supports a number of data structures.

The most common ones you'll see are:
- arrays
- dictionarys
- stacks
- queues
- linked lists
- trees
- graphs

However, I will only focus on the two most commonly used in this class.

##### Arrays
Arrays are a collection of items stored in contiguous memory.

Arrays can be declared like this:
```
const arr = [1,2,3,4,5]
```

You can directly access elements in an array by its index (starting at 0).
```
let num = arr[3] //this is '4' stored in the array above
```

Arrays in JavaScript aren't bound by type. You can store many different types of data, including other arrays.

```
const arr = ["Hello", Car1, 2, arr2]
```
Arrays have a large list of built in properties and functions. Find a full list [here](https://www.w3schools.com/js/js_array_methods.asp).
##### Dictionarys
Dictionarys are an object that work with key-value pairs. It is also referred to as a map or hash-table. They are useful when storing related data.

One distinct feature of dictionarys is that you cannot have two duplicate keys.

Dictionarys can be declared like this:
```
const dict = {
     "Father" : "Homer",
     "Mother" : "Marge",
     "Son" : "Bart",
     "Daughter" : "Lisa",
     "Daughter2" : "Maggie"}
```

Dictionary values can be accessed by using the key.
```
let name = dict["Son"] // this is "Bart"
```
A full list of built in methods for dictionaries can be found [here](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object).

### Libraries
JavaScript has a lengthy [list](https://en.wikipedia.org/wiki/List_of_JavaScript_libraries) of libraries.

These range from GUI, to web applications, to unit testing.

For this class we focused on using [node](https://nodejs.org/en/).

## **Supported Paradigms**
JavaScript supports Object Oriented Programming, Functional Programming, and Procedural Programming.
Since this class mostly focuses on Object Oriented Programming, this is what I will focus on as well.

### Object Oriented Programming
##### Classes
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

Objects can be instantiated similarly.
```
let bike1 = new Vehicle('Hayabusa', 'Suzuki', '1340cc');
```
Adding methods to a class is also very similar to Java.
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
To call a method we use the dot "." operator.
```
let car = new Vehicle("Civic", "Honda", "V12")
console.log(car.getDetails())
```

##### Encapsulation
While there are no access modifiers in JavaScript, we can still restrict the scope of variables in a class.

```
class person {
        constructor(fname,lname){
             let firstname = fname;
             let lastname = lname;
        }
        let getDetails_noaccess = function(){
            return (`First name is: ${firstname} Last 
                name is: ${lastname}`);
        }
      
        this.getDetails_access = function(){
            return (`First name is: ${firstname}, Last 
                name is: ${lastname}`);
        }
}
    let person1 = new person('Mukul','Latiyan');
    console.log(person1.firstname);
    console.log(person1.getDetails_noaccess);
    console.log(person1.getDetails_access());
```

##### Inheritance
Inheritance is implemented using the key words _extends_ and _super_

```
class person{
        constructor(name){
            this.name = name;
        }
        // method to return the string
        toString(){
            return (`Name of person: ${this.name}`);
        }
}
class student extends person{
        constructor(name,id){
            // super keyword for calling the above 
            // class constructor
            super(name);
            this.id = id;
        }
        toString(){
            return (`${super.toString()},
            Student ID: ${this.id}`);
        }
}
```
## **Under the Hood**

##### Memory Management
JavaScript utilizes a form of automatic memory management, referred to as "Garbage Collection".
There are however, libraries that will give you access if you want to get down to the nitty gritty of the language.

##### Scripting
As the name implies, JavaScript is indeed a scripting language. It is most commonly used as the scripting language for many web pages. 

JavaScript works very nicely with HTML, CSS, and SQL whether built in to the language itself, or using libraries such as JQuery or Nodejs. 

##### Compilation

JavaScript is considered a "Just in time" compiled programming language. This means that the language is compiled at run-time and there are no extra steps such as linking or making executables. 

["JIT compilation combines the speed of compiled code with the flexibility of interpretation, with the overhead of an interpreter and the additional overhead of compiling and linking (not just interpreting)."](https://en.wikipedia.org/wiki/Just-in-time_compilation)

### Summary
In summary, JavaScript is probably one of the most important languages today for it's central role in websites and web applications. It supports a variety of programming paradigms and has an extensive list of libraries suitable for any task. 

I wouldn't recommend JavaScript to a beginner because it can be very daunting with some of the syntax and the difficulties of asynchronous functions, especially when a language like Python exists. But I would recommend JavaScript to someone familiar with other languages like Java, someone who is interested in working with web technologies, and someone who is looking to enter the job market quickly.

***

### **References**
[Geeks for Geeks](https://www.geeksforgeeks.org/javascript/)

[W3 Schools](https://www.w3schools.com/js/)

[Mozilla](https://developer.mozilla.org/en-US/docs/Web/JavaScript)