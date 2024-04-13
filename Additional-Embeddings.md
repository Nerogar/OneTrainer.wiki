WIP

This tab allows you to add additional embeddings to your training.

![image](https://github.com/Nerogar/OneTrainer/assets/132208482/77a68b43-6418-42ec-916f-9d31bc2c0a36)
# Description
A technique for adding text embeddings into ANY training. This is not limited to LoRA training and can be used with FineTunes or even just to train multiple embeddings without training any Unet or Text Encoders. 

One use case for this type of training is to combine training of a LoRA unet with a text embedding. This allows you to embed a concept, style or person into a checkpoint while barely touching the text encoders while using the unet trained with the LoRA to provide graphical information for the embedding.

# Usage
Currently, when an additional embedding is made, a subfolder is created that will have the embedding inside it. This subfolder will be in the location where your finished safetensor file is stored. This also applies for incremental saves during training, subfolders will be created for each incremental save with the embedding inside it.

To use with generation, you need to include the LoRA and the embedding, or the finetune and the embedding, into your generation program of choice to get the combined results. 

# Additional Embeddings GUI Setup
## Add embedding
* Pressing this button will add a default embedding to the tab.

## Additional embedding settings
* Red X - Pressing this button will delete this additional embedding
* Green plus - Pressing this button will duplicate your additional embedding
* base embedding (default:blank) - Use this field to specify if you want to load an existing embedding for further training
* placeholder (default:`<embedding>`) - the placeholder for your embedding. It will be used as the filename and can be the trigger word you want to use in your captions.
* token count (default:1) - the number of tokens you want to use for your embedding
* train (default:on) - a toggle that specifies if your next training run will train this additional embedding
* stop training after (default:blank - NEVER) - Two fields that you can use to tell OneTrainer how long you want to train this embedding for. Specifying NEVER will allow the training run the entire length.
* initial embedding text (default: * ) - The word or words or letters you want to use for your embedding. Specifying less tokens than the token count will cause OneTrainer to use * as additional tokens.  Using a text longer than your token count will cause OneTrainer to truncate your text to the token count.

# More Info 
Pivotal tuning is a similar concept, and here is some additional information to understand more.
* https://github.com/danielroich/PTI
* https://huggingface.co/blog/sdxl_lora_advanced_script