[![stable_diffusion](https://github.com/Woolverine94/biniou/assets/146110286/216b4a06-93c7-4eb6-b31b-bd092f24fd52)](https://github.com/Woolverine94/biniou/assets/146110286/216b4a06-93c7-4eb6-b31b-bd092f24fd52)
## Informations
  * **Module :** Stable diffusion
  * **Function :** Generate images from a prompt and a negative prompt using [Stable Diffusion](https://stability.ai/stablediffusion)
  * **Input(s) :** Prompt, negative prompt
  * **Output(s) :** Image(s)
  * **HF model page :**

    - [SG161222/Realistic_Vision_V3.0_VAE](https://huggingface.co/SG161222/Realistic_Vision_V3.0_VAE)
    - [IDKiro/sdxs-512-dreamshaper](https://huggingface.co/IDKiro/sdxs-512-dreamshaper)
    - [IDKiro/sdxs-512-0.9](https://huggingface.co/IDKiro/sdxs-512-0.9)
    - [RunDiffusion/Juggernaut-XL-Lightning](https://huggingface.co/RunDiffusion/Juggernaut-XL-Lightning)
    - [Fluently-XL-v3-Lightning](https://huggingface.co/fluently/Fluently-XL-v3-Lightning),
    - [fluently/Fluently-XL-v4](https://huggingface.co/fluently/Fluently-XL-v4)
    - [recoilme/ColorfulXL-Lightning](https://huggingface.co/recoilme/ColorfulXL-Lightning)
    - [playgroundai/playground-v2-512px-base](https://huggingface.co/playgroundai/playground-v2-512px-base)
    - [playgroundai/playground-v2-1024px-aesthetic](https://huggingface.co/playgroundai/playground-v2-1024px-aesthetic)
    - [playgroundai/playground-v2.5-1024px-aesthetic](https://huggingface.co/playgroundai/playground-v2.5-1024px-aesthetic)
    - [stabilityai/sd-turbo](https://huggingface.co/stabilityai/sd-turbo)
    - [stabilityai/sdxl-turbo](https://huggingface.co/stabilityai/sdxl-turbo)
    - [thibaud/sdxl_dpo_turbo](https://huggingface.co/thibaud/sdxl_dpo_turbo)
    - [SG161222/RealVisXL_V4.0_Lightning](https://huggingface.co/SG161222/RealVisXL_V4.0_Lightning)
    - [cagliostrolab/animagine-xl-3.1](https://huggingface.co/cagliostrolab/animagine-xl-3.1)
    - [aipicasso/emi-2](https://huggingface.co/aipicasso/emi-2)
    - [IDEA-CCNL/Taiyi-Stable-Diffusion-XL-3.5B](https://huggingface.co/IDEA-CCNL/Taiyi-Stable-Diffusion-XL-3.5B)
    - [dataautogpt3/OpenDalleV1.1](https://huggingface.co/dataautogpt3/OpenDalleV1.1)
    - [dataautogpt3/ProteusV0.4](https://huggingface.co/dataautogpt3/ProteusV0.4)
    - [dataautogpt3/ProteusV0.4-Lightning](https://huggingface.co/dataautogpt3/ProteusV0.4-Lightning)
    - [etri-vilab/koala-1b](https://huggingface.co/etri-vilab/koala-1b)
    - [etri-vilab/koala-700m](https://huggingface.co/etri-vilab/koala-700m)
    - [digiplay/AbsoluteReality_v1.8.1](https://huggingface.co/digiplay/AbsoluteReality_v1.8.1)
    - [segmind/Segmind-Vega](https://huggingface.co/segmind/Segmind-Vega)
    - [segmind/SSD-1B](https://huggingface.co/segmind/SSD-1B)
    - [gsdf/Counterfeit-V2.5](https://huggingface.co/gsdf/Counterfeit-V2.5)
    - [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0)
    - [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5)
    - [nitrosocke/Ghibli-Diffusion](https://huggingface.co/nitrosocke/Ghibli-Diffusion)
## Help
  * **Usage :**
    - (optional) Modify the settings to use another model, generate several images in a single run or change dimensions of the outputs
    - (optional) Select a LoRA model and set its weight
    - Fill the prompt with what you want to see in your output image
    - Fill the negative prompt with what you DO NOT want to see in your output image
    - Click the Generate button
    - After generation, generated images are displayed in the gallery. Save them individually or create a downloadable zip of the whole gallery.
  * **Models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors models in the directory ./biniou/models/Stable Diffusion. Restart Biniou to see them in the models list.
  * **LoRA models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors LoRA models in the directory ./biniou/models/lora/SD or ./biniou/models/lora/SDXL (depending on the LoRA model type : SD 1.5 or SDXL). Restart Biniou to see them in the models list.

## Examples
  * **Prompt :** *a cute kitten playing with a ball, dynamic pose, close-up cinematic still, photo realistic, ultra quality, 4k uhd, perfect lighting, HDR, bokeh*
  * **Negative prompt :** *out of frame, bad quality, medium quality, blurry, ugly, duplicate, text, characters, logo*
  * **Output(s) :**

[![0_image](https://github.com/Woolverine94/biniou/assets/146110286/31ad184a-44a3-4fef-a6e5-37b3a8a3838b)](https://github.com/Woolverine94/biniou/assets/146110286/31ad184a-44a3-4fef-a6e5-37b3a8a3838b) 
[![1_image](https://github.com/Woolverine94/biniou/assets/146110286/0f1288f6-fb67-41c1-a12b-f3356a59796f)](https://github.com/Woolverine94/biniou/assets/146110286/0f1288f6-fb67-41c1-a12b-f3356a59796f)
[![2_image](https://github.com/Woolverine94/biniou/assets/146110286/75b03898-47ae-4a06-8dce-0aa33fcef01d)](https://github.com/Woolverine94/biniou/assets/146110286/75b03898-47ae-4a06-8dce-0aa33fcef01d) 
[![3_image](https://github.com/Woolverine94/biniou/assets/146110286/6c8fea40-c49a-40c0-a206-9776266f41e4)](https://github.com/Woolverine94/biniou/assets/146110286/6c8fea40-c49a-40c0-a206-9776266f41e4)