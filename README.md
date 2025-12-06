# llama-ministral-container

Docker container with `llama-server` (llama.cpp) already compiled for CUDA, configured to run the **Ministral-3-8B-Reasoning-2512-Q5_K_M.gguf** model on GPU.

This repository only packages the runtime: the `llama-server` binary and `.so` libraries must already have been compiled using the same image base (`nvidia/cuda:12.2.2-*-ubuntu22.04`) to avoid GLIBC issues.

---

## Overview

- Base image: `nvidia/cuda:12.2.2-runtime-ubuntu22.04`
- Server: `llama-server` (llama.cpp) with CUDA support
- Model: GGUF mounted as a volume at `/models`
- HTTP exposure: port `8080`
- Orchestration: `docker-compose`

---

## Requirements

- Docker installed with GPU support (NVIDIA Container Toolkit) configured.
- Docker Compose v2.
- `llama.cpp` repository compiled in an image **compatible** with the runtime:
  - Host (example): Ubuntu 24.04 (GLIBC 2.38+)
  - Runtime: Ubuntu 22.04 (GLIBC 2.35)
  - Therefore: the binary must be compiled **inside** a container based on `nvidia/cuda:12.2.2-devel-ubuntu22.04`.

---

## Step 1: compile llama.cpp with CUDA (build container)

On the host, run a development container with the same base as the runtime:

```bash
docker run --rm -it --gpus all \
  -v ~/repositories/llama.cpp:/workspace \
  nvidia/cuda:12.2.2-devel-ubuntu22.04 bash
```

Inside the container:

```bash
apt update && apt install -y \
  build-essential cmake git curl libcurl4-openssl-dev

cd /workspace
rm -rf build
mkdir build && cd build

cmake .. -DGGML_CUDA=ON -DLLAMA_BUILD_SERVER=ON -DGGML_CUDA_F16=ON
make -j$(nproc)
```

This generates the `llama-server` binary and `.so` libraries compatible with the CUDA 12.2 runtime on Ubuntu 22.04.

---

## Step 2: copy the binaries into this repository

On the host, copy the compiled artifacts from the `llama.cpp` repository into the `llama-bin/` folder of this project:

```bash
cd ~/repositories/llama-ministral-container
mkdir -p llama-bin

cp ~/repositories/llama.cpp/build/bin/llama-server llama-bin/
cp ~/repositories/llama.cpp/build/bin/*.so llama-bin/
```

Expected structure:

```text
llama-bin/
  llama-server
  libggml*.so
  libllama.so
  libmtmd.so
```

---

## Step 3: prepare the GGUF model

Place the GGUF model in the `model/` folder of this repository. Example used in `docker-compose.yml`:

```text
model/Ministral-3-8B-Reasoning-2512-Q5_K_M.gguf
```

This folder will be mounted as a volume in the container at `/models`.

---

## Step 4: build the Docker image

With the binaries already present in `llama-bin/`, build the image:

```bash
docker build -t ministral .
```

The `Dockerfile`:
- Uses `nvidia/cuda:12.2.2-runtime-ubuntu22.04`.
- Installs runtime dependencies (`libcurl4`, `libgomp1`).
- Copies `llama-server` to `/usr/local/bin/`.
- Copies all `.so` files to `/usr/local/lib/` and runs `ldconfig`.
- Creates `/models` (where the model will be mounted).
- Exposes port `8080`.

---

## Step 5: start with docker-compose

The `docker-compose.yml` already references the `ministral` image and the GGUF model:

```yaml
version: "3.9"

services:
  ministral:
    image: ministral
    container_name: ministral-server
    runtime: nvidia
    environment:
      - NVIDIA_VISIBLE_DEVICES=all
    volumes:
      - ./model:/models
    ports:
      - "8080:8080"
    command:
      [
        "llama-server",
        "--model", "/models/DevQuasar_mistralai.Ministral-3-8B-Reasoning-2512-GGUF_mistralai.Ministral-3-8B-Reasoning-2512.Q2_K",
        "--mmproj", "/models/DevQuasar_mistralai.Ministral-3-8B-Reasoning-2512-GGUF_mmproj-mistralai.Ministral-3-8B-Reasoning-2512.f16",
        "--host", "0.0.0.0",
        "--port", "8080",
        "--ctx-size", "4096"
      ]
```

To start:

```bash
docker compose up
```

The logs should show something like:

```text
server is listening on http://127.0.0.1:8080
starting main loop...
```

---

## Step 6: test the API

Health check:

```bash
curl http://localhost:8080/health
```

Completion example:

```bash
curl -X POST http://localhost:8080/completion \
  -H "Content-Type: application/json" \
  -d '{"prompt":"Hello","n_predict":50}'
```

In the described environment, the observed performance was approximately **70 tokens/s**.

---

## Summary

- The `llama.cpp` binary and libraries must be compiled **inside** an image compatible with the runtime (avoiding GLIBC errors).
- The `ministral` image packages only the runtime (no model).
- The GGUF model is mounted via volume at `/models`.
- The HTTP server runs on port `8080`, with host `0.0.0.0`, ready to be accessed via `localhost:8080` on the host.

End-to-end flow: compile → copy binaries → place model → build image → start with `docker compose up` → test the API.
