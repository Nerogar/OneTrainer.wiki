This section contains various information collected from the Discord server. Those on top has been given by the developers, others (followed by "by or from username") are shared experiences so consider them for what they are, not "a way to do" and may contain missleading information, if you find any please report them in the Discord wiki-discussion.

### Samples Issues
* If your sample images are black, set Override VAE Data type to bfloat16 or float32 (Model tab).
* For embeddings, if your samples image are always the same, you either forget to put `<embedding>` in the sample prompt or in the captions for your concept.
### Randomizing captions
* You can add multiple captions. One per line in the txt file. And it will randomly choose one for each epoch.
### Multi resolution training
* It's a new feature that can increase your training quality. Tested with a LoRA for SDXL and a small dataset (30 images). You can train multiple resolutions at the same time by specifying a comma separated list of numbers in the resolution field. Each step will train on a randomly selected resolution from the list. It has been noticed that multi resolution training can greatly improve the model quality.
* Example: Set the training resolution to 896,960,1024,1088,1152 (up and down by 64px) and add 5 identiqual concepts ready for at least 1152 resolution with resolution override set respictively to 896,960,1024,1088,1152, divide your required epochs by 5 as it will use 5x more steps.
* Optionally use [resolution override](https://github.com/Nerogar/OneTrainer/wiki/Concepts#image-augmentation-tab) on the concepts.


###  Image Results Differential Diagostics, from Alaiya @ OnePawProductions:
![Ai Error Types](https://images-wixmp-ed30a86b8c4ca887773594c2.wixmp.com/f/363a2504-4e10-4315-9d0e-68cb56347fea/dgplseb-00038eba-6c9e-4c19-9c7f-1bb2e57de060.png/v1/fit/w_828,h_496,q_70,strp/ai_errors_in_sdxl_lora_training__using_onetrainer_by_onepawproductions_dgplseb-414w-2x.jpg?token=eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9.eyJzdWIiOiJ1cm46YXBwOjdlMGQxODg5ODIyNjQzNzNhNWYwZDQxNWVhMGQyNmUwIiwiaXNzIjoidXJuOmFwcDo3ZTBkMTg4OTgyMjY0MzczYTVmMGQ0MTVlYTBkMjZlMCIsIm9iaiI6W1t7ImhlaWdodCI6Ijw9NzY4IiwicGF0aCI6IlwvZlwvMzYzYTI1MDQtNGUxMC00MzE1LTlkMGUtNjhjYjU2MzQ3ZmVhXC9kZ3Bsc2ViLTAwMDM4ZWJhLTZjOWUtNGMxOS05YzdmLTFiYjJlNTdkZTA2MC5wbmciLCJ3aWR0aCI6Ijw9MTI4MCJ9XV0sImF1ZCI6WyJ1cm46c2VydmljZTppbWFnZS5vcGVyYXRpb25zIl19.4CnHWHT_nOnNVbr8AlreAl3koI-fzGOYMo_nNNPIuZg)

Here we see three different examples of noisy images generated during the sampling process.

In the first image, the output is complete noise, as you can tell from the randomness and high degree of colorful contrast. This indicates that the resolution isn't matching. If the LORA being trained is SDXL (a resolution of 1024x1024) and you set the sampling image output to 512x512, it will not be able to generate coherent images.

In the second image, we see something cohesive, but noisy. There's gradients, both muted and high contrast colors, and it functions as an image, albeit a noisy one. There are no real identifiable shapes. This can happen when your unique identifier is unparsable to the ai, such as "lkjasdf", or "myGreatOC", or in this case "Muse". As the Ai looks at your dataset and learns to associate the images and tags with the unique identifier, it should converge (resolve into identifiable and replicatable patterns relating to your dataset) between steps 2-50, and become clearer and clearer.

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

### REX scheduler usage by Hypopo
* This scheduler will decay the LR from its initial value (set in the Learning Rate field) to 0 following a reverse exponential curve. Its hability is to train very fast. I've tested it combined with standard optimizers like ADAMW or CAME for **mostly embedding** and some LoRA, it also works good with a small dataset (6-20) for **embedding** again. Lora likes more images in general even 20 can be sufficient for a person.

Training an embedding with it on SD1.5 with 100 epochs and 15-20 images takes me (16GB VRAM) less than 5 minutes, 20 minutes on SDXL to give an idea.

<img width="233" alt="REX" src="https://github.com/Nerogar/OneTrainer/assets/129741936/6c6d1ed9-4983-4dd4-aaea-44ae64a279ff">

* Don't use any warmup with it.
* Try to use a high batch x AS combo (=< `#`images) with small dataset. Reduce it when your dataset is versatile. Note that if all your images are not on the same ratio batch x AS = `#`images will fail and some images will get dropped. Idea is to optimize the training time, a lower value will require more epochs.
* Trick is to find the good initial LR, for **embeddings** I start with 0.0038 to get a first idea then move it down to find the magic one, usually between 0.004 and 0.002 from my experience, feel free to try others. For LoRA you'll need a lower LR. The good LR depends on the dataset, number images and their consistency, when the model is overtrained, you can try to reduce it or the epochs.
* No need of many epochs as it trains very fast, for embedding having too many epochs won't have a big influence, I had good results with 100 epochs, sometimes a bit more, for a LoRa you'll need a lower LR and more epochs.
* Let the training go to its end as it needs to follow the full curve to be efficient. It also may not support to be continued from a last backup (not tested myself but some users were able to do it).
* I usually try to find first the good batch*AS combo then the good LR and finally reduce the epoch to only what's required.

### Stable Cascade LORA training by Drift Johnson
[Stable Cascade LORA training (Youtube)](https://www.youtube.com/watch?v=dmSZ5TWEWTQ)

[Stable Cascade LORA training with Onetrainer (Civitai)](https://civitai.com/articles/4253/stable-cascade-lora-training-with-onetrainer)

### Weird issue with ZLUDA by Heasterian
* If you're getting weird noisy non-ema samples every x epoch when using ZLUDA, check if loss is not lower on those epochs. If that's the case, turn of Autocast Cache. Looks like it's causing this issue.

### Video Tutorial for finetuning with low VRAM by SECourses
* [133 Min Full Video Tutorial](https://github.com/Nerogar/OneTrainer/wiki/Full-Stable-Diffusion-SD-&-XL-Fine-Tuning-Tutorial-With-OneTrainer-On-Windows-&-Cloud-%E2%80%90-Zero-To-Hero)

### ZLUDA Notes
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
