## **Syntax and Semantics**

### Functions
Functions in Racket are used with the "define" keyword.

Functions take the form:
```
(define <id> <expression>)
```

ex:
```
(define (add x y)(+ x y)) ;this is effectively x + y
```

### Variables
Variables in Racket can be instantiated using "define" or "let" keywords.

```
(let x 6)
(define y 5)
```
You can reassign variables using the "set!" function
```
(set! x y) ;this assigns x to the value of y
```

### Operators
Racket uses all the typical operators (+ - * / < > ). However, it uses them differently than most programming languages. The operator comes first, then the values.

```
(+ 1 2) == 3
(- 2 1) == 1
(* 2 3) == 6
(/ 6 2) == 3
```
### Comments
Comments in Racket are done a couple ways. 
```
;this is a single line comment
#;this will comment out an entire definition
#|
this is a multi line comment
|#
```


### Naming Conventions
In Racket, the typical naming convention is to use only lowercase letters, and dashes or hyphens.

```
(define (my-function x))
(let my-list (list))
``` 

### Conditionals and loops

##### Conditionals
Racket supports the use of all the typical conditionals (if, else, and, or). To use the else conditional, you need to use the "cond" keyword to evaluate conditions.

##### Conditional Syntax
**if**

The syntax for an if statement follows this pattern.
```
(if <test> <then> <else>)
```
ex:
```
(if (> 3 2) "this will execute" "this will not")
```

**else**

The else conditional follows this pattern.
```
(cond
[(if <test> <then> <else>)]
[else <expression>])
```
ex:
```
(cond
[(if (> 2 3) "This will not execute")]
[(else "This will execute")])
```
**and & or**

"And" and "or" conditionals are used the same way as the operators.
```
(if (and (> 3 2) (< 2 3)) "This will execute")
(if (or (> 3 2) (> 2 3)) "This will also execute")
```
##### Loops
The most common loop in Racket is a "for" loop. This is the default loop in base Racket. "while" loops have also been successfully implemented, but they are not built into the language.

##### Loop Syntax
There are many types of "for" loops in Racket, but I will only cover the most common one. Find more on the different "for" loops [here](https://docs.racket-lang.org/guide/for.html).

For loops are used following this pattern
```
(for ([<id> <sequence-expr>] ...)
<body> ...+)
```
ex:
```
(for ([x 5])
(display x)) ;this will display "01234"
```


## **Data Structures and Libraries**

### Data Structures
Racket uses a variety of different data structures. 

![image](https://user-images.githubusercontent.com/97363687/225471164-efbb26d4-288f-417f-b43e-da31d11ca6aa.png)

However, in this course we mainly focused on using lists.

##### Lists
Lists can be instantiated a couple of different ways. 

```
'() ;this is an empty list
(list 1 2 3 4) ;this will return '(1 2 3 4)
(build-list 10 values) ;this will return '(0 1 2 3 4 5 6 7 8 9)
```
Lists have a large list of built-in functions. Find a full list [here](https://docs.racket-lang.org/reference/pairs.html).


### Libraries
Racket has many different [libraries](https://docs.racket-lang.org/guide/More_Libraries.html).

In this class we mainly focused on [slideshow](https://docs.racket-lang.org/slideshow/).


## **Supported Paradigms**
Racket is a multi paradigm language, however in this class we only focused on functional programming, with a big focus on recursion.

## **Under the Hood**

##### Memory Management
Racket does support memory management, but this is not something that was focused on in this course.

More information can be found [here](https://docs.racket-lang.org/reference/memory.html).

##### Scripting
Racket can be used for scripting, it looks like it lends itself quite well to the Unix shell.

More information can be found [here](https://docs.racket-lang.org/guide/scripts.html).

##### Compilation
Racket programs are compiled automatically and on the fly (just in time compilation). 

This is above my current understanding of compilers, but more information can be found [here](https://docs.racket-lang.org/reference/compiler.html)


### Summary
In summary, I think Racket is a very interesting language. While it certainly has its uses, it is not something I would use for any kind of large-scale project. I see it as more of a hobby language than anything else. I would not recommend this language to beginner/intermediate programmers because stylistically and functionally, it is at times frustratingly different than most programming languages one might encounter.


***

### **References**
[Wikipedia](https://en.wikipedia.org/wiki/Racket_(programming_language))

[Racket Documentation](https://docs.racket-lang.org/guide/index.html)

[Beautiful Racket](https://beautifulracket.com/)
