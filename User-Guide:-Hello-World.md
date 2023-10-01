**REMARK**: From the O3DE Editor menu, Run **Tools** ->  **RenderJoy Wizard**. It will popup the wizard dialog which will do all the steps mentioned below with a single push of the **"Run Wizard"** button. enjoy!  
![](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/shader_wizard.png)  

# Back To This Tutorial
1. Create a new Level.
2. (Optional, not necessary at all) Remove the default Entity (and all of its Child Entities) called "Atom Default Environment".
3. Create a new Entity. Optionally change its name. Let's day "My Shader".
4. Add a "RenderJoy Shader" Component to the new Entity.
> 4.1. In the **Shader** attribute, pick the Shader available in the **RenderJoy Gem** named [ShaderToyDefault.shader](https://github.com/lumbermixalot/RenderJoy/blob/main/Gem/Assets/Shaders/ShaderToyDefault.shader).
> ![](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Hello_world_shader_component.png)

<!-- -->  
5. To see the shader output we need to add another Entity, which optionally you can name "My Billboard".
> 5.1. In the Transform component set its position to (x,y,z) = (0, 0, 3).
> 5.2. Add a "RenderJoy Billboard" Component to this entity.
> 5.3. For the *RenderJoy Shader* attribute pick the entity named "My Shader" (Same entity we created in step 3.)
> ![](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Hello_world_billboard_component.png)


Done! You can move the Editor camera around, get closer to the billboard, etc. 
The output should be an animated RGB blend, which is equivalent to the default ShaderToy shader:  
[Default ShaderToy Shader](https://www.shadertoy.com/new).  
Here is screenshot of the O3DE Editor:  
![Hello World Shader Billboard](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Hello_world_billboard_mode.png)  
  
Alternatively, if in the "RenderJoy Billboard" Component you pick **Display Mode**=*Flatscreen* then the shader will render across
all the viewport real estate:
![Hello World Shader Flatscreen](https://github.com/lumbermixalot/RenderJoy/blob/main/WikiMedia/Hello_world_flatscreen_mode.png)

  


