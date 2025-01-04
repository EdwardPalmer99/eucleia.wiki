## Struct Definition
A struct can be defined in a similar way to C programs:
```
struct SomeStruct
{
    int a;
    float b;
    string c;
};
```

## Struct Instances
```
struct SomeStruct instance;
instance.a = 1;
instance.b = 1.0;
instance.c = "hello";
```

## Struct Inheritance
A struct definition can extend an existing structure definition. The variable names defined in the parent cannot clash or be redefined.
```
struct AnotherStruct extends SomeStruct
{
    string d;
};
```
