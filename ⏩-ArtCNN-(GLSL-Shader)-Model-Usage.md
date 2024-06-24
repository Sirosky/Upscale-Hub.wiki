# Installation and Setup

## Prerequisites

- A video player that supports GLSL shaders. The shaders have only been tested with [mpv video player](https://mpv.io/installation/).

## How to Use

- In `mpv.conf`, have the following settings:

```
vo=gpu-next
gpu-api=vulkan
```

If you're on a fresh install of mpv, and don't have a `mpv.conf`, you can simply create your own or download one of the many pre-made configurations online.

- In `input.conf`, add the following:

`Ctrl+1      change-list glsl-shaders toggle "~~/shaders/ArtCNN_Shader_Name.glsl"`

This assumes that your shaders are saved into a `shaders` folder in your mpv directory. The setting will allow you to toggle the shader on and off with `Ctrl + 1`. 
