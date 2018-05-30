# Feed a Mag Cell ( feedcell )

Feed a Mag Cell allow you to feed your mag the specified mag cell. It follow the structure Action Object.

> The normal requirements of the mag cells will still apply, so you can't force feed a cell to a mag and make it evolve. If you want to change the mag to the cell form use [setmag](https://github.com/Aether89/Magatama/wiki/MFL-:-Changing-a-Mag-Form).

The particularity of feedcell  is that the object is the name of the mag in Magata or it Magatama ID.

If you like to feed a Heart of Angel's to your mag you can use the following command

**Example 1**

```
feedcell heart of angel's 
```

Also if you like to feed two Heart of Devil's to get a Devil's Tail you can use the following.

**Example 2**

```
cell Heart of Devil's
fc 10
```

Please take note that it is not case sensitive as demonstrated with Example 2 when compared to Example 1 and you can mix and match various options.
 

> To reduce chance of crashing if using the entered Magatama ID is higher than the maximum number of mag cell , MFL will replace the value with the current highest ID

> To reduce chance of crashing if using the entered Magatama ID is lower than 0, 0 will be the chosen value.

> If using the Magatama Name options and the name doesn't exist, MFL will change nothing.

Below is the list of valid action and valid object for Changing Class

## = References =

 | Action   | Alt  | Alt |
 | -------- | ---- | --- |
 | feedcell | cell | fc  |

 | Object        | Alt         |
 | ------------- | ----------- |
 | Magatama Name | Magatama ID |
