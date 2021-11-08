In the future, a node based UI will be  added to RenderJoy to make it more intuitive to design a Multi-Pass render pipeline.  
In the meantime, RenderJoy relies on the Component Entity system of O3DE to allow the use to design render pipelines.  
Here is a picture of an arbitrary render pipeline that highlights how complex and deep a render pipeline could be with RenderJoy.  
`The sky is the limit` (Well, RAM & VRAM are the limit :wink:).  
![Complex multi-pass pipeline](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/multi-pass%20diagram.png)  
Here are some takeaways from the picture above:  
* There's one Entity for each RenderJoy Component. An Entity can not have more than one RenderJoy component, even if the components are different.
* In O3DE, Entities always carry a Transform Component. Don't worry about it. RenderJoy doesn't make use of it. The Transform component can not be removed, so assume it doesn't exist.
* One and Only One, **RenderJoy Pass** component can be the output pass for the RenderJoy Viewport. See the far right Entity, whose **RenderJoy Pass** component has the **"The Output Pass"** checkbox enabled.  

  
