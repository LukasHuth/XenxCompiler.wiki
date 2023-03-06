# Language Structure
## Datatypes:
- int
- float
- string
- char
- bool

## function declaration:
```
func <name>(<argument name>: <argument type>, <argument name>: <argument type>) : <return type> =>
{
<body>
}
```
- main function is needed
## return expression:
```
return <value expression>;
```
## value expression definition:
- 1 - n combinations of these operations
### Binary Operation
```
<value> <operator> <value>
```
operators:
- `+`
- `-`
- `*`
- `/`
- `==`
- `!=`
### Unary Operation
```
<operator> <value>
```
operators:
- `-`
- `!`
- `~`
### Parenthesized Operation
```
( <operation> )
```
### Variable Expression
```
<variable name>
```
## variable declaration
```
<name>: <datatype>;
```
## variable initialization
```
<name> = <value expression>;
```
## variable declaration and initialization
```
<name>: <datatype> = <value expression>;
```
## if else
```
if(<bool expression>)
{
<body>
}
else if (<bool expression>)
{
<body>
}
else
{
<body>
}
```
## increment variable
```
<variable name>++;
```
## decrement variable
```
<variable name>--;
```
## flip variable
```
<variable name>~~;
```
## variable addition
```
<variable name>+=<value expression>;
```
## variable subtraction
```
<variable name-=<value expression>;
```