# Section 1: The position overlay

The position overlay tells you information about where you are in the world space, as well as what you're looking at. Each section is labelled for clarity. You can turn the overlay on and off by clicking the helpfully named button

<p align="center">
<img src="https://github.com/samamstar/PropPack/blob/main/WikiMedia/EditorGuide/CoordOverlayBreakdown.png?raw=true" title="[Fig. 1] A breakdown of the player position overlay">
</p>

- Fig. 1.1: This section represents where the player is standing in the world. Pretty self explanatory
- Fig. 1.2: This section represents the direction the player is facing. 
- Fig. 1.3: This represents the XYZ coordinates of where the player crosshair is looking.
- Fig. 1.4: These 3 items represent what *actor* you are looking at
    - Actor name is the actual name of the actor. Typically this will have a number in front of it *This value can usually be ignored*
    - Actor class is the class the actor has. *Usually this should be the same as Actor name, just with C instead of numbers*
    - Actor class path is the full path to the actor's class in the game files.
- Fig. 1.5: These 2 items represent the *component* (part of an actor) you are looking at
    - Component name is the name of the component. *Much like actor name, this can usually be ignored*
    - Component class is like actor class, but for the component!
- Fig. 1.6: This item only appears when the component class is staticMeshActor. It is the path to the mesh which the component represents inside the game files

# Example

![ExampleImg](https://github.com/samamstar/PropPack/blob/main/WikiMedia/EditorGuide/CoordOverlayExample.png?raw=true "An example of the overlay in action")
