# Docker Install Script for Ubuntu

Simple Bash script to install Docker on Ubuntu using the official Docker repository and installation method.

Based on the official Docker documentation:

:contentReference[oaicite:0]{index=0}

## What the script does

- Synchronizes system time
- Installs required dependencies
- Adds Docker official GPG key
- Adds Docker APT repository
- Installs Docker Engine and related plugins
- Enables and starts the Docker service
- Adds user to docker group (for rootless usage)

## Requirements

- Ubuntu 20.04+ recommended
- `sudo` access
- Internet connection

## Usage

Clone the repository and run the script:

```bash
git clone https://github.com/ilham-mstfv/install-docker-ubuntu.git
cd install-docker-ubuntu

sudo ./install-docker-ubuntu.sh
```

## Verify installation

After installation:

```bash
docker --version
docker compose version
sudo docker run hello-world
```