### Syntax and semantics
>COMMENTS
>>MATLAB has unique sets of comments. `%` is for single line comment Multi-line comment starts and ends with `%{` and `%}` respectively.
>>```MATLAB
>>% This is a single line comment
>>%{ This is a 
>>     multi-line comment
>>}%
>>```
>KEYWORDS
>>`disp()` keyword is used to print statements
>>```MATLAB
>> disp("Hello World!")
>>```
>>Semicolon `;` has different purposes and uses in MATLAB. It is used to suppress outputs. 
>>```MATLAB
>> mult = 5*4 % Notice no `;` in the end. Command window returns value 20
>> mult = 5*4; % value 20 is stored in mult but not printed on command window
>>```
>>`while` and `for` keywords are used for creating loops. The `end` keyword is used to end a loop.
>>```MATLAB
>>for even = 0:2:20
>>   disp(val) % returns 0 2 4 6 8 10 12 14 16 18 20 
>>end
>>```
>>`function` is used define functions  
>>```MATLAB
>>function sum = add(a, b)
>>   sum = a + b;
>>end
>> sum1 = add(6,2); % sum1 returns 8
>>```  
>>`linspcae()` is used to create evenly spaces points between two numbers  
>>```MATLAB
>>linspace(1, 100) % returns 1.0000 1.0909 1.1818 ... 9.9091   10.0000
>>linspace(1, 100, 10) % returns 1 12 23 34 45 56 67 78 89 100 
>>```
>OPERATORS  
>>`+ = - / %` are needed to perform mathematical operations  
>>`== ===` are used to compare two variables  

>IF/ELSE STATEMENTS   
>>`if` statement to specify a block of code to be executed if a condition is true. Use `else` or `elseif` if `if` is false.   
>>```MATLAB
>>if expression
>>    statements
>>elseif expression
>>    statements
>>else
>>    statements
>>end
>>```
>PLOT
>>MATLAB can produce different types of graphs such as bar, histogram, scatter, etc. We can label axes and also add a title. Below is an example provided from [mathworks.com](https://www.mathworks.com/help/matlab/creating_plots/combine-multiple-plots.html)
>>```MATLAB
>>x = linspace(0,10,50);
>>y1 = sin(x);
>>y2 = rand(50,1);
>>tiledlayout(2,1)
>>
>>% Top plot
>>nexttile
>>plot(x,y1)
>>title('Plot 1')
>>
>>% Bottom plot
>>nexttile
>>scatter(x,y2)
>>title('Plot 2')
>>```
>>![plot](https://www.mathworks.com/help/examples/graphics/win64/CombinePlotsTiledLayoutExample_02.png)


### Data Structures and Libraries
>MATLAB stores numeric variables as floating-point values by default. Other data types store text, integer or single-precision values, or combinations of these values. 
>>Structures
>>>Structures are named collections of data that are used to represent something more complicated than a list of numbers. Structures contain a list of fields, each naming a sub-section of data. Here is an example provided from [mathworks.com](https://www.mathworks.com/help/matlab/ref/struct.html#d123e1372670)
>>>```matlab
>>>field = 'f';
>>>value = {'some text';
>>>         [10, 20, 30];
>>>         magic(5)};
>>>s = struct(field,value)
>>>```    
>>Numeric
>>> In MATLAB you may define integers, floating-point numbers, and signed and unsigned integers. MATLAB stores all numeric values as double-precision floating-point numbers by default. However, you may define any number, or array of numbers, as an integer.
>>>`x = 5; % integer type`
>>>`y = 52.64 % double type`  

>>Characters and Strings
>>>As with numeric arrays, a character array contains a sequence of characters. Arrays of strings provide a way to store and work with data in the form of text. Strings are created using double quotes.
>>>`ch = 'Hello World'`  
>>>`str = "Hello World"`  
>>Arrays and Matrices
>>>MATLAB is an acronym for Matrix Laboratory. It works primarily on whole matrices and arrays, as opposed to other programming languages which mostly work with individual numbers.  
>>>`a = [1 2 3 4 5]; % creates array a = 1x5`  
>>>`a = [1 2 3; 4 5 6; 7 8 9]; % creates a matrix a = 3x3`    

>LIBRARIES  
>>Libraries contains a list of static and/or shared libraries containing custom object code to be linked into the target. 
>> HTML, CSS, JQUERY are some of the libraries that are used for web development. Enter _simulink_ at the MATLAB prompt (or click Simulink on the toolbar) to view the block libraries for your installed products. The Simulink Library Browser appears.


### Supported paradigms
>MATLAB is a multi-paradigm language. It supports various data types and paradigms. 
>>OOP  
>>>Object-Oriented Programming (OOP) is a programming style that allows you to generate multiple objects from a single base object. The produced objects are referred to as instances, whereas the common object is referred to as a blueprint. Each instance has its own set of properties that aren't shared by others. An example is provided below from [mathworks.com](https://www.mathworks.com/products/matlab/object-oriented-programming.html)
![oop-matlab](https://www.mathworks.com/content/mathworks/www/en/products/matlab/object-oriented-programming/_jcr_content/mainParsys/band_1981140664_copy_1348844862/mainParsys/columns/2/image_1551718569_cop.adapt.full.medium.gif/1614191433843.gif)

>>Functional Programming  
>>>Functional programming is a programming paradigm in which functions are used to generate and structure code. These functions take arguments as input and then display the output based on the inputs, which, given the same input, always produces the same output. Functional programming can also be used anonymous functions. An example is from [mathworks.com](https://www.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/39735/versions/4/previews/html/functional_programming_examples.html)provided below: 
>>>```matlab
>>>min_and_max = @(x) [min(x), max(x)];
>>>min_and_max([3 4 1 6 2])
>>>```  
>>Imoerative and Procedural Programming
>>>Using statements, imperative programming is a paradigm that consists of changing the state of a program. A procedural program is a method of imperative programming in which the code is built from one or more procedures.

### Under the Hood
>All matrices in MATLAB are actually long vectors. When you ask for a specific entry, it converts the (row, column) notation to a vector index and grabs it. That's why it's so easy to change vector dimensions in MATLAB. We need to know the matrix size before we can convert the subscripts into indices because MATLAB stores entries in what is called "column major" order, i.e., it starts with the first column, then goes to the second column, etc.  
>There is one thing that matters regarding all of this, which is that any matrix in MATLAB can be viewed as a vector (one index) or an array (multiple indexes), depending on your preferences.  
>MATLAB has automatic memory management, which allows the user to ignore what's happening in memory so that they can focus on the problem they are trying to solve. 

References  
[Plot](https://www.mathworks.com/help/matlab/creating_plots/combine-multiple-plots.html)  
[Data Types](https://www.mathworks.com/help/matlab/data-types.html)  
[struct](https://www.mathworks.com/help/matlab/ref/struct.html#d123e1372670)   
[Characters and Strings](https://www.mathworks.com/help/matlab/characters-and-strings.html)  
[Matrices and Arrays](https://www.mathworks.com/help/matlab/learn_matlab/matrices-and-arrays.html)  
[Libraries](https://www.mathworks.com/help/comm/gs/accessing-the-block-libraries.html)  
[OOP](https://www.mathworks.com/products/matlab/object-oriented-programming.html)  
[Functional Programming with Anonymous Functions](https://www.mathworks.com/matlabcentral/mlc-downloads/downloads/submissions/39735/versions/4/previews/html/functional_programming_examples.html)   
[Under the hood](https://people.duke.edu/~jmp33/matlab/basic_syntax.html#24)  

