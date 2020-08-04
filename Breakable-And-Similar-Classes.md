A Breakable object is an object which can be broken &ndash; changing it's description, name, and vocab words (it adds '(broken)' as an adjective), while at the same time making it unusable for most actions you do with it. It's primarily made for customizability, however. You can use it to change how things interact if something is broken -- and you can fix it! You can even define your own custom classes with this verb to make other types of 'breakable' objects. 

# Using The Class
Making something breakable is as easy as adding it as a mix-in class. Then use makeBroken(true) to break it, or use makeBroken(nil) to 'fix' it and revert it to its standard state. **NEVER** just change the `broken` property directly.
```
+ glassObject : Breakable, Thing 'glass object' 'glass object'
    "It's very fragile -- better not drop it."
    dobjFor(Drop) {
        action() { makeBroken(true); inherited(); }
    }
;
``` 
This is a very simple example of a Breakable object. It's glass &ndash; so it naturally breaks if you drop it.

### Descriptions
Usually, in IF, descriptions aren't changed using setMethod very much because it's a hassle and literal strings offer better workarounds. If, however, you change the description in a Breakable, you might mess things up and end up deleting that description when you fix it because I have to store the old description in the code. So, when changing the description in a Breakable, always use `updateStandardDesc();` to update the stored description.

As for changing names... I'm working on that. :sheep: 

### replaceName & replaceDesc
Sometimes you don't want to display the name or description of something if it's heavily broken. Using `replaceName` makes it so the 'broken' prefix is no longer a prefix but a replacement, and using `replaceDesc` replaces the description instead of appending it. Don't worry, it will still store the old responses when you fix it.

---
By default, any action that involves a broken object as an indirect object won't work, but you can override `iobjFor(All)`'s `verify()` to `inherited()` if you don't want that functionality. You can also use `broken` to add your own clauses.

# Customizing