## CUDA support

  * biniou has been thinked as a cpu-only-no-gpu-required application, but it should be really easy to make it use your NVIDIA GPU to accelerate inferences. As of commit [[630c975](https://github.com/Woolverine94/biniou/commit/630c9756ffdf8d80fd1e83195e2178610f8d08e3)] (11/27/23), biniou will support the following features **for all modules, except Chatbot, Llava 1.5 and Faceswap modules** :
    - Autodetection of CUDA device and configuration of biniou to use it
    - If CUDA is enabled, using fp16 torch_dtype, which will force you to re-download the models, but half the size of them (when supported).
    - If CUDA is enabled, using cpu_offload to save as much VRAM as possible (when supported).
  * Complementary prerequisites are a 4GB+ VRAM Nvidia GPU using a working CUDA 12.1 environment and an already functional biniou standard installation.
  * You can easily activate CUDA support by running :

    - `update_cuda.sh` if you are a GNU/Linux user
    - `update_win_cuda.cmd` if you are a Windows user

You must now always update biniou using these CUDA updates scripts, as the standards updates scripts will do a rollback to the cpu-only PyTorch version.