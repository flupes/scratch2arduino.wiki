# Infinite loops

Often, programs need to repeat the same sequence of actions over and over. This is the forever loop in Scratch.

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_control_forever.png]]

With Arduino there is a already a block that will keep repeating: the `loop()` function!
```C++
void loop() {
  // your code that needs to repeat goes here
}
```

If you really need another infinite loop, read below

# Loops with conditions

Scratch allows to repeat a sequence of blocks until a condition become **true**.

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_control_repeat_until.png]]

With Arduino, we can do the same sort of loop, but the condition is reversed: rather than execution the block of commands *until* something happens, it executes commands *while* something is true.

```C++
int index=10;
while ( index > 0 ) {
  index--;   // equivalent to index = index - 1;
}
```
This construct allows for infinite loops: just make the condition always true!
```C++
while ( true ) {
  // this will repeat for ever
}
```
However, be careful with such loops: unlike in Scratch where multiple actions can take place simultaneously in your program, the Arduino processors can only do one thing at a time. This means that if you start this infinite loop, no other part of the code will ever be executed, unless you `break;` the loop!
