# Description
Currently, the array-type in Eucleia can support multiple different object types. There is no option for the coder to create an array of a single type.

# Initializing an Array
```
array anArray = [1, 2, 3];
```

# Array Operations

## Extend an Array:
```
anArray + [4] # [1, 2, 3, 4]
```

## Access/Mutate an Element:
```
anArray[0] = 0; # [0, 2, 3, 4]
```

# Improvements:
- Require built-in 'methods' to pop(), insert(), clear(), append() elements.
