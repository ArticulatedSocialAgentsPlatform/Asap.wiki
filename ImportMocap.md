## Obtaining MotionBuilder
MotionBuilder and other autodesk software is now available for free for academic purposes at:
http://students.autodesk.com/

## Open Mocap databases
1. http://mocap.cs.cmu.edu/
1. http://accad.osu.edu/research/mocap/mocap_data.htm

## Armandia to MotionBuilder character name mapping
Hips: HumanoidRoot\\
Spine: vt10\\
Head: skullbase\\

## Importing existing (mocap) animation onto our avatars
Get the fbxtools from: https://github.com/herwinvw/AsapFbxTools/blob/master/tools/binaries/tools.zip


The CMU Motion Capture Database, and many other places offer free animations. The data at the CMU Motion Capture Database is processed up to the actor fitting stage. To make it steer one of our animations, the following steps have to be taken:

1.    Import the animation
1.    Merge the model you want to animate
1.    Make sure they both face in the direction of the positive Z-axis and are in the T-Pose
1.    Create 2 characters
1.    Map your model's joints to the Motionbuilder joints (character->character definition), selecting joints from the model.
1.    Do the same for the animated model onto the 2nd character
1.    'Lock' both characters
1.    On the model character: set its source to the the animated character
1.    The model should now move with the animation
1.    Press Animation->'plot selected', check plot on frames, de-select smartplot, select 'none' for rotation filter, de-select constant key reducer
1.    Save
    Export to !SkeletonInterpolator xml using the fbx !SkeletonInterpolator exporter: In a console type: 
```
SkeletonInterpolator mocapfile.fbx > skeletoninterpolatorfile.xml
```
