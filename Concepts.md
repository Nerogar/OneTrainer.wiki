That's the place to put your data set.

For a single run you can simply add concepts and edit them with a link to your dataset (with or without captions) then select the prompt source (single text file if you don't use any caption, from text file per sample if you set text files for the caption or from image name it you put the caption in the image name).
When working on multiple runs and subject to train, you can create a configuration (config) and add concept(s) to it. You'll be able to call it again later.

Note for embedding you need to include `<embedding>` in the prompt, not the embedding name but just `<embedding>` that acts as a placeholder. Either in the image caption or in the single text file.

On the augmentation tab, you can define how OneTrainer should modify your images before training on them. These modifications can increase the diversity of your training data. Use the Update Preview button to see the changes.  If you use augmentation either deactivate the latent caching in the Data tab or increase the "Latent Caching Epochs", otherwise only a single augmentation version will be cached.

