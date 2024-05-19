[![Ip-Adapter_FaceID](https://github.com/Woolverine94/biniou/assets/146110286/07b2c2ec-e329-4b56-8fb3-56c594d485ec)](https://github.com/Woolverine94/biniou/assets/146110286/07b2c2ec-e329-4b56-8fb3-56c594d485ec)

## Informations
  * **Module :** Photobooth
  * **Function :** Generate portraits using the face taken from the input image, a prompt and a negative prompt using [Stable Diffusion](https://stability.ai/stablediffusion), [IP-Adapter FaceID](https://huggingface.co/h94/IP-Adapter-FaceID), [Insight face](https://github.com/deepinsight/insightface) and [Photomaker](https://huggingface.co/TencentARC/PhotoMaker).
  * **Input(s) :** Input image, prompt, negative prompt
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
    - [SG161222/RealVisXL_V3.0](https://huggingface.co/SG161222/RealVisXL_V3.0)
    - [SG161222/RealVisXL_V4.0_Lightning](https://huggingface.co/SG161222/RealVisXL_V4.0_Lightning)
    - [cagliostrolab/animagine-xl-3.1](https://huggingface.co/cagliostrolab/animagine-xl-3.1)
    - [aipicasso/emi-2](https://huggingface.co/aipicasso/emi-2)
    - [digiplay/AbsoluteReality_v1.8.1](https://huggingface.co/digiplay/AbsoluteReality_v1.8.1)
    - [dataautogpt3/ProteusV0.4-Lightning](https://huggingface.co/dataautogpt3/ProteusV0.4-Lightning)
    - [gsdf/Counterfeit-V2.5](https://huggingface.co/gsdf/Counterfeit-V2.5)
    - [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5)
    - [nitrosocke/Ghibli-Diffusion](https://huggingface.co/nitrosocke/Ghibli-Diffusion)
## Help
  * **Usage :**
    - (optional) Modify the settings to use another model, generate several images in a single run
    - (optional) Select a LoRA model and set its weight
    - Upload or import an image using the Input image field
    - Set the the FaceID strength : lower values give more creativity to the portrait, higher values more fidelity to the input image.
    - Fill the prompt with what you want to see in your output image
    - Fill the negative prompt with what you DO NOT want to see in your output image
    - Click the Generate button
    - After generation, generated images are displayed in the gallery. Save them individually or create a downloadable zip of the whole gallery.
  * **Models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors models in the directory /biniou/models/Stable Diffusion. Restart Biniou to see them in the models list.
  * **LoRA models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors LoRA models in the directory ./biniou/models/lora/SD or ./biniou/models/lora/SDXL (depending on the LoRA model type : SD 1.5 or SDXL). Restart Biniou to see them in the models list.

## Examples
* **Input image :** 

![mona_lisa](https://github.com/Woolverine94/biniou/assets/146110286/dd41d697-f807-4654-a91a-a9186f9eeabc)

* **Prompt :** *a punk woman, eye contact, punk outfit, tattoo, background is a crowded street, RAW photo portrait, epic quality, intricate, epic details, sharp, clean, volumetric lighting, perfect lighting* 
* **Negative Prompt :** *bad quality, low quality, medium quality, blurry, characters, logo, text* 
* **Outputs :**

&nbsp; | &nbsp; | &nbsp; | &nbsp;
:-: | :-: | :-: | :-:
[![0_1705710418_191878](https://github.com/Woolverine94/biniou/assets/146110286/80982da3-cb9b-42a2-b34b-a8a8ea7331e5)](https://github.com/Woolverine94/biniou/assets/146110286/80982da3-cb9b-42a2-b34b-a8a8ea7331e5) | [![1_1705710432_4254632](https://github.com/Woolverine94/biniou/assets/146110286/f493154e-c300-438a-bdc4-a8b0926ed0d6)](https://github.com/Woolverine94/biniou/assets/146110286/f493154e-c300-438a-bdc4-a8b0926ed0d6) | [![2_1705710440_3135076](https://github.com/Woolverine94/biniou/assets/146110286/edc695c4-a356-4586-a56c-71b92080ef29)](https://github.com/Woolverine94/biniou/assets/146110286/edc695c4-a356-4586-a56c-71b92080ef29) | [![3_1705710448_1805632](https://github.com/Woolverine94/biniou/assets/146110286/296e361c-d71a-4052-8616-ebdb37b62d10)](https://github.com/Woolverine94/biniou/assets/146110286/296e361c-d71a-4052-8616-ebdb37b62d10)