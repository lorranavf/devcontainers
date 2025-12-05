FROM nvcr.io/nvidia/tensorflow:24.11-tf2-py3

RUN apt-get update && apt-get install -y \
    nvtop \
    htop \
    && rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]