# Introduction

This guide is a beginner's introduction on video upscaling, and will focus on the easiest way to get started with video upscaling. This assumes that you already have a model picked out already, and a video you would like to upscale. If you need help downloading or picking a model, [check out this guide](https://github.com/Sirosky/Upscale-Hub/wiki/%F0%9F%A4%B7-How-to-Pick-a-Model).

Note that while chaiNNer and enhancr both have video upscaling capabilities, we are using JaNaiGUI here because it is significantly faster than chaiNNer at videos and free (whereas enhancr is freemium). This makes it the best option for video upscaling if you need a user interface.

# Instructions

1.  Install [AnimeJaNaiConverterGui](https://github.com/the-database/AnimeJaNaiConverterGui/releases/tag/0.0.6), which is a free and open source app for upscaling and interpolating videos. Follow the link and download the latest release (either portable and installer).
2.  Launch the app and you will see the following, which is hopefully self-explanatory:
&nbsp;

![AnimeJaNaiConverterGui_ncValIVGht](https://github.com/Sirosky/Upscale-Hub/assets/2752448/869fd457-0bf4-4d62-b84b-6074d00377fd)


1.  Select the video you would like to upscale.
2.  Select where you want the video to be outputted to.
3.  Load the ONNX file. If the model you downloaded is in PTH format, simply follow [the PTH to ONNX conversion guide](https://github.com/Sirosky/Upscale-Hub/wiki/%F0%9F%9B%A0%EF%B8%8F-Converting-PTH-Models-to-NCNN-and-ONNX).
4.  Select the backend. For recent NVIDIA GPUs, you want to select TensorRT. Everything else (older NVIDIA GPUs or AMD GPUs), try DirectML first. TensorRT is extremely fast, but limited to fairly new NVIDIA GPUs. I don't know what the exact cutoff is, but 2000s, 3000s and 4000 GPUs definitely support TensorRT.
5.  Click upscale, and the process should begin. Note that for TensorRT, JaNai GUI will build an **engine** file first. This engine file is GPU-specific (i.e., you can't just build one and share it with a friend), and make take up to 20-3 minutes depending on your specifications and the size of the model. However, this process only happens once for the model-- once you've built an engine for a model, you won't need to do it again the next time you use the model.