# llama.cpp-setup
How to setup llama.cpp on linux

### Websites: 
- https://github.com/ggml-org/llama.cpp
- https://llama-cpp.com/getting-started/#how-to-install-llama-cpp-on-linux


## Installation

### Install compiler tools
1. `sudo apt update`
2. `sudo apt install -y git build-essential cmake`
3. `sudo apt-get install libssl-dev`

### Now verify your above installations
```
gcc --version
cmake --version
git --version
openssl version
```
### Install performance tools
1. BLAS libraries improve matrix multiplication performance on CPUs. Install OpenBLAS:<br>
`sudo apt install libopenblas-dev   # Ubuntu/Debian`
2. Nvidia GPU Support with CUDA. If you have an Nvidia GPU, you can significantly accelerate inference with the help of the [CUDA Toolkit](https://developer.nvidia.com/cuda/toolkit).<br>
Or using `sudo apt install nvidia-cuda-toolkit`<br> OR
`sudo apt-get -y install cuda-toolkit-13-2`



### Clone the Llama.cpp repository and build
1. `cd ~/Develop/llama.cpp`
2. `git clone https://github.com/ggml-org/llama.cpp.git .`
3. `mkdir build`
4. Build command: <br>
```
cmake -B build -DGGML_BLAS=ON -DGGML_BLAS_VENDOR=OpenBLAS -DGGML_CUDA=ON
cmake --build build --config Release
```
5. Verify GPU Usage: `nvidia-smi`

### Verify your Installation
1. `cd ~/Develop/llama.cpp`
2. `./build/bin/llama-cli --help`

