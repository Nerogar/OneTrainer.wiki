Here you can find various pages for guides, info and lessons learned

# Misc Info
* For SD3 and Flux (gated models in general) training you need a read token from HuggingFace (In HF go in your [settings](https://huggingface.co/settings/tokens) and create a read token) and set it in as an environment variable named "HF_TOKEN". Other solutions exist like a [Command line instruction (Discord discussion)](https://discord.com/channels/1102003518203756564/1102013112124706827/1264266275639525376) or using a [local copy (Discord discussion)](https://discord.com/channels/1102003518203756564/1188183242747158630/1259788529320595558) of the HF folder.
* Caption tokens limit: actually, most of them are limited to 77 tokens (75 without start and end tokens) because of clip. The only exceptions are:
pixart (alpha/sigma): 120, sana: 300. May change in the future.
* [Common Mistakes Coming From Kohya](https://github.com/Nerogar/OneTrainer/wiki/Common-Mistakes-Coming-From-Kohya) If you're failing to get similar results that you could get in Kohya.
* [Validation explained by its author](https://github.com/Nerogar/OneTrainer/wiki/Validation-%E2%80%90-Explained-by-its-author)

# Diffusion Models
* [Diffusion Models Overview](https://github.com/Nerogar/OneTrainer/wiki/Diffusion-Models-Overview)
* [Info on Flux](https://github.com/Nerogar/OneTrainer/wiki/Flux)

# Guides
* [OneTrainer March 2024 Guide (WIP)](https://github.com/Nerogar/OneTrainer/wiki/OneTrainer-March-2024-Guide)
A more exhaustive guide on OneTrainer built as a checklist.
* [Run One trainer on Runpod](https://github.com/Nerogar/OneTrainer/wiki/Run-One-trainer-in-Runpod), How to run OT on Runpod with CLI, still relevant but consider the [Cloud Training](https://github.com/Nerogar/OneTrainer/wiki/Cloud-Training) instead. Running on Runpod or any remote Linux server is now a built-in feature and offers many advantages.

# Other tools - Helpful Links
[Other Tools - Helpful Links](https://github.com/Nerogar/OneTrainer/wiki/Other-Tools-%E2%80%90-Helpful-Links)

# Lessons Learned
* [Frequently Asked Questions](https://github.com/Nerogar/OneTrainer/wiki/F.A.Q.)
* [Lessons Learnt and Tutorials](https://github.com/Nerogar/OneTrainer/wiki/Lessons-Learnt-and-Tutorials)