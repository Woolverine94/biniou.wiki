[![img2img](https://github.com/Woolverine94/biniou/assets/146110286/c03db56d-fb2f-4af9-8627-2d3faeac0901)](https://github.com/Woolverine94/biniou/assets/146110286/c03db56d-fb2f-4af9-8627-2d3faeac0901)
## Informations
  * **Module :** Img2img
  * **Function :** Generate images variations of an input image, from a prompt and a negative prompt using [Stable Diffusion](https://stability.ai/stablediffusion). You could use this module to refine an image produced by another module.
  * **Input(s) :** Input image, prompt, negative prompt
  * **Output(s) :** Image(s)
  * **HF model page :** 
    - [SG161222/Realistic_Vision_V3.0_VAE](https://huggingface.co/SG161222/Realistic_Vision_V3.0_VAE)
    - [IDKiro/sdxs-512-dreamshaper](https://huggingface.co/IDKiro/sdxs-512-dreamshaper)
    - [IDKiro/sdxs-512-0.9](https://huggingface.co/IDKiro/sdxs-512-0.9)
    - [RunDiffusion/Juggernaut-XL-Lightning](https://huggingface.co/RunDiffusion/Juggernaut-XL-Lightning)
    - [Fluently-XL-v3-Lightning](https://huggingface.co/fluently/Fluently-XL-v3-Lightning)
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
    - [dataautogpt3/OpenDalleV1.1](https://huggingface.co/dataautogpt3/OpenDalleV1.1)
    - [dataautogpt3/ProteusV0.4](https://huggingface.co/dataautogpt3/ProteusV0.4)
    - [dataautogpt3/ProteusV0.4-Lightning](https://huggingface.co/dataautogpt3/ProteusV0.4-Lightning)
    - [etri-vilab/koala-1b](https://huggingface.co/etri-vilab/koala-1b)
    - [etri-vilab/koala-700m](https://huggingface.co/etri-vilab/koala-700m)
    - [digiplay/AbsoluteReality_v1.8.1](https://huggingface.co/digiplay/AbsoluteReality_v1.8.1)
    - [segmind/Segmind-Vega](https://huggingface.co/segmind/Segmind-Vega)
    - [segmind/SSD-1B](https://huggingface.co/segmind/SSD-1B)
    - [gsdf/Counterfeit-V2.5](https://huggingface.co/gsdf/Counterfeit-V2.5)
    - [stabilityai/stable-diffusion-xl-refiner-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0)
    - [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5)
    - [nitrosocke/Ghibli-Diffusion](https://huggingface.co/nitrosocke/Ghibli-Diffusion)
## Help
  * **Usage :**
    - Upload, import an image or draw a sketch as an Input image
    - Set the balance between the input image and the prompt (denoising strength) to a value between 0 and 1 : 0 will completely ignore the prompt, 1 will completely ignore the input image
    - Fill the prompt with what you want to see in your output image
    - Fill the negative prompt with what you DO NOT want to see in your output image
    - (optional) Modify the settings to use another model or generate several images in a single run
    - Click the Generate button
    - After generation, generated images are displayed in the gallery. Save them individually or create a downloadable zip of the whole gallery.
  * **Models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors models in the directory /biniou/models/Stable Diffusion. Restart Biniou to see them in the models list.
## Examples
  * **Input sketch :** 

![4_image](https://github.com/Woolverine94/biniou/assets/146110286/197be30c-e1b6-442c-941a-0536a73f0222)

  * **Denoising strength :** *0.85*
  * **Prompt :** *a cute kitten playing with a ball, dynamic pose, close-up cinematic still, photo realistic, ultra quality, 4k uhd, perfect lighting, HDR, bokeh*
  * **Negative prompt :** *out of frame, bad quality, medium quality, blurry, ugly, duplicate, text, characters, logo*
  * **Output(s) :**

![0_image](https://github.com/Woolverine94/biniou/assets/146110286/0ae6dc80-150b-495d-b256-57a3f90a4e11)
![1_image](https://github.com/Woolverine94/biniou/assets/146110286/8094b62b-65b4-4b3c-bbda-1822bf92ce89)
![2_image](https://github.com/Woolverine94/biniou/assets/146110286/4289cdd9-f3ce-48e9-b614-530116a94b91)
![3_image](https://github.com/Woolverine94/biniou/assets/146110286/dd8e5852-520c-4d7a-9a10-2ce32378a408)