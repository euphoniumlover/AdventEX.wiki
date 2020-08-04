# Furniture

Here you will find how to use each furniture ease-of-use class for your own code. They are all ComplexContainers, just with special properties so it becomes easier to write code for them.

* [Tables](#table)
* [Cabinets](#cabinet)
* [TallTables](#talltable)
* [FloorCabinets](https://github.com/Th3OneAndOnly/AdventEX/wiki/_new#floorcabinet)

***
### Table
You probably write a lot of tables into a set of rooms. Beginners will make it a Surface, while more experienced Adv3 users might use a ComplexContainer to include the logical option of having something under it. But, it might get tedious to have to write a new ComplexContainer _every_ time you want to add a table in. This is the problem many of these Furniture classes solve. To make a table, it's as simple as:
```
tableName : Table 'vocabWords' 'name'
     "description"
;
```
And the code is done! Now you have a table in your game in which you can put stuff on or under. 

When adding child objects, do not forget to add `subLocation = &subSurface` -- replacing `subSurface` with `subUnderside` when necessary.

### Cabinet
Cabinets are generally objects where you can put things in, behind (sometimes, if not use GeneralBox), and under. You make one in the same way as a Table:
```
cabinetName : Cabinet 'vocabWords' 'name'
     "description"
;
```

### TallTable
A weird one, for sure, but it's not limited to representing 'tall tables'. A TallTable is an object which you can put things under or behind, but not on top. Code goes as follows:
```
tallTableName : TallTable 'vocabWords' 'name'
     "description"
;
```

### FloorCabinet
Another object where it's more useful as something other than its name. A FloorCabinet refers to anything where you can put things in, on, or behind, but not under. Code is the same as always:
```
floorCabinetName : FloorCabinet 'vocabWords' 'name'
     "description"
;
```

### Sofa
This isn't exactly in the same space as the other furniture types, but a Sofa is basically a chair that can fit multiple Actors. You can already do this, but this can customize the message, and specify an exact number of Actors that can fit. You can create one as follows:
```
+ sofa : Sofa 'sofa' 'sofa'
    "It's a sofa."
    maxActors = 4
;
```
`tooFullMsg` can be used to customize the message, and by default a Sofa carries 3 actors.

## Common Capabilities
Every one of these objects is a ComplexContainer, and they defined `contentsListed = nil`, so they won't list their contents twice. Keep this in mind when creating classes that extend these or customizing them.
NOTE: These classes are implemented directly. DO NOT mistake them for being of the type GeneralBox.

