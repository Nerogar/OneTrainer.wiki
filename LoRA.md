## LoRA
This tab is only visible if you set the mode to LoRA (top right dropdown)

There are a few options on this tab.

<img width="523" height="333" alt="image" src="https://github.com/user-attachments/assets/eddcc226-fa23-4fba-90a6-8151f24aaa58" />

* Type (default: `LoRA`): Which form of PEFT you want to use. Your options are LoRA (conventional) and LoHa (introduced by the Lycoris project) and OFTv2 (orthogonal finetuning).

* LoRA base model (default: `Blank`): Existing model to start off from (aka Resume). Alternatively, a backup folder can be used

* LoRA rank (default: `16`): Number of layers your LoRA will have.  The more layers, the more VRAM you will need but the more expressive it will be (also overfits faster.

* LoRA alpha (default: `1.0`): A tunable hyperparameter.  The alpha value divided by the rank will be multiplied by your learning rate. For example the defaults will provide a .0625 multiplier (1/16) to your learning rate.  Adaptive optimizers (dAdapt, Prodigy) will, as the name suggests, adapt to your alpha value.

* Decompose Weights (default: `off`): Only valid with LoRA. Perform magnitude/direction weight decomposition. This is often known as **DoRA** and can result in much better learning and faster convergence than traditional techniques. If you do select this option, you must vastly reduce your dropout probability to as much as 1/10th what you would set for regular LoRA.

* Dropout probability (default - 0.0): A technique to help with overfitting by randomly ignoring a percentage of the training nodes at each training step. One guide (the one linked below) recommends values between .1 and .5.  Check that guide if you want to learn more.

* LoRA weight data type (default: `float32`): What precision is used when loading the LoRA into memory. You should almost never change this

* Bundle Embeddings (default: on): If you train additional embeddings, this will bundle them into the LoRA file. This option is only supported in Automatic1111 and SD.Next; ComfyUI does not read these.


### Lora Alpha Values
We strongly recommend leaving it at 1. There are other views such as half of rank or squareroot of rank.

## OFTv2
OFTv2 (Orthogonal Fine Tuning) is way to try to solve some of the challenges a Lora creates, namely overfitting and loss of original model knowledge.

Take the following as rules of thumb

* Start with a blocksize of 32, increase if you need more expressive power for complex or multi-concept training. Anywhere from 32 to 512.
* For dropout, without DoRA: `0.01` to `0.05`. With DoRA: max `0.01`.
* For shorter runs less than multiple thousands of steps leave spectral norm clipping disabled (blank). For longer start with 0.95
* We strongly recommend enabling Scaled OFT. Without it, the behavior is unpredictable, and higher block sizes require smaller LR.
*  AdamW or ADOPT are the best optimizers for OFT. Matrix-wise optimizers like Muon or SinkSGD are highly not recommended and do not work well with OFT.

In order to use the OFTv2 safetensor output from OneTrainer in ComfyUI, you need to use a custom node to patch ComfyUI until it has native support. The custom node can be found [here](https://github.com/Koratahiu/ComfyUI-OFTv2).

Info about OFT and OFTv2
* [OFT](https://github.com/zqiu24/oft)
* [OFTv2](https://github.com/huggingface/peft/pull/2575#issue-3128673603)
* [OneTrainer PR](https://github.com/Nerogar/OneTrainer/pull/1073)