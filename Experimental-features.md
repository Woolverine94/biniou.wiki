## CUDA support
  * biniou has been thinked as a cpu-only-no-gpu-required application, but it should be really easy to make it use your NVIDIA GPU to accelerate inferences. As of commit [3ecb5c9](https://github.com/Woolverine94/biniou/commit/3ecb5c906f56ab9d488ef2d7c0a93c702d539bf4) (11/01/23), biniou will support the following experimental features **only for the Stable Diffusion image module** as a test :
    - Autodetection of CUDA device and configuration of biniou to use it
    - If CUDA is enabled, using fp16 torch_dtype, which will force you to re-download the models, but half the size of them.
    - If CUDA is enabled, using cpu_offload to save as much VRAM as possible.
  * As biniou use the cpu-only PyTorch version, you **must** replace it with the default one to benefits from these changes :  
  - On Debian 12, it could be done with something like that :
```bash
cd ./biniou
source ./env/bin/activate
pip uninstall torch torchvision torchaudio
pip install torch==2.1.0 torchvision torchaudio # Re-installing the default cuda-enabled version.
deactivate
./webui.sh
```

Rollback if not working :

```bash
cd ./biniou
source ./env/bin/activate
pip uninstall torch torchvision torchaudio
pip install torch==2.1.0 torchvision torchaudio --index-url https://download.pytorch.org/whl/cpu # Re-installing the cpu-only version.
deactivate
./webui.sh
```


  - On Windows 10/11, using CMD : 

```CMD
cd "%userprofile%\biniou"
call venv.cmd
pip uninstall torch torchvision torchaudio 
pip install torch==2.1.0 torchvision torchaudio --index-url https://download.pytorch.org/whl/cu121
```

Rollback if not working :

```CMD
cd "%userprofile%\biniou"
call venv.cmd
pip uninstall torch torchvision torchaudio 
pip install torch==2.1.0 torchvision torchaudio
```
