FROM ubuntu:latest

RUN apt-get update && apt-get install -y \
    build-essential \
    curl \
    git \
    nvtop \
    htop \
    && rm -rf /var/lib/apt/lists/*

RUN curl https://pyenv.run | bash

ENV HOME /root
ENV PYENV_ROOT $HOME/.pyenv
ENV PATH $PYENV_ROOT/bin:$PATH

RUN echo 'export PYENV_ROOT="$HOME/.pyenv"' >> $HOME/.bashrc
RUN echo 'export PATH="$PYENV_ROOT/bin:$PATH"' >> $HOME/.bashrc
RUN echo 'eval "$(pyenv init --path)"' >> $HOME/.bashrc
RUN echo 'eval "$(pyenv init -)"' >> $HOME/.bashrc

RUN pyenv install 3.11.9
RUN pyenv global 3.11.9

RUN pyenv exec python -m ensurepip
RUN pyenv exec python -m pip install --upgrade pip

COPY requirements.txt .

RUN pyenv exec pip install -r requirements.txt

CMD ["/bin/bash"]