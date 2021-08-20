Mac x86_64 + v1.9.0 + Docker
```
apt-get update && apt-get install -y \
        automake autoconf libpng-dev nano wget npm \
        curl zip unzip libtool swig zlib1g-dev pkg-config \
        git wget xz-utils python3-mock libpython3-dev \
        libpython3-all-dev python3-pip g++ gcc make \
        pciutils cpio gosu git liblapack-dev liblapacke-dev \
        libopenmpi-dev
pip3 install --upgrade pip \
    && pip3 install --upgrade onnx \
    && pip3 install --upgrade onnxruntime \
    && pip3 install --upgrade gdown \
    && pip3 install cmake==3.18.4 \
    && pip3 install --upgrade pyyaml \
    && pip3 install --upgrade ninja \
    && pip3 install --upgrade yapf \
    && pip3 install --upgrade six \
    && pip3 install --upgrade wheel \
    && pip3 install --upgrade moc \
    && pip3 install numpy==1.19.5 \
    && ldconfig
pip3 install -r requirements.txt
make clean
USE_NCCL=OFF USE_FBGEMM=OFF python3 setup.py build
USE_NCCL=OFF USE_MKLDNN=OFF USE_FBGEMM=OFF python3 setup.py build
```