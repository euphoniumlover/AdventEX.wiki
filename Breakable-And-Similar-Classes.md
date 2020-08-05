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
Usually, in IF, descriptions aren't changed using setMethod very much because it's a hassle and literal strings offer better workarounds. If, however, you change the description in a Breakable, you might mess things up and end up deleting that description when you fix it because I have to store the old description in the code. So, when changing the description in a Breakable, always use `updateStored('desc');` to update the stored description. Likewise `updateStored('name')` updates the name. Only use this when it actually changes, as updating a name when you haven't changed it might mess lead to it not working correctly.


### replaceName & replaceDesc
Sometimes you don't want to display the name or description of something if it's heavily broken. Using `replaceName` makes it so the 'broken' prefix is no longer a prefix but a replacement, and using `replaceDesc` replaces the description instead of appending it. Don't worry, it will still store the old responses when you fix it. This is usually used when [creating your own Breakable](#creating-your-own-breakable).

---
By default, any action that involves a broken object as an indirect object won't work, but you can override `iobjFor(All)`'s `verify()` to `inherited()` if you don't want that functionality. You can also use `broken` to add your own clauses.

# Creating your own Breakable
You can create your own Breakable by changing some properties around, and it becomes super easy to customize states!

There are two example classes provided to you within the extension itself: Freezeable & Burnable.

## Freezeable
```
class Freezeable : Breakable
    brokenDesc = "<.p>It's frozen."
    brokenPrefix = '(frozen) '
    brokenVocab = '(frozen)'
    brokenState = 'frozen'
    frozen = broken
    makeFrozen(state) { makeBroken(state); }
;
```
This is the entire definition of the Freezeable class, which does the same as Breakable, but adds a 'frozen' prefix instead of 'broken'. Let's break down each property and what they do.

* `brokenDesc`
\- a ***DOUBLE QUOTED*** postfix that is appended to the original description when `makeBroken(true)` is called.
* `brokenPrefix`
\- the _single quoted_ string that is prefixed to the beginning of the name when `makeBroken(true)` is called.
* `brokenVocab`
\- be careful with this as it's the adjective applied to the `vocabWords` of the object when broken. Do it wrong, and it can lead to very odd results. I recommend using the 'fuzzy' selecting with this adjective (The parentheses).
* `brokenstate`
\- used in phrases like 'You can't &ndash; the object is **broken**.'
The other properties are there because using `frozen` instead of `broken` and `makeFrozen(state)` instead of `makeBroken(state)` make more sense in this situation.

## Burnable
This class definition is more complicated, because we are implementing custom behavior dependent on a new state &ndash; `melted`.
```
class Burnable : Breakable
    melted = nil
    
    brokenDesc = "<.p>It's melted."
    
    brokenPrefix = '(burnt) '
    
    brokenVocab = '(burnt)'
    
    brokenState = 'burnt'
    
    burnt = broken
    
    makeBurnt(state) { makeBroken(state); }
    
    makeBroken(state) {
        local nowName = name;
        if(melted) {
            name = brokenPrefix + nowName;
            setMethod(&desc, {: "<<brokenDesc()>>" });
            cmdDict.addWord(self, brokenVocab, &adjective);
        } else {
            inherited(state);
        }
    }
    beforeAction() {
        if(melted && (gDobj == self || gIobj == self)) { "It doesn't work -- {the dobj/him} is completely melted. Useless!"; exit; }
        inherited();
    }
    melt() {
        melted = true;
        brokenPrefix = '(melted) ';
        brokenVocab = '(melted)';
        brokenState = 'melted';
        name = name.findReplace('(burnt) ', '', ReplaceOnce);
        cmdDict.removeWord(self, '(burnt)', &adjective);
        makeBroken(true);
        setMethod(&desc, {: "It's completely melted, and as such you can't make out any detail."});
    }
;
```

Let's break it down again.

```
melted = nil

brokenDesc = "<.p>It's melted."

brokenPrefix = '(burnt) '

brokenVocab = '(burnt)'

brokenState = 'burnt'

burnt = broken

makeBurnt(state) { makeBroken(state); }
```
These are defined the same as the properties in Freezeable. `melted` is a property we'll use later.

```
makeBroken(state) {
    local nowName = name;
    if(melted) {
        name = brokenPrefix + nowName;
        setMethod(&desc, {: "<<brokenDesc()>>" });
        cmdDict.addWord(self, brokenVocab, &adjective);
    } else {
        inherited(state);
    }
}
```

Our altercation to the `makeBroken()` function involves checking if we're melting. We use the `melted` property both as a flag and a query -- if we are melted, we need to stay melted, no matter what. This also prevents unexpected 'fixing' if the author tries to makeBroken(nil), it will stay melted.

```
melt() {
    melted = true;
    brokenPrefix = '(melted) ';
    brokenVocab = '(melted)';
    brokenState = 'melted';
    name = name.findReplace('(burnt) ', '', ReplaceOnce);
    cmdDict.removeWord(self, '(burnt)', &adjective);
    makeBroken(true);
    setMethod(&desc, {: "It's completely melted, and as such you can't make out any detail."});
}
```
This function is what you call when you want to burn something. It changes the prefixes to match a melted object, sets `melted` to true, then makes sure that if it was burnt, fix it before we melted it. After we melt it, we set it's description, and that, in effect, 'replaces' it.
```
beforeAction() {
    if(melted && (gDobj == self || gIobj == self)) { "It doesn't work -- {the dobj/him} is completely melted. Useless!"; exit; }
    inherited();
}
```
This prevents any action that involves the object when it's melted. Remember `exit;` ends the command execution, so no other scripts will run after it. If it doesn't pass, then it passes to `inherited`. Results will slightly change whether or not you have `beforeRunsBeforeCheck` set to true. I have it true, usually, because it makes sense to prevent something because it's melted first, than any other reason. It should work either way, however.