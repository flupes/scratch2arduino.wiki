## Starting and looping

In Scratch, blocks of programs are triggered by events. One of the most common is the start button:
[[https://github.com/flupes/scratch2arduino/blob/master/scratch_start.png]]

For basic Arduino programs (things can get much more complicated in advanced programs), there are only two entry points to your program:

 * `setup()` : run once
 * `loop()` : run continuously after setup is executed

So an Arduino program always has the same structure:
```C++
void setup() {
   // perform initialization before looping
   // this code runs only once
}

void loop() {
   // here goes your main program
   // this function is called repeatedly
}
```

## Functions

`setup()` and `loop()` are C++ **functions**. A function is a group of code that another part of the program can call when needed. For setup and loop, there is a little bit of magic and the main Arduino environment call these functions automatically (setup once, and loop repeatedly).

However you can (and should) define you own function to break down you code in more manageable pieces. Scratch also offers functions.

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_function.png]]

```C++
int adder(int value1, int value2) {
  // value1 and value2 are inputs to the function
  int result = value1 + value2;
  // the return value is considered the output of the function
  return result;
}
...
// main program
int v1 = 2;
int v2 = 3;
int vsum = adder(v1, v2);
```
Notice that with Arduino you need to:
  - declare inputs (value1 and value2)
  - declare the data type of your inputs
  - declare the output type of your function
  - return something as a result (function sometime do not need to return anything, in which case the return type is *`void`*. `setup()` or `loop()` are example of function not returning anything.
