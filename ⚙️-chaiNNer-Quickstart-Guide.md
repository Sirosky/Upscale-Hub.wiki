# Introduction

chaiNNer is the swiss army knife utility of super resolution and image processing workflows. Regardless of whether you plan to actually use chaiNNer to upscale, it is a versatile tool

# Instructions

1.  Download and install chaiNNer from [chainner.app](/C:/Program%20Files/Joplin/resources/app.asar/chainner.app "chainner.app").
2.  Once installed, launch chaiNNer and hit the Manage Dependencies button.  
    ![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/518f4052-249b-468c-80eb-4257e9c88135)
3.  Download any missing dependencies.  
    ![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/cd69716a-701b-4493-8c8c-623c6c244cb0)
4.  Open Settings (right next to the Manage Dependencies button) > Python > Pytorch > turn on FP16 if isn't on already. Do the same in the ONNX tab.  
    ![image](https://github.com/Sirosky/Sirosky-Upscaling-Models/assets/2752448/82c14bde-8716-4250-a3fb-229b849c9856)
5.  You should now see all the essential nodes. I recommend checking out [Kim's pre-made ChaiNNer templates](https://github.com/Kim2091/chaiNNer-Templates) to get started, but if you would prefer to make your own chains, it's essentially just an exercise of drag-and-drop and *chaining* nodes together.