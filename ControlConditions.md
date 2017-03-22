## Single test

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_if_then.png]]
```C++
if ( index < 0 ) {
  index = 1000;
}
```

## Test and alternative

[[https://github.com/flupes/scratch2arduino/blob/master/scratch_if_then_else.png]]
```C++
if ( 10 == index ) {
  index = 0;
} else {
  index++;    // this is equivalent to index=index+1, but is more efficient for the program
}
```
