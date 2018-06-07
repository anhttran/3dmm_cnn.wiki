This is the [installation script](https://pastebin.com/7yk054AG) for all dependencies of this repository, which I prepared for convenient installation on a clean Ubuntu 16.04, Cuda 9.2 with Conda. 

Credit goes to [https://github.com/seva100](https://github.com/seva100).

#### Installation instructions:
1. Download the repository and recreate additional files, as described on the repository home page
2. Download and install CUDA for Ubuntu 16.04 (9.2 is the current latest version):
```bash
wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/cuda-repo-ubuntu1604_9.2.88-1_amd64.deb
sudo dpkg -i cuda-repo-ubuntu1604_9.2.88-1_amd64.deb
sudo apt-key adv --fetch-keys http://developer.download.nvidia.com/compute/cuda/repos/ubuntu1604/x86_64/7fa2af80.pub
sudo apt-get update
sudo apt-get install cuda
```
3. Download latest Anaconda or Miniconda
4. Do
```bash
conda create -n=3dmm_cnn python=2.7.*
source activate 3dmm_cnn
```
5. Download [install.sh](https://pastebin.com/7yk054AG) to the project folder, where all the files from repository are contained.
6. Then
   `bash install.sh`

The script installs everything in a conda virtual environment `3dmm_cnn`.