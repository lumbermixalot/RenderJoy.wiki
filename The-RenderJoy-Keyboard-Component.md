This component outputs a texture that represents the current state of the keyboard buttons. It can be assigned to one of the 4 Input Channels of a [[RenderJoy Shader|The RenderJoy Shader Component]] component.  
![RenderJoy Keyboard component](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Keyboard.png)  
This component only has one field:
* **Clear Key Pressed Wait Time**: Wait This Time In Milliseconds Before Clearing The **Key Was Pressed** State.  
  
The output texture that represents the state of all the keyboard keys has the following characteristics (identical to ShaderToy):
* Dimensions: 256x3 pixels.
* Pixel format: AZ::RHI::Format::R8_UNORM.
* Key State Encoding: The Column Index represents the JavaScript virtual key code of the key, which is equivalent to `KeyEvent::nativeVirtualKey() & 0xFF`.
> * Row 0: contain the current state of the 256 keys.  
> * Row 1: contains Keypress. The time the value of this row remains enabled is controlled by the **Clear Key Pressed Wait Time** field in the component.  
> * Row 2: contains a toggle for every key.  
  
## For C++ Aficionados
The code is located:  
[RenderJoyKeyboardComponentController.h](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyKeyboardComponentController.h)  
[RenderJoyKeyboardComponentController.cpp](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyKeyboardComponentController.cpp)  

But the real "brains" class is this one:  
[RenderJoyKeyboardTextureManager.cpp](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Clients/RenderJoyKeyboardTextureManager.cpp)  
[RenderJoyKeyboardTextureManager.h](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Clients/RenderJoyKeyboardTextureManager.h)  

## Sample level
For details on how to use the Keyboard as an input texture to a shader you can see the ShaderToy original:  
[ShaderToy Keyboard demo](https://www.shadertoy.com/view/lsXGzf).  
In RenderJoy, there's this level with equivalent functionality:  
[RenderJoy Keyboard demo location](https://github.com/lumbermixalot/RenderJoy/tree/main/DemoProject/Levels/Keyboard_Input_Demo).  
Here is a screenshot from RenderJoy:  
![Keyboard Demo](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/keyboard.png)


