WIP
# First Things First

![image](https://github.com/Nerogar/OneTrainer/assets/132208482/0b40c78e-7ad3-4c9c-988a-0efee36f30da)

There are two important notes about the optimizers.
* You can press the three dots (...) to open the settings for that optimizer.
* The default settings are the optimizer defaults, and are likely not the best for training diffusion models.

### The standard optimizers:
* Adagrad (8 bit version available) - Adaptive Gradient Algorithm
* ADAM (8 bit version available) - Adaptive Moment Estimation
* ADAMW (8 bit version available) - Adaptive Moment Estimation with weight decay
* LAMB (8 bit version available) -  Layer-wise Adaptive Moments optimizer for Batch training
* LARS (8 bit version available) - Layer-wise Adaptive Rate Scaling
* LION (8 bit version available) - Linear Integration Of Neurons
* RMSPROP (8 bit version available) - Root Mean Square Propagation
* SGD (8 bit version available) - Stochastic Gradient Descent

_**Note: The 8 bit versions save VRAM by using 8-bit quantization. There is a quality trade off for doing this.**_

### The DAdapt optimizers 
(Distributed Adaptive Decay Adaptation with Parametrized Timestep). 
These optimizers are adaptive versions of standard optimizers
* DADAPT_ADA_GRAD
* DADAPT_ADAM
* DADAPT_ADAN
* DADAPT_LION
* DADATP_SGD

### The Unique Adaptive Optimizer
* Prodigy - A special optimizer. While pure ADAM or ADAMW can provide better results, Prodigy is a good starting point if you have no idea what learning rate to use or number of steps are needed.  Prodigy is VRAM intensive and is likely only valid for LoRA training unless you have massive amounts of VRAM. Prodigy is ADAMW under the hood.  Prodigy can be used with Tensorboard to see what learning rate Prodigy stabilizes at for use in AdamW.

### The Special 
* Adafactor - Adafactor can be used as a low memory ADAMW with a constant (or other) scheduler or as an adaptive optimizer with the Adafactor scheduler. 

### The Options
| Optimizer | LR Decay | Weight Decay | Initial Accumulator Value | EPS | Optim Bits | Min 8 bit size | Percentile Clipping | Block Wise |
| ------------- | ------------- | ------------- | ------------- |------------- |------------- |------------- |------------- |------------- |
| Adagrad | Content Cell  |
| Adagrad 8bit | Content Cell  |