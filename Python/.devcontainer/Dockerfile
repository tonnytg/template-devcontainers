# Start with ARM64 Ubuntu image (works natively on Apple Silicon)
FROM --platform=linux/arm64 python:3.11-slim

# Install system dependencies
RUN apt-get update && apt-get install -y \
    build-essential git curl wget unzip \
    && rm -rf /var/lib/apt/lists/*

# Upgrade pip and install Jupyter
RUN pip install --upgrade pip setuptools wheel \
    && pip install jupyterlab

# Install TensorFlow for Apple Silicon (ARM build)
# Note: tensorflow-macos works only on macOS host.
# For Linux ARM containers, use official tensorflow >= 2.12 which has ARM wheels.
RUN pip install tensorflow==2.16.1

# Set working directory
WORKDIR /workspace

