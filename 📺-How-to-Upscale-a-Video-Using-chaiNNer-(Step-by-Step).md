# Introduction

This guide is directed towards complete beginners that have never upscaled a video in their life. The objective of this guide is to keep things as simple as possible. As a result, there will be more complicated concepts and methodologies that are out of scope here.

This guide only covers the use of chaiNNer for upscaling. enhancr is a great option as well. Refer to the [enhancr or chaiNNer?](https://github.com/Sirosky/Sirosky-Upscaling-Models/wiki/How-to-Upscale-a-Video-Using-chaiNNer-(Step-by-Step)#enhancr-or-chainner) section for a discussion of which to pick.

# Prerequisites

A computer not from the stone ages. That being said, having a good GPU, especially a NVIDIA one, will help _substantially_ with the inference speed.

# Setup

 1. Download and install chaiNNer from [chainner.app](chainner.app).
 2. Once installed, launch chaiNNer and hit the Manage Dependencies button.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/518f4052-249b-468c-80eb-4257e9c88135)
 3. Download any missing dependencies.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/cd69716a-701b-4493-8c8c-623c6c244cb0)
 4. Open Settings (right next to the Manage Dependencies button) > Python > Pytorch > turn on FP16 if isn't on already. Do the same in the ONNX tab.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/82c14bde-8716-4250-a3fb-229b849c9856)
 
# Create a Chain

1. chaiNNer has a node-based interface. While it's not too hard to get started, we already have pre-made chains (chains are  for upscaling videos so why reinvent the wheel? We'll be downloading chains created by fellow community member Kim2091. If you have a nvidia GPU, download [this chain](https://github.com/Kim2091/chaiNNer-Templates/blob/main/Pytorch/Simple%20Video%20Iterator.chn). If you have an AMD GPU, download [this chain](https://github.com/Kim2091/chaiNNer-Templates/blob/main/NCNN/Simple%20Video%20Iterator.chn). If you have an integrated GPU or something else, download [this chain](https://github.com/Kim2091/chaiNNer-Templates/blob/main/ONNX/Simple%20Video%20Iterator.chn). To download, just hit the button on the top right.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/f14c00eb-d381-4244-97d8-358be465be95)
2. Open the chain in chaiNNer, or drag in the .chn file into chaiNNer.
3. You should be greeted with something like this.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/ff298e7b-ca1a-4a3c-a239-5e0d0ffab2b5)
4. The next step is to actually find a model to upscale with!

# Finding the Right Model

* A quick, oversimplified primer on models. Models are essentially instructions that tell the computer how to upscale or restore an image. All models are locked in scale, with most video models being 2x (that is, doubling the video resolution), and some being 4x.
* Selecting a good model for the source is very important. For example, if you instructed someone on how to draw a cartoon, you wouldn't give them those same instructions to draw a realistic image. 

1. The vast majority of models can be found on [OpenModelDB](https://openmodeldb.info/). You can filter and sort to your heart's content. But for simplicity's sake, I'll assume you're upscaling a modern anime. To that end, download [Ani4K](https://openmodeldb.info/models/2x-Ani4K).
2. The download should be a file with the extension .pth. If you have a nvidia GPU, you can continue to the next step. If you have an AMD GPU or Intel GPU, please refer to the [Converting the Model](https://github.com/Sirosky/Sirosky-Upscaling-Models/wiki/How-to-Upscale-a-Video-Using-chaiNNer-(Step-by-Step)#converting-the-model-for-amd-gpus-or-intel-gpus) section first.

# Actually Upscaling!

1. Remember the chain that we downloaded and opened in chaiNNer? Well we're in the final stage now. Return to the chain you opened up in chaiNNer.
2. First, select the video you actually want to upscale. Then drag in the model file into the Load Model node. The Load Model node might be a different color depending on which chain you downloaded.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/1b2b0b3e-2c4a-42b2-9f45-52a474081ff9)
3. If the model is loaded, it should look something like this.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/2cde8d64-17a3-4080-b82c-c78b59500f4d)
4. Feel free to tweak the encoding options in the Write Output Frame node, but encoding is a whole other can of worms I don't want to get into here. Hit the big green button on the top, and it'll begin upscaling if everything was set up properly.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/50f74b8d-f98c-4d6b-970b-1f25a5966e2c)
5. Wait for it to finish processing, and once it's done, you should see the output in the base directory the original video was located at.

# Converting the Model (for AMD GPUs or Intel GPUs)

1. AMD GPUs and Intel GPUs do not work with Pytorch models in chaiNNer, and as most models are distributed in Pytorch form (.pth extension), AMD / Intel GPU users will have to use NCNN and ONNX respectively.
2. Fortunately, converting a Pytorch model to NCNN or ONNX is easily done in chaiNNer, as shown below. You can find the nodes by using the search function on the left hand bar. Remember-- you're creating one or the other. If you're on an Intel GPU, use the above chain to convert to ONNX, if you're on an AMD GPU, use the below chain to convert to NCNN.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/3a28bc00-e991-48c5-bd3d-291cf76d9aec)
3.  Hit the big green button to proceed with the conversion.
![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/50f74b8d-f98c-4d6b-970b-1f25a5966e2c)
4. Once converted, return to the [Actually Upscaling!](https://github.com/Sirosky/Sirosky-Upscaling-Models/wiki/%F0%9F%93%BA-How-to-Upscale-a-Video-Using-chaiNNer-(Step-by-Step)) section and we can get to to the fun part. :)

# enhancr or chaiNNer?

Both enhancr and chaiNNer support video inference. However, chaiNNer is more of a multi-purpose image and video utility rather than a dedicated video upscaling application. enhancr is dedicated to video upscaling, interpolation and restoration. As a result, it is substantially faster than chaiNNer-- even in its free tier. The [paid tier](https://www.patreon.com/mafiosnik), unlocked at $7.50 per month on Patreon, supports tensorrt inference. I won't bore you with the technical mumbo jumbo of tensorrt-- it is effectively just a massive speedboost (think 5x faster or more) for nvidia GPUs. So if you have a lot of episodes of the Simpsons to get through, and have a nvidia GPU and don't mind shelling out some cash, then enhancr is hands-down the far better solution. This guide won't cover setting up enhancr, as fulsome documentation is available [here](https://github.com/mafiosnik777/enhancr/wiki). 

That being said, despite being slower, chaiNNer is still a great option because of its broad utility. It also supports a wider array of models than enhancr. If you want to upscale individual images, manga/comics, Stable Diffusion or Midjourney output etc., chaiNNer is the way to go.



