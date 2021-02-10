# animations
animations is a JSON object that contains properties for different animations that are used by a character in the SpriteSplit project. An example of a character who only has two actions, let's say idle and walk, can be seen below:
```json
"animations": {
  "idle": {
    "frameSize": {
      "w": 39,
      "h": 44
    },
    "frames": 6,
    "fps": 8,
    "interruptable": true
  },
  "walk": {
    "frameSize": {
      "w": 47,
      "h": 45
    },
    "frames": 8,
    "fps": 11
  }
}
```

Each individual animation that a character has is a JSON object that is part of the larger animations object. These JSON objects are named to match the spritesheets for the animation which is also placed inside of the character's folder (these names are case sensitive). These spritehseet images must be png files. For the character that we've used as an example above, the character folder would contain two spritesheets: an idle.png file and a walk.png file. This JSON object name will also be the name that is used when adding this animation to a character's action (again, these names are case sensitive).


### Animation Properties
Each animation also has its own properties that provide information about the animation. These properties can be listed in any order, and some of these properties can be left out depending on what the animation needs. A list of supported properties can be seen below.
* frameSize: This property has a w and h property for the width and height of a frame of the animation. Each frame of the animation should be the same size. This property is required for every animation.
* frames: This property is the number of frames in the animation. This property is required for every animation.
* fps: This property is the frames per second that the animation should run at. This property is required for every animation.
* padding: This property is a number that denotes the amount of blank space between frames of an animation in the spritesheet image. This property is set to 0 by default and does not need to be included unless your spritesheet does have space between frames.
* interruptible: This property is a boolean (true or false) that denotes if the animation can be interrupted. This is false by default and the property does not need to be included unless you do want the animation to be interruptible. By default, a character looping an animation can only change animations when it is at the end of its current animation cycle. If interruptible is set to true, the character will instead change animations , as long as it has completed the animation cycle at least once.
* offset: This property has an x and y property for the amount of pixels that the animation should be offset by. The offset for x and y is set to 0 by default and this property does not need to be included unless you want to offset the animation. With an offset of 0, the animation is drawn centered in the x direction and at the bottom of the canvas for the y direction (excluding the canvasPadding).
An example of an animation that has an offset of 11 in the x direction and 3 in the y direction can be seen below:
```json
"gold_end": {
  "frameSize": {
    "w": 42,
    "h": 52
  },
  "offset": {
    "x": 11,
    "y": 3
  },
  "frames": 6,
  "fps": 11
}
```

### Using Animations
The SpriteSplit project animates characters by calling a character's action when certain events happen in LiveSplit (a runner splits, resets, etc.). In order for a character's animations to play, the animations must first be added to the character's actions. More information about setting up a character's actions can be found on the [actions wiki page](https://github.com/KiernanBrown/SpriteSplit/wiki/actions).