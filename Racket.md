### Syntax and semantics
>KEYWORDS  
>>`define` is used to declare a variable or function  
```
(define (series mk)
  (hc-append 4 (mk 5) (mk 10) (mk 20)))
```
>>`lambda` can be used create anonymous functions  
```
(define series
  (lambda (mk)
    (hc-append 4 (mk 5) (mk 10) (mk 20))))
```
>COMMENTS
>>Racket has a unique set of comments. Single line comment starts with `;`. Block comments starts and ends with `#|` and `|#` respectively.
```
;This is a single line comment

#| This is a 
     multi-line 
        comment
|#
```
>OPERATORS  
>>`+ = - / %` are needed to perform mathematical operations  
```
(* 5 2) ; returns 10
(+ (- (* 2 5) 9) 2) ; returns 3
```

>LOOPS  
>> `for` and `while` can be used for looping in Racket.
```
(define (while condition body)
  (when (condition)
    (body)
    (while condition body)))
```

>IF/ELSE STATEMENTS
>>`if` statement to specify a block of code to be executed if a condition is true. Use `else` if the condition is false.  
```
(if (= 25 (* 5 5))
  'true-result
  'false-result) ; correct syntax

(if (= 63 (* 6 8))
  "hello"
  42
  'true-result
  'false-result) ; wrong: too many expressions after `if`
```
Use `let` to put multiple expressions in a branch
```
(if (= 42 (* 6 7))
  (let ()
    "foo"
    42
    'true-result)
  'false-result)
```
>GENERATOR  
>>The generator form uses a body that evaluates a `yield` function to return values from the generator. A `generator()` is a procedure that returns a sequence of values, escalating the sequence each time the generator is called.
```
> (define g (generator ()
              (let loop ([l '(x y z)])
                (if (null? l)
                    0
                    (begin
                      (yield (car l))
                      (loop (cdr l)))))))
> (g)
'x

> (g)
'y

> (g)
'z

> (g)
0
```

### Data Structures and Libraries
>>boolean  
>>>true/false are the boolean values stored in Racket. True is spelled #true or #t and False is spelled #false or #f. When used in a condi­tional expres­sion, every value other than #false counts as true.
```
(if #false  'true 'false) ; 'false
(if "#f"    'true 'false) ; 'true 
(if (not #false) 'true 'false) ; 'true
(if (not #true)  'true 'false) ; 'false
```  
>>list  
>>>Lists of linked pairs, like iter­a­tion and recur­sion, are optimized for sequential access since they're made from linked pairs, so they're char­ac­ter­istic data structures.
```
> (list "red" "green" "blue") ; returns '("red" "green" "blue")
```
>>pair  
>>> A pair holds two values. A pair is made with `cons`. 
```
(cons "bat" "ball") ; returns '(bat . ball) 
```  

>>string
>>>Strings are fixed-length arrays of characters. They can be mutable or immutable. Racket provide many built-in function for strings. Few examples are provided below.
```
(string-length "Hello") ; returns 5
(string #\A #\p #\p #\l #\e) ; returns "Apple"
(string-append-immutable "Hello" "Banana") ; returns "HelloBanana"
``` 
>>libraries
>>>The `racket/draw` library provides tools for drawing basic bitmaps and PostScript files, as well as drawing contexts such as drawing contexts.  
>>>The `racket/gui` library provides GUI widgets such as windows, buttons, checkboxes, and text fields and also includes a sophisticated and extensible text editor.  
>>>The `pict` library provides a more functional abstraction layer over racket/draw. This layer is especially useful for creating slide presentations.  
>>>The `2htdp/image` library is similar to `pict`. It is more streamlined for pedagogical use, but also slightly more specific to screen and bitmap drawing.

>>queues  
>>> `require data/queue` module provides a simple mutable queue representation, providing first-in/first-out semantics.
```
(define q (make-queue))
 
> (enqueue! q 1)
> (dequeue! q)
1

> (enqueue! q 2)
> (enqueue! q 3)
> (dequeue! q)
2

> (dequeue! q)
3
```
>>>![queue](https://www.javascripttutorial.net/wp-content/uploads/2016/08/JavaScript-Queue-Illustration.png)  

>>structure  
>>>An instance of a structure type is a first-class value that contains values for each field of the structure type. A structure type is a record datatype composed of fields. 
```
> (struct document (author title content))
> (struct book document (publisher))

> (struct point (x y) #:inspector #f)
> (point 3 5) ; returns (point 3 5)
```

### Supported Paradigms
>The Racket programming language is multi-paradigm and can be used for functional, imperative, logical, and object-oriented programming  
>>Functional Programming
>>>Functional programmers write programs using only functions. The use of loops is forbidden in functional paradigms. This paradigm is often used when performing a lot of math-based calculations, because pure functions are not affected by anything mutable.   

>>Imperative Programming
>>>Procedural programming utilizes statements to change a program's state. Racket has access to mutable variables, vectors, and structs that can be used as procedural programming blocks.  
>>Logical Programming
>>>This paradigm is based on formal logic. Some of the logical programming languages are _racklog_ and _datalog_.  

>>OOP  
>>>Racket also uses object-oriented programming! Objects are used as the basis for the object-oriented paradigm. Their attributes and functions define the objects. Additionally, Racket supports inheritance and overriding! 

>>Logical Programming  
>>>To use logical programming in Racket, you will need to set the #lang to one of the previously mentioned languages. Racket has three logic programming languages, including racklog, datalog, and miniKanren.

### Under the Hood  
>In each file, the #lang statement identifies which file should be used to interpret the code.  
>The process involves passing the written code to another Racket program, which converts each line into a valid Racket expression, then executes it.  
>In the interactive environment, Racket code is compiled instantly and not saved after the program executes. The raco command line tool can be used to compile Racket to an executable file. 
>Racket has automatic memory management. Racket comes with a garbage collector and manages the memory that is used by each program automatically - a benefit to programmers who might struggle with memory leaks in a language such as C.  

References:
https://docs.racket-lang.org/reference/strings.html  
https://beautifulracket.com/explainer/data-structures.html  
https://docs.racket-lang.org/guide/keywords.html  
https://stackoverflow.com/questions/60420545/the-while-loop-in-racket  
https://docs.racket-lang.org/guide/More_Libraries.html  

