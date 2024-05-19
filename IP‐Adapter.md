[![IP-Adapter](https://github.com/Woolverine94/biniou/assets/146110286/d1a26fa0-cc6c-477b-96cf-20117b30866d)](https://github.com/Woolverine94/biniou/assets/146110286/d1a26fa0-cc6c-477b-96cf-20117b30866d)

## Informations
  * **Module :** IP-Adapter
  * **Function :** Transform an input image, with a conditional IP-Adapter image, a prompt and a negative prompt using [Stable Diffusion](https://stability.ai/stablediffusion), [IP-Adapter](https://ip-adapter.github.io/) and [ostris/ip-composition-adapter](https://huggingface.co/ostris/ip-composition-adapter)
  * **Input(s) :** Input image, conditional IP-Adapter image, prompt, negative prompt
  * **Output(s) :** Image(s)
  * **HF model page :**
    - [SG161222/Realistic_Vision_V3.0_VAE](https://huggingface.co/SG161222/Realistic_Vision_V3.0_VAE)
    - [RunDiffusion/Juggernaut-XL-Lightning](https://huggingface.co/RunDiffusion/Juggernaut-XL-Lightning)
    - [Fluently-XL-v3-Lightning](https://huggingface.co/fluently/Fluently-XL-v3-Lightning)
    - [fluently/Fluently-XL-v4](https://huggingface.co/fluently/Fluently-XL-v4)
    - [recoilme/ColorfulXL-Lightning](https://huggingface.co/recoilme/ColorfulXL-Lightning)
    - [playgroundai/playground-v2-512px-base](https://huggingface.co/playgroundai/playground-v2-512px-base)
    - [playgroundai/playground-v2-1024px-aesthetic](https://huggingface.co/playgroundai/playground-v2-1024px-aesthetic)
    - [playgroundai/playground-v2.5-1024px-aesthetic](https://huggingface.co/playgroundai/playground-v2.5-1024px-aesthetic)
    - [stabilityai/sdxl-turbo](https://huggingface.co/stabilityai/sdxl-turbo)
    - [SG161222/RealVisXL_V4.0_Lightning](https://huggingface.co/SG161222/RealVisXL_V4.0_Lightning)
    - [cagliostrolab/animagine-xl-3.1](https://huggingface.co/cagliostrolab/animagine-xl-3.1)
    - [aipicasso/emi-2](https://huggingface.co/aipicasso/emi-2)
    - [dataautogpt3/OpenDalleV1.1](https://huggingface.co/dataautogpt3/OpenDalleV1.1)
    - [dataautogpt3/ProteusV0.4](https://huggingface.co/dataautogpt3/ProteusV0.4)
    - [dataautogpt3/ProteusV0.4-Lightning](https://huggingface.co/dataautogpt3/ProteusV0.4-Lightning)
    - [digiplay/AbsoluteReality_v1.8.1](https://huggingface.co/digiplay/AbsoluteReality_v1.8.1)
    - [gsdf/Counterfeit-V2.5](https://huggingface.co/gsdf/Counterfeit-V2.5)
    - [stabilityai/stable-diffusion-xl-base-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-base-1.0)
    - [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5)
    - [nitrosocke/Ghibli-Diffusion](https://huggingface.co/nitrosocke/Ghibli-Diffusion)
## Help
  * **Usage :**
    - (optional) Modify the settings to use another model or generate several images in a single run
    - (optional) Select a LoRA model and set its weight
    - Select the IP-Adapter type to use : standard (image to image + prompt) or composition (import composition into the output image)
    - Upload or import an image as an Input image (if using standard IP-Adapter)
    - Upload an image as an IP-Adapter image
    - Set the balance between the input image and the prompts (Ip-Adapter image, prompts, negative prompt) by choosing a denoising strength value between 0.01 and 1 : 0.01 will mostly ignore the prompts, 1 will completely ignore the input image
    - Fill the prompt with what you want to see in your output image
    - Fill the negative prompt with what you DO NOT want to see in your output image
    - Click the Generate button
    - After generation, generated images are displayed in the gallery. Save them individually or create a downloadable zip of the whole gallery.
  * **LoRA models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors LoRA models in the directory ./biniou/models/lora/SD or ./biniou/models/lora/SDXL (depending on the LoRA model type : SD 1.5 or SDXL). Restart Biniou to see them in the models list.

## Examples : 
  * **Input image :** 

![Woolverine94](https://github.com/Woolverine94/biniou/assets/146110286/8c4b1a13-57db-435d-b81f-f0bac4ea2a15)

  * **IP-Adapter image :** 

![JFP_512](https://github.com/Woolverine94/biniou/assets/146110286/c05b6045-c18e-4da1-8bae-a5da52661dd9)

  * **Prompt :** *high quality*

  * **Negative prompt :** *low quality, blurry*

  * **Output(s) :** 

![1701660529 8899987](https://github.com/Woolverine94/biniou/assets/146110286/9068c6a9-32a4-487b-875f-92a541036680)
