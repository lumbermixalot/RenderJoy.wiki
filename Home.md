# Welcome to the RenderJoy wiki!

This user guide assumes you have compiled the O3DE *Editor*, with the **RenderJoy** gem enabled for a particular game project.
Follow the *README.md* provided at the root of the RenderJoy github repository for details.

RenderJoy is a clone of ShaderToy(https://www.shadertoy.com/) for O3DE.

*But, I don't know what's ShaderToy?* It's a very convenient sandbox to write multi-pass pixel shaders.

## Why?

1. Shaders in *ShaderToy* are written in *GLSL* (The WebGL variant). In O3DE shaders are written in **AZSL** (A superset of *HLSL*).  
**RenderJoy** provides the same conveniences as *ShaderToy*, but from the comfort of writing the shaders in **AZSL**.  
This means you can prototype or practice **AZSL** shader development without having to write C++ code. You can design really complex
multi-pass pipelines at runtime, only limited by your imagination.

2. The main renderer of O3DE is ATOM. ATOM is modular and data-driven, allowing developers to create custom render pipelines with ease.  
**RenderJoy** is an opportunity to showcase such flexibility.

***

Before delving into how to use RenderJoy, take a look at some snapshots of the demos available in the companion **RenderJoyDemoProject**:
[[Examples Available In RenderJoyDemoProject]]






---
