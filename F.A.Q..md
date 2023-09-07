* Where can I put training photo dataset ?
> In the concepts tab. First add a config then add a concept to this config. When you click on the concept it open a window where you specify the path to your dataset. You can define several concepts for a config.

* Where can I put the trigger word ?
> The trigger word for Lora and Embedding is simply the name of the output model, just name it tomcruise.safetensors if you want tomcruise as trigger word.
> For your sample use a prompt calling the LoRA name or `<embedding>` that acts as a placeholder.
> LoRA: photo of man `<lora:tomcruise>`
> Embedding: photo of a `<embedding>`
