In the future, a node based UI will be  added to RenderJoy to make it more intuitive to design a Multi-Pass render pipeline.  
In the meantime, RenderJoy relies on the Component Entity system of O3DE to allow the use to design render pipelines.  
Here is a picture of an arbitrary render pipeline that highlights how complex and deep a render pipeline could be with RenderJoy.  
`The sky is the limit` (Well, RAM & VRAM are the limit :wink:).  
![Complex multi-pass pipeline](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/multi-pass%20diagram.png)  
Here are some takeaways from the picture above:  
* There's one Entity for each RenderJoy Component. An Entity can not have more than one RenderJoy component, even if the components are different.
* In O3DE, Entities always carry a Transform Component. Don't worry about it. RenderJoy doesn't make use of it. The Transform component can not be removed, so assume it doesn't exist.
* One and Only One, **RenderJoy Pass** component can be the output pass for the RenderJoy Viewport. See the far right Entity, whose **RenderJoy Pass** component has the **"The Output Pass"** checkbox enabled.
* In the middle pass, there's an Entity named **"Generator"**, which has a recursive reference to itself in **Input Channels[0]**. This is a common technique to have "memory" or record state in your pipeline. the Level demo "PacMan" from the companion game project "RenderJoyDemoProject" is a good example of this technique. The input texture to the  **"Generator"** component will be the output produced by this component in the previous frame.

# Real Life Case Study: PacMan
The example shown above was arbitrary, and not based on any particular real demo. In the companion game project **RenderJoyDemoProject** you can experiment with a multi-pass example that recreates the classic game PacMan.  
REMARK: The provided PacMan demo is a port from this original ShaderToy example: [ShaderToy PacMan](https://www.shadertoy.com/view/Ms3XWN)  
  
    // Created by inigo quilez - iq/2014
    // License Creative Commons Attribution-NonCommercial-ShareAlike 3.0 Unported License.
    // postprocess (thanks to Timothy Lottes for the CRT filter - https://www.shadertoy.com/view/XsjSzR)  
  
This is how the passes are interconnected in this demo:  
![PacMan Pipeline](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/pacman-case-study.png)

