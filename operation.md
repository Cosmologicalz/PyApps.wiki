# Operation
### What is Operation
Operation is a data language, like json or toml, but simpler you could say.

You can only have one level of data (as of now) and can hold simple strings, integers, floats, and booleans.
# 

`json`

     {
          "name":"John", 
          "age":30, 
          "car":null
     }

#

`toml`

     # This is a TOML document

     title = "TOML Example"

     [person]
     name = "John"
     age = 30
     car = null

#

`operation`

     <<op.opType.data>>;
     @str <name>:john;
     @int <age>:30;
     @str <car>:null;
     @bol <has_a_computer?>:true;
     @dbl <height>:76.5;
 
     # another valid way of writing it
     <<op.opType.data>>;@str <name>:john;@int <age>:30;@str <car>:null;@bol <has_a_computer?>:true;@dbl <height>:76.5;

***

## syntax

<<>> : headers/section, tells what the purpose is: op.opType.type. current types: data. cant be repeated more than once in a file, will be joined in one group

<> : variable name (not definition)

@int : tells the variable in front of it is an integer (needs one space after it)

@str : tells the variable in front of it is an str (needs one space after it)

@bool : tells the variable in front of it is an boolean (needs one space after it)

@dbl : tells the variable in front of it is an double/has a decimal value (needs one space after it)

: : assign

; : end of line or expression, things can be stacked on 1 line

[] : matrix: must be inside {}

, : next key/item in a matrix

**comments**

\# : anything after is a comment

#/ /\# : between is a comment




