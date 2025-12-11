FROM mcr.microsoft.com/devcontainers/universal:2-linux

#install node.js (lTS)
ARG NODE_VERSION=20
RUN curl -fsSL https://deb.nodesource.com/setup_${NODE_VERSION}.x | sudo -E bash - \
    && apt-get update \
    && apt-get install -y nodejs \
    && npm install -g @vue/cli

#install flask
RUN pip3 install flask