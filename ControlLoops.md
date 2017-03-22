## Infinite loops

Often, programs need to repeat the same sequence of actions over and over. This is the forever loop in Scratch.

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_control_forever.png]]

With Arduino there is a already a block that will keep repeating: the `loop()` function!
```C++
void loop() {
  // your code that needs to repeat goes here
}
```

If you really need another infinite loop, read below

## Loops with conditions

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

## Repeat n times

The repeat block below in Scratch allows to repeat a sequence of commands for the desired number of times.

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_control_repeat.png]]

With Arduino, we can write the equivalent code using a `for` loop. A `for` loop needs a counter.
```C++
int i;   // This is the counter. In the example below, it will range from 1 to 10
for (i=1; i <= 10; i=i+1) { // the for loop contains 3 statements
                            // 1: starting condition --> i=1
                            // 2: loop condition (repeat while it is true) --> i <= 10
                            // 3: what do do at each iteration --> i=i+1
                            //    it is possible to put this statement in the core of the block { }
}
```
It is often written with a more concise form:
```C++
for (int i=0; i<10; i++) {
  // This loop will also iterate 10 times, with i ranging from 0 to 9.
}
```

Because with Arduino we control the counter, it does not have to go by 1 increment, and can also be used for you internal purpose.
```C++
print("count down... ");
for (int i=10; i>=0; i--) {
  print (i);  // This loop will print a count-down sequence: 10 9 8 ... 0
  delay(1000);
}
print("fire!");
```
