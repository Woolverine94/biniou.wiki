[![inpaint](https://github.com/Woolverine94/biniou/assets/146110286/8ee4f132-933f-4f03-b034-3fe57a078733)](https://github.com/Woolverine94/biniou/assets/146110286/8ee4f132-933f-4f03-b034-3fe57a078733)
## Informations
  * **Module :** Inpaint
  * **Function :** Inpaint the masked area of an input image, from a prompt and a negative prompt using [Stable Diffusion](https://stability.ai/stablediffusion)
  * **Input(s) :** Input image, inpaint masked area, prompt, negative prompt
  * **Output(s) :** Image(s)
  * **HF model page :** 
    - [Uminosachi/realisticVisionV30_v30VAE-inpainting](https://huggingface.co/Uminosachi/realisticVisionV30_v30VAE-inpainting)
    - [diffusers/stable-diffusion-xl-1.0-inpainting-0.1](https://huggingface.co/Uminosachi/diffusers/stable-diffusion-xl-1.0-inpainting-0.1)
    - [runwayml/stable-diffusion-inpainting](https://huggingface.co/runwayml/stable-diffusion-inpainting)
## Help
  * **Usage :**
    - Upload or import an image using the Input image field
    - Using the sketch tool of the inpaint field, mask the area to be modified
    - Modify the denoising strength of the inpainted area : 0 will keep the original content, 1 will ignore it
    - Fill the prompt with what you want to see in your WHOLE (not only the inpaint area) output image
    - Fill the negative prompt with what you DO NOT want to see in your output image
    - (optional) Modify the settings to use another model or generate several images in a single run
    - Click the Generate button
    - After generation, generated images are displayed in the gallery. Save them individually or create a downloadable zip of the whole gallery.
  * **Models :**
    - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors models in the directory /biniou/models/Stable Diffusion. Restart Biniou to see them in the models list.
## Examples
  * **Input image :** 

![Mona_Lisa,_by_Leonardo_da_Vinci,_from_C2RMF_retouched_grande](https://github.com/Woolverine94/biniou/assets/146110286/a6cf0ed5-1e83-4638-8cea-7e0f4413bd23)

  * **Prompt :** *a woman wearing an heavy iron armor, masterpiece, intricate, highly detailed*
  * **Negative prompt :** *out of frame, bad quality, medium quality, blurry, ugly, duplicate, text, characters, logo*
  * **Output(s) :**

![0_image](https://github.com/Woolverine94/biniou/assets/146110286/fba9970f-175c-4816-97f9-c9de2ed65008)
![1_image](https://github.com/Woolverine94/biniou/assets/146110286/926deda8-ecf8-402f-ad6f-2c42572d7e70)
![2_image](https://github.com/Woolverine94/biniou/assets/146110286/00948627-02a0-42ec-9d9c-f11c527755bb)
![3_image](https://github.com/Woolverine94/biniou/assets/146110286/74c17dd2-be39-4d01-9066-65d93976d087)