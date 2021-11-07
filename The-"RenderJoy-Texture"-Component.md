The "RenderJoy Texture" component is used to load an input, read only, static texture. It can be assigned to one of the 4 Input Channels of a RenderJoy Pass component.  
![RenderJoy Texture component](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Texture.png)  
This component produces an output texture that preserves the original pixel format of the input file. Keep this in mind when sampling or loading texel data in shader code.  
  
To use this component, simply add a new Entity to your level, give it a unique name. In the *Entity Inspector*, add a **"RenderJoy Texture"** component to this entity.  In the **Texture** field specify a **"*.streamingimage"** assets (png, tif, bmp, etc). In some other Entity, there should be one "RenderJoy Pass" component, and in one of the  **Input Channels** slots you assign the entity that contains the **"RenderJoy Texture"** component.  
  
## For C++ aficionados
The code for the "RenderJoy Texture" component is located at:  
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyTextureEditorComponent.cpp  
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyTextureEditorComponent.h  

The