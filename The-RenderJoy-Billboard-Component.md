This is the component that defines how to display the texture produced by a [[RenderJoy Shader|The RenderJoy Shader Component]] component. Its ShaderToy equivalent is the Viewport that ShaderToy allocates to the top left of the browser page.
![](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Billboard.png).  
  
On its own, this component doesn't do much, but if the *RenderJoy Shader* attribute points to an entity that owns a [[RenderJoy Shader|The RenderJoy Shader Component]] component, then "magic" happens and the shader effect becomes visible.  

# Attributes (or properties) Of The RenderJoy Billboard Component
* **RenderJoy Shader**: Defines the entity,  that owns a [[RenderJoy Shader|The RenderJoy Shader Component]] component. This entity "produces" the texture(or image) that is rendered by the shader. This component simply displays said texture.  
* **Display Mode**: This is a ComboBox with two options: *Billboard* or *Flatscreen*.  
    * *Billboard*: The texture renders as a billboard (a two triangles mesh) in World Space. Use  the Transform component to define the position, orientation and scale (only uniform scale is supported) in World Space. REMARK: The Billboard will preserve the aspect ratio per "Render Target Width"/"Render Target Height" as defined by the entity that owns the [[RenderJoy Shader|The RenderJoy Shader Component]] component.
        * **Billboard Options**:
            * **Always Face Camera**: If enabled (default) the billboard will always face the camera. If disabled, the billboard will be oriented according to the "Rotate" attribute in the Transform component.  
    * *Flatscreen*: The texture renders as a square in screen space coordinates. If the *Flatscreen Options* are kept at default values, the texture will render in "fullscreen" mode, overtaking the whole viewport real estate.
        * **Flatscreen Options**:
            * **Scale X**: A scale value for the *Width* attribute.
            * **Scale Y**: A scale value for the *Height* attribute.
            * **Pos X** and **Pos Y**: Position of the top left corner of the texture, relative to the top left corner of the viewport. Default value is (0.0, 0.0) respectively.
            * **Width**: Defines how wide the texture will be rendered relative to the Viewport width. Default value is 1.0, which means the texture will match the viewport width.
            * **Height**: Defines how tall the texture will be rendered relative to the Viewport height. Default value is 1.0, which means the texture will match the viewport height.
 
