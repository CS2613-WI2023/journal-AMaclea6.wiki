## **Syntax and Semantics**

### Functions
Functions in Matlab can be written as:
```
function myFunction1(x)
    x;
end
```
or
```
function y = myFunction2(x)
    y = x+x;
end
```
depending on whether or not the function should return something.

### Variables
Most variables in Matlab are arrays/vectors. 
Variables in Matlab can be declared using the assignment operator (=) in the following ways:
```
x = 5;
a = myFunction2(x);
b = [x a];
```

### Operators
Matlab supports the usual arithmetic, relational, and logical operators

##### Arithmetic

* Addition (+)
* Subtraction (-)
* Multiplication (*)
* Division (/)

Example:
```
x = 1+1;
y = x-1
z = x*y
i = x/y
```
##### Relational

* Equals (==)
* Not equals (~=)
* Less than (<)
* Greater than (>)
* Less than or equal to (<=)
* Greater than or equal to (>=)

Example:
```
1==1
1~=2
1<2
3>2
1<=2
3>=2
```
##### Logical
* AND (&) (&&)
* OR (|) (||)
* NOT (~)

```
3>2 & 3<4 %true
3>2 | 3>1 %true
~(3==3)   %false
```
### Comments
Comments in Matlab are denoted with the % character

```
%this is a single line comment

%{
This is a 
multi line comment
%}
```

### Naming Conventions
Matlab files, variables, and functions should follow the camelCase naming convention. 

### Conditionals and loops

##### Conditionals


##### Conditional Syntax
##### Loops

##### Loop Syntax


## **Data Structures and Libraries**

### Data Structures

##### Lists
### Libraries


## **Supported Paradigms**

## **Under the Hood**

##### Memory Management

##### Scripting


##### Compilation



### Summary



***

### **References**

