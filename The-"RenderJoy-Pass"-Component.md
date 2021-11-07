The "RenderJoy Pass" Component is the most important component provided by the RenderJoy Gem.  
To render into the RenderJoy Viewport, at a minimum, you only need one Entity with this component.  
![RenderJoy Pass component](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Pass.png)
  
These are the fields of the component:  
* **Shader**: Accepts a compiled *.shader (*.azshader) file.
* **Input Channels**: Up to 4 input textures can be given to the shader specified in the **Shader** field. Each one of these sub fields accept an Entity Reference, where in turn those Entities must contain one of these components: 
    * RenderJoy Pass
    * RenderJoy Texture
    * RenderJoy Keyboard
* **The Output Pass**: If enabled, the output texture of this pass will become visible in the RenderJoy Viewport. **One and only one** Entity can have a **RenderJoy Pass** component with this flag enabled.

