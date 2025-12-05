FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
	build-essential \
	curl \
	git \
	rsync \
	htop \
	nvtop \
    && rm -rf /var/lib/apt/lists/*

CMD ["/bin/bash"]
