# Int
Keyword _int_ for long-signed integer type.
```
int anInt = 1;
```

# Float
Keyword _float_ for 64-bit floating-point type.
```
float aFloat = 1.0;
```

# Bool
```
bool aBool = true;
```

# String
```
string aString = "hello";
```
## String Operations
### Addition:
```
string output = aString + " , world!"; # "hello, world!"
```
### Equality:
```
aString != output # true
```

# [Array](Array)

# [Struct](Struct)

# Class

Classes in Eucleia are very simple. Below is the example of a very simple class with a method to square its member variable. There are currently no init/deinit methods.
```
class SquareMe
{
   func square()
   {
      return (num * num);
   }

   int num;
};
```

## Instances
Similar to in C with structs, we require the keyword _class_ followed by the class definition name and the instance name.
```
class SquareMe instance;
```

There are no private/protected members currently. To access/mutate a member variable or call a method, we use dot notation.
```
instance.num = 2;
print(instance.square()); # Expect 4.
```

## Inheritance
To inherit from another class, use the keyword _extends_ after the class definition name as in the example below. Methods and member variables in the parent class will be accessible in the child class. Currently, if the method name matches the name of a method in the parent class (even if the return types/arguments differ), it will override the definition in the parent class.
```
class Base
{
    func printGreeting()
    {
        print("Hello from the base class!");
    }
};

class Child extends Base 
{
    func printGreeting()
    {
        print("Hello from the child class!");
    }
};

class Child instance;
instance.printGreeting() # Prints "Hello from the child class!"
```
