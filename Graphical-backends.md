[vkd3d](https://wiki.winehq.org/Vkd3d)? [dxvk](https://github.com/doitsujin/dxvk)? wined3d? What are those things?

# API translation layer

Microsoft developed [DirectX](https://en.wikipedia.org/wiki/DirectX) as a graphical backend for its operating system and game console and a lot of games today run over that API. Specially games that are focused on the Microsoft environment.

But well... DirectX is not available on Linux or any other operating system, that is expected. Linux and BSD rely on Vulkan and OpenGL and MacOS rely on Metal.

And there is where those names come from, those are softwares that translate DirectX calls to OpenGL or Vulkan calls to be ran on Linux and there's a reason why there are so many of them.

# WineD3D

WineD3D is the first translation API for Wine long before even steam launched on Linux. It was the only API supported by Wine and it **had** a big performance hit on DirectX applications. This API dates back to Windows XP era and its still developed as part of Wine to this day.

WineD3D started as a translation layer from DirectX 7, 8 and 9 to OpenGL. Today has both a Vulkan and OpenGL backend and also partially supports DirectX 10 and 11.

The overall goal of WineD3D is not to play games and its to be a 1 to 1 compatibility layer between DirectX and Vulkan / OpenGL.

By default proton doesn't use WineD3D for DX11-. But you can enable by setting `PROTON_USE_WINED3D=1`.

# DXVK

[DXVK](https://github.com/doitsujin/dxvk) is the opposite of WineD3D, its focus is to run games as good as possible. Its relatively new and translate DirectX 9, 10 and 11 to Vulkan (not OpenGL). And due to its overall better performance it replaces WineD3D on proton by default. So if you run a DirectX 11 game on proton you're already running DXVK.

But why both? Well.. They have different purposes and sometimes games will run better with WineD3D or even wont run at all without. And until DirectX 11 and lower translation isn't "perfect" we will have options.

# Vkd3d

Did you see that I've not mentioned DirectX 12 and theres a reason. DirectX 12 is far different than its predecessor, it more similar to Vulkan than anything else. Its more "bare metal" for a lack of better word. So repurposing existent translation layers don't make sense.

For that [vkd3d](https://wiki.winehq.org/Vkd3d) was developed, which is basically a translation layer from DirectX 12 to Vulkan. Its bult-in on Wine and its the default layer for any DirectX 12 game.

Here you'll see advanced stuff being implemented like DLSS, RayTracing and more and its what make sense since those technologies evolved together with those modern APIs.

# OpenGL and Vulkan

Games that run natively on OpenGL or Vulkan don't pass trough those compatibility layers, they are just ran directly similar to native games.