## Updates archive
  * **2023-11-20** : ***New feature : dark mode switch button*** Adding an icon next to the biniou logo that permits switching easily between light and dark mode. Note that this will instantly reload the page, so do not use it during a generation.
  * **2023-11-19** : 🔥 ***Adding Windows netinstall executable*** 🔥 This [little executable](https://github.com/Woolverine94/biniou/raw/main/biniou_netinstall.exe) -using NSIS installer-, offer a quick and simple way to install biniou on Windows 10/11. It is not required to run it as administrator, but doing it will avoid manual confirmation of each pre-requisite software installation.
  * **2023-11-17** : 🔥 ***New image module : MagicMix*** 🔥 MagicMix offers a very simple and fun way to edit pictures by prompt, while preserving layouts. It is a good alternative to Instruct pix2pix and img2img.
  * **2023-11-15** : 🔥 ***New audio module : MusicLDM*** 🔥 MusicLDM allow generation of music using a prompt and a negative prompt. A very interesting alternative to Musicgen. 
  * **2023-11-14** : 
    - 🔥 ***Chatbot llama-cpp module updates*** 🔥 New default model for the Chatbot, **Openchat-3.5**. This model is supposed to compete with GPT-3.5, which from the firsts tests under biniou ... really seems to be the case ! Also adding **zephyr-7B-beta** to the models list.
    - ***New chatbot feature :*** automatic prompt template management. For each model in the built-in list, a corresponding prompt template will be automatically loaded at model selection. For unknown models (e.g.: manually downloaded .gguf files), the default `{prompt}` template will be applied.
    - ***Update of Whisper module :*** New default model (updated to whisper-large-v3), which also add the Cantonese language support.
  * **2023-11-13** : 🔥 ***New audio module : MusicGen Melody*** 🔥 Using the melody feature of MusicGen, this new module allow to generate music by extracting the melody of an audio file or recording from a microphone. 
  * **2023-11-12** : 
    - 🔥 ***New image module : PixArt-Alpha*** 🔥 Adding module [PixArt-Alpha](https://pixart-alpha.github.io/). Note that is module requires 8GB RAM for 512x512 default model, but 16GB for 1024x1024 model. Both models requires ***a lot*** of storage (around 25GB per model).
    - ***Features enhancement*** : For modules handling both Stable Diffusion 1.5 and SDXL models flavors (Stable Diffusion, LCM, PixArt-Alpha, img2img and ControlNet), adding an automatic selection of recommended dimensions when choosing model.
    - 🔥 ***New model for LCM module*** 🔥 Adding the model *latent-consistency/lcm-ssd-1b* which allow usage of SSD-1B model in LCM module. Model SSD-1B for Stable Diffusion is required (will be downloaded if needed). 
  * **2023-11-11** : 🔥 ***New Chatbot feature : support for 128k context size.*** 🔥 Adding the model *Yarn-Mistral-7B-128k-GGUF* and rising the context size limit up to 128k tokens. Using this model setting the context size to the maximum value, and using a void prompt template, should allow to handle very long conversations, but requires a lot of RAM (16GB only permits 64k context size).
  * **2023-11-09** : 🔥 ***Bugfix : Rewriting of deprecated features in diffusers module.*** 🔥 Following the previous quickfix adressing the compatibility issue with diffusers 0.22.1+, biniou is now fully compatible with newest versions of diffusers. Use update script to upgrade.
  * **2023-11-07** : 
    - 🔥 ***Bugfix : Diffusers update.*** 🔥 Following today update of Diffusers to `0.22.1`, a lot of modules based on it were broken. This [quickfix](https://github.com/Woolverine94/biniou/commit/aeda0f266df533edf66edfb734ca77382130167a) temporarily freeze the Diffusers version to `0.22.0-dev` and (should) definitively fix the LCM module.
    - Adding a ***biniou console*** at the bottom of the interface. This console is common to all modules and will show statistics and informations about generations. Note that this is NOT a log output and does not display messages outside of biniou itself.
  * **2023-11-05** : ***New feature : timer.*** Total duration is now reported in the console output at the end of the generation process. 
  * **2023-11-04** : ***Enhancement of reproducibility for images modules :*** *Stable Diffusion, Midjourney-mini, Image Variation, inpaint, Paint by example, outpaint and ControlNet* can now generates reproducible images batchs (seeds inside a batch are not random anymore, but pre-calculated), and the seed is now included in the name of the generated file. Images modules not cited in this list are not eligible to this modification or are not using random seed. 
  * **2023-11-03** : ***New model and optimizations for Whisper module*** Adding model [distil-whisper/distil-large-v2](https://huggingface.co/distil-whisper/distil-large-v2) and optimizations to Whisper module, which does not require 16GB RAM anymore.
  * **2023-11-01** : ***Experimental CUDA support*** Introducing experimental CUDA support on **module Stable Diffusion only**. See [this wiki page](https://github.com/Woolverine94/biniou/wiki/Experimental-features) for details on how to enable use of CUDA with biniou. Default biniou installation will stay on cpu-only, but autodetection of CUDA at install will be implemented and CUDA support deployed for most modules in a near future. 
  * **2023-10-30** : 
    - 🔥 ***New choice of model for Stable Diffusion module : SSD-1B.*** 🔥 [SSD-1B](https://huggingface.co/segmind/SSD-1B) is a terrific brand new model distilled from SDXL. It produces awesome results at a 1024x1024 size (pretty long generation time comparing to other models ... but worth the wait !), and require to upgrade to the git version of diffusers, which will be done automatically by the update script.
    - New features and simplification of code for Prompt generator : adding seed and batch size settings. These modifications change the default storage for Prompt generator models. You can delete the content of the /models/Prompt_generator directory to save some space.
  * **2023-10-29** : ***Introducing optional TCMalloc support for GNU/Linux.*** If TCMalloc is installed on your distribution, it will automatically be used by biniou. It will contribute to reduce the frequency of OOM crash encountered. You can install it as sudoer or root, using : `apt install google-perftools`<br/>
  * **2023-10-28** : 🔥 ***New module : Midjourney-mini.*** 🔥 This module use a model presented as a "trimmed-down version of Midjourney".<br/>
  * **2023-10-27** : 🔥 ***New module : Prompt generator.*** 🔥 Following idea of [@koinkoin-project](https://github.com/koinkoin-project), you can now use the prompt generator module to create personas prompt for the chatbot or generate rich complex prompt for images and videos modules .<br/>
  * **2023-10-26** : ***Bugfix broken LCM module (2):*** use update script to upgrade diffusers and download the new version of the module. It seems that there is a lot of changes on the diffusers library concerning LCM , so it may be quite unstable for some times. Be patient, bugfixes will come asap if needed.<br/>
  * **2023-10-25** : 🔥 ***New module : paintbyex.*** 🔥 Use **Paint by Example** to modify a masked area of an input image by providing an example image of the expected result.<br/>
  * **2023-10-25** : ***Bugfix broken LCM module:*** use update script to upgrade diffusers and download the new version of the module<br/>
  * **2023-10-24** : 🔥 ***New module : img2shape.*** 🔥 generate 3D animated gifs and 3D models (.glb format) from a single input image. <br/>
  * **2023-10-23** : 🔥 ***New category (3d) and new module : txt2shape.*** 🔥 Using OpenAI Shap-E, the new module txt2shape let you generate 3D animated gifs and 3D models (.glb format) from a single prompt. <br/>
  * **2023-10-20** : 🔥 ***New module : LCM (Latent consistency model).*** 🔥 LCM is a brand new way of generating image contents in a very efficient and fast way (default setting uses only 4 steps for inference). <br/>
  * **2023-10-17** : *New Chatbot feature : prompt template setting*. Refers to each Model page to know what to use. Don't modify if you use the default model.<br/>
  * **2023-10-16** : *New Chatbot UI*.<br/>
  * **2023-10-15** : ***New module : Outpaint.*** Create a border around an input image and inpaint it with Stable Diffusion.<br/>
  * **2023-10-14** : *New feature : Save/load favorite settings for modules.* Current behavior is to load defaults settings at startup and let user choice to save/load favorite settings for each modules.<br/>
  * **2023-10-11** : ***New module : image variation.*** Use an input image to generate variations of itself with Stable Diffusion.  Video modules tweaks<br/>
  * **2023-10-10** :  Optimization of chunks usage for Text2Video-Zero module<br/>
  * **2023-10-09** :  ***New Module Video Instruct-pix2pix***. Modify and edit the content of a video by a simple instruct prompt !<br/>
  * **2023-10-09** :  Temporary removed "anything-v4.5-vae-swapped" from the model list for the Stable Diffusion based modules. You could still use the **.safetensors** file by placing it in the folder *./models/Stable_Diffusion/*.<br/>
  * ** 2023-10-08** :  Modelscope bugfix, Chatbot enhancements and new default model for llama-cpp<br/>
  * **2023-10-07** :  Compel compatibility and better integration for SDXL in  Stable Diffusion, img2img and ControlNet<br/>
  * **2023-10-06** : New features, documentation update<br/>
  * **2023-10-04** : Bugfixes and settings tuning on image captioning, ControlNet preview not fully displaying and deprecation warnings during install<br/>
  * **2023-10-03** : Bugfixes of installer, Text2Video-Zero module and broken zip gallery on Windows systems<br/>
  * **2023-10-02** : Adding <a href="https://github.com/Woolverine94/biniou/wiki">Wiki documentation</a><br/>
  * **2023-10-01** : Adding docker support through <a href="#dockerfile">Dockerfile</a><br/>
  * **2023-09-30** : Adding <a href="#macos-homebrew-install">macOS Homebrew experimental installer</a><br/>
  * **2023-09-29** : Adding <a href="#windows-10--windows-11">Windows 10/11 installer</a><br/>