This page is a work in progress as information as the Chroma fork is tested and Chroma continues to be developed.

Until merged, please do not ask for help or support. The PR should be merged soon after the code is considered stable and bugs found are fixed.

Chroma (Chroma1.HD) is a DiT Transformer flowmatching model that is derived from Flux Schnell.  It is not just a finetune, however. CLIP has been removed and the model now uses CFG.

OneTrainer Details for Flux:
* Huggingface Link: lodestones/Chroma1-HD
* How to use: `git clone https://github.com/dxqb/OneTrainer -b chroma`
* PR: https://github.com/Nerogar/OneTrainer/pull/945
* Do not use FULL layers, as this will include the distilled_guidance_layer, which is not recommended to train. Needs lora layers update. Hardcoded for finetune not to include.
* ~~Does not currently work with DEBUG enabled (known bug)~~ Fixed
* Lora's work in Comfy/Swarm (same key structure as Flux)
* Sample Settings for OneTrainer - CFG 3, Steps 40 (Sampler is always Euler, no matter what you choose)
* Token Limit for Chroma: 512
* Training at 1024px is slow, even compared to Flux. Note: Most training for Chroma was 512px.
* Use of Dynamic Timestep Shift is not recommended (Chroma was not trained using it)


Current Tests:
* Lora works in ComfyUI (Swarm)
* Dora works in ComfyUI (Swarm)
* Lora works in SD.Next 
* Lora does not work in Forge (depends on Fork?)
* Masked prior prediction training works.
* Prodigy Plus RC2 works with Lora Training

VRAM usage:
* FP8 Model weights, batch 2, 512px, 11 to 12 GB
* 1024px, batch 2, is possible on 16GB cards (without offload) with the use of Prodigy Plus 2, factored and fused back pass but likely provides no real benefit compared to speed reduction.
* Configs made for various VRAM options - will be updated in wiki when published.

Other Notes:
* ~~FP8 Finetune "works", but likely requires more research and using various versions of fp8 for forward pass vs. backward pass. Any use of this is considered strictly research.~~ Recommended to use 8GB or 16GB templates with BF16
