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
>>`== ===` are used to compare two variables  

>PRINTING  
>>`console.log()` function is used to print statements on console and adds automatically adds a new line  
>>`${}` is used for formatting  

>WHITESPACE CHARACTERS
>>`\n` character returns the position where the new line character was found  
>>`\t` character returns the position where the tab was found  

>IF/ELSE STATEMENTS
>>`if` statement to specify a block of code to be executed if a condition is true. Use `else` if the condition is false.  
```javascript
let x = 5, y = 5;
if(x==y) { console.log("This is true"); }
else { console.log("This is false"); }
```


### Data Structures and Libraries
>JavaScript has various primitive data structures some of which are boolean, number, string, etc.  
>>boolean  
>>>true/false are the boolean values stored in JavaScript. 
```javascript
let a=5, b=8;
let flag = false;
if(a<b) { flag = true; } 
```  
>>number
>>> The number primitive represents integers and floating point values. Values of other data types can be converted to number using the `Number()` function.  
>>>`Number.MAX_VAUE` is used to largest positive number  
>>>`Number.MIN_VAUE` is used to smallest positive representable number   

>>string
>>>String can represented in different ways in JavaScript. `'Hello world'` `"Hello world"` ``Hello world``. There are also different string functions to perform different tasks on a string  
>>>`return java.charAt(3)  // returns v`  
>>>`toUpperCase()` converts all letter to uppercase  

> Non-primitive data structures are mutable and they include arrays, queue, stacks, etc.  

>>arrays  
>>>Arrays are homogenous collection of data  
>>>`let ar1 = [4, 1, 5, 83]` array of numbers  
>>>`let ar2 = ["cs", "26", "13"]` array of strings  
>>>`ar1.length` returns 4  
>>>`ar2[0]` returns cs  

>>queues  
>>>queues work based on First In First Out (FIFO) operation  
>>>`push()` is used to enqueue an item in a queue  
>>> `shift()` method is used dequeue an item from of the queue  
>>>![queue](https://www.javascripttutorial.net/wp-content/uploads/2016/08/JavaScript-Queue-Illustration.png)  

>>stacks  
>>>stacks work in Last In Fast Out (LIFO) operation   
>>>`push()` is used to place an item at on top of the stack  
>>> `pop()` is used to delete an item from top of the stack
>>>![stackPush](https://www.javascripttutorial.net/wp-content/uploads/2016/08/JavaScript-Stack-Push-Operations.png)  
>>>![stackPop](https://www.javascripttutorial.net/wp-content/uploads/2016/08/JavaScrippt-Stack-Pop.png)  

>LIBRARIES  
>>A JavaScript framework is a group of JavaScript code libraries that provide pre-written code for common programming tasks to web developers. Frameworks are context-specific structures that assist you in developing web applications inside that context.  
>> HTML, CSS, JQUERY are some of the libraries that are used for web development.  


### Supported paradigms
>Its a multi-paradigm language. It supports various data types and is very dynamic in nature. It is iterative, i.e., supports OOP and procedural programming. It is also declarative, i.e., supports functional programming as well.  
>>OOP  
>>>Object-Oriented Programming (OOP) is a programming style that allows you to generate multiple objects from a single base object. The produced objects are referred to as instances, whereas the common object is referred to as a blueprint. Each instance has its own set of properties that aren't shared by others.  

>>Functional Programming  
>>>Functional programming is a programming paradigm in which functions are used to generate and structure code. These functions take arguments as input and then display the output based on the inputs, which, given the same input, always produces the same output.  

>>HTTP
>>>HTTP stands for Hyper Text Transfer Protocol. The World Wide Web (WWW) is all about communication between web clients and servers. Sending HTTP Requests and receiving HTTP Responses is how client computers and web servers communicate.  


### Under the Hood
>JavaScript runs on the client side of the web. It is interpreted language which means we don't have to compile before sending it over to the browser. The code is transformed into machine code before the execution of a program. Every major browser has developed its own JS engine. V8 engine what Google Chrome uses because of its use in Node.js and Electron.  
>1. First, JS downloads the code from the network  
>2. The code is then parsed by V8 and converted to Abstract Syntax Tree (AST)
>3. The Ignition interpreter produces bytecode based on the AST  
>4. The engine then begins to execute the code and collect type feedback
>5. The byte code, together with feedback data, can be given to the optimizing compiler to make it run faster. Based on this, the optimizing compiler makes some assumptions and then generates highly optimized machine code    
>6. If one of the assumptions turns out to be erroneous at some stage, the optimizing compiler de-optimizes and returns control to the interpreter

References

https://subscription.packtpub.com/book/programming/9781838641917/13/ch13lvl1sec03/javascript-paradigms  
https://javascript.plainenglish.io/a-beginners-guide-to-javascript-under-the-hood-bc60fc352163  
https://www.freecodecamp.org/news/javascript-under-the-hood-v8/  
https://opensource.com/article/17/6/functional-javascript  
https://generalassemb.ly/blog/what-is-a-javascript-library/  
https://slideplayer.com/slide/8257645/

