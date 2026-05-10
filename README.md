# Awesome Diffusion Model Papers

In this page, I provide a curated list of influential papers on diffusion models and their applications in image synthesis, video generation, 3D content creation, and beyond. Diffusion models have become the dominant paradigm for generative AI since 2022, powering systems like Stable Diffusion, DALL·E, and Sora. If there is a paper missing here, please open an issue or submit a pull request, and I would be happy to include it in this list.

# Background

Diffusion models generate data by learning to reverse a gradual noising process. Starting from pure noise, they iteratively denoise to produce high-quality samples. Since the seminal DDPM paper in 2020, diffusion models have surpassed GANs in image quality and diversity, and have been extended to video, 3D, audio, and scientific domains. The field continues to evolve rapidly with innovations in architecture, sampling efficiency, and controllability.

# Table of Contents
[1. Foundational Diffusion Models](#foundational)
[2. Text-to-Image Generation](#text2img)
[3. Architecture Innovations](#architecture)
[4. Sampling Acceleration & Distillation](#acceleration)
[5. Controllable Generation](#controllable)
[6. Personalization & Customization](#personalization)
[7. Image Editing](#editing)
[8. Video Generation](#video)
[9. 3D Generation](#3d)
[10. Diffusion Model Surveys](#surveys)

---

### 1. Foundational Diffusion Models <a name="foundational"></a>
* [Denoising Diffusion Probabilistic Models (DDPM)](https://arxiv.org/abs/2006.11239) (NeurIPS, 2020)
* [Score-based generative modeling through stochastic differential equations](https://arxiv.org/abs/2011.13456) (ICLR, 2021)
* [Denoising Diffusion Implicit Models (DDIM)](https://arxiv.org/abs/2010.02502) (ICLR, 2021)
* [Improved Denoising Diffusion Probabilistic Models](https://arxiv.org/abs/2102.09672) (ICML, 2021)
* [Diffusion Models Beat GANs on Image Synthesis](https://arxiv.org/abs/2105.05233) (NeurIPS, 2021)
* [Classifier-free diffusion guidance](https://arxiv.org/abs/2207.12598) (NeurIPS Workshop, 2022)

### 2. Text-to-Image Generation <a name="text2img"></a>
* [High-resolution image synthesis with latent diffusion models (Stable Diffusion)](https://arxiv.org/abs/2112.10752) (CVPR, 2022)
* [Hierarchical text-conditional image generation with CLIP latents (DALL·E 2)](https://arxiv.org/abs/2204.06125) (arXiv, 2022)
* [Photorealistic text-to-image diffusion models with deep language understanding (Imagen)](https://arxiv.org/abs/2205.11487) (NeurIPS, 2022)
* [SDXL: Improving latent diffusion models for high-resolution image synthesis](https://arxiv.org/abs/2307.01952) (ICLR, 2024)
* [Improving image generation with better captions (DALL·E 3)](https://arxiv.org/abs/2401.11950) (arXiv, 2024)
* [eDiff-I: Text-to-image diffusion models with an ensemble of expert denoisers](https://arxiv.org/abs/2211.01324) (arXiv, 2022)

### 3. Architecture Innovations <a name="architecture"></a>
* [Scalable Diffusion Models with Transformers (DiT)](https://arxiv.org/abs/2212.09748) (ICCV, 2023)
* [All are worth words: A ViT backbone for diffusion models (U-ViT)](https://arxiv.org/abs/2209.12152) (CVPR, 2023)
* [Scaling rectified flow transformers for high-resolution image synthesis (SD3)](https://arxiv.org/abs/2403.03206) (ICML, 2024)
* [Scalable Interpolant Transformers (SiT)](https://arxiv.org/abs/2401.08740) (arXiv, 2024)
* [Flow Matching for Generative Modeling](https://arxiv.org/abs/2210.02747) (ICLR, 2023)

### 4. Sampling Acceleration & Distillation <a name="acceleration"></a>
* [Consistency Models](https://arxiv.org/abs/2303.01469) (ICML, 2023)
* [Latent Consistency Models: Synthesizing high-resolution images with few-step inference](https://arxiv.org/abs/2310.04378) (arXiv, 2023)
* [Progressive Distillation for Fast Sampling of Diffusion Models](https://arxiv.org/abs/2202.00512) (ICLR, 2022)
* [DPM-Solver: A fast ODE solver for diffusion probabilistic model sampling](https://arxiv.org/abs/2206.00927) (NeurIPS, 2022)
* [Adversarial Diffusion Distillation (SDXL Turbo)](https://arxiv.org/abs/2311.17042) (arXiv, 2023)

### 5. Controllable Generation <a name="controllable"></a>
* [Adding conditional control to text-to-image diffusion models (ControlNet)](https://arxiv.org/abs/2302.05543) (ICCV, 2023)
* [IP-Adapter: Text compatible image prompt adapter for text-to-image diffusion models](https://arxiv.org/abs/2308.06721) (arXiv, 2023)
* [T2I-Adapter: Learning adapters to dig out more controllable ability for text-to-image diffusion models](https://arxiv.org/abs/2302.08453) (AAAI, 2024)
* [GLIGEN: Open-set grounded text-to-image generation](https://arxiv.org/abs/2301.07093) (CVPR, 2023)

### 6. Personalization & Customization <a name="personalization"></a>
* [DreamBooth: Fine tuning text-to-image diffusion models for subject-driven generation](https://arxiv.org/abs/2208.12242) (CVPR, 2023)
* [An image is worth one word: Personalizing text-to-image generation using textual inversion](https://arxiv.org/abs/2208.01618) (ICLR, 2023)
* [Multi-concept customization of text-to-image diffusion (Custom Diffusion)](https://arxiv.org/abs/2212.04488) (CVPR, 2023)
* [Subject-driven text-to-image generation via apprenticeship learning (SuTI)](https://arxiv.org/abs/2304.00186) (arXiv, 2023)

### 7. Image Editing <a name="editing"></a>
* [InstructPix2Pix: Learning to follow image editing instructions](https://arxiv.org/abs/2211.09800) (CVPR, 2023)
* [Prompt-to-Prompt image editing with cross attention control](https://arxiv.org/abs/2208.01626) (ICLR, 2023)
* [SDEdit: Guided image synthesis and editing with stochastic differential equations](https://arxiv.org/abs/2108.01073) (ICLR, 2022)
* [Imagic: Text-based real image editing with diffusion models](https://arxiv.org/abs/2210.09276) (CVPR, 2023)
* [Null-text inversion for editing real images using guided diffusion models](https://arxiv.org/abs/2211.09794) (CVPR, 2023)

### 8. Video Generation <a name="video"></a>
* [Stable Video Diffusion: Scaling latent video diffusion models to large datasets](https://arxiv.org/abs/2311.15127) (arXiv, 2023)
* [Make-A-Video: Text-to-video generation without text-video data](https://arxiv.org/abs/2209.14792) (ICLR, 2023)
* [Imagen Video: High definition video generation with diffusion models](https://arxiv.org/abs/2210.02303) (arXiv, 2022)
* [Video generation models as world simulators (Sora)](https://openai.com/index/video-generation-models-as-world-simulators/) (OpenAI, 2024)
* [Align your Latents: High-resolution video synthesis with latent diffusion models](https://arxiv.org/abs/2304.08818) (CVPR, 2023)

### 9. 3D Generation <a name="3d"></a>
* [DreamFusion: Text-to-3D using 2D diffusion](https://arxiv.org/abs/2209.14988) (ICLR, 2023)
* [Magic3D: High-resolution text-to-3D content creation](https://arxiv.org/abs/2211.10440) (CVPR, 2023)
* [Point-E: A system for generating 3D point clouds from complex prompts](https://arxiv.org/abs/2212.08751) (arXiv, 2022)
* [Score Jacobian Chaining: Lifting pretrained 2D diffusion models for 3D generation](https://arxiv.org/abs/2212.00774) (CVPR, 2023)
* [Zero-1-to-3: Zero-shot one image to 3D object](https://arxiv.org/abs/2303.11328) (ICCV, 2023)

### 10. Diffusion Model Surveys <a name="surveys"></a>
* [Denoising diffusion models: A generative learning big bang](https://arxiv.org/abs/2209.00796) (arXiv, 2022)
* [Diffusion models: A comprehensive survey of methods and applications](https://arxiv.org/abs/2209.00796) (ACM CSUR, 2024)
* [Text-to-image diffusion models in generative AI: A survey](https://arxiv.org/abs/2303.07909) (arXiv, 2023)
