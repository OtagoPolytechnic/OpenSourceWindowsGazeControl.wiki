# Classes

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


**How it works** An EHighlightShader enum is passed into the CreateShader method this is check with a switch staement and the apprpriate GazeHighlightShager is instantiated and passed back.
<br>
<br>
<br>
<img src="https://github.com/OtagoPolytechnic/OpenSourceWindowsGazeControl/blob/wiki_images/Classes/ShaderEnum.PNG" align="right">
<br>
<br>
<br>
<br>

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




