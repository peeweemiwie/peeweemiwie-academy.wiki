### Lexical Scoping

http://eloquentjavascript.net/03_functions.html

In short, each local scope can also see all the local scopes that contain it. The set of variables visible inside a function is determined by the place of that function in the program text. All variables from blocks around a function’s definition are visible—meaning both those in function bodies that enclose it and those at the top level of the program. This approach to variable visibility is called **_lexical scoping_.**


### Closure

Being able to reference a specific instance of local variables in an enclosing function—is called _**closure**_. A function that “closes over” some local variables is called _**a closure**_. This behavior not only frees you from having to worry about lifetimes of variables but also allows for some creative use of function values.