# stable-diffusion.cpp

actual version: 7010bb4
https://github.com/leejet/stable-diffusion.cpp/releases/tag/master-471-7010bb4

- [AVX2 version](https://github.com/leejet/stable-diffusion.cpp/releases/download/master-471-7010bb4/sd-master-7010bb4-bin-win-avx2-x64.zip)
- [Vulkan version](https://github.com/leejet/stable-diffusion.cpp/releases/download/master-471-7010bb4/sd-master-7010bb4-bin-win-vulkan-x64.zip)


## Model
https://civitai.com/models/4384/dreamshaper

Dreamshaper 8
For our tutorial I am going to use DreamShaper version 8, created by Lykon: in the CivitAI repo you have several options, versions and even LCM (Latent Consistency Models) models (able to generate images even in one single step).

You can download the file from here ([dreamshaper_8.safetensors](https://civitai.com/api/download/models/128713?type=Model&format=SafeTensor&size=pruned&fp=fp16))

Simply download it (it is 1.9 Gb) in the main project directory.

remeber that if you have a GPU you must download the Vulkan or the CUDA binaries
