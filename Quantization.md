# LoRa training

## Recommendations
For best accuracy, `bfloat16` or `GGUF` with a Q8 `.gguf` file is recommended. All other types are a trade-off between quality and speed, but they can be very close to the original and accurate enough.

For best speed, either `int W8A8` or `GGUF A8 int` is recommended. `int W8A8` is faster than `GGUF A8 int`, but if you use a mid-range GGUF like `Q4_K_S` of a large model, `GGUF A8 int` can be faster overall, if this reduces CPU offloading.

Some models have visible artifacts in samples using `int W8A8`. This does not seem to impact training performance**, but it can be fixed by enabling `SVDQuant`, or by using `float W8A8` instead. `float W8A8` is more accurate but slower than `int W8A8`, but `int W8A8` with `SVDQuant` is still faster than `float W8A8`.

All `A8` types are faster only if `Compile transformer blocks` is enabled. `RTX 40xx`+ is required to use one of the float `A8` types. The int `A8` types also work on `RTX 30xx`.

Use a `Quantization Layer Filter` with preset `blocks` for most models. Some models might not suffer from `full` quantization, but others do.

** statements based on limited tests / more tests required

## Data Types

### float8 (W8)
Baseline.
Similar speed to `bfloat16`, but less VRAM. Accurate enough for most models, but `Quantization Layer Filter` is still recommended.

Technical: Tensor-wise quantization of weights in float8 e4m3. Dequantized to your `Train Data Type` during training.

### nfloat4
Similar speed to `bfloat16`.
Not accurate enough for most models. Accuracy can be improved with `SVDQuant` and could be on par with other data types then, but this has not been tested because GGUF models are preferred for low-bit quantizations.

Technical: Block-wise quantization of weights. Dequantized to `Train Data Type` during training.

### float W8A8
Much faster. Less accurate in theory than float8, but tests show similar training behaviour.

Technical: Tensor-wise quantization of weights in float8 e4m3. Activations are quantized token-wise during training and Linear layer matrix multiplications are performed in float8.

`RTX40xx`+ required.

### int W8A8
Even faster than `float W8A8`. Less accurate than `float W8A8` with visible artifacts using Qwen. Artifacts can be removed using `SVDQuant` with very little performance impact (still faster than `float W8A8`). Similar training behaviour otherwise.

Technical: Tensor-wise quantization of weights in int8. Activations are quantized token-wise during training and Linear layer matrix multiplications are performed in int8.

### GGUF

Loads the quantization as-is from a GGUF file. Slower than `bfloat16` but with `Compile transformer blocks` it runs at a similar speed.
`Quantization Layer Filter` has no effect: The GGUF file decides which layers are quantized. `SVDQuant` cannot be used.

Technical: Weights quantization according to the GGUF file, dequantized to `Train Data Type` during training.


### GGUF A8 int

Loads the quantization as-is from a GGUF file. Much faster at similar accuracy.
The `Quantization Layer Filter` only affects which layers activation quantization is used, not which layers are quantized at all - this is still according to the GGUF file.

Technical: Weights quantization according to the GGUF file. Weights are re-quantized from GGUF to int8 axis-wise. Activations are also quantized axis-wise (token-wise) during training and Linear layer matrix multiplications are performed in int8.

### GGUF A8 float

Like `GGUF A8 int` but slower and worse training behaviour in some tests. Generally not recommended, but it could be useful for some models.

Technical: Weights quantization according to the GGUF file. Weights are re-quantized from GGUF to float8 e4m3 axis-wise. Activations are also quantized axis-wise(token-wise) during training and Linear layer matrix multiplications are performed in float8.


## SVDQuant

SVDQuant according to https://arxiv.org/abs/2411.05007 is used to reduce the quantization difficulty, and therefore improve the quantization quality. Can be combined with all quantized data types except GGUF. Recommended for use with `int W8A8` and Qwen, or other models and data types if you see visible artifacts in samples.

`SVDQuant` data type `bfloat16` and `Rank` 16 seems to be enough.

