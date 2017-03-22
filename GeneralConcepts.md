# General concepts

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

## Other syntax

Basic instructions to the computer are statements. Statement resemble short sentences.
In Arduino language (which is really C++), statments are terminated by a semi-colon (","). The semi-colon instruct the computer that a statement is finished, and it can process the next one.

```C++
index=0; index=index+10; // You can include multiple statements on a single line, but it is easier 
                         // to read you code when you keep one statement per line.
```