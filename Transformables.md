A Transformable is an object which can be transformed, that is, changed into a completely different object, while still having an easy way to keep track of the same object. 

## Usage

To start, a Transformable must have a `referenceObj`. The only other thing you need to define is how it transforms!

```
cube : Transformable, Thing 'cube' 'cube'
    "It's a cube. "
    dobjFor(Examine) {
        action() { inherited(); self.transform(); }
    }
    referenceObj = sphere
;

sphere : Thing 'sphere' 'sphere'
    "It's a sphere."
;
```
Here we have a simple way of transforming the object &ndash; we just change it on examine. You could put _whatever_ code you wanted to change it, just call `self.transform` (it works with other objects, too, using `obj.transform`) and it will 'turn into' it's reference obj. But now, if you want to query it's location, it says that `cube.location` is equal to `nil`! That's not what we want, so now we have to check whether it's transformed or not... or we can use `obj.self_`! 

Every object in the game has a `self_` property<sup>[1](#ftn1)</sup> which usually points to its `self`. However, when a Transformable transforms, it's `self_` property is defined as whatever it transforms into. That way, you can query `cube.self_.location` and it will show the correct location no matter what!

For instance, you could loop through every Thing in the game and change its description to 'Harry':

```
forEachInstance(Thing, {obj: obj.self_.setMethod(&desc, {: "Harry."})});
```
This would work for Transformables as well. 

## Doubling Transformables
You can use two Transformables that point to each other to make an object that can switch back and forth. For example, what if we made our sphere a Transformable as well? (You'd have to make your own Use verb if you're copying from here.)

```
cube : Transformable, Thing 'cube' 'cube'
    "It's a cube. "
    referenceObj = sphere
;

sphere : Transformable, Thing 'sphere' 'sphere'
    "It's a sphere."
    referenceObj = cube
;

wand : Thing 'magic oak wood wand/staff' 'magic wand'
    "Very woodsy. Perhaps by telling it to transform, it could relay it to others?"
    dobjFor(Use) {
        verify() { }
        action() { cube.self_.transform(); }
    }
;
```
When both objects are Transformables, neither sends the other to nil, like they usually do. They rather behave as if they switch identities around, so you could define these two in separate rooms and they'd switch. Note how we call `cube.`**`self_`**`.transform()` to transform whatever is the current object.

## Player Feedback
By default, Transformable objects don't provide any kind of feedback to player in the form of 'the object transformed'. Mostly, it's left up to you.

### The Unthing
A courtesy we provide is a standard Unthing left in it's place, telling any player who tries to reference the old object that the new object is what that is now. For example, if someone types in:
```
> x cube
It's a cube.
> use wand
> x cube
The sphere used to be that.
> x sphere
It's a sphere.
```
You can see a clear example of the Unthing in action. If you do not want to leave behind an Unthing, set the object's unThing property to nil.

### isMe
If you want to know if the current object of the Transformable is a certain `obj`, use `obj.isMe` to query. It returns whether `(self.self_ == self)`.

And that's everything on Transformables!
