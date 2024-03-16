WIP
# First Things First

![image](https://github.com/Nerogar/OneTrainer/assets/132208482/0b40c78e-7ad3-4c9c-988a-0efee36f30da)

There are two important notes about the optimizers.
* You can press the three dots (...) to open the settings for that optimizer.
* The default settings are the optimizer defaults, and are likely not the best for training diffusion models.

***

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

### The DAdapt Family of Optimizers 
(Distributed Adaptive Decay Adaptation with Parametrized Timestep). 
These optimizers are adaptive versions of standard optimizers
* DADAPT_ADA_GRAD
* DADAPT_ADAM
* DADAPT_ADAN
* DADAPT_LION
* DADATP_SGD

### The Unique Adaptive Optimizer
* Prodigy - A special optimizer and a favorite. While pure ADAM or ADAMW can provide better results, Prodigy is a good starting point if you have no idea what learning rate to use or number of steps are needed.  Prodigy is VRAM intensive (especially for 1024x models) and is likely only able to be used for LoRA or Embeddings training unless you have massive amounts of VRAM. Prodigy is ADAMW under the hood.  Tensorboard can be used to see what learning rate Prodigy stabilizes at for use in AdamW or AdamW 8bit.

### The Special 
* Adafactor - Adafactor can be used as a low memory ADAMW with a constant (or other) scheduler or as an adaptive optimizer with the Adafactor scheduler. 


***


### Prodigy Specific Settings Details

### Adafactor Specific Settings Details

### ADAM(W) Specific Settings Details

***

### All The Options
* adam_w_mode: Whether to use weight decay correction for Adam optimizer. type: boolean
* alpha: Smoothing parameter for RMSprop and others. type: float
* amsgrad: Whether to use the AMSGrad variant for Adam. type: bool
* beta1: optimizer_momentum term. type: float
* beta2: Coefficients for computing running averages of gradient. type: float
* beta3: Coefficient for computing the Prodigy stepsize. type: float
* bias_correction: Whether to use bias correction in optimization algorithms like Adam. type: bool
* block_wise: Whether to perform block-wise model update. type: bool
* capturable: Whether some property of the optimizer can be captured. type: bool
* centered: Whether to center the gradient before scaling. Great for stabilizing the training process. type: bool
* clip_threshold: Clipping value for gradients. type: float
* Initial D: Initial D estimate for D-adaptation. type: float
* D Coefficient: Coefficient in the expression for the estimate of d. type: float
* Dampening: Dampening for optimizer_momentum. type: float
* Decay Rate: Rate of decay for moment estimation. type: float
* Decouple: Use AdamW style optimizer_decoupled weight decay. type: bool
* Differentiable: Whether the optimization function is optimizer_differentiable. type: bool
* EPS: A small value to prevent division by zero. type: float
* EPS 2: A small value to prevent division by zero. type: float
* ForEach: 'Whether to use a foreach implementation if available. This implementation is usually faster. type: bool
* FSDP in Use: Flag for using sharded parameters. type: bool
* Fused: Whether to use a fused implementation if available. This implementation is usually faster and requires less memory. type: bool
* Growth Rate: Limit for D estimate growth rate. type: float
* Initial Accumulator Value: Initial value for Adagrad optimizer. type: float
* Is Paged: Whether the optimizer's internal state should be paged to CPU. type: bool
            'log_every': {'title': 'Log Every', 'tooltip': 'Intervals at which logging should occur.', 'type': 'int'},
            'lr_decay': {'title': 'LR Decay', 'tooltip': 'Rate at which learning rate decreases.', 'type': 'float'},
            'max_unorm': {'title': 'Max Unorm', 'tooltip': 'Maximum value for gradient clipping by norms.', 'type': 'float'},
            'maximize': {'title': 'Maximize', 'tooltip': 'Whether to optimizer_maximize the optimization function.', 'type': 'bool'},
            'min_8bit_size': {'title': 'Min 8bit Size', 'tooltip': 'Minimum tensor size for 8-bit quantization.', 'type': 'int'},
            'momentum': {'title': 'optimizer_momentum', 'tooltip': 'Factor to accelerate SGD in relevant direction.', 'type': 'float'},
            'nesterov': {'title': 'Nesterov', 'tooltip': 'Whether to enable Nesterov optimizer_momentum.', 'type': 'bool'},
            'no_prox': {'title': 'No Prox', 'tooltip': 'Whether to use proximity updates or not.', 'type': 'bool'},
            'optim_bits': {'title': 'Optim Bits', 'tooltip': 'Number of bits used for optimization.', 'type': 'int'},
            'percentile_clipping': {'title': 'Percentile Clipping', 'tooltip': 'Gradient clipping based on percentile values.', 'type': 'float'},
            'relative_step': {'title': 'Relative Step', 'tooltip': 'Whether to use a relative step size.', 'type': 'bool'},
            'safeguard_warmup': {'title': 'Safeguard Warmup', 'tooltip': 'Avoid issues during warm-up stage.', 'type': 'bool'},
            'scale_parameter': {'title': 'Scale Parameter', 'tooltip': 'Whether to scale the parameter or not.', 'type': 'bool'},
            'stochastic_rounding': {'title': 'Stochastic Rounding', 'tooltip': 'Stochastic rounding for weight updates. Improves quality when using bfloat16 weights.', 'type': 'bool'},
            'use_bias_correction': {'title': 'Bias Correction', 'tooltip': 'Turn on Adam\'s bias correction.', 'type': 'bool'},
            'use_triton': {'title': 'Use Triton', 'tooltip': 'Whether Triton optimization should be used.', 'type': 'bool'},
            'warmup_init': {'title': 'Warmup Initialization', 'tooltip': 'Whether to warm-up the optimizer initialization.', 'type': 'bool'},
            'weight_decay': {'title': 'Weight Decay', 'tooltip': 'Regularization to prevent overfitting.', 'type': 'float'},