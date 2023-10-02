[![controlnet](https://github.com/Woolverine94/biniou/assets/146110286/2b3dd92f-e9ad-4d2f-a2f7-caf2428856b9)](https://github.com/Woolverine94/biniou/assets/146110286/2b3dd92f-e9ad-4d2f-a2f7-caf2428856b9)
## Informations
  * **Module :** ControlNet
  * **Function :** Generate images from a prompt, a negative prompt and a control image using [Stable Diffusion](https://stability.ai/stablediffusion) and [ControlNet](https://stablediffusionweb.com/ControlNet)
  * **Input(s) :** Prompt, negative prompt, ControlNet input
  * **Output(s) :** Image(s)
  * **HF Stable Diffusion models pages :** 
    - [SG161222/Realistic_Vision_V3.0_VAE](https://huggingface.co/SG161222/Realistic_Vision_V3.0_VAE)
    - [ckpt/anything-v4.5-vae-swapped](https://huggingface.co/ckpt/anything-v4.5-vae-swapped)
    - [stabilityai/stable-diffusion-xl-refiner-1.0](https://huggingface.co/stabilityai/stable-diffusion-xl-refiner-1.0)
    - [runwayml/stable-diffusion-v1-5](https://huggingface.co/runwayml/stable-diffusion-v1-5), [nitrosocke/Ghibli-Diffusion](https://huggingface.co/nitrosocke/Ghibli-Diffusion)
  * **HF ControlNet models pages :** 
    - [lllyasviel/control_v11p_sd15_canny](https://huggingface.co/lllyasviel/control_v11p_sd15_canny)
    - [lllyasviel/control_v11f1p_sd15_depth](https://huggingface.co/lllyasviel/control_v11f1p_sd15_depth)
    - [lllyasviel/control_v11p_sd15s2_lineart_anime](https://huggingface.co/lllyasviel/control_v11p_sd15s2_lineart_anime)
    - [lllyasviel/control_v11p_sd15_lineart](https://huggingface.co/lllyasviel/control_v11p_sd15_lineart)
    - [lllyasviel/control_v11p_sd15_mlsd](https://huggingface.co/lllyasviel/control_v11p_sd15_mlsd)
    - [lllyasviel/control_v11p_sd15_normalbae](https://huggingface.co/lllyasviel/control_v11p_sd15_normalbae)
    - [lllyasviel/control_v11p_sd15_openpose](https://huggingface.co/lllyasviel/control_v11p_sd15_openpose)
    - [lllyasviel/control_v11p_sd15_scribble](https://huggingface.co/lllyasviel/control_v11p_sd15_scribble)
    - [lllyasviel/control_v11p_sd15_softedge](https://huggingface.co/lllyasviel/control_v11p_sd15_softedge)
## Help
  * **Usage :**
    - (optional) Modify the settings to use another model, change the settings for ControlNet or adjust threshold on canny
    - Select a Source image that will be used to generate the control image
    - Select a pre-processor for the control image
    - Click the Preview button
    - If the Control image generated suits your needs, continue. Else, you could modify the settings and generate a new one
    - You should not modifiy the value in the ControlNet Model field, as it is automatically selected from the used pre-processor
    - Fill the prompt with what you want to see in your output image
    - Fill the negative prompt with what you DO NOT want to see in your output image
    - Click the Generate button
    - After generation, generated images are displayed in the gallery. Save them individually or create a downloadable zip of the whole gallery
  * **Models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors models in the directory ./biniou/models/Stable Diffusion. Restart Biniou to see them in the models list.