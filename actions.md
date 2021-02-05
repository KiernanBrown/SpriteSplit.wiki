# actions
actions is a JSON object that contains properties for different actions that are used by the SpriteSplit project. An example of a character who only has two actions, let's say the default and ahead actions, can be seen below:
```json
"actions": {
  "default": [
    {
      "animation": "idle",
      "loop": true
    }
  ],
  "ahead": [
    {
      "animation": "dodge",
      "loop": true
    }
  ]
}
```

Each action that a character has is a property of the larger actions object. Each action has an array of objects that are used when the action is used by the project. Each of these objects can contain the following properties:
* animation: This property should be set to the name of the animation to be used.
* loop: This property is a boolean that denotes if the animation should loop (true/false). This is false by default and the property does not need to be used if you are not planning on looping the animation.
* offsetX: This property is a number that specifies how many pixels in the x direction that the animation should be offset by. This is 0 by default and the property does not need to be used if you aren't planning on offsetting the animation.
* offsetY: This property is a number that specifies how many pixels in the y direction that the animation should be offset by. This is 0 by default and the property does not need to be used if you aren't planning on offsetting the animation.

When an action is used, it will play all of the animations specified in the order that they are provided in the array. For example, an action that would play multiple animations can be seen below:
```json
"split_timesave": [
  {
    "animation": "hit1"
  },
  {
    "animation": "hit2"
  },
  {
    "animation": "hit3"
  }
]
```
This action would play the hit1, hit2, and hit3 animations defined in the character's animations when the split_timesave action is used.
More information on animations can be found on the [animations wiki page](https://github.com/KiernanBrown/SpriteSplit/wiki/animations).

### Standard Actions
A list of actions that are used by the project can be found below:
* default: This action is used when the project is started up, before the runner has started a run.
* ahead: This action is used when the runner is currently ahead of their current comparison. When a run has just started, or if there is no comparison for the current split, this action is used.
* behind: This action is used when the runner is currently behind their current comparison. 
* split_timesave: This action is used when the runner splits and the split has saved time to their current comparison. This action is immediately followed by either the ahead or behind actions depending on whether the runner is ahead of or behind their current comparison.
* split_timeloss: This action is used when the runner splits and the split has lost time to their current comparison. This action is immediately followed by either the ahead or behind actions depending on whether the runner is ahead of or behind their current comparison.
* split_gold: This action is used when the runner splits and the split has beaten their best segment. This action is immediately followed by either the ahead or behind actions depending on whether the runner is ahead of or behind their current comparison.
* reset: This action is used when the runner resets their timer.
* retry: This action is used when the runner starts their timer after having reset a run.
* finish: This action is used when the runner splits for the last split in the run. This is the only action that is used for the last split of the run, so split_timesave, split_timeloss, and split_gold are ignored on this split.

### Custom Actions
Characters can also use more than these predefined action, so you can add actions of your own custom names if you want to. At this point in time, these custom actions can be called in run files and can be used when switching between characters. More information on what can be done in a run file can be found on the [runs wiki page](https://github.com/KiernanBrown/SpriteSplit/wiki/runs).
For example, an action switch_fw can be defined as follows:
```json
"switch_fw": [
  {
    "animation": "getup"
  }
]
```
and then this action can be used when switching characters as follows:
```json
{
  "action": "start",
  "switchCharacter": "FW_Sora",
  "switchOut": "switch_fw",
  "override": true
}
```