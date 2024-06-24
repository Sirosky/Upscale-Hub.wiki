# Installation and Setup

## Prerequisites

- A video player that supports GLSL shaders. The shaders have only been tested with [mpv video player](https://mpv.io/installation/).

## Basics

- If you're using a fresh install of mpv create `mpv.conf` and `input.conf` files in the base directory (or find pre-made configs online-- there's TONs of them).

![explorer_SOyWGAttQG](https://github.com/Sirosky/Upscale-Hub/assets/2752448/98270b62-7c67-4c53-aa08-4768225d8824)

- In `mpv.conf`, have the following settings:

```
vo=gpu-next
gpu-api=vulkan
```

## Activating the Shader

- In `input.conf`, add the following:

```
Ctrl+1      change-list glsl-shaders toggle "~~/shaders/ArtCNN_Shader_Name.glsl"
Ctrl+0      no-osd change-list glsl-shaders clr ""; show-text "GLSL shaders cleared"
```

This assumes that your shaders are saved into a `shaders` folder in your mpv directory. The setting will allow you to toggle the shader on and off with `Ctrl + 1`. `Ctrl + 0` can be used to clear all shaders.

## Confirming the Shader is Active

During playback of a video, press `Tab`. This should bring up a bunch of information. Then, press `2`. This should bring up a screen with the active changes being applied to each frame. If the shader was successfully activated, you should see a large number of ArtCNN-related entries on the screen. Press `Tab` again to dismiss the screen.

![mpvnet_OAV4YPsWS5](https://github.com/Sirosky/Upscale-Hub/assets/2752448/64ed08ca-b41c-47a1-a429-0234998a1a6e)



