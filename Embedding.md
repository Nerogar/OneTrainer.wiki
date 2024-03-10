This tab appears only for training Embeddings.

![image](https://github.com/Nerogar/OneTrainer/assets/132208482/e8d9250e-0bcb-4c3c-bb5a-f5cc6a0f10e1)


* Base embedding (default - blank): fill it only if you want to train more to an existing embedding, leave it empty for a new embedding.
* Token Count (default - 1): The number of tokens to use for your embedding. The size of a token changes per model. 2 can be ok for simple embeddings, more tokens can help for more complex prompts (6 to 10 for example).
* Initial embedding text (default - * ): The initial embedding text used when creating a new embedding. Keep this short, either as '*' or 'a man' or 'a woman' for example to help the model understand what you are training.
* Embedding Weight Data Type (default - float32): What the embedding will be loaded into memory as.  As embeddings are small, there is little reason to move to bfloat16, but it is an option.
