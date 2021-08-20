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
    && pip3 install astunparse \
    && pip3 install mkl \
    && pip3 install mkl-include \
    && pip3 install setuptools \
    && pip3 install typing_extensions \
    && pip3 install future \
    && pip3 install requests \
    && pip3 install dataclasses \
    && pip3 install pkg-config \
    && pip3 install libuv \
    && ldconfig
pip3 install -r requirements.txt
python setup.py clean
USE_NCCL=OFF USE_MKLDNN=OFF USE_FBGEMM=OFF python3 setup.py build
```