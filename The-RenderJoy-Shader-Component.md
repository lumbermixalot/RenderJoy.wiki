This is the most important component provided by the RenderJoy Gem. But at a minimum you'll need one [[RenderJoy Billboard|The RenderJoy Billboard Component]] component to display the shader output in the O3DE viewport.  
  
Its ShaderToy equivalent depends on whether this entity is connected to a [[RenderJoy Billboard|The RenderJoy Billboard Component]] Component or to another **RenderJoy Shader** Component.  
   
In particular, when the entity that owns this component is connected to the [[RenderJoy Billboard|The RenderJoy Billboard Component]]."RenderJoy Shader" attribute, this shader becomes the ShaderToy "Image" main shader. But if this entity is connected to one of the four "Input Channels" of another **RenderJoy Shader** component, then the shader behaves like a "Buffer A", "Buffer B", "Buffer C" or "Buffer D" ShaderToy shader.  
![RenderJoy Shader component](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Shader.png)
  
# Attributes (or properties) Of The RenderJoy Shader Component  
* **Shader**: The shader asset that contains the shader code.
* **Input Channels**: Up to 4 input texture attachments that can be given to the shader specified in the **Shader** field as one of the "iChannelX" SRVs. Each one of these sub fields accept an Entity Reference, where in turn those Entities must contain one of these components: 
    * RenderJoy Shader
    * [[RenderJoy Texture|The RenderJoy Texture Component]]
    * [[RenderJoy Keyboard|The RenderJoy Keyboard Component]]
* **Render Target Width**: Defines the width of the render target in pixels. Defaults to 0, which means that it will be as wide as the O3DE Viewport.
* **Render Target Height**: Defines the height of the render target in pixels. Defaults to 0, which means that it will be as tall as the O3DE Viewport.
* **Render Target Format**: Defines the pixel format of the render target. Defaults to R32G32B32A32_FLOAT, which is the same default as ShaderToy (Float32 per color component).
* **Save To Disk**: This is a unique feature of RenderJoy not available in ShaderToy. At anytime you can save an image file that represents the current frame of the render target texture. Very convenient for debugging or sharing a screenshot. Supports DDS and PNG files. Keep in mind that PNG only works if the **Render Target Format** is R8G8B8A8_UNORM. Simply click the **Capture Save** button.
 

## How to write a shader for RenderJoy.
Two files are needed, at a minimum, in order to provide a shader to the "RenderJoy Shader" component:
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
  
This is a complete AZSL file that will produce a Solid Red output texture, and if the entity is connected to a [[RenderJoy Billboard|The RenderJoy Billboard Component]] component then a red billboard will be displayed.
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
The same shader uniforms available in ShaderToy, are also available in RenderJoy.  
Granted, by virtue of the conventions of AZSL, the shader inputs are encapsulated inside the RenderJoyPassSrg.  
When you include &lt;RenderJoy/RenderJoyPassSrg.azsli&gt;, you are referencing the file:  
[RenderJoyPassSrg.azsli](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Assets/ShaderLib/RenderJoy/RenderJoyPassSrg.azsli)  
In particular you can see these macros that preserve the naming convention of the shader constants(uniforms) defined by ShaderToy:  
```cpp
// Convenience macros to ease porting from ShaderToy
#define iResolution PassSrg::m_resolution
#define iTime PassSrg::m_time
#define iTimeDelta PassSrg::m_timeDelta
#define iFrame PassSrg::m_frame
#define iFrameRate PassSrg::m_frameRate
#define iMouse PassSrg::m_mouse
#define iChannelResolution PassSrg::m_channelResolution
#define iChannel0 PassSrg::m_channel0
#define iChannel1 PassSrg::m_channel1
#define iChannel2 PassSrg::m_channel2
#define iChannel3 PassSrg::m_channel3
```
  
## For C++ aficionados
The source code of the "RenderJoy Shader" component is located at:  
[RenderJoyShaderComponentController.cpp](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyShaderComponentController.cpp)  
[RenderJoyShaderComponentController.h](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyShaderComponentController.h)  
  
In turn, the "RenderJoy Shader" component becomes a subclass of AZ::RPI::RenderPass:  
[RenderJoyShaderPass.cpp](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Render/RenderJoyShaderPass.cpp)  
[RenderJoyShaderPass.h](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Render/RenderJoyShaderPass.h)  
  
