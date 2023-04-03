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
Most variables in Matlab are arrays/matrices. 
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

![](https://maximus136.gallerycdn.vsassets.io/extensions/maximus136/change-string-case/1.1.2/1571421328667/Microsoft.VisualStudio.Services.Icons.Default)

Example:
```
myVariable = 1;

function myFunction(x)
    x = x+1;
end
```

### Conditionals and loops

##### Conditionals
Matlab uses if, else, elseif, and switch statements for conditionals.

##### Conditional Syntax
* if
```
if 1==1
    disp("True")
end
```

* if/else/elseif
```
if 1==2
    disp("This won't execute")
elseif 1==1
    disp("This will execute")
else disp("This won't execute")
end 
```

* switch
```
switch n
    case 1:
        disp("n = 1")
    case 2:
        disp("n = 2")
    otherwise:
        disp("n ~= 1 and n ~= 2")
end
```
##### Loops
Matlab supports for loops and while loops.

##### Loop Syntax
* for
```
for i=1:100
    disp(i) %this will print the numbers from 1-100
end
```
* while
```
while i<100
    disp(i) %this will also print the numbers from 1-100
    i = i+1;
end
```

## **Data Structures and Libraries**

### Data Structures
The primary data structure in Matlab is the array/matrix. This feels different at first because in most other programming languages, an array is one of many data structure, but arrays lend themselves quite nicely to Matlab. With arrays you can store different types of data, combine them to make tables/matrices, and easily plot the data of an array to a graph.

To instantiate an empty array:

```
a = [];
```

To instantiate an array with elements:
```
a = [1 2 3 4];

% a = 1 2 3 4
```

You can even instantiate a matrix:
```
a = [1 2 3; 4 5 6; 7 8 9];

%     1 2 3
% a = 4 5 6
%     7 8 9

```
For example, if we wanted to graph a = [1 2 3 4] to a polynomial function of the form $x^{2}-4x+4$:
```
a = [1 2 3 4];
p = [1 -4 4];

plot(polyval(p,a));
```
Would display:

![image](https://user-images.githubusercontent.com/97363687/229597975-523ae3fb-a420-4990-921b-eceac4e7c3af.png)



### Libraries
Matlab has a large list of libraries (called Toolboxes) ranging from simple statistics to image processing and deep learning.

[Here](https://www.mathworks.com/help/thingspeak/matlab-toolbox-access.html) is a full list of supported Toolboxes.

## **Supported Paradigms**
Matlab supports object-oriented, functional, imperative, and procedural programming. 

Since I only had experience working with object-oriented programming, that is what I will focus on.

For example, we can create an object class that represents coordinates like this:
```
classdef Points
    properties
        X
        Y 
    end
    
    methods
        function obj = Points(X, Y) 
        end
        
        function distance =  dis(obj, inputArg)
            distance = sqrt((obj.X - inputArg.X)^2 + (obj.Y - inputArg.Y)^2); 
        end
    end
end
```

And we can instantiate the object like this:

```
 Point1 = Points;
    Point1.X = 3;
    Point1.Y = 3;
```
or:

```
Point1 = Points(3,3);
```

Object attributes can be accessed using the dot notation:

```
Point1 = Points(3,3);
disp(Point1.X) %This will print out 3
```

Object functions can be called in a similar fashion:

```
Point1 = Points(3,3);
Point2 = Points(4,4);
d = dis(Point1, Point2);
```

## **Under the Hood**

##### Memory Management
Matlab does allow direct memory allocation and handling.
However, this is not something we used in class and more information can be found [here](https://www.mathworks.com/help/matlab/matlab_prog/memory-allocation.html).

##### Scripting
Most of the programs in Matlab are scripts. This is the file that will execute when you type its name at the command line or press "Run". The other most common file types are classes and standalone functions.

##### Compilation
["MATLAB® Compiler™ enables you to share MATLAB programs as standalone applications and web apps. With MATLAB Compiler you can also package and deploy MATLAB programs as MapReduce and Spark™ big data applications and as Microsoft® Excel® add-ins. End users can run your applications royalty-free using MATLAB Runtime."](https://www.mathworks.com/help/compiler/)


### Summary
In summary, I actually really liked using Matlab. It took a while to adjust to the use of arrays/matrices for most data structures, but it became quite intuitive when using it for the assignments. I don't know if I would use Matlab for any of my personal projects, but I definitely see its use in academia and when working with data. The use of graphs and plots was really fun, and it was something I haven't seen in any other programming languages so far. I wouldn't recommend Matlab to a beginner when something like Python exists, but if you have experience with C or Java I could see someone adapting quickly as a lot of the functionality is similar.


***

### **References**
[Matlab Documentation](https://www.mathworks.com/help/matlab/index.html?s_tid=CRUX_lftnav)

[Geeks for geeks](https://www.geeksforgeeks.org/introduction-to-matlab/)

[Wikipedia](https://en.wikipedia.org/wiki/MATLAB)
