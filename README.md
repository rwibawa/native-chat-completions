# native-chat-completions
Using the Foundry Local SDK v2 to build an AI app. This one shows how to run streaming chat completions in-process.

## References

- H/W: MS Surface Ultra - RTX Spark 128 GB Unified RAM
- Win11 on ARM
- [Foundry Local - Get Started](https://learn.microsoft.com/en-us/azure/foundry-local/get-started?pivots=programming-language-python)


## 1. Native Chat Completions (Python)

Run streaming chat completions in-process using the SDK v2 typed `ChatSession`
API. No local HTTP service is required.

> Part of the [Foundry Local samples for Python](../).

### Prerequisites

- [Foundry Local](https://learn.microsoft.com/azure/foundry-local/) installed
- Python 3.11+

### 1.1. Setup `miniconda` on Ubuntu (WSL2)
```shell
$ wget https://repo.anaconda.com/miniconda/Miniconda3-latest-Linux-aarch64.sh
$ bash Miniconda3-latest-Linux-aarch64.sh
$ source ~/.bashrc
$ conda --version

$ conda create -n npu-arm64 python=3.13
$ conda activate npu-arm64
$ python --version

```

### Better setup: one JupyterLab, multiple Conda kernels
Instead of installing an entire copy of Jupyter for every project:
```
Ubuntu WSL2
│
├── Conda
│   │
│   ├── jupyter
│   │      └── JupyterLab
│   │
│   ├── ollama-ai
│   │      ├── Python
│   │      └── Ollama client
│   │
│   └── spark-ml
│          ├── Python
│          └── GPU/ML libraries
│
└──────── HTTP ──────────► Windows Ollama :11434
                                  │
                                  ▼
                              RTX Spark
                                  │
                     qwen / gpt-oss / coder
```

#### Install `ollama`
```shell
$ sudo apt-get install zstd -y
$ curl -fsSL https://ollama.com/install.sh | sh
$ sudo systemctl stop ollama
$ sudo systemctl disable ollama
# $ curl http://localhost:11434/api/tags
$ WINDOWS_HOST=$(ip route show | awk '/default/ {print $3; exit}')
$ echo "$WINDOWS_HOST"
$ curl -v "http://${WINDOWS_HOST}:11434/api/tags"
$ export OLLAMA_HOST="http://${WINDOWS_HOST}:11434"
$ ollama list
```

#### Build `conda` environments
```shell
$ conda create -n jupyter python=3.14 jupyterlab notebook ipykernel -y
$ conda deactivate
$ conda activate jupyter
$ python --version
$ jupyter lab
$ conda deactivate

$ conda create -n ollama-ai python=3.14 ipykernel pip -y
$ conda activate ollama-ai
$ pip install ollama
$ python -m ipykernel install \
    --user \
    --name ollama-ai \
    --display-name "Python (Ollama)"
$ conda activate jupyter
$ jupyter lab
$ conda deactivate
$ python --version
```

### 1.2 Run

```bash
# $ pip install foundry-local-sdk openai
$ cd python
$ pip install -r requirements.txt
$ python src/app.py
```


## 2. Native Chat Completions (Rust)

Non-streaming and streaming chat completions using the stateful v2 `ChatSession` API.

> Part of the [Foundry Local samples for Rust](../).

## Prerequisites

- [Foundry Local](https://learn.microsoft.com/azure/foundry-local/) installed
- Rust 1.70+

### 2.1. Setup & Run
```shell
$ cd rust/

# Install rust
$ lsb_release -a
$ curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
$ cat ~/.cargo/env 
$ source ~/.cargo/env 
$ vi ~/.profile 
$ rustc --version
$ cargo --version

$ sudo apt install build-essential -y
$ rustup component add clippy rustfmt
$ rustup update

$ cargo add foundry-local-sdk
$ cargo add tokio --features full
$ cargo add tokio-stream anyhow

$ vi src/main.rs
$ cargo run
$ sudo apt update && sudo apt install -y pkg-config libssl-dev
$ cargo run
$ find ~ /usr /opt -name "libfoundry_local.so" 2>/dev/null
$ export FOUNDRY_LOCAL_LIB_DIR=/home/ryan/miniconda3/envs/ollama-ai/lib/python3.14/site-packages/foundry_local_sdk/_native/linux-arm64
$ export LD_LIBRARY_PATH=$FOUNDRY_LOCAL_LIB_DIR:$LD_LIBRARY_PATH
$ cargo run

$ find /home/ryan/miniconda3/envs/ollama-ai -name "libonnxruntime*.so*"
$ SITE_PKGS=/home/ryan/miniconda3/envs/ollama-ai/lib/python3.14/site-packages
$ mkdir -p ~/foundry-native-libs
$ ln -sf "$SITE_PKGS/foundry_local_sdk/_native/linux-arm64/libfoundry_local.so" ~/foundry-native-libs/
$ ln -sf "$SITE_PKGS/onnxruntime_genai_core/bin/libonnxruntime-genai.so" ~/foundry-native-libs/
$ ln -sf "$SITE_PKGS/onnxruntime/capi/"*.so* ~/foundry-native-libs/
$ ln -sf "$SITE_PKGS/onnxruntime/capi/libonnxruntime.so.1.32.0" ~/foundry-native-libs/libonnxruntime.so
$ export FOUNDRY_LOCAL_LIB_DIR=~/foundry-native-libs
$ export LD_LIBRARY_PATH="$FOUNDRY_LOCAL_LIB_DIR:/usr/local/cuda/lib64:$LD_LIBRARY_PATH"

$ cargo run
```


## 3. Native Chat Completions (JavaScript)

Initialize the SDK, download a model, and run non-streaming and streaming chat completions.

> Part of the [Foundry Local samples for JavaScript](../).

### Prerequisites

- [Foundry Local](https://learn.microsoft.com/azure/foundry-local/) installed
- Node.js 20+

### 3.1 Run

```bash
npm install
npm start
```
