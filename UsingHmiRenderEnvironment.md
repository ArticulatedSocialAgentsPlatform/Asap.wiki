## Keyboard shortcuts
### Navigation
* W/forward arrow: forward
* S/backward arrow: backward
* A: strafe left
* D: strafe right
* PGUP/up arrow: move up
* PGUP/up arrow: move down
* Arrow left: rotate left
* Arrow right: rotate right
## Active object navigation
Select an active object (e.g. light) with CTRL+0-9, move it with the CTRL + navigation keys


## Setting the camera position
```
HmiRenderEnvironment hre = ...
..
hre.setViewPoint(new float[]{0,2,0});
```

## Other
CTRL+P: print current camera and light positions