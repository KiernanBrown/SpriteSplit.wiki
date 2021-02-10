# config
There is a config.json file that is included with the SpriteSplit project that allows you to change certain settings for the project! The properties of this file are detailed below:
* livesplitPort: This is the port that the LiveSplit Websocket Server is running on. Make sure that this matches the port number that you have set in LiveSplit.
* canvasSize: This property has a w and h property for the width and height of the canvas. 
* canvasPadding: This property represents the padding that the canvas has for its height. This can be useful when you are offsetting animations for a character in the y direction.
* defaultRun: This is the run that the project will use by default. Make sure that the run here matches the name of one of the run files in the runs folder.

Keep in mind that any changes made to the config file will not take effect until you restart the project.