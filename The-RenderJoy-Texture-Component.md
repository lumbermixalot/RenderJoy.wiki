This component is used to load an input, read only, texture asset. It can be assigned to one of the 4 Input Channels of a [[RenderJoy Shader|The RenderJoy Shader Component]] component.  
![RenderJoy Texture component](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Texture.png)  
This component produces an output texture that preserves the original pixel format of the input file. Keep this in mind when sampling or loading texel data in shader code.  
  
To use this component, simply add a new Entity to your level. In the *Entity Inspector*, add a **RenderJoy Texture** component to this entity.  In the **Texture** field specify a **"*.streamingimage"** asset (png, tif, bmp, etc). In some other Entity, there should be one [[RenderJoy Shader|The RenderJoy Shader Component]] component, and in one of the  **Input Channels** slots you assign the entity that contains this **RenderJoy Texture** component.  
  
## For C++ aficionados
The code for the **RenderJoy Texture** component is located at:  
[RenderJoyTextureComponentController.cpp](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyTextureComponentController.cpp)  
[RenderJoyTextureComponentController.h](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyTextureComponentController.h)  

