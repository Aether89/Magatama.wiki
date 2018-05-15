# Add Stats ( Add Stats )

Add Stats allow you add a stats increase to your mag. It follow the structure Action Object Argument Argument, The first argument is how many level of the stats you want to increase and the second is used by DEF,POW,DEX and MIND to increase to increase the progress bar.

>IQ and Synchro do not make use of the second argument for the progress, if added it will be ignored.

If you like to increase your Mag IQ by 10 and DEF by 1 and 50 progress you can use the following

**Example 1**

```
Add IQ 10
a def 1 50
```
As you can clearly see in Example 1 this is not case sensitive and you can mix and match various options.

And if you want to increase your mag DEX by 10 and 20 progress and then increse your MIND by 1 and 0 progress you can use

**Example 1**

```
a dex 10 20
a mind 1
```



> To reduce chance of crashing if no arguments is entered, MFL will presume the first argument to be 1 and the second one (progress) to be 0.

> If a non numerical value is entered it will be converted to it ASCII value;However, if it more than one character longs only the first character will be considered.

Below is the list of valid action and valid object for Changing Class

## = References =

 | Action | Alt |
 | ------ | --- |
 | add    | a   |

 | Object  | Alt  | Alt     |
 | ------- | ---- | ------- |
 | IQ      | i    |         |
 | Synchro | sync | synchro |
 | Def     | def  | df      |
 | Pow     | pow  | pw      |
 | Dex     | dex  | dx      |
 | Mind    | mind | md      |