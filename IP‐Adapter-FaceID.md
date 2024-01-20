[![Ip-Adapter_FaceID](https://github.com/Woolverine94/biniou/assets/146110286/07b2c2ec-e329-4b56-8fb3-56c594d485ec)](https://github.com/Woolverine94/biniou/assets/146110286/07b2c2ec-e329-4b56-8fb3-56c594d485ec)

## Informations
  * **Module :** IP-Adapter FaceID
  * **Function :** Generate images portrait using the face taken from the input image from a prompt and a negative prompt using [Stable Diffusion](https://stability.ai/stablediffusion), [IP-Adapter FaceID](https://huggingface.co/h94/IP-Adapter-FaceID) and [Insight face](https://github.com/deepinsight/insightface).
  * **Input(s) :** Input image, prompt, negative prompt
  * **Output(s) :** Image(s)
  * **HF model page :** 
    - [SG161222/Realistic_Vision_V3.0_VAE](https://huggingface.co/SG161222/Realistic_Vision_V3.0_VAE)
    - [digiplay/AbsoluteReality_v1.8.1](https://huggingface.co/digiplay/AbsoluteReality_v1.8.1)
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