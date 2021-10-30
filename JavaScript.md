### Syntax and semantics
>KEYWORDS
>>`let` is used to declare a variable. Identifiers should either start with a letter or underscore. No special characters allowed except underscore. Subsequent characters may be letters, digits or underscore.
>>```javascript
>>let x = 10, y = 20;
>>let sum = 0;
>>sum = x + y;
>>```
>>`function` defines a function
>>```javascript
>>function sum(a, b) { return (a + b); }
>>```
>>`while, do ,for` are used for creating loops
>>```javascript
>>let a = 5, b = 9;
>>while (a<b) { a++; }
>>```
>COMMENTS
>>JavaScript has comments same as C++ and many other languages.
>>```javascript
>>//This is a single line comment
>>/* This is a 
>>     multi-line comment
>>*/
>>```
>OPERATORS
>>`+ = - / %` are needed to perform mathematical operations

>>`== ===` are used to compare two variables.

>PRINTING

>>`console.log()` function is used to print statements on console and adds automatically adds a new line

>>`${}` is used for formatting

>WHITESPACE CHARACTERS
>>`\n` character returns the position where the new line character was found

>>`\t` character returns the position where the tab was found

### Data Structures and Libraries
>JavaScript has primitive and non-primitive data structures. >Primitive data structures include Boolean, number, string, etc. >Non-primitive data structures include arrays, queue, linked, >lists, etc.

### Supported paradigms
Its a multi-paradigm language. It supports various data types and is very dynamic in nature. It is iterative, i.e., supports OOP and procedural programming. It is also declarative, i.e., supports functional programming as well.

### Under the Hood
JavaScript runs on the client side of the web. It is interpreted language which means we don't have to compile before sending it over to the browser. The code is transformed into machine code before the execution of a program.

References

https://subscription.packtpub.com/book/programming/9781838641917/13/ch13lvl1sec03/javascript-paradigms
https://javascript.plainenglish.io/a-beginners-guide-to-javascript-under-the-hood-bc60fc352163