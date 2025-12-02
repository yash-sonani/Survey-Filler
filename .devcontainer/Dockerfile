# Base OS
FROM ubuntu:22.04

RUN apt-get update \
&& apt-get upgrade -y \
&& DEBIAN_FRONTEND=noninteractive \
apt-get install -y --no-install-recommends \
  gpg-agent=* \
  software-properties-common=* \
  tzdata=* \
  git=* \
  vim=* \
  make=* \
  openssh-client=* \
  less=* \
  zip=* \
  unzip=* \
&& apt-get clean \
&& rm -rf /var/lib/apt/lists/* \
&& add-apt-repository ppa:deadsnakes/ppa -y

# Install Python 3.12
RUN DEBIAN_FRONTEND=noninteractive \
    apt-get update \
    && apt-get install -y --no-install-recommends \
        python3.12=* \
        python3-pip=* \
        python3.12-distutils=* \
        python3.12-venv=* -y \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/* \
    && rm /usr/bin/python3 \
    && ln -s /usr/bin/python3.12 /usr/bin/python3 \
    && ln -s /usr/bin/python3.12 /usr/bin/python \
    && python -m ensurepip --upgrade \
    && python -m pip install --upgrade setuptools

# Set Environment
ARG DOCKER_TZ=US/Central
ENV TZ=$DOCKER_TZ
