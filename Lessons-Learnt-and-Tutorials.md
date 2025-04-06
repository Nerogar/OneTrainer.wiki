This section contains various information collected from the Discord server. Those on top has been given by the developers, others (followed by "by or from username") are shared experiences so consider them for what they are, not "a way to do" and may contain missleading information, if you find any please report them in the Discord wiki-discussion.

### Samples Issues
* If your sample images are black, set Override VAE Data type to bfloat16 or float32 (Model tab).
* For embeddings, if your samples image are always the same, you either forget to put `<embedding>` in the sample prompt or in the captions for your concept.
### Randomizing captions
* You can add multiple captions. One per line in the txt file. And it will randomly choose one for each epoch.
### Multi resolution training
* You can train multiple resolutions at the same time by specifying a comma separated list of numbers in the resolution field. Each step will train on a randomly selected resolution from the list. This can help in some cases
* Example: Set the training resolution to 896,960,1024,1088,1152 (up and down by 64px) and add 5 identiqual concepts ready for at least 1152 resolution with resolution override set respictively to 896,960,1024,1088,1152, divide your required epochs by 5 as it will use 5x more steps.
* Optionally use [resolution override](https://github.com/Nerogar/OneTrainer/wiki/Concepts#image-augmentation-tab) on the concepts.

---


### Dataset, Batch Size, and Training Strategy (by Caith)

In general, your batch size should be about **0.2%** of your total dataset size, up to a maximum of **512**.  
However, this guideline is primarily intended for medium to large datasets (roughly **10,000** to **10,000,000** images).

#### Small Datasets (1–1,000 images)

When you only have a small dataset, things get more complicated.

-   Your batch size must remain under **10%** of your total dataset size,
-   but it can be **significantly larger** than **0.2%** if needed.

### What Does "Batch Size" Do?

For **very small datasets**, the following points are especially relevant. _(For larger datasets, simply stick to around 0.2% unless you have a good reason not to.)_

1.  **Small Batch Size**
    
    -   **Pros**: The model updates its understanding more frequently. Each new example can immediately influence learning, which helps latch onto unique details (e.g., a specific style or object) in a small dataset.
    -   **Cons**: Because it’s only seeing a few examples at a time, the updates can be “noisy.” The model might overreact to quirks in those few images, leading to potential overfitting (especially with datasets of 10–100 images).

2.  **Large Batch Size**
    
    -   **Pros**: The model sees a broader set of images before adjusting, resulting in more stable and consistent learning. It’s like grading an entire stack of homework at once rather than piece by piece—less chance of over-correcting based on a single odd example.
    -   **Cons**: With only 10–1,000 images, a large batch size might mean the entire dataset is processed in just a few batches. This reduces the number of updates, potentially hindering the model’s ability to pick up small nuances in captions. (Hence why we stick to under 10% of max dataset!)

### What Does This Mean?

-   If you’re training on a **single, very obvious concept** (like your own face), a **lower batch size** can actually be helpful.
-   The **more distinct concepts** you include (as long as they’re consistently tagged in captions), the **larger** the batch size you may need to keep those concepts from bleeding into each other.

---


These insights come from a Discord discussion where Caith explained his methods. For a complete strategy and example, see the Civitai page: [Juno for Flux (by Caith) – Overwatch 2](https://civitai.green/models/714292/juno-for-flux-by-caith-overwatch-2).

![enter image description here](https://image.civitai.com/xG1nkqKTMzGDvpLrqFT7WA/441b9b0e-20d6-42dd-af8d-cdc9be308ef5/width=525/441b9b0e-20d6-42dd-af8d-cdc9be308ef5.jpeg)

**Dataset Preparation**

-   Caith typically devotes 30% of the dataset to close-up images, 50% to what he wants the final outputs to resemble, and 20% to concepts that might be used alongside his LoRA or fine-tune. This helps the model adapt more effectively.
    -   For instance, if the character is associated with gambling, that extra 20% might include images of cards, empty casinos, bustling casinos, bars, and so on.
    -   When working with a specific style, he adds about 20% of the dataset with images that are _not_ in that style (e.g., cars, people, backgrounds). This acts like targeted “regularization” data rather than random filler.

**Batch Size**

-   Keep it below 10% of your total dataset, but at least 1%. If you’re limited by VRAM, you can use gradient accumulation (accumulation steps) to effectively increase the batch size.

**Captions and Training Strategy**

-   These are explained on the Civitai page (using Lokr and Simple Tuner), but the process can be replicated on OT, using DoRa, or full fine-tuning for SDXL.
-   For Flux, you would need enough regularization dataset, since you don’t have access to Lokr.

---

### A (personal experience) guide to train SDXL LoRas with One Trainer by [Corleone11](https://www.reddit.com/user/Corleone11/)
Corleone11: this guide touches on the subject of training realistic LoRas of humans - a concept already known probably all base models of SD. This is a quick tutorial how I go about it creating very good results. I don't have a programming background and I also don't know the ins and outs why I used a certain setting. But through a lot of testing I found out what works and what doesn't - at least for me. :)

[Reddit Link](https://www.reddit.com/r/StableDiffusion/comments/1gvp073/a_personal_experience_guide_to_training_sdxl/)

###  Image Results Differential Diagostics, from Alaiya @ OnePawProductions:
![Ai Error Types](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/363a2504-4e10-4315-9d0e-68cb56347fea/dgplseb-00038eba-6c9e-4c19-9c7f-1bb2e57de060.png/v1/fit/w_828,h_496,q_70,strp/ai_errors_in_sdxl_lora_training__using_onetrainer_by_onepawproductions_dgplseb-414w-2x.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9NzY4IiwicGF0aCI6IlwvZlwvMzYzYTI1MDQtNGUxMC00MzE1LTlkMGUtNjhjYjU2MzQ3ZmVhXC9kZ3Bsc2ViLTAwMDM4ZWJhLTZjOWUtNGMxOS05YzdmLTFiYjJlNTdkZTA2MC5wbmciLCJ3aWR0aCI6Ijw9MTI4MCJ9XV0sImF1ZCI6WyJ1cm46c2VydmljZTppbWFnZS5vcGVyYXRpb25zIl19.4CnHWHT_nOnNVbr8AlreAl3koI-fzGOYMo_nNNPIuZg)

Here we see three different examples of noisy images generated during the sampling process.

In the first image, the output is complete noise, as you can tell from the randomness and high degree of colorful contrast. This indicates that the resolution isn't matching. If the LORA being trained is SDXL (a resolution of 1024x1024) and you set the sampling image output to 512x512, it will not be able to generate coherent images.

In the second image, we see something cohesive, but noisy. There's gradients, both muted and high contrast colors, and it functions as an image, albeit a noisy one. There are no real identifiable shapes. This can happen when your unique identifier is unparsable to the ai, such as "lkjasdf", or "myGreatOC", or in this case "Muse". As the Ai looks at your dataset and learns to associate the images and tags with the unique identifier, it should converge (resolve into identifiable and replicatable patterns relating to your dataset) between epochs 2-50, and become clearer and clearer.

In the last image, we see an identifiable image, though it is highly incorrect and unrelated to the dataset. This can happen when the unique identifier used carries with it other concepts that the Ai thinks are associated with those words/that word. The unique identifier might be something like "Hannah Bearlet", or "myElegantCharacterBearnois", or something similar. This image came from "Taylor Hebert", and convergence happened very early, in Epoch 2, when the Ai realized Taylor Hebert is not, in fact, a bear.

![Ai Not Recognizing Data](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/363a2504-4e10-4315-9d0e-68cb56347fea/dgplib3-32188c19-e92b-4901-ba44-7d061be00dc4.png/v1/fit/w_828,h_372,q_70,strp/onetrainer_troubleshooting_by_onepawproductions_dgplib3-414w-2x.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9NTc2IiwicGF0aCI6IlwvZlwvMzYzYTI1MDQtNGUxMC00MzE1LTlkMGUtNjhjYjU2MzQ3ZmVhXC9kZ3BsaWIzLTMyMTg4YzE5LWU5MmItNDkwMS1iYTQ0LTdkMDYxYmUwMGRjNC5wbmciLCJ3aWR0aCI6Ijw9MTI4MCJ9XV0sImF1ZCI6WyJ1cm46c2VydmljZTppbWFnZS5vcGVyYXRpb25zIl19.X8p4-sXQSOoomMPRtSQ7h2w3rVJWKdDBpahT4QjK8Do)

In this training run of 100 epochs, we see that the Ai isn't recognizing and connecting the dataset to the image training and output. The first image is pure noise, and because it's SDXL, it tried to include some text. But even as the epochs progress, the images remain noisy, despite increasing clarity in the resolution.

This can be remedied by taking into account how OneTrainer reads your data. In OneTrainer > Concepts > General, you will find:
* from text files per sample
* from single text file
* from image file name 

From Text Files Per Sample: this will read the data from a .txt file that shares the same name as your image, such as image1.png, image1.txt. This lets you have a longer description and more tags associated with your image than by using the image file name, which (at least in Windows) has a set cap on the length of the image title.

From Single Text File: this will read a single text file and apply it to all of the images, similar (I believe) to the process of a textural inversion embedding

From Image File Name: this will read data from the image file name, which can be a useful work-saving measure, but note that image file names are often capped at a certain length. If you go over, it could corrupt your file (it did mine).

![Ai Functioning Well](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/363a2504-4e10-4315-9d0e-68cb56347fea/dgplm9d-dd97e45e-60dd-4799-ab6f-9268e5d3da16.png/v1/fit/w_828,h_506,q_70,strp/onetrainer_troubleshooting__ai_functioning_well_by_onepawproductions_dgplm9d-414w-2x.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9NzgxIiwicGF0aCI6IlwvZlwvMzYzYTI1MDQtNGUxMC00MzE1LTlkMGUtNjhjYjU2MzQ3ZmVhXC9kZ3BsbTlkLWRkOTdlNDVlLTYwZGQtNDc5OS1hYjZmLTkyNjhlNWQzZGExNi5wbmciLCJ3aWR0aCI6Ijw9MTI4MCJ9XV0sImF1ZCI6WyJ1cm46c2VydmljZTppbWFnZS5vcGVyYXRpb25zIl19.Ry2ChFSalxtZwRRp62OA5tNIqUkIemoDVNrGE_yGdNY)

Here we see what one can expect when the process goes right. My sampling text "Muse jumping" at first was rendered by the Ai in early epochs (less than 10) as the rock band Muse, jumping. At mid stages of the epochs (10-50 epochs) we see the figures begin to develop animal characteristics, as the dataset is comprised of shots of Muse, the Pink Calico Mascot. By later epochs, we see convergence has happened, and the Ai now recognises the tag "Muse" (or, myMuse) as belonging to the images in the dataset. We see the dropshadow, grey background, style, and characteristics that were tagged in the dataset.


###  Notes on Gradient Accumulation and Batch Size, by Alaiya @ OnePawProductions

Gradient Accumulation and Batch Size (ie, how many images are referenced during training, and then during use of the LORA) can have a nice impact on the output from the LORA, both in a positive and negative way. You can see this pattern through the use of your LORA over time when, due to the gradient accumulation of 1 (image that is referenced is one single image, not many images), some of the images are very highly obviously spawned off of one particular image or another.

Gradient Accumulation and Batch Size of "1" has positives and negatives:

Positive: more differentiation in the dataset between related concepts, ie, I'm making a LORA for Taylor Hebert...but which Taylor? Beautiful!Taylor? Canon!Taylor? Tinker Taylor, or the variant from one specific fanfic? With a gradient accumulation of 1, each time I run a gen session (using the Combinatorial Prompt Extension, which I highly recommend using for dataset diversification) I get a plethora of different images spawned, each, off of a single image. These go into different folders, for each of the different variants, so that my LORA for Taylor can dial in the flexibility. It's a big part of how I'm designing all-Ai in put datasets for LORA. Hopefully avoiding model collapse. So images spawned using a GA of 1 might produce variations on the Beautiful variant, Canon/Perfect variant, Tinker variant, or Skitter variant, and by using the Combinatorial Dynamic Prompting Extension, these variants can be made to do a variety of different things, wearing different clothes, in different backgrounds, with different facial and body expressions.

Negatives: If you reference, in your prompts, tags that derive from several images but using a LORA trained with a GA of 1, you might end up with crazy things like double-headed twins (as far as I can tell, an unfortunate result of using the "flip copy" data diversification tactic. I think the flip copy is useful, however, especially in cases where bilateral symmetry doesn't matter). It can also make it hard to create a cohesive "look", ie, full facial fidelity is a mite bit harder to achieve. By using a higher GA, you reference several images for each output, which can help resolve the facial fidelity into a more cohesive whole.

### LoRA Training suggestions with Prodigy by Malessar
* Use the same value for the Lora Rank and alpha. 8/8 seems good for a person, 16/16 can be better but less flexible unless with a very good image captioning. Note alpha needs to be equal or lower than rank.
* Use Prodigy optimizer with bias correction on and a weight decay of 0.01 (default is 0.1 and also can work).
* Scheduler Cosine
* Use a learning Rate of 1 for TE and Unet, Note: the TE is optional and hard to train for SDXL, up to you to use it or not, you can try either TE 1 or 2 as they work differently.
* Batch size: whatever your vram can hold, multiples of 2 are look more efficient.
* Data type set to float 32 everywhere (training and model tabs) if your VRAM can handle it. But default values coming with the preset works fine.

### Stable Cascade LORA training by Drift Johnson
[Stable Cascade LORA training (Youtube)](https://www.youtube.com/watch?v=dmSZ5TWEWTQ)

[Stable Cascade LORA training with Onetrainer (Civitai)](https://civitai.com/articles/4253/stable-cascade-lora-training-with-onetrainer)

### Weird issue with ZLUDA by Heasterian
* If you're getting weird noisy non-ema samples every x epoch when using ZLUDA, check if loss is not lower on those epochs. If that's the case, turn of Autocast Cache. Looks like it's causing this issue.

### Video Tutorial for finetuning with low VRAM by SECourses
* [133 Min Full Video Tutorial](https://github.com/Nerogar/OneTrainer/wiki/Full-Stable-Diffusion-SD-&-XL-Fine-Tuning-Tutorial-With-OneTrainer-On-Windows-&-Cloud-%E2%80%90-Zero-To-Hero)

### ZLUDA Notes by Calamdor
Zluda is being developed to be able to allow AMD graphics cards to work with CUDA. Currently RoCm is only available on Linux, which limits the use of AMD cards on windows.
The best fork for ZLUDA is here (as the original developer posted the work, but will not work on it) (https://github.com/lshqqytiger/ZLUDA)
It is not necessary to use this ZLUDA package, OneTrainer will allow the option to install ZLUDA as part of the install.bat process and it will be installed to a subfolder in OneTrainer.
The best information on getting working and notes about it is currently on the SD.next wiki (https://github.com/vladmandic/automatic/wiki/ZLUDA)
Some notes about ZLUDA:
- Check your device. (https://rocm.docs.amd.com/projects/install-on-windows/en/develop/reference/system-requirements.html) If your card does not have checkboxes in both columns, you will need to download the special libraries for Rocmlibs found on the SD.next wiki or build them yourself.
- Ensure you have the AMD pro drivers (optional?) and HIP framework installed. Links are on the SD.next wiki.
- Have patience. ZLUDA needs to compile at first use. No info is displayed that it is doing this, and it can take quite a long time. This compile is likely for every new CUDA function that occurs (the first time).
- XFormers does not work, so use default or SDP when training.
- ZLUDA is a CUDA wrapper, so use CUDA as the device.
- Be aware of the standard ZLUDA limitations, especially with regards to integrated AMD graphics.

### Low VRAM Configuration - by efhosci
Using the right settings it's just barely possible in OneTrainer to get under 3 GB of VRAM usage while training with SD 1.5, which might be feasible for older laptop GPUs, low-end desktop GPUs, or VRAM-limited "mining" GPUs. It's probably not going to be fast on older cards, but for a single-concept LoRA you may be able to have it complete in under an hour, compared to possibly several hours running on CPU. Disclaimer - I don't really understand the underlying mechanism of most of these settings, I'm just watching how changing them affects VRAM usage. System is running Linux Mint, GPU is P100, VRAM usage was monitored using nvidia-smi. Information is up-to-date as of May 2024.

Here are the main things that seem to help, or I verified have no effect. Anything not listed has probably no effect - I didn't tweak every setting, but anything that's a multiplier to the learning rate or noise strength or similar would be unlikely to have an effect on memory usage. Roughly in order by tabs:
- It doesn't matter if you use a "pruned" or "full" model, at least with the following weight settings. Pruned ones should be around 2 GB file size, as opposed to full checkpoints which are around 5-6 GB.
- Set all weights in "model" to float8 if possible, float16 otherwise. Biggest effect seems to be with the UNet, the difference between setting it to float8/16 is about 0.8 GB. Text encoder is around 100 MB and VAE has no perceptible difference. Setting output data type to float8 caused errors with sampling and saving so that was kept to float16, and be aware that low precision for all stages may potentially cause some quality issues in the output.
- Turning latent caching on saves around 100 MB.
- Using ADAMW_8BIT instead of ADAMW saved around 50 MB, regardless of whether model weights were set to float16 or float8. ADAFACTOR was around the same. Some of the optimizer-specific settings may affect VRAM usage, but the defaults should be fine. See [here](https://github.com/Nerogar/OneTrainer/wiki/Optimizers) for more specifics on that.
- Batch size needs to be set at 1 - going to 2 more than doubled VRAM used (from 2.8 GB to almost 7 GB). Batch size 3 and 4 were also both around 7 GB, going to 8 was around 8.3 GB, and at 32 it seemed to top at 13.5 which would suggest roughly 250 MB per additional image in a batch (at 512 resolution).
    - Update: After doing some further testing with SDXL, I think the reported VRAM usage here may not be accurate - I'm not certain what's happening, but it seems like some files may be kept in memory without clearing them, and thus nvidia-smi is reporting more memory usage than what OneTrainer actually is using. Batch size 2 or 3 may be able to fit in 4 GB of VRAM.
- Accumulation steps had a minor effect of 20 MB or less when increasing it above 1. Increasing this should be functionally similar to a higher batch size, but significantly slower. Comparing batch size 8 and gradient accumulation steps 1 to the inverse, the former finished more than twice as fast.
- Compared to "default" attention, xformers and SDP both save around 2.8 GB, about half of what it used otherwise, so always enable either of those.
- Turning gradient checkpointing on also saves nearly 2 GB, but cut the speed by at least 30%.
- Setting train data type as float16 instead of float32 saves around 80 MB.
- Autocast cache mentions a difference in speed and memory, but I saw no difference between on/off.
- Image resolution at 768 (both in "training" and on the active concept) vs at 512 on both was a difference of about 0.7 GB, so keep maximum resolutions set low.
- AlignProp uses a LOT of VRAM, EMA had little/no impact. Neither should be necessary to enable for simple LoRA or embedding training.
- Enabling masked training didn't increase VRAM used by much, maybe a few MB, but currently it does not work when latent caching is enabled.
- Different loss weight functions varied by only a few MB.
- During sampling, with a 512x512 image, VRAM peaked at around 2.7 GB. This is less than it settles at during training (around 2.8 GB with all the above optimizations) so don't worry about disabling sampling to save VRAM. 768x768 sample images seemed to be steady around 2.8 GB but may have briefly spiked just above 3 GB when switching to training, so don't increase the resolution too much if you're running close to the limit.
- No significant spike in VRAM used during backup or save.
- I trained at LoRA rank 16 for all previous tests - rank 32 was around 60 MB higher, rank 64 was about 200 MB higher, rank 8 was around 40 MB less so it's roughly linear. Rank 16 should be sufficient for most purposes. Alpha and dropout didn't have any effect on VRAM.
- Changing LoRA weight data type from float32 to bfloat16 saved maybe 30 MB of VRAM, however I'm using an older card that doesn't support it, so the benefit may be higher if using >3000 series cards - but then you're less likely to have heavy VRAM constraints.
- Training an additional embedding along with a LoRA adds about 80 MB to VRAM usage, higher token count doesn't have any effect.

With all above optimizations, the program maxed out around 2.8 GB while running. Training went at about 1.1 it/s for me, with 1000 steps total (plus some time for sampling) total training time was about 1100 seconds, or 19 minutes. The card I'm using is listed at 19 TFLOPS fp16 and 9.5 FLOPS fp32 on TechPowerup, you may be able to estimate training time for other GPUs based on that. For example with a T1200 laptop GPU (7.3/3.6 fp16/fp32, 4 GB VRAM) it should theoretically take around 2.5x longer, around 50 minutes, though the addition of tensor cores to newer GPUs means they may perform faster in practice. Also going to be difficult to estimate differences due to memory speed, cache, and some other factors. If a card has a listed lower fp16 than fp32, or none listed, you can assume for practical purposes it's equal to fp32. Really old Nvidia GPUs (more than 10 years old) may not work at all due to software support issues, and AMD is probably similar. 

[Here's an example config file for training under 3 GB.](https://github.com/Nerogar/OneTrainer/files/15445637/lowvram-3GB.json) Settings related to learning rate and epochs may need to be altered depending on your data, but I was able to get a somewhat decent single-character LoRA using this.

If you have 4 GB of VRAM available, the most beneficial settings to change would probably be changing the model weights to fp16, train data type to fp32, using a non 8-bit optimizer, and maybe increase training resolution to 640. That came just under 4 GB for me. With 6 GB, you can probably turn off gradient checkpointing for the speed boost, or you could try even higher resolutions and float precisions.


Update (August 2024): I did some quick testing with SDXL as well - using the same settings as above (weights as fp8, latent caching, batch 1, SDP on, gradient checkpointing on, etc) but with resolution set to 1024 the VRAM usage peaked around 5.8 GB and ran around 3.5 s/it. Lowering the resolution to 768 or even 512 seemed to barely affect VRAM used. With batch size of 2, VRAM usage showed around 15.1 GB and it ran around 5 s/it, however it seems like a lot of that reported VRAM usage is "leftover" files that aren't being removed from memory until it's nearly full, and the true VRAM usage might be under 8 GB. I tested that same config on an 8 GB card and it looks like batch 2 at fp8 was just barely able to fit in VRAM, though it was painfully slow.

Increasing all the weights to fp16 hits around 8.6 GB at batch size 1, you should be able to get under 8 GB if you set the text encoder weights to fp8 or only train one of the text encoders. At batch size 2, VRAM settles around 10.4 GB - I think this is because of what I mentioned above, with the increased memory usage at fp16 it clears out the memory sooner and thus seems to run at a lower memory. This would fit in a 10/2080 Ti's weird 11 GB memory in theory, but I can't confirm that. Either way, you should be able to train SDXL models with only 6 GB of video memory if required, though 8 GB is going to be a lot easier to work with.


### Images Containing Artifacts or Lower than Expected Quality by Lim1tBreak

If you have trained a LoRA on a certain concept with a good dataset, prompts and training parameters but still get results with subpar quality such as the following image, try applying a hi-res fix to the generation.

![without hi-res fix](https://i.imgur.com/H4Iz5Ah.png)

In A111, this is as simple as enabling the hi-res section.

In ComfyUI, take the latent from the first Ksampler's output, upscale the latent by at least 1.25 and use that latent as the input to an identical Ksampler with 0.5-0.7 denoising strength. Applying this technique to the above image yielded the following result:

![Hi-res fix applied](https://i.imgur.com/cEmvo8F.png)


### Training with PixArt Sigma by Ejektaflex

PixArt Sigma so far seems to be quite capable when it comes to training - however, Prodigy in some cases may massively underestimate the learning rate if used when training PixArt. If samples don't seem to be indicative of learning, or learning is slow, it might be beneficial to increase `d_coef` in the optimizer settings by even a **large** margin. Anecdotally, 1.0 has been too little and 8.0 has caused model collapse, with a `d_coef=4.0` hitting the sweet spot in terms of learning that roughly equates to similar learning speeds with SDXL when using cosine annealing (cosine with hard restarts with only one cycle). 

Another option is to increase "Initial-D" to combat the lower starting LR. The higher you place it, the less Prodigy needs to compensate. However, Prodigy will only ever *increase* the LR and will never decrease it, so too high of an Initial-D value will very likely be too high of a LR for your model and Prodigy will never lower itself to compensate!

Additionally, Prodigy can be almost useless for guessing learning rates when used to train an embedding (as of 2024-06-19). The chosen learning rate (it settled on 1e-5) was too small to even encourage changes in the sample images. Using ADAMW optimizer with a LR of **0.1** seemed to give results, though not enough testing has been done to determine an optimal ballpark rate.

As bad as Prodigy might seem, **it is still a useful tool** for finding an optimal LR, as long as you don't mind doing one sub-optimal training session. I generally let Prodigy find the LR on it's own for one training, and then look at the peak LR that it ever finds. Using that peak LR, I either:
* Do another Prodigy training at d_coef=1.0 with an Initial-D equal to that peak LR
* Do a training with ADAMW at an LR equal to that peak LR

The most important takeaway here is that PixArt, Prodigy and possibly other adaptive optimizers may underestimate the learning rate and be the cause of slow learning. This may also be present in other DiT models such as Stable Diffusion 3, though time will tell.


### Getting OneTrainer to work on AMD/Linux by Thomas

I've confirmed OneTrainer works well for SDXL LoRA training using ROCm on Arch Linux. It did require some tweaking before it ran smoothly, though, so I've documented my findings here. Hopefully it'll save someone else the headache.

- My card is an RX 6700 XT (12 GiB VRAM), but other cards should work just as well.
  - This card takes 3-4s/it for 1024x1024 SDXL LoRA training, comparable to all other training software I've tried.

#### Installation and setup

- You may need a specific version of Python in order for the installation to proceed smoothly. I used `pyenv` to set the version to `3.10.9` before installing OneTrainer.
- If you're doing a manual installation, you need to use `pip install -r requirements-rocm.txt` rather than the normal requirements.txt file. If you simply use the `install.sh` script, it should figure things out automatically.
- Before training, ensure your user is in the `render` and `video` groups with `sudo usermod -a -G video,render $USER` and a reboot. Confirm your group membership with the `id` command.
- Make sure you're using the `amdgpu` kernel driver (check with `lsmod | grep amdgpu`)
- If you're on Xorg, make sure you're using the `xf86-video-amdgpu` module; you can look through your `Xorg.0.log` to confirm this.

#### Environment variables

- You can put changes to the environment (`export FOO=BAR`) into the beginning of the `start-ui.sh` file to have them applied on every launch
- If your card technically doesn't support ROCm (like the 6700 XT), you can pretend it's a different card with `export HSA_OVERRIDE_GFX_VERSION=10.3.0`
- If you get an error that mentions `hipblaslt`, work around it with `export TORCH_BLAS_PREFER_HIPBLASLT=0`
- If you get crashes due to memory corruption, e.g. "malloc(): corrupted top size", you can work around this by using `tcmalloc`. Install `google-perftools` and launch OneTrainer with `LD_PRELOAD=/usr/lib/libtcmalloc.so.4`. I've also had good experiences using `jemalloc` by instead preloading `/usr/lib/libjemalloc.so.2`
- If you have environment variables set up for other training software in your `~/.bashrc`, they can interfere with OneTrainer and cause hard-to-debug issues. In that case, try unsetting env vars like `HCC_AMDGPU_TARGET`, `PYTORCH_HIP_ALLOC_CONF`, and `HIP_VISIBLE_DEVICES` before launching OneTrainer
- If you're having VRAM issues due to memory fragmentation, try setting `export PYTORCH_HIP_ALLOC_CONF="max_split_size_mb:128"`. 
  - Different values for `max_split_size_mb` may help, depending on your setup; 512 didn't work for me, but 128 did. 
  - You can also experiment with the `garbage_collection_threshold` setting. 
  - More options can be found in the [pytorch documentation](https://pytorch.org/docs/stable/notes/cuda.html#optimizing-memory-usage-with-pytorch-cuda-alloc-conf)


#### Initial training settings

- Even though you're using HIP/ROCm, you still need to enter "cuda:0" as your training device, and "cpu" as your temp device under the "general" tab training settings.
- To ease debugging, try to start with the simplest, most basic training settings possible
  - Once you have training running smoothly, you can then change *one* variable at a time and check that everything still works as you transition to a more complicated training setup.
- To make troubleshooting faster, start with a low training resolution (e.g., 512x512) and a low LoRA rank (e.g., 8)
  - This also saves enough VRAM that you can probably turn off gradient checkpointing, further simplifying the setup
- If you get Out-Of-Memory errors during early caching (before the actual training starts and you see `step: 1/30` in the console), try setting `Dataloader Threads` under the "general" tab to 1.
- VAE decode is always slow the first time it runs on a new resolution. This is normal, so have patience.
  - This seems to be a general AMD hardware issue, as it also occurs in other training software and across different cards. 
  - Therefore, if your first run looks like it's hanging, try leaving it alone for 5-10 minutes. Things *will* speed up after that. 
  - Consider disabling `Clear cache before training` to not have to wait for this initial VAE decode every time. Do note you'll have to clear the cache whenever you change your data set ("concepts").
- You can make VAE decoding super fast by enabling tiled decoding
  - Tiling makes caching super fast and enables sampling at 1024x1024 without running out of memory. 
  - To enable tiling, add a line to the source code.
  - Open the file `OneTrainer/modules/modelLoader/StableDiffusionXLLoRAModelLoader.py` and find the line that says `def load(`
  - The following lines, up to the line that says `return model`, contain the code for the `load` function
  - Add a new line that reads `model.vae.enable_tiling()` immediately before the `return model` line, so you end up with something [like this](https://gist.github.com/tehybel/656a3f8fa8df20cf8665b1793fb1745a)

#### Stuttering and lagg during training on Linux

- If you don't have a lot of RAM (<= 16 GiB), and your system gets unresponsive and stutters during training, it's likely because memory contents are getting swapped out to disk.
  - You can check if this is happening by running `watch -d -n1 free -mh` while you train
  - If your system is swapping, you may want to try tweaking `vm.page-cluster`, `vm.swappiness` and `vm.vfs_cache_pressure` for better performance. Also consider benchmarking zram/zswap on/off.
  - I've also found `sudo sysctl vm.compaction_proactiveness=35` to help keep the training process proceeding smoothly over time.

#### Debugging Freezes and hangs
- If you get full system lockups/freezes during training, it's likely due to bugs in the amdgpu driver or hardware issues.
- Adding the kernel parameter `amdgpu.ppfeaturemask=0xfff7ffff` allows greater control over GPU voltages and frequencies, which may help stabilize your system.
  - If your system freezes, consider temporarily adding a little voltage (slowly working up to +50 mV or so; more may be unsafe!) to check if this helps with stability.
  - Lowering max memory clocks temporarily is also worth a shot, to see if it's a VRAM corruption issue due to high speeds or too-low voltage
  - You can make these changes by setting the `ppfeaturemask` kernel parameter to allow overclocking, then rebooting, then using e.g. `lact` or `corectrl` to set the values.
- I made debugging progress by setting `amdgpu.gpu_recovery=1 amdgpu.noretry=0` and testing different values for `amdgpu.reset_method`. A non-default `reset_method=3` meant that rather than a full system freeze, only Xorg crashed. From there I could read the errors in `dmesg` and google those.
  - You can find more parameters to try and tweak under the [kernel documentation](https://docs.kernel.org/gpu/amdgpu/module-parameters.html)
- When running any kind of `ROCm`-based softwware, including SD training and inference, my system would freeze completely. Errors in dmesg included:
  - `amdgpu: Queue preemption failed for queue with doorbell_id: 80004008` into `amdgpu: GPU reset(1) succeeded`
  - `amdgpu: ring gfx_0.0.0 timeout, signaled seq=550221, emitted seq=550223` into ` VRAM is lost due to GPU reset`
  - `[drm:amdgpu_cs_ioctl [amdgpu]] *ERROR* Failed to initialize parser -125`
  - `amdgpu: Failed to evict queues of pasid 0x8006` / `amdgpu: Failed to evict process queues`
- Added months later: the source of all my instability was the `GFXOFF, DS_GFXCLK, BACO` features. I disabled all three via a firmware write using MorePowerTool. I've had 100% stability since.
- Freezes could also be a hardware issue. Check that your PSU is strong enough, that your GPU isn't overheating, and that it's seated properly in the PCIe slot. Also check its power connectors.

 
#### Other tips and tricks

- You can use `Tools` -> `Profiling Tool` -> `Dump stack` to see where the program is hanging or what's causing a slowdown
- The CAME optimizer seems to be extremely effective for me compared to other optimizers, and I've heard others mention this on AMD hardware as well
- I've found the `lact` software handy to change voltages and max frequencies on my card.
- You can also control and monitor your GPU with `radeontop`, `amd-smi` / `rocm-smi`, and `corectrl`.
- To use the 8-bit optimizers on AMD cards, build ROCm-bitsandbytes from source by following the [AMD instructions](https://rocm.blogs.amd.com/artificial-intelligence/bnb-8bit/README.html). Specifically: 
  - Grab the source with `git clone --recurse https://github.com/ROCm/bitsandbytes && cd bitsandbytes && git checkout rocm_enabled`
  - Build it with ` pip install -r requirements-dev.txt && cmake -DCOMPUTE_BACKEND=hip -DBNB_ROCM_ARCH="gfx1030" -S .  && make`
  - Then install bitsandbytes from the current folder with `pip install .` after activating your OneTrainer `venv`
