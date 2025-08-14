# Generative Image Restoration with Stable Diffusion Inpainting

This project leverages **Stable Diffusion 2.0**, a state-of-the-art generative AI framework, to perform **image inpainting** on a custom dataset of paintings.  
The objective is to restore or creatively fill in the **central one-third region** of each image while preserving the rest of the artwork’s details and style.  
Such a method can be applied to **art restoration, photo editing, and creative content generation**.

## 🛠 Proposed Method

### Preprocessing
- All paintings are resized to **512×512 pixels** and normalized.
- A circular mask is created to cover the **central 1/3** region of the image, which is the target area for inpainting.

### Noise Injection
- Pure Gaussian noise is injected into the masked region.
- The surrounding parts of the image remain untouched to help the model learn to regenerate realistic content inside the masked area.

### Fine-Tuning with Stable Diffusion
- **Base Model:** `StableDiffusionInpaintPipeline`
- **Trainable Modules:** UNet and VAE (full model weights updated)
- **Inputs:** Image + Mask + Prompt
- **Inpainting Process:** Model predicts the masked region using surrounding context.
- **Loss Function:** MSE between predicted and original image.
- **Optimization:** Backpropagation + AdamW optimizer.

### Testing and Visualization
- The fine-tuned model is evaluated on unseen test images.
- The generated inpainted center is blended with the preserved outer region to form the final output.
- Side-by-side visualizations compare the **original**, **noisy**, and **restored** images.


## 📌 Applications
- Art restoration
- Damaged image repair
- Creative image editing
- Context-aware image generation


**Author:** Hrushika Reddy  
📧 [hrushikareddy@gmail.com]  

