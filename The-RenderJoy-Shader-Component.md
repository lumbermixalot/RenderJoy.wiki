This is the most important component provided by the RenderJoy Gem. But at a minimum you'll need one [[RenderJoy Billboard|The RenderJoy Billboard Component]] component to display the shader output in the O3DE viewport.  
  
Its ShaderToy equivalent depends on whether this entity is connected to a [[RenderJoy Billboard|The RenderJoy Billboard Component]] Component or to another **RenderJoy Shader** Component.  
   
In particular, when the entity that owns this component is connected to the "RenderJoy Billboard"."RenderJoy Shader" attribute, this shader becomes the ShaderToy "Image" main shader. But if this entity is connected to one of the four "Input Channels" of another RenderJoy Shader Component, then the shader behaves like a "Buffer A", "Buffer B", "Buffer C" or "Buffer D" ShaderToy shader.  
![RenderJoy Shader component](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Shader.png)
  
These are the fields of the component:  
* **Shader**: Accepts a compiled *.shader (*.azshader) file.
* **Input Channels**: Up to 4 input textures can be given to the shader specified in the **Shader** field. Each one of these sub fields accept an Entity Reference, where in turn those Entities must contain one of these components: 
    * RenderJoy Pass
    * RenderJoy Texture
    * RenderJoy Keyboard
* **The Output Pass**: If enabled, the output texture of this pass will become visible in the RenderJoy Viewport. **One and only one** Entity **must** have a **RenderJoy Pass** component with this flag enabled.  
> * When this checkbox in enabled, the pixel format of the output texture will depend whether HDR is enabled or not for your monitor. If HDR is disabled, the pixel format will be, most likely, R8G8B8A8_UNORM. When HDR is enabled the pixel format will be  R10G10B10A2_UNORM.  
> * When this checkbox in disabled, the pixel format of the output texture will be R32G32B32A32_FLOAT.  

## How to write a shader for RenderJoy.
Two files are needed, at a minimum, in order to provide a shader to the "RenderJoy Pass" component:
1. A "<some_name>.azsl" file.
2. A "<another_name>.shader" file.
### The "<some_name>.azsl" File
The AZSL file contains the *real* code. For a functional shader, you'd need at a minimum:  
> #include <RenderJoy/RenderJoyPassSrg.azsli> 
  
Provide a pixel shader entry function with the following structure:  
> PSOutput MainPS(VSOutput IN)  
> {  
>     PSOutput OUT;  
>     ...  
>     // All your code goes here, the final pixel color should be assigned to  
>     // OUT.m_color  
>     ...  
>     return OUT;  
> }  
  
This is a complete AZSL file that will produce a Red output texture, and if the **The Output Pass** checkbox is enabled, the RenderJoy Viewport will be Red.  
<pre><p>  
#include &lt;RenderJoy/RenderJoyPassSrg.azsli&gt;  
PSOutput MainPS(VSOutput IN)  
{  
    PSOutput OUT;  
    OUT.m_color = float4(1, 0, 0, 0);  
    return OUT;  
}  
</p></pre>  
  
### The "<another_name>.shader" File
The .shader file is the source asset file that defines where is the code (The main AZSL file) and the name of the entry function pixel shader. It also defines the name of the entry function vertex shader, but this shader is not exposed to the RenderJoy developer. Suffice to say that the Vertex Shader simply deals with a single triangle that covers the whole screen.  
Simply copy any of the provided .shader files located in "RenderJoy\Gem\Assets\Shaders\" to your game project, next to the AZSL file you created above, 
 "<some_name>.azsl". Edit the .shader file and make sure the **"Source" property** is "<some_name>.azsl".  
Example:  
Let's say you have a game project at "D:\GIT\MyGame\".  
* Create a file named "MyDemo.azsl" in the folder "D:\GIT\MyGame\Assets\".  
* Make "MyShader.shader" file in the folder "D:\GIT\MyGame\Assets\", with the following content:  
<pre><p>
    {  
        "Source" : "MyDemo.azsl",  
        "DepthStencilState" :  
        {  
            "Depth" :  
            {  
                "Enable" : false  
            },  
            "Stencil" :  
            {  
                "Enable" : false  
            }  
        },  
        "ProgramSettings":  
        {  
          "EntryPoints":  
          [  
            {  
              "name": "MainVS",  
              "type": "Vertex"  
            },   
            {  
              "name": "MainPS",  
              "type": "Fragment"  
            }  
          ]  
        }  
    }  
</p></pre>  
  
## Shader Inputs (aka The Shader Uniforms).
The same shader inputs available in ShaderToy, are also available in RenderJoy.  
Granted, by virtue of the conventions of AZSL, the shader inputs are encapsulated inside the RenderJoyPassSrg.  
When you include &lt;RenderJoy/RenderJoyPassSrg.azsli&gt;, you are referencing the file:  
[RenderJoyPassSrg.azsli](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Assets/ShaderLib/RenderJoy/RenderJoyPassSrg.azsli)  
  
## For C++ aficionados
The source code of the "RenderJoy Pass" component is located at:
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyPassEditorComponent.cpp  
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyPassEditorComponent.h  

In turn, the "RenderJoy Pass" component materializes as an Atom RenderPass in the class:  
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/RenderJoyTrianglePass.cpp  
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/RenderJoyTrianglePass.h  
  
