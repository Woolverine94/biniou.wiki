***⚠️ Work in progress ⚠️***

# Image modules

## Stable Diffusion module

**Generation settings :** Model=dataautogpt3/ProteusV0.4 | XL model=True | Sampler=DPM++ 2M SDE Karras | Steps=25 | CFG scale=7 | Size=1024x1024 | GFPGAN=True | Token merging=0.6 | LoRA model= | LoRA weight=1 | Textual inversion= | nsfw_filter=True | Prompt=Ghost in the Shell Stand Alone Complex, action pose, RAW photo, ultra realistic, masterpiece, best quality, intricate, highly detailed, sharp, clean, perfect lightning | Negative prompt=out of frame, bad quality, worst quality, ugly, blurry, (bad and ugly hands:1.3),  (bad and ugly faces:1.3), (bad and ugly eyes:1.3), text, characters, logo | Seed List=8693806620

[![8693806620_1709080867_2153425](https://github.com/Woolverine94/biniou/assets/146110286/5da06867-114c-4dc5-9ce9-5111bca768f3)](https://github.com/Woolverine94/biniou/assets/146110286/5da06867-114c-4dc5-9ce9-5111bca768f3)

## LCM module

**Generation settings :** Model=latent-consistency/lcm-lora-sdxl | Steps=4 | CFG scale=0 | Size=1024x1024 | GFPGAN=True | LoRA model= | LoRA weight=1 | Textual inversion= | nsfw_filter=True | Prompt=Cyberpunk synthwave style, [Wolverine|Predator] wearing high-tech heavily damaged armor, action pose, RAW photo portrait, ultra realistic, masterpiece, best quality, intricate, highly detailed, sharp, clean, perfect lightning | Seed List=1023577637

[![1023577637_1709165841_4242449](https://github.com/Woolverine94/biniou/assets/146110286/cfa621a1-14ca-489c-8d98-e713927982f4)](https://github.com/Woolverine94/biniou/assets/146110286/cfa621a1-14ca-489c-8d98-e713927982f4)

## ControlNet module

**Generation settings :** Model=dataautogpt3/ProteusV0.4 | XL model=True | Sampler=DPM++ 2M SDE Karras | Steps=25 | CFG scale=7.5 | Size=1024x1024 | ControlNet strength=0.8 | Start ControlNet=0.0 | Stop ControlNet=1.0 | GFPGAN=True | Token merging=0.6 | LoRA model= | LoRA weight=1 | Textual inversion= | nsfw_filter=True | ControlNet model=patrickvonplaten/controlnet-canny-sdxl-1.0 | Prompt=an elegant woman of the 18th century in a street of Paris in 1780, RAW photo portrait, ultra realistic, photo realistic, masterpiece, high quality, intricate, highly detailed, dramatic, epic, sharp, clean, 8k uhd, perfect lighting, most beautiful image ever seen | Negative prompt=out of frame, bad quality, worst quality, ugly, blurry, (bad and ugly hands:1.3), (bad and ugly faces:1.3), (bad and ugly eyes:1.3), text, characters, logo | Seed List=6640698516

Original image | Control Image | Output image
--|--|--
[![8693806620_1709080867_2153425](https://github.com/Woolverine94/biniou/assets/146110286/5da06867-114c-4dc5-9ce9-5111bca768f3)](https://github.com/Woolverine94/biniou/assets/146110286/5da06867-114c-4dc5-9ce9-5111bca768f3) | [![1_controlnet](https://github.com/Woolverine94/biniou/assets/146110286/87b3000a-8c86-4276-a7a9-ef24be56db99)](https://github.com/Woolverine94/biniou/assets/146110286/87b3000a-8c86-4276-a7a9-ef24be56db99) | [![0_6640698516_1709399955_383269](https://github.com/Woolverine94/biniou/assets/146110286/cd2411a6-b16d-4192-ab11-5f4a49322e8e)](https://github.com/Woolverine94/biniou/assets/146110286/cd2411a6-b16d-4192-ab11-5f4a49322e8e)



