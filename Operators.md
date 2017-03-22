# Arithmetic
[[https://github.com/flupes/scratch2arduino/blob/master/scratch_operators_arithm.png]]
```C++
a+b;
a-b;
a*b;
a/b;
```

# Comparison
[[https://github.com/flupes/scratch2arduino/blob/master/scratch_operators_comparison.png]]
```C++
a<b;
a==b; // WARNING: Note that to compare if two values are equal, we use the == sign
      // the single = sign is used for assignment (see GeneralConcepts).
a>b;
```
It is a very common mistake to write an assignment rather than an equality test!
```C++
int a = 1;
if ( a = 11 ) { print("a stores 11"); }  // This is will printed because an assignment is always true
if ( a == 11 ) { print("a stores 11"); } // This will not be printed, because a does not equal 11...
```
A good way to avoid making this mistake is to write comparisons in the reverse order
```C++
int a = 1;
if ( 11 == a ) { }   // This is a valid test
// if ( 11 = a ) { } // This line is not valid code and generates an error
```

