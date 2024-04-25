**That's the place to put your data set.**

For a single run you can simply add concepts and edit them with a link to your dataset (with or without captions) then select the prompt source (single text file if you don't use any caption, from text file per sample if you set text files for the caption or from image name it you put the caption in the image name).
When working on multiple runs and subject to train, you can create a configuration (config) and add concept(s) to it. You'll be able to call it again later.

Note for embedding and additional embeddings, you need to include the embedding placeholder (defaulted to `<embedding>`) in the caption, it can be `<embedding>` or any other word(s) you want. Either in the image caption or in the single text file. Yes, it can be several words separated by spaces, so with a caption like "Blurry photograph of a man wearing a military suit", you could use 'Blurry photograph", "man" and "military suit" as placeholders for 3 embeddings.

**Concept options.**

You can use the default settings or enable image variations to enhance the training quality.

Each concept has four options:

* Image variations: Specifies the number of differently cached image versions of a concept.
* Text variations: The same for the text. This only applies if the text encoder is not trained.
* Balancing: With this option you can adjust the number of images of a concept that are included in each epoch. Either use Repeats as a multiplier of the concept (it can be less than 1) or Samples to specify the exact number of images used per epoch (it can be higher than the number of images in the concept).
* Loss Weight: This is a multiplier for the loss for this concept.

Here is an example:

* Concept A: 10 images, 10 image variations, 5.0 repeats
* Concept B: 100 images, 2 image variations, 1.0 repeats
* Concept C: 5000 images, 1 image variations, 0.1 repeats

Concept A will be cached 10 times, concept B twice, and concept C only once. This is similar to the latent caching epochs, but adjustable for each concept. The latent caching epochs have been removed.
Each epoch is trained on 50 images from concept A, 100 images from concept B, and 500 images from concept C.


Some additional remarks:
* Resolution override for each concept. You can set the resolution individually for each concept.
* Fixed image augmentations: instead of using random numbers, you can specify fixed values for image augmentations.
* Enabling or disabling of concepts. Each concept can be disabled individually.
* You can now add single concepts to the training run without caching the entire dataset again. Only the new concept will be cached.
* Loss weight for each concept. This can be useful for things like regularization images that should not be trained as regular training images.
* Text Variations can be either tag shuffle (see option) or multi-line caption files. As noted, this is required when not training the text encoder.

