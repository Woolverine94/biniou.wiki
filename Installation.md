biniou uses a Python virtual environment, therefore it is cross-platform and you can run it on the following platforms :<br/><br/>
  • <a href="#debian-12---ubuntu-22043--linux-mint-212">Debian 12 / Ubuntu 22.04.3 / Linux Mint 21.2</a><br/>
  • <a href="#windows-10--windows-11">Windows 10 / Windows 11</a><br/>
  • <a href="#macos-homebrew-install">macOS Homebrew install</a><br/>
  • <a href="#dockerfile">Docker via Dockerfile</a><br/>

⚠️ As biniou is still in an early stage of development, it is **recommended** to install it in an "expendable" virtual machine ⚠️<br/>
<p align="justify">biniou itself works inside his Python virtual environment and thus, should be harmless to your system, but its prerequisites could conflict with already installed softwares. If you're not sure how to install, and have this option, use the <a href="#dockerfile">Dockerfile install method</a>, which does not modify at all your operating system and create an isolated docker container. You could also use a virtual machine with a supported OS.</p>

## Debian 12 /  Ubuntu 22.04.3 / Linux Mint 21.2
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

## Windows 10 / Windows 11
Windows installation has more prerequisites than linux one, and requires following softwares (that will be installed automatically during the install process) : 
  - Git 
  - Python 
  - OpenSSL
  - Visual Studio Build tools
  - Windows 10/11 SDK
  - Vcredist x86/64
  - ffmpeg
  - ... and all their dependencies.
<p align="justify">It's a lot of changes on your operating system, and this <b>could potentially</b> bring unwanted behaviors on your system, depending on which softwares are already installed on it.</br></br>
⚠️ You should really make a backup of your system and datas before starting the installation process. ⚠️ 
</p>

  1. **Download** [wget](https://eternallybored.org/misc/wget/) for windows :<br/> 
[https://eternallybored.org/misc/wget/1.21.4/64/wget.exe](https://eternallybored.org/misc/wget/1.21.4/64/wget.exe)<br/> 
><u>Note :</u> **DO NOT** move wget from your default downloads folder, it will be used by the install script and is expected to be in the same directory.

  2. **Download and execute** from your default downloads folder :<br/> 
    * **for Windows 10 :** [install_win10.cmd](https://raw.githubusercontent.com/Woolverine94/biniou/main/install_win10.cmd)<br/> 
    * **for Windows 11 :** [install_win11.cmd](https://raw.githubusercontent.com/Woolverine94/biniou/main/install_win11.cmd)<br/> 
*<p align=center>(right-click on the link and select "Save Target/Link as ..." to download)</br><br/></p>*
All the installation is automated, but Windows UAC will ask you confirmation for each software installed during the "prerequisites" phase. 
## macOS Homebrew install
⚠️ Homebrew install is ***theoretically*** compatible with macOS, but has not been tested. Use at your own risk. ⚠️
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
  2. **Launch** the container : 
```bash
docker run -it -p 7860:7860 \
-v biniou_outputs:/home/biniou/biniou/outputs \
-v biniou_models:/home/biniou/biniou/models \
-v biniou_cache:/home/biniou/.cache/huggingface \
-v biniou_gfpgan:/home/biniou/biniou/gfpgan \
biniou:latest
```
><u>Note :</u> to save storage space, the previous container launch command defines common shared volumes for all biniou containers.<br/>