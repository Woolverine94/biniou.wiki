## About LoRA models in biniou
  * Since commit [540a437](https://github.com/Woolverine94/biniou/commit/540a4370192d313f65a5cb69da5c1c4907412b53), biniou offers experimental support for LoRA models on Stable Diffusion SD 1.5/SDXL-based models : 
    - Currently, only **Stable Diffusion**, **img2img**, **IP-Adapter** and **ControlNet** modules are compatibles.
    - You can find the LoRA options for these modules at the very bottom of their settings panels. 
    - After selection of a model in the model list, only LoRA compatibles with the model version will be displayed in the LoRA models list.
    - Select a LoRA, and, if necessary, set its strength. 
    - If a trigger keyword is needed (and known !) for the LoRA model, it will be automatically added to the prompt.

## Adding LoRA models
  * You can add customs or downloaded from [Hugging Face](https://huggingface.co) / [CivitAI](https://civitai.com/) LoRA models, by copying their `.safetensors` file to the directory :
    - For SD 1.5 : `./biniou/models/lora/SD/`
    - For SDXL : `./biniou/models/lora/SDXL/`

  * You should now relaunch biniou and refresh the webui to see your models in the list. Please also note that you must append the trigger keyword manually to the prompt if required.

## Built-in LoRA models list (by Stable Diffusion model version):
  * SD 1.5 :
    - [Norod78/SD15-IllusionDiffusionPattern-LoRA](https://huggingface.co/Norod78/SD15-IllusionDiffusionPattern-LoRA)

  * SDXL :
    - [openskyml/dalle-3-xl](https://huggingface.co/openskyml/dalle-3-xl) : Mimic Dall-e 3 rendering
    - [Pclanglais/Mickey-1928](https://huggingface.co/Pclanglais/Mickey-1928) : Mickey 1928 (Mickey Minnie Pete)
    - [Norod78/SDXL-YarnArtStyle-LoRA](https://huggingface.co/Norod78/SDXL-YarnArtStyle-LoRA) : Yarn style
    - [KappaNeuro/1987-action-figure-playset-packaging](https://huggingface.co/KappaNeuro/1987-action-figure-playset-packaging) : Generate action figure packages 
    - [KappaNeuro/director-tim-burton-style](https://huggingface.co/KappaNeuro/director-tim-burton-style) : Give your creation a Tim Burton style
    - [KappaNeuro/vintage-postage-stamps](https://huggingface.co/KappaNeuro/vintage-postage-stamps) : Create vintage stamps
    - [KappaNeuro/diorama](https://huggingface.co/KappaNeuro/diorama) : Create images of diorama
    - [artificialguybr/movie-poster-redmond-for-sd-xl-create-movie-poster-images](https://huggingface.co/artificialguybr/movie-poster-redmond-for-sd-xl-create-movie-poster-images) : Generate movie posters
    - [KappaNeuro/movie-poster](https://huggingface.co/KappaNeuro/movie-poster) : Generate movie posters vintage style
    - [DoctorDiffusion/doctor-diffusion-s-xray-xl-lora](https://huggingface.co/DoctorDiffusion/doctor-diffusion-s-xray-xl-lora)
    - [openskyml/soviet-diffusion-xl](https://huggingface.co/openskyml/soviet-diffusion-xl) : Generate vintage Soviet posters 
    - [HarroweD/HarrlogosXL](https://huggingface.co/HarroweD/HarrlogosXL) : Logos creation 
    - [SvenN/sdxl-emoji](https://huggingface.co/SvenN/sdxl-emoji) : Generate Emoji "Apple-style"
    - [KappaNeuro/cute-animals](https://huggingface.co/KappaNeuro/cute-animals) : Create cute animals
    - [ostris/ikea-instructions-lora-sdxl](https://huggingface.co/ostris/ikea-instructions-lora-sdxl) : Create fake Ikea instructions notices
    - [ostris/super-cereal-sdxl-lora](https://huggingface.co/ostris/super-cereal-sdxl-lora) : Create fake cereal boxes
    - [Norod78/SDXL-JojosoStyle-Lora-v2](https://huggingface.co/Norod78/SDXL-JojosoStyle-Lora-v2) : Generate anime images in the style of JoJo : Stone Ocean.
    - [Norod78/SDXL-simpstyle-Lora-v2](https://huggingface.co/Norod78/SDXL-simpstyle-Lora-v2) : Give your images a Simpson style.
    - [Norod78/SDXL-Caricaturized-Lora](https://huggingface.co/Norod78/SDXL-Caricaturized-Lora) : Create caricatures
    - [Norod78/SDXL-StickerSheet-Lora](https://huggingface.co/Norod78/SDXL-StickerSheet-Lora) : Create a full sheet of stickers
