# Introduction

This guide covers the conversion of PTH models to ONNX or NCNN. For the uninitiated (and vastly simplified), each of them are machine learning farmeworks. Community models are typically trained in PyTorch (resulting in PTH models), and then converted into ONNX or NCNN.

NCNN and ONNX are commonly used as part of inferencing / upscaling process, with NCNN typically being used by those with AMD GPUs, while ONNX can be used by both AMD and NVIDIA GPUs. In particular, ONNX is very common used for TensorRT inference on NVIDIA GPUs, which provides a significant boost to inference speed.

# Chainner Conversion (Local)

-  if you don't have chaiNNer installed, you can follow [the guide here](https://github.com/Sirosky/Upscale-Hub/wiki/%E2%9A%99%EF%B8%8F-chaiNNer-Quickstart-Guide).

## Instructions

1.  For converting into ONNX, [download the chain here](https://github.com/Sirosky/Upscale-Hub/blob/main/Chains/PTH%20to%20ONNX.chn). For converting to NCNN, [download the chain here](https://github.com/Sirosky/Upscale-Hub/blob/main/Chains/PTH%20to%20NCNN.chn). Make sure to hit the "Download raw file" button as seen below.

![firefox_Mxue818bTA](https://github.com/Sirosky/Upscale-Hub/assets/2752448/3b92202c-6c80-4928-ac47-573719190e9a)

2. Launch chaiNNer, and drag the downloaded .chn file into chaiNNer. Below is an example of what the PTH to ONNX chain looks like. 

![chaiNNer_TeAOpj7QZt](https://github.com/Sirosky/Upscale-Hub/assets/2752448/99ea685a-1673-4955-a795-ef9d17b3d9f0)

3. Under the "Load Model" node, select the model you would like to convert. Everything else can be left on default unless you know what you're doing.
4. Hit the run button, and done!

# Huggingface Conversion (Cloud; ONNX Only)

1. Visit the [HF space here](https://huggingface.co/spaces/Zarxrax/sisr2onnx) created by community member Zarxrax.

1. Drag your .PTH file onto the big conversion box.

2. The File information should process, and say something like `{'architecture_name': 'ESRGAN', 'input_channels': 3, 'output_channels': 3, 'scale': 1, 'tags': ['64nf', '23nb'], 'supports_fp16': True}`.

3. Hit Convert!

*Typically, you won't need to adjust settings. However, if there are issues with the ONNX, try static shapes or opset 17.*