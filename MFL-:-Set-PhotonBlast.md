# Set Photon Blast ( setpbx )

SetPBx allow you to change your PhotonBlast to the one you want. It follow the structure Action Object.

If you want to set your First PhotonBlast to Golla and your Second to Mylla & Youlla and remove the one in the third slot you can use 

**Example 1**

```
SetPB1 Golla
pb2 my
setpb3 none
```

As you can clearly see in Example 1 this is not case sensitive and you can mix and match various options.

Also some descriptive option are present so for example you would like to Give Farlla in Slot 2 and Mylla & Youlla in slot 3 you can use the following.

**Example 2**

```
pb2 spin
pb3 twin 
```


Below is the list of valid action and valid object for Changing the Photon Blast

## = References =

 | Action | Alt |
 | ------ | --- |
 | SetPB1 | pb1 |
 | SetPB2 | pb2 |
 | SetPB3 | pb3 |

 | Object | Alt | Alt    | Alt   | Alt | Alt    |
 | ------ | --- |--------| ----- | --- | ------ |
 | none   | na  |        |       |     |        |
 | Farlla | fl  | spin   |       |     |        |
 | Estlla | el  | line   |       |     |        |
 | Leilla | ll  | health | resta |     |        |
 | Golla  | gl  | focus  |       |     |        |
 | Pilla  | pl  | aerial |       |     |        |
 | Mylla  | my  | twin   | buff  | sd  | youlla |
