This page is a work in progress

# Foreward
This guide will try to help you understand the basics of the OneTrainer program.  How to setup your run using the GUI, in a semi logical method (also known as "what I do").

This guide does not cover
* Setting up a runpod or other remote install
* How to utilize the CLI (command line interface). It is best (almost required) to use the GUI to make the settings for running OneTrainer with the CLI.

This area (diffusion models) is continuously updating and changing, so this guide may be old before it even hits the web.
This guide also assumes Nvidia hardware and Windows, WSL or Linux install, which is all that I have familiarity with.
AMD/Intel/Apple hardware can be a challenge to use and experience is still minimal to learn from, making this work without deep knowledge and the desire to tinker and tweak with settings may not be possible.

# The Models
OneTrainer currently works with the following models
* Stable Diffusion 1.5
* Stable Diffusion 2 and 2.1
* Stable Diffusion XL
* Würstchen 2
* Stable Cascade (Würstchen 3)
* Pixart Alpha

In my experience, most people focus their efforts on SD 1.5 and SDXL. People attempt to train SD2.x occasionally.  Stable Cascade is looked at by people with research interests as it has certain advantages for finetunes in this regard.

## Notes
* Stable Cascade currently has inherent challenges as a research only model.  This means distribution and generation is difficult. This may make relegate it to custom ComfyUI work flows. Note, the standard StableSwarm package for SC differs from the original distribution.
* Pixart Alpha had high hopes at release, but the use of T5 makes this a unet only trainable model for consumer GPUs
* SD2.x uses v-prediction training, which had hopes but was not able to deliver. People still try to make something more out of this model, as the resource requirements are not huge.

# Training Types
There are currently 4, soon to be 5 training types done in OneTrainer

* Textual Embedding (shortened to just Embedding). The entire model is loaded (VRAM requirement), but the calculations are fast as the program tries to find the tokens that will make your training concept. Embeddings are small files, as they are just tokens.
* LoRA (Low Rank Adaption of Large Language Models). Parts or the entire model can be loaded (Variable VRAM Requirement), to create layers that will sit on top of your base diffusion model. LoRAs can train unet, text encoders or both.  As LoRAs sit on top of the diffusion model, it is almost impossible to not have LoRA to bleed over to other parts of the base model that were not intended.
* FineTune. Parts or the entire model can be loaded (Variable VRAM Requirement) and directly affected by training.  To prevent destroying the base model it is important to minimize the gradients updates as much as possible. This requires large batch or virtual batch sizes and therefore FineTunes require the best hardware available to do a meaningful finetune in a time that does not stretch to weeks or months.
* InPaint Training. Same as Finetune, but intended for an impainting workflow. I do not have any experience with this, so I am unable to share much details.
* Work in Progress - UNDER DEVELOPMENT - Universal Embedding (also known as pivotal tuning). A technique to embed special tokens that are attached to a LoRA. In essence, it tried to take the strengths of an embedding (unique tokens) and LoRA (addition of new information not known to the model) and overcome the weaknesses of each (difficulty of an embedding in finding tokens for concepts not known to the model and how a LoRA affects layers it should not).

# General OneTrainer Workflow
When setting up a training run in OneTrainer, or for your first run, it is best to do the following.
* Use the left drop down to set your model and workflow. Note, it is best to do this first as it will overwrite all of the settings stored in this file. This can be very frustrating if you set everything up and then have to redo it.
* Once you set your model and workflow now we can go through and get things in order for our run.
1. General Tab - Setup your workspace directory, where you want your project files (tensorboard, samples, save, backup) to be saved.
