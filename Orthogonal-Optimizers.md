Orthogonal optimizers are a new family of optimizers that train neural networks differently than traditional optimizers like AdamW or SGD.

### **The Simple Explanation:**
Traditional optimizers (e.g., Adam, Prodigy, SGD) look at every single number (parameter) individually. They ask, "Should this specific number go up or down?"
**Orthogonal Optimizers** look at the parameters of a layer as a whole group (a matrix). They force the update to be "balanced" across the whole layer. This prevents the model from getting obsessed with one easy pattern and ignoring other important details, often leading to better quality training in less time.

*   **Note:** Muon cannot handle 1D parameters (biases, normalization scales, embeddings, etc.). Therefore, Muon must be paired with an auxiliary optimizer (AdamW) to handle these tensors.
    OneTrainer handles all the complexity for you. You do not need to separate your layers manually; these optimizers automatically detect which layers should use Muon and which should use a standard optimizer (AdamW) when using `MuonWithAuxAdam`.

---

### Included Optimizers:

| Optimizer | Description |
|-----------|-------------|
| `MUON` | The original Muon with a basic Auxiliary AdamW |
| `MUON_ADV` | Advanced Muon implementation with Auxiliary ADAMW_ADV | 
| `ADAMUON_ADV` | Sign-based orthogonalization with adaptive second-estimation scaling |


#### Muon Optimizer
**Muon** (MomentUm Orthogonalized by Newton-Schulz) was introduced by [Keller Jordan](https://github.com/KellerJordan/Muon). It is designed specifically for the internal 2D (matrix) transformations of a neural network (e.g., Linear layers, reshaped Conv2D).

It combines the basic Muon optimizer with a basic Auxiliary Adam.


#### Advanced Variants

These are advanced variants of Muon with more improvements and settings.

| Optimizer | Description |
|-----------|-------------|
| `Muon_adv` | Advanced Muon implementation with CANS, NorMuon, Low-Rank ortho, etc. features. |
| `AdaMuon_adv` | Combines Muon's geometry with Adam's adaptive scaling and sign-based orthogonalization. The downside is that it introduces a whole new state (same memory footprint as the model). |

*   **Note:** These variants use AdamW_Adv as the auxiliary optimizer, with all its features.

---

### Configuration Options

* NOTE: [Universal Safe Features](https://github.com/Nerogar/OneTrainer/wiki/Advanced-Optimizers/#a-universal-safe-features) from adavanced optimizers page also applies here

| Feature | Description | Recommended Usage | Performance Impact | Theoretical Basis | Compatibility |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Newton-Schulz Iterations** | The "Newton-Schulz" step is the heart of Muon; it balances the update matrix. This controls how hard the optimizer tries to make the update "perfect". | **Default: 5.** Leave at 5. | Lowering it (3-4) saves a tiny bit of speed but reduces quality. Raising it (6+) is usually wasted effort. | Newton-Schulz | All |
| **Accelerated Newton-Schulz** | Enables **C**hebyshev-**A**ccelerated **N**ewton-**S**chulz (**CANS**). Instead of using static math, it calculates the optimal formula dynamically at every step. | **Default: Disabled.** If used, set Newton-Schulz Iterations to 7. | Makes the "cleaning" process much faster and more accurate. Reaches better orthogonality in fewer steps. | Chebyshev Acceleration | Advanced Variants |
| **Low-Rank Orthogonalization** | Instead of orthogonalizing the full matrix, sketches the matrix to a smaller size (`Ortho Rank`), orthogonalizes that, and projects back. | **Default: Disabled.** Use for full finetuning, disable for LoRAs/OFTs. | Significantly faster step times on very large matrices (e.g., full finetuning) and increased robustness to noise. | Matrix Sketching | Advanced Variants |
| **Simplified AdEMAMix** | Incorporates long-term momentum with an emphasis on recent gradients. Retains the same LR as without it due to Muon normalization. | **Default: Disabled.** Use it with **AdaMuon_adv** (uses sign of update, ignores magnitude). | Performs better in small batch sizes with the right tuning. Less optimizer "forgetting" with long-term momentum. | Simplified AdEMAMix | Advanced Variants |
| **RMS Rescaling** | Scales the internal updates to match AdamW. | **Default: True. Keep ON.** Allows you to use standard Learning Rates you are used to. | Enables usage of standard Learning Rates. | RMS Normalization | Advanced Variants |
| **NorMuon Variant** | Adds a "Normalization" step to the neurons to keep orthogonal updates consistent and prevent magnitude drift. | **Default: True.** Recommended for all cases of **Muon_adv** and **AdaMuon_adv**. | **Makes Muon have the same variance as Adam** (lower variance). **Massive VRAM savings for AdaMuon** (converts to scalar state). | NorMuon | Advanced Variants |

---


### Configuration Options

These settings allow you to tune the optimizer for speed, VRAM usage, or accuracy.

#### Newton-Schulz Settings (The "Cleaning" Process)
The "Newton-Schulz" step is the heart of Muon. It's the math that balances the update matrix.

*   **`Newton-Schulz Iterations`** (Default: 5)
    *   **What it does:** Controls how hard the optimizer tries to make the update "perfect".
    *   **Advice:** Leave at 5. Lowering it (3-4) saves a tiny bit of speed but reduces quality. Raising it (6+) is usually wasted effort.

*   **`Accelerated Newton-Schulz`** (Default: Disabled)
    *   **What it does:** Enables **C**hebyshev-**A**ccelerated **N**ewton-**S**chulz (**CANS**). Instead of using static math, it calculates the optimal formula dynamically at every step.
    *   **Benefit:** It makes the "cleaning" process much faster and more accurate.
    *   **Advice:** This allows the optimizer to reach better orthogonality in fewer steps. If you want to use it, you can set the Newton-Schulz Iterations to 7; this will make it maintain the same speed/matmuls as the original while being more accurate.

#### Low-Rank Orthogonalization
Standard Muon is slow on massive matrices (e.g., full finetuning) because it has to calculate on larger matrices.

*   **`Low-Rank Orthogonalization`** (Default: Disabled)
    *   **What it does:** Instead of orthogonalizing the full matrix, this method sketches the matrix to a smaller size, orthogonalizes that, and projects back.
    *   **`Ortho Rank`**: The size of the "sketch" (e.g., 128).
    *   **Benefit:** Significantly faster step times on very large matrices (e.g., full finetuning) and increased robustness to noise.
    *   **Advice:** Use for full finetuning, disable for LoRAs/OFTs.

## Momentum theories

*   **`Nesterov`** (Default: True)

*   **`Simplified AdEMAMix`** (Default: Disabled)
    *   **What it does:** I adapted Simplified AdEMAMix theory to Muon variants by incorporating long-term momentum with an emphasis on recent gradients. Unlike Adam variants, Simplified AdEMAMix in Muon retains the same LR as without it, due to the normalization of Muon.
    *   **Benefit:** Performs better in small batch sizes with the right tuning. Less optimizer "forgetting" with long-term momentum.
    *   **Advice:** Use it with AdaMuon_adv, as it uses the sign of the update and ignores the magnitude of large Simplified_AdEMAMix updates.


#### Stabilization & Scaling

*   **`rms_rescaling`** (Default: True)
    *   **What it does:** The original Muon requires very unusual Learning Rates (like x10 to x100 of Adam's LR). This setting scales the internal updates to match AdamW.
    *   **Advice:** **Keep ON.** This allows you to use standard Learning Rates that you are already used to.

*   **`NorMuon Variant`** (Default: True)
    *   **What it does:** Adds a "Normalization" step to the neurons.
    *   **Why?** Pure orthogonal updates can sometimes drift in magnitude; NorMuon keeps them consistent.
    *   **Benefit:** With a scalar state (a few KBs in size), this makes Muon have the same variance as Adam (lower variance = better).

*   **Note:** I recommend using the NorMuon Variant in all cases for Muon_adv and AdaMuon_adv; it's just a free lunch.
*   **Note:** The NorMuon Variant reduces the VRAM usage of AdaMuon as explained below (converts it to a 1-state optimizer instead of 2-states).


#### VRAM Saving Options
Muon needs to store a "Momentum Buffer" (history of past updates), which takes up VRAM.
AdaMuon needs to store a "Momentum Buffer" + "Variance Buffer" (double the cost of Muon).

*   **`Factored Optimizer`**
    *   **What it does:** Uses **Factorization** to compress the states. Instead of storing a huge matrix, it stores two tiny vectors that *describe* the matrix.
    *   **Benefit:** Massive VRAM savings (1-bit cost).
    *   **Trade-off:** Slightly less precise, but usually negligible for finetuning.

*   **`NorMuon Variant` for AdaMuon**
    *   **What it does:** For AdaMuon, it replaces AdaMuon's large state with a scalar one (potentially from a few gigabytes to a few KBs), while retaining the same performance/quality.
    *   **Benefit:** Scalar state (few KBs size) instead of full state (the same size as the model). With this, AdaMuon will have the same cost as Muon.

---

### Other notes:

- OrthoGrad is experimental for Muon variants; its effectiveness is still to be proven.
- I don't recommend touching beta2 of AdaMuon/NorMuon; 0.95 is carefully tuned for Muon and shouldn't be changed.
- Original Muon uses a simple version of RMS rescaling by default.
- Original Muon uses Nesterov momentum by default.

---

### Quick Usage Configs

#### The "I just want it to work" Config:
*   **Optimizer:** `Muon`
*   **Learning Rate:** (Same as you use for AdamW)

#### The "I have low VRAM" Config:
*   **Optimizer:** `AdaMuon_adv` (More accurate than normal Muon with the factored option (less focus on the factored magnitude, due to sign-based update)).
*   **Fused Backpass:** `True` (Saves gradients memory footprint).
*   **Factored Optimizer:** `True` (Compresses state).
*   **AuxAdam Factored Optimizer:** `True` (Compresses the AuxAdam state too).
*   **NorMuon Variant:** `True` (Converts it to a 1-state optimizer instead of 2-states).
*   **Others:** The same as you usually use or the recommended settings.

#### The "My Batch Size is Small (1-16)" Config:
*   **Optimizer:** `AdaMuon_adv` (As explained above, AdaMuon is very friendly with Simplified AdEMAMix).
*   **Simplified AdEMAMix:** `True`
*   **a Grad:** `100.0` (High responsiveness).
*   **beta1:** `0.99` to `0.9999` (Long-term momentum depending on your training length).
*   **Others:** The same as you usually use or the recommended settings.