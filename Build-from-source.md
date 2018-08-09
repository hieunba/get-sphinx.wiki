# Build from source

Assuming, _docker_ is installed and configured properly. If you have not had Docker yet, please follow [Install Docker for Windows](https://docs.docker.com/docker-for-windows/install/)

## Start building

To build from scratch, clone the git repo and run docker build:

```sh
git clone https://github.com/hieunba/get-sphinx.git
cd get-sphinx/build/docker/texlive-2017
docker build -t texlive-2017-windows:latest .
```

_Please note_, if you are building for the first time, it will take a while to complete. The most time-consuming part is getting dependencies from TexLive 2017 repository.
