OneTrainer is an all in one solution to train almost anything for Stable Diffusion. At first sight the UI looks simple but always the same questions raise up, the interface is not always intuitive at the beguinning but you'll get used to it very fast. If coming from A1111 for embedding training you'll find many more parameters, if coming from Kohya you'll find it less messy and easier to use.

As I'm more used to embedding and LoRA, I'll stick to it for this onboarding guide.

### Getting Start

On top left you have a dropdown list where you can choose a predefined configuration for a kind of training. You can stick to it at the moment. You'll find more information in the other Wiki pages.

Next is to define which some local folders for One Trainer. Go in the General tab and set at least folders for the Workspace and the Cache. The debug folder is only required for debugging.

### Model & Data
In the Model tab set the base model you want to use with its full path. Ex: C:\stable-diffusion-webui\models\Stable-diffusion\v1-5-pruned.safetensors
Set the output model, it will be your embedding or LoRA, you have to create manually the safetensors file first, ex: C:\stable-diffusion-webui\models\Lora\TomCruise.safetensors or C:\stable-diffusion-webui\embeddings\TomCruise.safetensors.
I personally use my SD repository for it but you can choose any local folder.

TomCruise will be your trigger word to call the embedding or LoRA.

In the Data tab, you can keep the default settings. Aspect Ratio Bucketing is a cool feature that allow you to not resize your images, no need to crop them or use square images. Latent caching will save some training time but you need to deactivate it in some cases (explained in the dataset chapter).

### Dataset
Prepare your dataset as usual with images with caption text as seperated text files or in the image name. Captions are optionnal but still recommended.

You also can first go in the Tools tab, open your dataset and generate captions from there. It offers also more options I won't describe there.

Important:  for embedding, you need to include `<embedding>` in your caption, it acts as a placeholder. Lora dosen't need the trigger word in the caption.

Now navigate to the Concepts Tab, and add a concept, click on it and provide the path of your dataset. In the prompt source indicate how you captionned your images. If using "from single text file" (only relevant for embedding), it means you didn't maintained any caption and need to provide a template, an example in given in the embedding_templates folder.

With augmentation, you can ask OneTrainer to make random variations on your images, if you use it either deactivate the latent caching in the Data tab or increase the "Latent Caching Epochs", otherwise only a single augmentation version will be cached.

### Training
Check this [page](https://github.com/Nerogar/OneTrainer/wiki/Training) for more information or keep the default values as a beguinning.

### Samples and backup
Optionnal but usefull.

Check this [page](https://github.com/Nerogar/OneTrainer/wiki/Sampling-and-Backup) for more information.

### Lora or Embedding tab

The place to add some settings for your Lora or embedding.

Lora rank: default value is 16 for SD1.5, it's good to start, the more it is the more your LoRA will be stong.

Token count for embedding: it's the number of token the embedding will use in a prompt. You can have good results with just 2 tokens but don't think the more it is, the better the embedding will be. I never use more than 8 personally.

Initial embedding text: it will help your embedding to train. `*` can be fine but a few words are better, don't use a sentence that uses more tokens than the token count. Ususally "Man", "Blonde woman" are perfectly fine.

### Start !
Hit the start training button, you can see the training progression bottom left and monitor it with the tensorboard.





