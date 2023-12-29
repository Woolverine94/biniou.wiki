![outpaint](https://github.com/Woolverine94/biniou/assets/146110286/156018b9-604a-4e11-b0ea-183b0ad70764)

⚠️ *This module requires **at least** 16GB RAM* ⚠️

## Informations
* **Module :** outpaint
* **Function :** Outpaint an input image, by defining borders and using a prompt and a negative prompt, with [Stable Diffusion](https://stability.ai/stablediffusion)
* **Input(s) :** Input image, outpaint mask, prompt, negative prompt
* **Output(s) :** Image(s)
* **HF model page :** 
  - [Uminosachi/realisticVisionV30_v30VAE-inpainting](https://huggingface.co/Uminosachi/realisticVisionV30_v30VAE-inpainting)
  - [diffusers/stable-diffusion-xl-1.0-inpainting-0.1](https://huggingface.co/Uminosachi/diffusers/stable-diffusion-xl-1.0-inpainting-0.1)
  - [runwayml/stable-diffusion-inpainting](https://huggingface.co/runwayml/stable-diffusion-inpainting)
## Help
* **Usage :**
  - Upload or import an image using the Input image field
  - Define the size in pixels of the borders to add for top, bottom, left and right sides 
  - Click the Create mask button to add borders to your image and generate a mask
  - Modify the denoising strength of the outpainted area : 0 will keep the original content, 1 will ignore it
  - Fill the prompt with what you want to see in your WHOLE (not only the outpaint area) output image
  - Fill the negative prompt with what you DO NOT want to see in your output image
  - (optional) Modify the settings to use another model or generate several images in a single run
  - Click the Generate button
  - After generation, generated images are displayed in the gallery. Save them individually or create a downloadable zip of the whole gallery.
* **Models :**
  - You could place [huggingface.co](https://huggingface.co/) or [civitai.com](https://www.civitai.com/) Stable diffusion based safetensors models in the directory /biniou/models/Stable Diffusion. Restart Biniou to see them in the models list.
## Examples
  * **Input image :** 

![Woolverine94](https://github.com/Woolverine94/biniou/assets/146110286/bc0a3f68-fbd7-4b5f-9fe7-d40a3e662912)

  * **Top :** *0*
  * **Bottom :** *256*
  * **Left :** *0*
  * **Right :** *0*
  * **Prompt :** *a honey badger with a red sweater riding a bicycle*
  * **Negative prompt :** *None*
  * **Output(s) :**

![image5](https://github.com/Woolverine94/biniou/assets/146110286/0b1a8d8a-0bad-4474-baab-5178ad22f133)
