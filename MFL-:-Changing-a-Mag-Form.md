# Set Mag ( setmag )

Set Mag allow you change your mag to the specified form. It follow the structure Action Object.

The particularity of setmag is that the object is the name of the mag in Magatama or it Magatama ID.

If you like to change your mag to a Sato you can use the following command

**Example 1**

```
setmag Sato
```

Also the following is a valid method to change your mag to a Sato

**Example 2**

```
mag 64
```

As per usual in MFL you can mix and math various method to call the same action or it object and it is not case sensitive.

> To reduce chance of crashing if using the entered Magatama ID is higher than the maximum number of mag, MFL will replace the value with the current highest ID

> To reduce chance of crashing if using the entered Magatama ID is lower than 0, 0 will be the chosen value.

> If using the Magatama Name options and the name doesn't exist, MFL will change nothing.

Below is the list of valid action and valid object for Changing Class

## = References =

 | Action | Alt |
 | ------ | --- |
 | setmag | mag |

 | Object        | Alt        |
 | ------------- | ---------- |
 | Magatama Name | Magatama ID |
