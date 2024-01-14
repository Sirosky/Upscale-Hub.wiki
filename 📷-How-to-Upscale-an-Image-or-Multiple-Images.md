# Introduction

This guide covers how to upscale an image or bulk images-- whether it be Stable Diffusion output, comics, photos, etc.

# Prerequisites

-  This guide assumes that you have chaiNNer installed-- if not, you can follow [the guide here](https://github.com/Sirosky/Upscale-Hub/wiki/%E2%9A%99%EF%B8%8F-chaiNNer-Quickstart-Guide).
-  This guide assumes that you have a model. If not, you can grab [this one](https://openmodeldb.info/models/4x-NomosUni-span-multijpg) for the purposes of the guide.

# General Instructions

- We will be utilizing the pre-made templates which fellow community member Kim created. First, visit the [templates page] (https://github.com/Kim2091/chaiNNer-Templates/tree/main).
- The repo is organized into NCNN, ONNX and Pytorch. If you are using a **NVIDIA** GPU, you will be using the Pytorch chains. If you are using an **AMD or Intel** GPU, you will be using the NCNN chains.

![firefox_byrgX51X6q](https://github.com/Sirosky/Upscale-Hub/assets/2752448/ad425af0-979f-452d-9e7f-31a435e9b9b2)

- If you are on an AMD or Intel GPU, and the model you downloaded is a .PTH file (Pytorch), you will need to first convert it to NCNN. [Here's how to do that](https://github.com/Sirosky/Upscale-Hub/wiki/%F0%9F%9B%A0%EF%B8%8F-Converting-PTH-Models-to-NCNN-and-ONNX).

# Upscaling a Single Image

- Based on your GPU, go to the applicable folder (Pytorch or NCNN).
- Download the **Simple Image Upscale.chn** chain.
- Load the chain into chaiNNer.
- If you've installed chaiNNer correctly, you should see something like the below (the example is from the Pytorch chain).

![chaiNNer_sPtctUpb6E](https://github.com/Sirosky/Upscale-Hub/assets/2752448/dc3687fa-56c4-4a45-9a87-e36e2c4267fd)

- (1) load the image you wish to upscale, then (2) load the model you downloaded.
- Click the green button on the top, and begin upscaling!

# Upscaling Multiple Images

- Based on your GPU, go to the applicable folder (Pytorch or NCNN).
- Download the **Simple Image Iterator.chn** chain.
- Load the chain into chaiNNer.
- If you've installed chaiNNer correctly, you should see something like the below (the example is from the Pytorch chain).

![chaiNNer_OmvBy3Z2X1](https://github.com/Sirosky/Upscale-Hub/assets/2752448/3ab9ab82-cba2-443e-9c63-58c96d77c402)

- (1) load the image you wish to upscale, then (2) load the model you downloaded.
- Click the green button on the top, and begin upscaling!