Here you can find various pages for guides, info and lessons learned

# Misc Info
* For SD3 and Flux (gated models in general) training you need a read token from HuggingFace (In HF go in your [settings](https://huggingface.co/settings/tokens) and create a read token) and set it in as an environment variable named "HF_TOKEN". Other solutions exist like a [Command line instruction (Discord discussion)](https://discord.com/channels/1102003518203756564/1102013112124706827/1264266275639525376) or using a [local copy (Discord discussion)](https://discord.com/channels/1102003518203756564/1188183242747158630/1259788529320595558) of the HF folder.
* Caption tokens limit: actually, most of them are limited to 77 tokens (75 without start and end tokens) because of clip. The only exceptions are:
pixart (alpha/sigma): 120, sana: 300. May change in the future.
* [Common Mistakes Coming From Kohya](https://github.com/Nerogar/OneTrainer/wiki/Common-Mistakes-Coming-From-Kohya) If you're failing to get similar results that you could get in Kohya.
* [Validation explained by its author](https://github.com/Nerogar/OneTrainer/wiki/How-Validation-works)

# Model Support
* [Overview](https://github.com/Nerogar/OneTrainer/wiki/Model-Support-Overview)
* [Diffusion Models](https://github.com/Nerogar/OneTrainer/wiki/Diffusion-Models-Overview)
* [Flux.1-Dev](https://github.com/Nerogar/OneTrainer/wiki/Flux)
* [Chroma](https://github.com/Nerogar/OneTrainer/wiki/Chroma)

# Guides
* [OneTrainer March 2024 Guide](https://github.com/Nerogar/OneTrainer/wiki/OneTrainer-March-2024-Guide)
A more exhaustive guide on OneTrainer built as a checklist. Now outdated but still relevant in some points.
* [Cloud Training](https://github.com/Nerogar/OneTrainer/wiki/Cloud-Training) The OT native and supported way of running on Runpod or any remote Linux server to train.
* [Manually setup OneTrainer in Runpod](https://github.com/Nerogar/OneTrainer/wiki/Manually-setup-OneTrainer-in-Runpod) Outdated since we now natively support it in the UI, but still an option.

# Other tools - Helpful Links
[Other Tools - Helpful Links](https://github.com/Nerogar/OneTrainer/wiki/Other-Tools-%E2%80%90-Helpful-Links)

# Lessons Learned
* [Frequently Asked Questions](https://github.com/Nerogar/OneTrainer/wiki/F.A.Q.)
* [Lessons Learnt and Tutorials](https://github.com/Nerogar/OneTrainer/wiki/Lessons-Learnt-and-Tutorials)