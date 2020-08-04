RunningScripts are used to run scripts at a specified interval of turns. There are several ways of making one, listed below.

### The Core Functionality
```
RunningScript
    run(isDaemon) {
        // Stuff...
    }
;
```
This is the most basic use of RunningScripts. The above code will run the `run()` function, with `isDaemon` being true, once every turn. How they work is that each RunningScript has an inner Daemon which is set at initialization time. 

### Some Extra Features/Caveats
```
myScript : RunningScript
    run(isDaemon) {
        // Stuff ...
    }
    runEvery = 4
;
```
This will run the `run(true)` of that object every 4 turns. 
```
myScript : RunningScript
    run(isDaemon, otherVar) {
        // Stuff ...
    }
;
```
***THIS WILL BREAK!*** The program won't know what to put in the second parameter slot, so you will get a runtime error. Set `runEvery` to `nil` to make sure a Daemon is never created. Instead, either make your own RunningScript variant, or use two RunningScripts, like so:
```
RunningScript
    run(isDaemon) {
        myScript.run(nil, 'Hi!');
    }
;

myScript : RunningScript
    run(isDaemon, otherVar) {
        // Stuff ...
    }
    runEvery = nil
;
```
This will run the `myScript.run()` every turn. Note the `nil` as the first parameter. Remember that is the `isDaemon`. Most of the time you want to put nil there as it makes sense to have code rely on whether or not the automatic daemon is running the script or another script. 

---
Note: Use `end()` to end the Daemon &ndash; thus stopping the loop, and `restart()` to restart the Daemon. When restarting, make sure `runEvery` is not `nil`.

## Creating Your Own RunningScript
I again have an example to show you: ActorScript. It's not inherently useful, but it's a good example of trying custom arguments with a RunningScript.
```
class ActorScript : RunningScript
    /* Our target actor to run on. */
    targetActor = nil
    run(isDaemon, actor) { }
    run_() { run(targetActor, true); }
;
```
You can see how easy it is to make a custom script to pass special parameters into &ndash; just make sure to override `run_()` and not `run()` with the right code.