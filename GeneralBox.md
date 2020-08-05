A GeneralBox is a completely custom object where you can define exactly which conditions must be met to place things on, under, or behind it. Using RestrictedBox allows you to access its subContainer as a RestrictedContainer, the same as you would in a ComplexContainer.


## Usage

To use a GeneralBox, you must first write it into your room. The Simplest form of box goes as follows:
```
boxName : GeneralBox 'vocabWords' 'name'
    "description"
;
// Note that `contentsListed = nil` as well for GeneralBox.
```
You will notice that you can't use it! Well, you can put things _in_ it, but not on, behind, or under! That's okay, all you need to do is set the allowOn, allowBehind, and/or allowUnder to something that returns true or nil. To always allow something on it, you could write:
```
myBox : GeneralBox 'basic box' 'My Box'
   "It's very square."
   allowOn(obj) { return true; }
;
```
And as simple as that, it allows anything on the object. But what if you wanted the box to only accept _specific_ things on it? The `obj` parameter in allowOn(obj) is the obj that is trying to be put on the GeneralBox. So, for instance, you only want coats to be put on the box (it's a coat hanger), and nothing else, you can write
```
coatHanger : GeneralBox 'coat hanger' 'coat hanger'
   "It's very square."
   allowOn(obj) { return obj.ofKind(Coat); }
;
```
or `obj == coat` or whatever kind of condition you put in there. 

### Customizing Messages

Sometimes "You can't put that on there. " isn't the right fit for your work of fiction. Using `failOnMsg`, you can change that response to whatever you'd like. 
There's also `failBehindMsg` and `failUnderMsg` to complement it. Make sure to use single quotes!
Ex.:
```
myBox : GeneralBox 'basic box' 'My Box'
   "It's very square."
   allowOn(obj) { return obj.ofKind(Coat); }
   failOnMsg = 'I\'m afraid {the dobj/him} will not fit on there.'
;
```