# Software

## System packages

Name a system package the way the image's distribution names it.

| Ubuntu | CentOS Stream |
|---|---|
| `build-essential` | `gcc`, `gcc-c++` and `make` |
| `python3-dev` | `python3-devel` |
| `libssl-dev` | `openssl-devel` |

Ubuntu images use apt. CentOS Stream images use dnf.

## NVIDIA GPUs

Boot the image with `CUDA` in its name. It ships the NVIDIA driver and CUDA, with `nvcc` in `/usr/local/cuda/bin`. Don't install the driver. Install the CUDA toolkit only if the artifact needs a different version than the image ships.

## Docker

The images don't include Docker.

A container that uses an NVIDIA GPU needs NVIDIA's container toolkit, configured as a Docker runtime. Restart Docker after configuring it.

Add `cc` to the `docker` group to run Docker without `sudo`. The change applies from the next login.

## ARM

ARM images run on `aarch64` hosts. Node.js and many other projects name ARM downloads `arm64`. Python wheels name them `aarch64`.

## Environment

Set environment variables in `~/.profile` on Ubuntu and `~/.bash_profile` on CentOS Stream, not `~/.bashrc`.
