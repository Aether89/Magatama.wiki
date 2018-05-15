# Set Stats ( Set Stats )

Set Stats allow you add set your mag stats to a specific level. It follow the structure Action Object Argument Argument.The first argument is which level you want to set the stats and the second is used by DEF,POW,DEX and MIND to set the progress bar to the specified amount.

If you like to set your Mag Synchro to 80 and POW to 7 with 77 progress and DEX to 3 you can use the following

**Example 1**

```
Set Syncro80
s pow 7 77
s dx 3
```

As you can clearly see in Example 1 this is not case sensitive and you can mix and match various options.

> To reduce chance of crashing if no arguments is entered, MFL will presume the first argument to be 1 and the second one (progress) to be 0.

> If a non numerical value is entered it will be converted to it ASCII value;However, if it more than one character longs only the first character will be considered.  

Below is the list of valid action and valid object for Changing Class

## = References =

 | Action | Alt |
 | ------ | --- |
 | set    | s   |

 | Object  | Alt  | Alt |
 | ------- | ---- | --- |
 | IQ      | i    |     |
 | Synchro | sync | sc  |
 | Def     | df   |     |
 | Pow     | pw   |     |
 | Dex     | dx   |     |
 | Mind    | md   |     |