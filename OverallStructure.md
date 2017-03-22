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

`setup() an `loop()` are C++ **functions**. A function is a group of code that another part of the program can call when needed. For setup and loop, there is a little bit of magic and the main Arduino environment call these functions automatically (setup once, and loop repeatedly)

However you can (and should) define you own function to break down you code in more manageable pieces. Scratch also offers functions.

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_function.png]]

```C++
int adder(int value1, int value2) {
  int result = value1 + value2;
  return result;
}
...
// main program
int v1 = 2;
int v2 = 3;
int vsum = adder(v1, v2);
```
