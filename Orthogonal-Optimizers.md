Orthogonal optimizers are a new family of optimizers that train neural networks differently than traditional optimizers like AdamW or SGD.

### **The Simple Explanation:**
Traditional optimizers (e.g., Adam, Prodigy, SGD) look at every single number (parameter) individually. They ask, "Should this specific number go up or down?"
**Orthogonal Optimizers** look at the parameters of a layer as a whole group (a matrix). They force the update to be "balanced" across the whole layer. This prevents the model from getting obsessed with one easy pattern and ignoring other important details, often leading to better quality training in less time.

*   **Note:** $\mathbf{Muon}$ cannot handle 1D parameters (biases, normalization scales, embeddings, etc.). Therefore, $\mathbf{Muon}$ must be paired with an auxiliary optimizer (AdamW) to handle these tensors.
    OneTrainer handles all the complexity for you. You do not need to separate your layers manually; these optimizers automatically detect which layers should use $\mathbf{Muon}$ and which should use a standard optimizer (AdamW) when using `MuonWithAuxAdam`.

---

### Included Optimizers:

| Optimizer | Description |
|-----------|-------------|
| `MUON` | The original $\mathbf{Muon}$ with a basic Auxiliary AdamW |
| `MUON_ADV` | Advanced $\mathbf{Muon}$ implementation with Auxiliary ADAMW_ADV | 
| `ADAMUON_ADV` | Sign-based orthogonalization with adaptive second-estimation scaling |


#### $\mathbf{Muon}$ Optimizer
**$\mathbf{Muon}$** (MomentUm Orthogonalized by Newton-Schulz) was introduced by [Keller Jordan](https://github.com/KellerJordan/$\mathbf{Muon}$). It is designed specifically for the internal 2D (matrix) transformations of a neural network (e.g., Linear layers, reshaped Conv2D).

It combines the basic $\mathbf{Muon}$ optimizer with a basic Auxiliary Adam.


#### Advanced Variants

These are advanced variants of $\mathbf{Muon}$ with more improvements and settings.

| Optimizer | Description |
|-----------|-------------|
| `Muon_adv` | Advanced $\mathbf{Muon}$ implementation with CANS, NorMuon, Low-Rank ortho, etc. features. |
| `AdaMuon_adv` | Combines $\mathbf{Muon}$'s geometry with Adam's adaptive scaling and sign-based orthogonalization. The downside is that it introduces a whole new state (same memory footprint as the model). |

*   **Note:** These variants use AdamW_Adv as the auxiliary optimizer, with all its features.

---

### Configuration Options

* NOTE: [Universal Safe Features](https://github.com/Nerogar/OneTrainer/wiki/Advanced-Optimizers/#a-universal-safe-features) from adavanced optimizers page also applies here

| Feature | Description | Recommended Usage | Performance Impact | Theoretical Basis | Compatibility |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Newton-Schulz Iterations** | The "Newton-Schulz" step is the heart of $\mathbf{Muon}$; it balances the update matrix. This controls how hard the optimizer tries to make the update "perfect". | **Default: 5.** Leave at 5. | Lowering it (3-4) saves a tiny bit of speed but reduces quality. Raising it (6+) is usually wasted effort. | [Newton-Schulz](https://kellerjordan.github.io/posts/muon/) | All |
| **Accelerated Newton-Schulz** | Enables **C**hebyshev-**A**ccelerated **N**ewton-**S**chulz (**CANS**). Instead of using static math, it calculates the optimal formula dynamically at every step. | **Default: Disabled.** If used, set Newton-Schulz Iterations to 7 (7 in CANS $\approx$ 5 when disabled). | Makes the "cleaning" process much faster and more accurate. Reaches better orthogonality in fewer steps. | [Chebyshev Acceleration](https://arxiv.org/abs/2506.10935) | Advanced Variants |
| **Low-Rank Orthogonalization** | Instead of orthogonalizing the full matrix, sketches the matrix to a smaller size (`Ortho Rank`), orthogonalizes that, and projects back. | **Default: Disabled.** Use for full finetuning, disable for LoRAs/OFTs. | Significantly faster step times on very large matrices (e.g., full finetuning) and increased robustness to noise. | [Matrix Sketching](https://arxiv.org/abs/2509.11983) | Advanced Variants |
| **Nesterov Momentum** | Applies Nesterov's "lookahead" property. It mixes the momentum with the raw gradient for improved training. | **Default: True.** Keep enabled. | Improves convergence speed and stability. | [Nesterov Acceleration](http://www.cs.toronto.edu/~hinton/absps/momentum.pdf) | All.  <br>• Original $\mathbf{Muon}$ use it by default. <br>• Disabled if `Simplified AdEMAMix` is active. |
| **Simplified AdEMAMix** | Incorporates long-term momentum with an emphasis on recent gradients. Retains the same LR as without it due to $\mathbf{Muon}$ normalization. | **Default: Disabled.** Use it with **AdaMuon_adv** (uses sign of update, ignores magnitude). | Performs better in small batch sizes with the right tuning. Less optimizer "forgetting" with long-term momentum. | [Simplified AdEMAMix](https://arxiv.org/abs/2502.02431) | Advanced Variants |
| **RMS Rescaling** | Scales the internal updates to match AdamW. | **Default: True. Keep ON.** Allows you to use standard Learning Rates you are used to. | Enables usage of standard Learning Rates. | [RMS Normalization](https://arxiv.org/abs/2502.16982) | Advanced Variants |
| **NorMuon Variant** | Adds a "Normalization" step to the neurons to keep orthogonal updates consistent and prevent magnitude drift. | **Default: True.** Recommended for all cases of **Muon_adv** and **AdaMuon_adv**. | **Makes $\mathbf{Muon}$ have the same variance as Adam** (lower variance). **Massive VRAM savings for AdaMuon** (converts to scalar state). | [NorMuon](https://arxiv.org/abs/2510.05491) | Advanced Variants |

---

### $\mathbf{Muon}$ and Optimal Batch Size

According to a **[recent paper](https://arxiv.org/abs/2507.01598)**, $\mathbf{Muon}$ shows a **decrease in the optimal batch size** by **increasing $\beta_1$** (the lifespan of momentum).

![image](https://github.com/user-attachments/assets/f30dec98-e36a-4356-a11d-f5f02486c31a)


This means you need a **higher $\beta_1$** when your **batch size is smaller** and your **dataset is larger**.

For a rough example: if you have a batch size of **1** and **800 images** (with $\text{repeat}=1$), then it's beneficial to have a $\beta_1$ of around **0.999**, as the momentum will effectively **cover your dataset** (roughly a 1000-step memory). You could even increase it further to cover **2-4 epochs**, but finding the optimal $\beta_1$ requires experimentation. These are approximate values intended to give an idea of how to tune the parameter.

#### 📉 The Downside of $\beta_1$ and **Approx MARS-M**

The main downside of tuning $\beta_1$ is the **inherent trade-off** it creates:

* **Low $\beta_1$** (e.g., 0.95) $\rightarrow$ **High Responsiveness** (quick adaptation to recent gradients).
* **High $\beta_1$** (e.g., 0.999) $\rightarrow$ **High Smoothing** (effective reduction of gradient noise, or longer memory).

Optimally small batch sizes (e.g., $\mathbf{<512}$) require both **responsiveness** (to adapt to the limited information) and **smoothing** (to mitigate the higher relative noise from the small sample size) to work well.

* **NOTE:** This trade-off is the core idea addressed by **Simplified AdEMAMix**, which mixes the **long-term momentum** (for noise smoothing) with the **raw current gradients** (for responsiveness).

**`Approx MARS-M`** is designed to balance and combine these two desirable characteristics. It achieves this by modifying the momentum update: it effectively incorporates the **difference between the current gradient step and the previous gradient step** into the momentum. This mechanism makes the momentum **reactive** to sudden changes in the gradient landscape while simultaneously **retaining its long-term memory**. 

**Trade-off:** The main downside is that **`Approx MARS-M`** requires additional state to store the previous step's gradient. However, this is negligible for LoRA training or if spare VRAM is available for full fine-tuning.


---

### $\mathbf{Muon}$ and Weight Decay (Regularization)

$\mathbf{Muon}$ is fast to train; however, **without weight decay or regularization, it might overfit**, fail to reach the optimal result, or **achieve poor generalization**. Therefore, you should consider one of the following:

* **Use weight decay**, with typical values ranging from $0.01$ to $0.5$.
* **Use OrthoGrad instead**. OrthoGrad introduces some overhead but achieves the same benefits of weight decay **without the need for tuning** (you just turn it on).

---

### Quick Usage Configs

#### The "I just want it to work" Config:
*   **Optimizer:** Default `Muon_adv`
*   **Learning Rate:** (Same as you use for AdamW)
* ⚠️ NOTE: You can use the original $\mathbf{Muon}$, but it lacks the RMS rescaling option, leading to a different LR than you’d typically use for AdamW, this results in roughly 10× higher LR and 10× smaller weight decay.

#### The "I have low VRAM" Config:
*   **Optimizer:** `AdaMuon_adv` (More accurate than normal $\mathbf{Muon}$ with the factored option (less focus on the factored magnitude, due to sign-based update)).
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