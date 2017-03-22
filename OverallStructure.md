## Starting and looping

In Scratch, blocks of programs are triggered by events. One of the most common is the start button:
[[https://github.com/flupes/scratch2arduino/blob/master/scratch_start.png]]

For basic Arduino programs (things can get much more complicated in advanced programs), there is are only two entry point to your program:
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
   // this function is called repeatedle
}

