
Decription of each class and how it is used

---
### GazeHighlight [](https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/wiki/Classes/#gazehighlight)  
<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/GazeHightlight.PNG" align="right">

**Purpose:** This Class draws a transparent circle where the users current gaze is during a fixation, as the fixation progresses the colour of the highlight circle changes.

**How it works:** At instantiation, it is passed a instance of FixationDectection, the setPercent method is subscribed to the event 'currentProgress' of FixationDectection. When this event happens a data bucket is passed in that contains the current fixation coortdinates and percent of progress through the fixation, this data is recorded and used when the DrawHighLight method is called.  
During instantiation a canvas is referenced the object that instantiates it, this canvas is where the highglight is drawn. Also initally a enum is passed in, this is what is used to dermin the tye of shader use which is instantiate and passed back by HazeHighlightShaderFactory.

Once all set up, the DrawHighlight method is called by the owning object to draw the highlight over the top of the passed in canvas. 

----

### GazeHighLightShaderFactory [](https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/wiki/Classes/#gazehighlightshaderfactory)  
<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/GazeHighlightShaderFactory.PNG" align="right">

**Purpose** Instantiate different GazeHighlight Shaders, for the GazeHighlight class to draw with.


**How it works** An EHighlightShader enum is passed into the CreateShader method this is checked with a switch statement and the appropriate GazeHighlightShader is instantiated and passed back.

<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/ShaderEnum.PNG" align="right">
<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/rtogShader.PNG" align="right">

<br>
<br>
<br>
<br>
<br>
<br>

---

### IGazeHighlightShader [](https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/wiki/Classes/#igazehighlightshader)  
<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/IGazeHighlightShader.PNG" align="right">

**Purpose:** This outlines the requiments to create a shader that can be used by the GazeHightlightClass

**Required Method**

    SolidBrush GenerateBrush(int scalarValue, int transValue);

---

### CustomFixationDataStream [](https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/wiki/Classes/#CustomFixationDataStream )
<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/CustomFixationDataStream.PNG" align="right">

**Purpose:** Provide stream of data that contains information about where a user's gaze is fixating on screen.

**How it works:** This class is driven on a from a typical coordinate data stream that comes from an eye tracker containing a x and y coordinate and a timestamp. As Events are fired from the stream of normal coordinates a ring bugger of the x and y coordinates is continually filled. At each event The average gaze location is worked out as well as the variance from the average. When the average is subtracted from the variance it gives the value of the standard deviation, If the standard deviation is 0 for the x axis the current gaze is not moving horizontally the same is true for the y axis except it means the gaze is not moving vertically. The standard deviation of the gaze is checked against a threshold, if below that threshold on both axis, the users eyes are typically not moving it it can be determined that user is starting to fixate on an area on the screen. If the beginning of a fixation is detected, the CustomFixationDataStream will move into a Beginning Fixation state and raise and event with the average gaze location coordinates, a timestamp, and the type of CustomFixationEvent which is EFixationStreamEventType.Start. If the standard deviation of the gaze stays below the threshold the the CustomFoxationDataStream will continue to raise events with the fixation type of EFixationStreamEventType.Middle, This continues until the  gaze moves and the standard deviation goes above the set threshold. From these events fixations can be determined, this work is carried out by the FixationDetection class.

The CustomFixationClass can be tuned by changing the values of xFixationThreshold, yFixationThreshold and Buffersize. Lowering the fixation the Threshold values makes it less likely for fixations to be detected. Lowering the buffersize makes fixations quicker to detect but also as this data is used for drawing current onscreen gaze, it makes this animation jerky.

<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/CustomFixationEventArgs.PNG" align="right">

<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/EfFixationStreamEventType.PNG" align="right">

<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>
<br>

---

### FixationDetection [](https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/wiki/Classes/#FixationDetection)

<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/FixationDetection.PNG" align="right">

**Purpose:**

**How it works:**

---

