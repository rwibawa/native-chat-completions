# NVIDIA CUDA Toolkit 13.5
```shell
$ lsb_release -a

$ wget https://developer.download.nvidia.com/compute/cuda/repos/ubuntu2604/sbsa/cuda-ubuntu2604.pin
$ sudo mv cuda-ubuntu2604.pin /etc/apt/preferences.d/cuda-repository-pin-600
$ wget https://developer.download.nvidia.com/compute/cuda/13.5.0/local_installers/cuda-repo-ubuntu2604-13-5-local_13.5.0-1_arm64.deb
$ sudo dpkg -i cuda-repo-ubuntu2604-13-5-local_13.5.0-1_arm64.deb
$ sudo cp /var/cuda-repo-ubuntu2604-13-5-local/cuda-*-keyring.gpg /usr/share/keyrings/
$ sudo apt-get update
$ sudo apt-get -y install cuda-toolkit-13-5
```

# NVIDIA cuDNN
```shell
$ wget https://developer.download.nvidia.com/compute/cudnn/9.29.0/local_installers/cudnn-local-repo-ubuntu2604-9.29.0_1.0-1_arm64.deb
$ sudo dpkg -i cudnn-local-repo-ubuntu2604-9.29.0_1.0-1_arm64.deb
$ sudo cp /var/cudnn-local-repo-ubuntu2604-9.29.0/cudnn-*-keyring.gpg /usr/share/keyrings/
$ sudo apt-get update
$ sudo apt-get -y install cudnn
$ sudo apt-get -y install cudnn9-cuda-13
```

# NVIDIA TensorRT
```shell
$ wget https://developer.download.nvidia.com/compute/tensorrt/11.5.0/local_installers/nv-tensorrt-local-repo-ubuntu2604-11.5.0-cuda-13.5_1.0-1_arm64.deb
$ sudo dpkg -i nv-tensorrt-local-repo-ubuntu2604-11.5.0-cuda-13.5_1.0-1_arm64.deb 
$ sudo cp /var/nv-tensorrt-local-repo-ubuntu2604-11.5.0-cuda-13.5/nv-tensorrt-local-5BA3D35B-keyring.gpg /usr/share/keyrings/
$ sudo apt-get update
$ sudo apt-get -y install nv-tensorrt
$ sudo apt-get -y install tensorrt
```
