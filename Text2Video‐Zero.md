[![text2video-zero](https://github.com/Woolverine94/biniou/assets/146110286/2763c53a-b4dc-452f-8d98-c5bd710800a9)](https://github.com/Woolverine94/biniou/assets/146110286/2763c53a-b4dc-452f-8d98-c5bd710800a9)

## Informations
  * **Module :** Text2Video-Zero
  * **Function :** Generate video from a prompt and a negative prompt using [Text2Video-Zero](https://github.com/Picsart-AI-Research/Text2Video-Zero) with [Stable Diffusion](https://stability.ai/stablediffusion) Models
  * **Input(s) :** Prompt, negative prompt
  * **Output(s) :** Video
  * **HF model page :** 
    - [SG161222/Realistic_Vision_V3.0_VAE](https://huggingface.co/SG161222/Realistic_Vision_V3.0_VAE)
    - [RunDiffusion/Juggernaut-XL-Lightning](https://huggingface.co/RunDiffusion/Juggernaut-XL-Lightning)
    - [Fluently-XL-v3-Lightning](https://huggingface.co/fluently/Fluently-XL-v3-Lightning)
    - [fluently/Fluently-XL-v4](https://huggingface.co/fluently/Fluently-XL-v4)
    - [recoilme/ColorfulXL-Lightning](https://huggingface.co/recoilme/ColorfulXL-Lightning)
    - [playgroundai/playground-v2-512px-base](https://huggingface.co/playgroundai/playground-v2-512px-base)
    - [playgroundai/playground-v2-1024px-aesthetic](https://huggingface.co/playgroundai/playground-v2-1024px-aesthetic)
    - [stabilityai/sdxl-turbo](https://huggingface.co/stabilityai/sdxl-turbo)
    - [SG161222/RealVisXL_V4.0_Lightning](https://huggingface.co/SG161222/RealVisXL_V4.0_Lightning)
    - [cagliostrolab/animagine-xl-3.1](https://huggingface.co/cagliostrolab/animagine-xl-3.1)
    - [aipicasso/emi-2](https://huggingface.co/aipicasso/emi-2)
    - [dataautogpt3/OpenDalleV1.1](https://huggingface.co/dataautogpt3/OpenDalleV1.1)
    - [dataautogpt3/ProteusV0.4](https://huggingface.co/dataautogpt3/ProteusV0.4)
    - [dataautogpt3/ProteusV0.4-Lightning](https://huggingface.co/dataautogpt3/ProteusV0.4-Lightning)
    - [etri-vilab/koala-1b](https://huggingface.co/etri-vilab/koala-1b)
    - [etri-vilab/koala-700m](https://huggingface.co/etri-vilab/koala-700m)
    - [digiplay/AbsoluteReality_v1.8.1](https://huggingface.co/digiplay/AbsoluteReality_v1.8.1)
    - [segmind/Segmind-Vega](https://huggingface.co/segmind/Segmind-Vega)
    - [segmind/SSD-1B](https://huggingface.co/segmind/segmind/SSD-1B)
    - [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5)
    - [nitrosocke/Ghibli-Diffusion](https://huggingface.co/nitrosocke/Ghibli-Diffusion)
<!--    - [ckpt/anything-v4.5-vae-swapped](https://huggingface.co/ckpt/anything-v4.5-vae-swapped) -->
## Help
  * **Usage :**
    - Fill the prompt with what you want to see in your output video
    - Fill the negative prompt with what you DO NOT want to see in your output video
    - (optional) Modify the settings to use another model, modify the number of frames to generate, fps of the output video or change dimensions of the outputs
    - Click the Generate button
    - After generation, generated video is displayed in the Generated video field.
  * **Models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors models in the directory /biniou/models/Stable Diffusion. Restart Biniou to see them in the models list.
## Examples
  * **Prompt :** *a panda is playing guitar on Times Square*
  * **Negative prompt :** *out of frame, ugly*
  * **Output(s) :**

[text2video-zero.webm](https://github.com/Woolverine94/biniou/assets/146110286/06710fcf-6eb3-4876-8344-230cc02bdcb4)