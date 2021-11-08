This component outputs a, read only, texture that represents the current state of the keyboard buttons. It can be assigned to one of the 4 Input Channels of a RenderJoy Pass component.
![RenderJoy Keyboard component](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Components/RenderJoy_Keyboard.png)  
This component only has one field:
* **Clear Key Pressed Wait Time**: Wait This Time In Milliseconds Before Clearing The **Key Was Pressed** State.  
  
The output texture that represents the state of all the keyboard keys has the following characteristics:
* Dimensions: 256x3 pixels.
* Pixel format: AZ::RHI::Format::R8_UNORM.
* Key State Encoding: The Column Index represents the JavaScript virtual key code of the key, which is equivalent to `QKeyEvent::nativeVirtualKey() & 0xFF`.
> * Row 0: contain the current state of the 256 keys.  
> * Row 1: contains Keypress. The time the value of this row remains enabled is controlled by the **Clear Key Pressed Wait Time** field in the component.  
> * Row 2: contains a toggle for every key.  
  
## For C++ Aficionados
The code is located:  
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyKeyboardEditorComponent.cpp  
https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Code/Source/Components/RenderJoyKeyboardEditorComponent.h  
