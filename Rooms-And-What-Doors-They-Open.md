All Rooms now automatically create doors between their connections. As an author, this is completely backwards-compatible &ndash; you likely won't have to do anything different, other than make `createDoors = nil` for the odd room.

### Connectors
Each direction in a room now has a [direction]Connector. So to target the east door, use obj.eastConnector. You can even set eastConnector to something else, and the program will connect it for you. 

---
### isInitialized<sup id="a1">[1](#f1)</sup>
isInitialized<sup>[1](#f1)</sup> is a property used for the door creation &ndash; but you can use it too! It starts out nil for every object, but is set to true _at the end of their initialization_.

--- 

### DirLoc
Likewise every direction has an eastDirLoc, but for every direction. So northDirLoc (and others) stands for _where the door leads to_. By default, I can assume that a door that leads to the north leads back south, but sometimes you might want to create rooms... that don't exactly lead back where you where. You can use this to link two doors in the directions that make sense to you, that way you won't have a door that's open and closed at the same time. 

### createDoors
Setting `createDoors` to nil in a Room will prevent the automatic creation of doors, leaving you with the default behavior. Note: Any rooms that expect a door there will throw an error if there isn't! Either set those rooms' `createDoors` to false or make that specific direction's Connector to a Door object. If you do, set it's masterObject to the other room's Connector, in that direction. This is because masterObjects are arbitrary &ndash; I have no idea which object will trigger first. By default, Adv3 already gets rid of recursive masterObjects so you don't have to worry about that. Also set it's `location` to it's `lexicalParent`.
For example:
```
room : Room 'room'
    "Roomy."
    south = groovyRoom
;

groovyRoom : Room 'groovy room'
    "Groovy."
    northConnector : Door {
        name = 'north door'
        vocabWords = 'north door'
        desc = "It leads north."
        location = lexicalParent
    }
    north = aRoom
    createDoors = nil
;
```
This way, there's only a door leading north, and everywhere else there aren't.