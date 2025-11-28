### Sections
Note screenshot may not be up to date as OT receives continuous enhancements, a tooltip is available for each parameter.

![image](https://github.com/user-attachments/assets/797e375a-d449-4a1c-8af5-d518f8b4972c)

## Optimizer Info
Additional info can be found for optimizers [here](https://github.com/Nerogar/OneTrainer/wiki/Optimizers)

## Train Text Encoder (1 and 2) 
The text encoder LR overrides the base LR if set.

SDXL Includes 2 text encoders (TENC1 - CLIP-ViT/L and TENC2 - OpenCLIP-ViT/G). It has been suggested that TENC1 works better with tags and TENC2 works better with natural language, but this is not proven and based more upon testing observation and feeling. Trying to determine the best way to make the text encoders act in concert to get the result you want is one of the biggest challenges with SDXL finetuning. Most success stories have had access to commercial grade hardware, and not consumer grade. [For reference, here is the hardware information for the original CLIP models.](https://github.com/Nerogar/OneTrainer/assets/132208482/8e5ecdc2-fc63-47ab-9c74-691902fe681b).


## Train UNet 
The unet encoder LR overrides the base LR if set.

[Text and Unet encoders](https://rentry.org/59xed3#text-encoder-learning-rate)

## Masked Training 
With masked training, you can instruct the model to focus on some parts of your training images. For example, if you want to train a subject, but less the background or some specific parts, this setting will help. To enable masked training, you need to add a mask for every training image that need it, not all images need to have a mask. This mask is a black and white image file, where white regions define what should get the focus, and black regions less. The files need the same name as the images, with an added "-masklabel.png" extension. Masks must be in the png format. These masks can be created in the tools section, both automatically or using a painting function. When doing masked training, OneTrainer will point less attention where the mask is (have a look at this [discussion](https://github.com/Nerogar/OneTrainer/discussions/347#discussioncomment-9807611) to understand better about masked training).  

The options available for masked training are:  
_Unmasked probability_: the number of steps that will be run without the mask. Should be thought of as a percentage. Value: 0 to 1. Default: .1

_Unmasked Weight_: The weighted loss value during unmasked training of the area where the mask is. Should be thought of as a percentage. Value: 0 to 1. Default: .1

_Normalize Masked Area Loss_: a toggle (on/off), should be used when the masked area is very large (example: jewelry). For smaller size masks, this will increase the smooth loss, which is likely unwanted. For example, runs with this on have made the smooth loss go from .06 to .12 with masks that are less than 50% of the image.

## Validation

Validation is a technical way to determine when your training starts to overfit. A prediction is performed on every image in the validation concept, and the loss is averaged within the concept. More info on loss and what validation does can be found [here](https://github.com/Nerogar/OneTrainer/wiki/How-Validation-works).

Quick steps to enable it:

* Enable validation in the general tab and set the interval for validation calcultion (like for sample).
* Add validation concept(s), flagged as validation concept and captionned as you would do in any image generation program.
* For validation concepts, don't use your training images - seems obvious but worth to be said. You also can use totally different images in another concept to get another information (validation loss should grow up slowly).
* Validation concepts (flagged as such) doesn't impact a training.
* Results can be seen in the Tensorboard: a validation loss graph for each validation concept.

See also this [page](https://github.com/Nerogar/OneTrainer/wiki/How-to-setup-and-evaluate-validation-datasets) for a detailled configuration and usage.



## Main settings
The most important settings you'll want to adapt are the Learning Rate, Learning Rate Min Factor, Scheduler and Optimizer. Then come the epochs, batch size and accumulation steps. Others can be kept by default as a beginning.

The training resolution is set by default depending on the based model. You can train multiple resolutions at the same time by specifying a comma separated list of numbers in the resolution field. Each step will train on a randomly selected resolution from the list. 

Ex of multi resolution values (idea is to step up and down by 64px):
* SD1.5: 384,448,512,576,640 
* SDXL: 896,960,1024,1088,1152 

See also [Multi Resolution Training](https://github.com/Nerogar/OneTrainer/wiki/Lessons-Learnt-and-Tutorials#multi-resolution-training) for more information and optionaly use [resolution override](https://github.com/Nerogar/OneTrainer/wiki/Concepts#image-augmentation-tab) on the concepts.

Note: you also can train at a specific resolution like 896x1152 but in that case it supports only one training resolution.

### EMA (Experimental Moving Average)
![image](https://github.com/user-attachments/assets/e2d619e6-662a-4e2f-ad9c-0a7784cac5a3)

A moving average is a statistical tool to determine the direction of a trend. Exponential Moving Average is a type of Moving Average, which applies more weight to the most recent data points than those which happened in past.

Only useful for bigger datasets with multiple concepts as EMA will reduce diversity, more EMA is less diversity.
If your dataset isn't too complex with wide variation, then leave it OFF. If you can't get good results with EMA OFF then try to enable it. For datasets of hundreds or thousands of images, set EMA Decay to 0.9999. For smaller datasets, set it to 0.999 or even 0.998.

There are some claims that it needs to be adjusted based on LR as well https://arxiv.org/pdf/2312.02696

EMA Has three settings in the train tab:
* EMA (Default: OFF): Enable EMA with either CPU, GPU, or disable (OFF)
* EMA Decay (Default: .999): Controls how many steps will be averaged. Larger datasets should use .9999, smaller datasets can use .999 or .998
* EMA Update Step Interval (Default: 5): How often the EMA update calculation will be performed. 1 is best, but is only recommended if you can manage EMA with GPU. 5 is a good compromise value for CPU calculation of EMA.


### Gradient Checkpointing 
Reduces the memory usage but increase the training time.

There are three options available:
* Off: Highest VRAM usage but fastest training speed.
* On: Reduces VRAM usage with some impact on training speed.
* CPU Offloaded: VRAM reduction by using System memory, with some impact on training speed. 

When using CPU Offloaded mode:
To enable it, set "Gradient checkpointing" to CPU_OFFLOADED, then set the "Layer offload fraction" to a value between 0 and 1. Higher values will use more system RAM instead of VRAM. 

Important considerations:
* VRAM usage is not reduced much when training unet models like SD1.5 or SDXL 
* VRAM usage is still suboptimal when training Flux or SD3.5-M and using an offloading fraction near 0.5 
* Accumulation steps must be set to 1 when Fine Tuning with CPU Offloading, as Fused Back Pass does not support Accumulation Steps

Fine Tuning with CPU Offloading on requires an optimizer that supports Fused Back Pass:
* ADAMW
* ADAM
* ADAFACTOR
* CAME

[Reddit publication](https://www.reddit.com/r/StableDiffusion/comments/1gi2w2e/onetrainer_now_supports_efficient_ram_offloading/) on this feature, technical name is RAM offloading if you search more info on the Discord server. Tech info is on [Github](https://github.com/Nerogar/OneTrainer/blob/master/docs/RamOffloading.md).

### Optimizer

Refer to this page [here](https://github.com/Nerogar/OneTrainer/wiki/Optimizers)


### Learning Rate Scheduler
The scheduler method will caluculate the learning progression based on the initial learning rate value (set in the Learning Rate field).

The Learning Rate Min Factor determines the value of the final learning  rate. Ex: if set to 0.1 the final LR will be 10% of the initial LR, when set to 0 it doesn't change anything on the calculated LR.

Ex with Cosine: Blue curve is with Learning Rate Min Factor = 0, red is with Learning Rate Min Factor = 0.3.

![LRminFactor1](https://github.com/user-attachments/assets/e994d512-19a6-4119-b451-9bdafb673dda)

Note: their are several learning rate fields in addition to the base learning rate (simply called Learning Rate). These are for the text encoder(s), Unet and embeddings (for additional embeddings),if they are empty they will use the base LR, if set they will overwrite the base LR value.

* Constant: fixed learning rate.
* Linear: linear learning rate decay from the initial learning rate to 0.
<img width="227" alt="linear" src="https://github.com/Nerogar/OneTrainer/assets/129741936/95237662-3f87-4383-b7f7-850a4da54e76">

* Cosine

This scheduler decay fast as the beguinning, slower at the end.

<img width="233" alt="cosine" src="https://github.com/Nerogar/OneTrainer/assets/129741936/1dbcd622-5964-4421-b9e8-4270554d8ed6">

* Cosine with restarts

* Cosine with hard restarts

* REX: reverse exponential learning rate decay starting from the initial learning rate and ending at 0. Also known as the "brute", can perform very fast training in some cases.

<img width="233" alt="REX" src="https://github.com/Nerogar/OneTrainer/assets/129741936/6c6d1ed9-4983-4dd4-aaea-44ae64a279ff">

* Custom Scheduler 

Custom Schedule Information can be found here: https://github.com/Nerogar/OneTrainer/wiki/Custom-Scheduler

### Train Data Type
Internally, this sets the mixed precision data type when doing the forward pass through the model. This setting trades precision for speed during training. Not all data types are supported on all GPUs. In practice, float16 only slightly reduces the quality, while providing a significant speed boost. But for best quality use float32 (reduce speed).

### Epochs / batch / accumulation steps

* Epochs: an epoch is a cycle where all your images are trained. Depending on the batch size and dataset it can use one or more iterations.
* Batch size: number of images sent to the GPU for processing.
* Accumulation steps: multiplier of the batch size. Ex: if you want a batch of 16 but are limited to batch 4, set the accumulation step to 4.

### Layer Filter 

Select which layers to train, this apply to full finetuning and Lora. Possible values depends on the training type (Lora or full finetuning) and on the base model. The default is simple sub-string matching or regex if enabled. We recommend to stick to the default value coming with the preset but you always can choose another value or even "custom" and specify your own, comma separated, a blank value will train all layers.

This can  improve full finetuning for newer models, because some layers are probably not meant to be trained. For some models, there is new a preset called "blocks" that trains almost the entire model, but except a few layers that could be problematic.

For Lora, "attn-mlp" and "attn-only" are a safe choice.

### Loss Weight Function

We reccomend using `min_snr_gamma` with a value of 5 for SD1.5 and SDXL. For other models you will need to enquire with humans and google.

### Rescale Noise Scheduler

This enables V-pred and ZTSNR for the model. Do not enable `min_snr_gamma` if you choose to enable Rescale Noise Scheduler as it will lead to greyed out samples soon enough. This is the feature that enabled NAIv3 to have dramatically better fidelity gens verus SDXL. https://arxiv.org/abs/2409.15997

### Force Circular Padding
If you wish to train seamless game textures, enable this. Otherwise leave it off.