<!-- # General concepts -->

## Comments

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_comment.png]]
```C++
index++;  // Increment by 1. This is a comment on a single line
// Everything after the double-slash is considered comments until a new line
```
```C++
/*
  It is also possible to create comments
  that span over multiple lines
  by using the construct slash-star ... star-slash
*/
```

Remember: comments are ignored by the compiler, and thus do not take active part in your running program. However comments are very important explain what the program is doing, because tomorrow you will not remember, and other want to understand quickly your art!

## Basic Syntax

Basic instructions to the computer are statements. Statement resemble short sentences. In Scratch, each block is a statement.
In Arduino language (which is really C++), statements are terminated by a semi-colon **` ; `**. The semi-colon instruct the computer that a statement is finished, and it can process the next one.

```C++
index=0; index=index+10; // You can include multiple statements on a single line, however,
                         // one statement per line of text is often easier to read.
```

## Basic Grammar

Computer programs allow to group statement together. The following Scratch example group the two moving commands and instruct the computer to repeat them for ever. 
[[https://github.com/flupes/scratch2arduino/blob/master/scratch_group.png]]

With Arduino, blocks of instructions are delimited with curly braces: **`{ ... }`**

```C++
while(true) {
  // This will print Hello every 1 sec, forever
  print("Hello");
  delay(1000);
  // open and closing curly-braces can also appear on the same line
}
```

## Variables

Like in Scratch, Arduino can store the value of numbers in *variables* (under the `Data` section in Scratch, `Make a Variable`. Unlike in Scratch where you can store either numbers or text in a variable, with Arduino, you need to tell ahead what type of value the variable will store.
```C++
int my_integer;        // store any integer number between -32,000 to +32,000
float my_real_number;  // store numbers with decimal points, like 3.1415 or -10.01
boolean door_closed;    // store either true or false
```
There are many other data types for Arduino. You can learn about them in [[Arduino Language Reference | https://www.arduino.cc/en/Reference/HomePage]]

## Assignment

The instruction to store a value into a variable is called an assignment. The character equal *` = `* is used to declare an assigment.
```C++
int a = 10;     // store the value 10 into the variable index ( a <-- 10 )
int b;          // declare a new variable b, but do not store any value in it yet
b = a + 1;      // now store the value 11 (10+1) in the variable b;
```
