# Scopes
Internally, we use the concept of scopes to ensure that objects are destroyed when we exit a scope. 

# Variable Shadowing
Variables defined in an inner-scope will hide the definition of a variable in an outer-scope as you would expect.
```
{
    int a = 2;

    {
        int a = 3;
        print(a); # 3
    }

    print(a); # 2
}
```