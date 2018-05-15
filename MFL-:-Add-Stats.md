# Add Stats ( Add Stats )

Add Stats allow you add a stats increase to your mag. It follow the structure Action Object Argument Argument, The first argument is how many level of the stats you want to increase and the second is used by DEF,POW,DEX and MIND to increase the progress bar by the specified amount.

>IQ and Synchro do not make use of the second argument for the progress, if added it will be ignored.

If you like to increase your Mag IQ by 10; DEF by 1 and 50 progress and MIND 8 you can use the following

**Example 1**

```
Add IQ 10
a def 1 50
a md 8
```
As you can clearly see in Example 1 this is not case sensitive and you can mix and match various options.

> To reduce chance of crashing if no arguments is entered, MFL will presume the first argument to be 1 and the second one (progress) to be 0.

> If a non numerical value is entered it will be converted to it ASCII value;However, if it more than one character longs only the first character will be considered.

Below is the list of valid action and valid object for Changing Class

## = References =

 | Action | Alt |
 | ------ | --- |
 | add    | a   |

 | Object  | Alt  | Alt |
 | ------- | ---- | --- |
 | IQ      | i    |     |
 | Synchro | sync | sc  |
 | Def     | df   |     |
 | Pow     | pw   |     |
 | Dex     | dx   |     |
 | Mind    | md   |     |