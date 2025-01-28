
This section is about other tools/programs that can be useful for training purpose. They are not part of One Trainer solution, some were introduced in the [other-tools](https://discord.com/channels/1102003518203756564/1134202924495544541) Discord thread.

Feel free to suggest any others in the [Wiki](https://discord.com/channels/1102003518203756564/1144311654385983538) discussion on Discord.

# Dataset helper

## Captioning 

### TagGUI

Tag manager and captioner for image datasets.

* [Github](https://github.com/jhc13/taggui)
* [Discord Thread](https://discord.com/channels/1102003518203756564/1194558844878209054)

Features:

* Keyboard-friendly interface for fast tagging
* Tag autocomplete based on your own most-used tags
* Integrated Stable Diffusion token counter
* Batch tag operations for renaming, deleting, and sorting tags
* Advanced image list filtering
* Automatic caption generation with models including CogVLM, LLaVA, moondream, and more
* Option to load auto-captioning models in 4-bit for reduced VRAM usage

### JoyCaption Alpha Two

Caption tools using Joy Caption.

* [Github (D3voz)](https://github.com/D3voz/joy-caption-alpha-two-gui-mod)
* [Github (fpgaminer)](https://github.com/fpgaminer/joycaption)
* [Discord Thread](https://discord.com/channels/1102003518203756564/1291333024356630658)

Features:

* 4bit model support for lower VRAM (D3voz).
* Batch processing

Notes:
* In (D3voz) version prompt options can be edited in gui_updated.py (section EXTRA_OPTIONS_LIST), it updates the UI and the command sent to the model but as Alpha Two is not a general instruction follower, it will not follow prompts outside its training data well. Use this feature with caution.
* Do not support webp format by default (D3voz) but you can enable it in gui_updated.py (load_images class, image_extensions constant).
* I've maded some modifications on it to support webp format, exclude masked images from the image selection and add an option to generate captions as new lines. You can get the files [here (discord)](https://discord.com/channels/1102003518203756564/1291333024356630658/1333717333549518930).

## Image Manipulation

### [Birme.net](https://www.birme.net/?target_width=512&target_height=512)

Online solution to crop images to a specific resolution.

### Image Cropper

Automatically crops images to the closest aspect ratio from a defined list that fits the subject (face, subject).

* [Github](https://github.com/dioxic/image-cropper)
* [Discord Thread](https://discord.com/channels/1102003518203756564/1277207050157293618)

# Testing Models - Prompt helpers

### [JoyCaption Pre-Alpha ](https://huggingface.co/spaces/fancyfeast/joy-caption-pre-alpha)

Online solution for Joy Caption. Input an image, it will give you a long prompt in natural language. More relevant for Flux, SD3 and beyond

### Master Prompt

Based on A1111 Unprompted extension. It can generate robust and various prompts for SD1.5, SDXL and SDXL Turbo.

* [Discord Link](https://discord.com/channels/1102003518203756564/1196065267797721108)
* [Civitai](https://civitai.com/models/264781?modelVersionId=374396)

Features:

* Many generation options such as image type (realistic, digital art), resolution, SFW or not, ethnicity, age, gender, ...
* Can include one or several models (embedding, Lora)

Notes:
* As it's based on an A1111 extension, it's not supported by all solutions. An comfyUI support has been announced but I didn't test it.




