# Set Stats ( Set Stats )

Set Stats allow you add set your mag stats to a specific level. It follow the structure Action Object Argument Argument.

If you like to set your Mag IQ to 10 and DEF to 1 with 50 progress you can use the following

**Example 1**

```
Set IQ 10
s def 1 50
```

As you can clearly see in Example 1 this is not case sensitive and you can mix and match various options.

> To reduce chance of crashing if no arguments is entered, MFL will presume the first argument to be 1 and the second one (progress) to be 0.

> If a non numerical value is entered it will be converted to it ASCII value;However, if it more than one character longs only the first character will be considered.  

Below is the list of valid action and valid object for Changing Class

## = References =

 | Action | Alt |
 | ------ | --- |
 | set    | s   |

 | Object  | Alt  | Alt     |
 | ------- | ---- | ------- |
 | IQ      | i    |         |
 | Synchro | sync | synchro |
 | Def     | def  | df      |
 | Pow     | pow  | pw      |
 | Dex     | dex  | dx      |
 | Mind    | mind | md      |