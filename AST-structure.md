# variable declaration
```
<name>: <datatype> = <value>;
ast node:
{
    tag: AssignmentExpression,
    syntax:
    {
        type: <type:String>
        value: <value:Expression>
        name: <name:String>
    }
}
```