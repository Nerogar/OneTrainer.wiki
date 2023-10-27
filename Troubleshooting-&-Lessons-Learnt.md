* If your sample images are black, set Override VAE Data type to bloat16 or float32 (Model tab).
* For embeddings, if your samples image are always the same, you either forget to put `<embedding>` in the sample prompt or in the captions for your concept.
* Randomizing captions : You can add multiple captions. One per line in the txt file. And it will randomly choose one for each epoch.
* If you change any data related settings and use latent caching, you should either clear the cache directory, or choose a new one.