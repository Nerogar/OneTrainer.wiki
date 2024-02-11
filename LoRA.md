This tab is only visible if you are making a LoRA

There are a few options on this page.
![image](https://github.com/Nerogar/OneTrainer/assets/132208482/6f9d719e-4d81-440e-9845-a9fa0c4bf638)


LoRA base model (default: Blank): This allows you to load a LoRA to continue working in it. Alternatively, a backup folder can be used, but be warned that when loading a backup folder you are more limited in what can be done.

LoRA rank (default: 16): This is the value that determines the number of layers your LoRA will have.  The more layers, the more VRAM you will need but the more data can be stored.

LoRA alpha (default: 1.0): A tunable hyperparamater for most (read AdamW) schedulers.  The alpha value divided by the rank will be multiplied by your learning rate.  Prodigy expects the alpha to equal the rank.  Dadapt may adjust, but normally the alpha is equal to the rank for these optimizers as well.

LoRA weight data type (default: float32): What precision is used when loading the LoRA into memory that is listed in the LoRA base model option.