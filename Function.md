# Description
Functions in Eucleia are defined using the _func_ keyword. All function arguments must have a type declared explicitly (unlike other interpreted languages such as Python!). No return type currently can be specified which will be rectified later.

# Example

A simple function which uses the built-in `print` function to print the arguments.
```
func mySimpleFunction(int a, float b, string c)
{
   print(a, b, c);
}

mySimpleFunction(1, 2.5, "hello!");
```

