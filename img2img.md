[![img2img](https://github.com/Woolverine94/biniou/assets/146110286/c03db56d-fb2f-4af9-8627-2d3faeac0901)](https://github.com/Woolverine94/biniou/assets/146110286/c03db56d-fb2f-4af9-8627-2d3faeac0901)
## Informations
  * **Module :** Img2img
  * **Function :** Generate images variations of an input image, from a prompt and a negative prompt using [Stable Diffusion](https://stability.ai/stablediffusion). You could use this module to refine an image produced by another module.
  * **Input(s) :** Input image, prompt, negative prompt
  * **Output(s) :** Image(s)
  * **HF model page :** 
    - [SG161222/Realistic_Vision_V3.0_VAE](https://huggingface.co/SG161222/Realistic_Vision_V3.0_VAE)
    - [ckpt/anything-v4.5-vae-swapped](https://huggingface.co/ckpt/anything-v4.5-vae-swapped)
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