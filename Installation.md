biniou uses a Python virtual environment, therefore it is cross-platform and you can run it on the following platforms :<br/><br/>
  • <a href="#GNULinux">GNU/Linux</a><br/>
&nbsp;&nbsp;&nbsp;&nbsp; • <a href="#OpenSUSE-Leap-155--OpenSUSE-Tumbleweed">OpenSUSE Leap 15.5 / OpenSUSE Tumbleweed</a><br/>
&nbsp;&nbsp;&nbsp;&nbsp; • <a href="#Rocky-93--Alma-93--CentOS-Stream-9--Fedora-39">Rocky 9.3 /  Alma 9.3 / CentOS Stream 9 / Fedora 39</a><br/>
&nbsp;&nbsp;&nbsp;&nbsp; • <a href="#debian-12--ubuntu-22043--ubuntu-2404--linux-mint-212">Debian 12 / Ubuntu 22.04.3 / Ubuntu 24.04 / Linux Mint 21.2</a><br/>
  • <a href="#windows-10--windows-11">Windows 10 / Windows 11</a><br/>
  • <a href="#macos-intel-homebrew-install">macOS Intel Homebrew install</a><br/>
  • <a href="#dockerfile">Docker via Dockerfile</a><br/>

<p align="justify">biniou itself works inside his Python virtual environment and thus, should be harmless to your system, but its prerequisites could conflict with already installed softwares. If you're not sure how to install, and have this option, use the <a href="#dockerfile">Dockerfile install method</a>, which does not modify at all your operating system and create an isolated docker container. You could also use a virtual machine with a supported OS.</p>

## GNU/Linux

### OpenSUSE Leap 15.5 / OpenSUSE Tumbleweed

#### One-click installer : 

  1. **Copy/paste and execute** the following command in a terminal : 
```bash
sh <(curl https://raw.githubusercontent.com/Woolverine94/biniou/main/oci-opensuse.sh || wget -O - https://raw.githubusercontent.com/Woolverine94/biniou/main/oci-opensuse.sh)
```

### Rocky 9.3 / Alma 9.3 / CentOS Stream 9 / Fedora 39

#### One-click installer : 

  1. **Copy/paste and execute** the following command in a terminal : 
```bash
sh <(curl https://raw.githubusercontent.com/Woolverine94/biniou/main/oci-rhel.sh || wget -O - https://raw.githubusercontent.com/Woolverine94/biniou/main/oci-rhel.sh)
```

### Debian 12 / Ubuntu 22.04.3 / Ubuntu 24.04 / Linux Mint 21.2

#### One-click installer : 

  1. **Copy/paste and execute** the following command in a terminal : 
```bash
sh <(curl https://raw.githubusercontent.com/Woolverine94/biniou/main/oci-debian.sh || wget -O - https://raw.githubusercontent.com/Woolverine94/biniou/main/oci-debian.sh)
```

#### Manual installation : 

  1. **Install** the pre-requisites as root :
```bash
apt install git pip python3 python3-venv gcc perl make ffmpeg openssl
```
  2. **Clone** this repository as user : 
```bash
git clone https://github.com/Woolverine94/biniou.git
```
  3. **Launch** the installer :
```bash
cd ./biniou
./install.sh
```
  4. (optional) **Install** TCMalloc as root to optimize memory management :
```bash
apt install google-perftools
```
### Windows 10 / Windows 11

Windows installation has more prerequisites than GNU/Linux one, and requires following softwares (which will be installed automatically) : 
  - Git 
  - Python 
  - OpenSSL
  - Visual Studio Build tools
  - Windows 10/11 SDK
  - Vcredist
  - ffmpeg
  - ... and all their dependencies.

<p align="justify">It's a lot of changes on your operating system, and this <b>could potentially</b> bring unwanted behaviors on your system, depending on which softwares are already installed on it.</br>

⚠️ You should really make a backup of your system and datas before starting the installation process. ⚠️ 
</p>

  - **Download and execute**  : [biniou_netinstall.exe](https://github.com/Woolverine94/biniou/raw/main/win_installer/biniou_netinstall.exe)<br/> 
***<p align=left>OR</p>***
  - **Download and execute**  : [install_win.cmd](https://raw.githubusercontent.com/Woolverine94/biniou/main/install_win.cmd) *(right-click on the link and select "Save Target/Link as ..." to download)*<br/>

All the installation is automated, but Windows UAC will ask you confirmation for each software installed during the "prerequisites" phase. You can avoid this by running the choosen installer as administrator.

## macOS Intel Homebrew install
⚠️ Homebrew install is ***theoretically*** compatible with macOS Intel, but has not been tested. Use at your own risk. Also note that biniou is currently incompatible with Apple silicon. ⚠️

⚠️ <u>Update 01/09/2024:</u> Thanks to [@lepicodon](https://github.com/lepicodon), there's a workaround for Apple Silicon's users : you can install biniou in a virtual machine using OrbStack. See [this comment](https://github.com/Woolverine94/biniou/issues/42#issuecomment-2323325835) for explainations. ⚠️ 

  1. **Install** [Homebrew](https://brew.sh/) for your operating system
  2. **Install** required homebrew "bottles" : 
```bash
brew install git python3 gcc gcc@11 perl make ffmpeg openssl
```
  3. **Install** python virtualenv : 
```bash
python3 -m pip install virtualenv
```
  4. **Clone** this repository as user : 
```bash
git clone https://github.com/Woolverine94/biniou.git
```
  5. **Launch** the installer :
```bash
cd ./biniou
./install.sh
```
## Dockerfile
*These instructions assumes that you already have a configured and working docker environment.*
  1. **Create** the docker image :
```bash
docker build -t biniou https://github.com/Woolverine94/biniou.git
```
 or, for CUDA support : 

```bash
docker build -t biniou https://raw.githubusercontent.com/Woolverine94/biniou/main/CUDA/Dockerfile
```
Alternatively, you can directly pull a weekly updated image from ghcr.io using  :

```bash
docker pull ghcr.io/woolverine94/biniou:main
```

 or, for CUDA support : 

```bash
docker pull ghcr.io/woolverine94/biniou-cuda:main
```

  2. **Launch** the container :

  - For Dockerfile generated images :

```bash
docker run -it --restart=always -p 7860:7860 \
-v biniou_outputs:/home/biniou/biniou/outputs \
-v biniou_models:/home/biniou/biniou/models \
-v biniou_cache:/home/biniou/.cache/huggingface \
-v biniou_gfpgan:/home/biniou/biniou/gfpgan \
biniou:latest
```

 or, for CUDA support : 
 
```bash
docker run -it --gpus all --restart=always -p 7860:7860 \
-v biniou_outputs:/home/biniou/biniou/outputs \
-v biniou_models:/home/biniou/biniou/models \
-v biniou_cache:/home/biniou/.cache/huggingface \
-v biniou_gfpgan:/home/biniou/biniou/gfpgan \
biniou:latest
```

  - For docker images pulled from ghcr.io :

```bash
docker run -it --restart=always -p 7860:7860 \
-v biniou_outputs:/home/biniou/biniou/outputs \
-v biniou_models:/home/biniou/biniou/models \
-v biniou_cache:/home/biniou/.cache/huggingface \
-v biniou_gfpgan:/home/biniou/biniou/gfpgan \
ghcr.io/woolverine94/biniou:main
```
or, with CUDA support :

```bash
docker run -it --gpus all --restart=always -p 7860:7860 \
-v biniou_outputs:/home/biniou/biniou/outputs \
-v biniou_models:/home/biniou/biniou/models \
-v biniou_cache:/home/biniou/.cache/huggingface \
-v biniou_gfpgan:/home/biniou/biniou/gfpgan \
ghcr.io/woolverine94/biniou-cuda:main
```
<u>Note :</u> to save storage space, the previous container launch command defines common shared volumes for all biniou containers and ensure that the container auto-restart in case of OOM crash. Remove `--restart` and `-v` arguments if you didn't want these behaviors.<br/>