Building for Linux
-----------------

To install software requirements, please follow instructions.
This manual is for Ubuntu 20.04, for other OS it may be different.

DLI supports several inference frameworks:

- [Intel® Distribution of OpenVINO™ Toolkit][openvino-toolkit] (C++ and Python APIs).
- [Caffe][caffe] (Python API).
- [TensorFlow][tensorflow] (Python API).
- [TensorFlow Lite][tensorflow-lite] (C++ and Python APIs).
- [ONNX Runtime][onnx-runtime] (C++ and Python APIs).
- [MXNet][mxnet] (Python Gluon API).
- [OpenCV DNN][opencv-dnn] (C++ and Python APIs).
- [PyTorch][pytorch] (C++ and Python APIs).
- [Apache TVM][tvm] (Python API).
- [Deep Graph Library][dgl-pytorch] (PyTorch-based).
- [Spektral][spektral] (Python API).
- [RKNN][rknn] (C++ API).
- [ncnn][ncnn] (Python API).
- [PaddlePaddle][paddlepaddle] (Python API).
- [ExecuTorch][executorch] (C++ API).


## Common pre-requisites

1. Install Python tools (Python 3.8 is already installed
   by default in Ubuntu 20.04).

   ```bash
   sudo apt install python3-pip python3-venv python3-tk
   ```

1. Create and activate virtual environment.

   ```bash
   cd ~/
   python3 -m venv dl-benchmark-env
   source ~/dl-benchmark-env/bin/activate
   python3 -m pip install --upgrade pip
   ```

1. Clone repository.

   ```bash
   sudo apt install git
   git clone https://github.com/itlab-vision/dl-benchmark.git
   ```

1. Install requirements.

    ```bash
    pip install -r ~/dl-benchmark/requirements.txt
    ```

## OpenVINO toolkit pre-requisites

### Python API

If you would like to infer deep models using the [Intel® Distribution of OpenVINO™ Toolkit][openvino-toolkit] (Python API), please, install `openvino-dev` package using `pip`.

```bash
pip install openvino-dev[caffe,mxnet,onnx,pytorch,tensorflow]==2022.1.0
```

**Note:** there is no way to install `tensorflow` and `tensorflow2` packages to the single virtual environment, so to convert `tensorflow2` models, please, create another virtual environment and install `openvino-dev` package with the support of `tensorflow2`:

```bash
pip install openvino-dev[tensorflow2]==2022.1.0
```

**Note:** please, set the OpenVINO version instead of `2022.1.0`.

### C++ API

If you would like to infer deep models using the [Intel® Distribution of OpenVINO™ Toolkit][openvino-toolkit] (C++ API), please, [install the OpenVINO toolkit from sources][openvino-buildingforlinux] or [download pre-built package][openvino-download-page] and follow [Benchmark C++ tool build instructions][openvino-benchmark-app-build] to get OpenVINO C++ benchmark app built.

## Сaffe pre-requisites

If you prefer [Caffe][caffe] to infer deep neural networks, please, install [Miniconda][miniconda] or [Anaconda][anaconda] and corresponding package `caffe`.

```bash
conda install caffe
```

**Note:** Caffe requires Python <=3.7.

## TensorFlow pre-requisites

If you would like to infer deep models using the [TensorFlow][tensorflow], please, install package `intel-tensorflow` using `pip`.

```bash
pip install tensorflow
```

## TensorFlow Lite pre-requisites

### Python API

To infer deep learning models using the TensorFlow lite framework please install `tensorflow` python package.

```bash
pip install tensorflow
```

### C++ API

TensorFlow lite CPP requires to be built from sources along with dedicated benchmark tool.
Please refer to [build instruction](https://github.com/itlab-vision/dl-benchmark/blob/master/src/cpp_dl_benchmark/tflite_launcher/README.md#build-tensorflow-lite-benchmark) to build binaries.

## ONNX Runtime pre-requisites

### Python API

To infer deep learning models using ONNX Runtime (Python API), please, install the corresponding package.

```bash
pip install onnxruntime
```

### C++ API

ONNX Runtime requires to be built from sources along with dedicated benchmark tool.
Please refer to [build instruction](https://github.com/itlab-vision/dl-benchmark/tree/master/src/cpp_dl_benchmark/onnxruntime_launcher#build-onnx-runtime-benchmark) to build binaries.

## MXNet pre-requisites

### Python API

If you would like to infer deep models using MXNet please install `mxnet` python package.

```bash
pip install mxnet
```

## OpenCV DNN pre-requisites

### Python API

To use OpenCV DNN backend inferring deep models, please, install the `opencv-python` package.

```bash
pip install opencv-python
```

To use the OpenVINO Inference Engine backend, please, install the `openvino` and `openvino-dev` Python packages
and build OpenCV from sources. Set `WITH_OPENVINO` option executing `cmake`. The sequence of required instructions
is represented below. Don't foget to update environment variables.

```bash
OCV_VERSION=4.7.0
git clone --recurse-submodules https://github.com/opencv/opencv.git \
          --depth 1 --branch ${OCV_VERSION} --single-branch
OpenCV_BUILD_DIR=build-opencv
mkdir $OpenCV_BUILD_DIR
cd $OpenCV_BUILD_DIR
cmake -G Ninja \
  -D CMAKE_INSTALL_PREFIX=install \
  -D CMAKE_BUILD_TYPE=Release \
  -D BUILD_EXAMPLES=OFF \
  -D BUILD_TESTS=OFF \
  -D BUILD_DOCS=OFF \
  -D WITH_OPENVINO=ON \
  -D OPENCV_LIB_INSTALL_PATH=lib \
  -D OPENCV_CONFIG_INSTALL_PATH=cmake \
  -D PYTHON3_PACKAGES_PATH=install/python/python3 \
  ./opencv && ninja && cmake --install .'
OpenCV_INSTALL_DIR="$OpenCV_BUILD_DIR/install"
OpenCV_DIR="$OpenCV_INSTALL_DIR/cmake"
LD_LIBRARY_PATH="$OpenCV_INSTALL_DIR/lib${LD_LIBRARY_PATH:+:$LD_LIBRARY_PATH}"
PYTHONPATH="$OpenCV_INSTALL_DIR/python/python3/cv2/python-3.8${PYTHONPATH:+:$PYTHONPATH}"
```

**Note:** please, set the OpenCV version instead of `4.7.0`.

### C++ API

OpenCV DNN CPP requires to be built from sources along with dedicated benchmark tool.
Please refer to [build instruction](https://github.com/itlab-vision/dl-benchmark/tree/master/src/cpp_dl_benchmark/opencv_launcher#build-opencv-dnn-benchmark) to build binaries.

## PyTorch pre-requisites

### Python API

To infer deep learning models using PyTorch, please, install the following packages:

```bash
pip install torch torchvision torchaudio
```

### C++ API

PyTorch CPP requires to be built from sources along with dedicated benchmark tool.
Please refer to [build instruction](https://github.com/itlab-vision/dl-benchmark/blob/master/src/cpp_dl_benchmark/pytorch_launcher/README.md#build-pytorch-benchmark) to build binaries.

## DGL pre-requisites

### Python API

To infer deep learning models using PyTorch, please, install the following packages:

```
pip install  dgl -f https://data.dgl.ai/wheels/torch-2.1/repo.html
```

**Note:** if you have installed dgl-cuXX package, please uninstall it first.

## Spektral pre-requisites

### Python API

If you would like to infer deep models using [Spektral][spektral], please, install the package `spektral`
using pip.

```
pip install spektral
``` 

## RKNN pre-requisites

### C++ API

RKNN requires to be built from sources along with dedicated benchmark tool.
Please refer to [build instruction](https://github.com/itlab-vision/dl-benchmark/blob/master/src/cpp_dl_benchmark/rknn_launcher/README.md#build-rknn-benchmark) to build binaries.

## ncnn pre-requisites

### Python API

To infer deep learning models using ncnn, please, install the following packages:

```bash
pip install ncnn
```

## Apache TVM pre-requisites

### Python API

To infer deep learning models using Apache TVM, please, install the following package:

```bash
pip install apache-tvm
```

**Notes**:

1. If you would like to infer Caffe, MXNet, PyTorch, TensorFlow Lite or ONNX models directly or convert
   these models to the TVM format, please, install the corresponding framework.
1. If you would like to infer TensorFlow models, please, convert these models to the ONNX format using
   [tf2onnx][tensorflow-onnx] according to the recommendations of Apache TVM developers.

## PaddlePaddle pre-requisites

### Python API

To infer deep learning models using PaddlePaddle, please, install the following packages.

Command to install CPU version:
```bash
python -m pip install paddlepaddle -i https://mirror.baidu.com/pypi/simple
```
or
```bash
python -m pip install paddlepaddle -i https://pypi.tuna.tsinghua.edu.cn/simple
```

If you only want to install GPU version, please refer the command below.
```bash
python -m pip install paddlepaddle-gpu -i https://mirror.baidu.com/pypi/simple
```
or
```bash
python -m pip install paddlepaddle-gpu -i https://pypi.tuna.tsinghua.edu.cn/simple
```

## ExecuTorch pre-requisites

### C++ API

[TBD]


<!-- LINKS -->
[openvino-toolkit]: https://software.intel.com/en-us/openvino-toolkit
[openvino-benchmark-app-build]: https://github.com/openvinotoolkit/openvino/tree/master/samples/cpp/benchmark_app
[openvino-download-page]: https://storage.openvinotoolkit.org/repositories/openvino/packages
[caffe]: https://caffe.berkeleyvision.org
[tensorflow]: https://www.tensorflow.org
[miniconda]: https://conda.io/miniconda.html
[anaconda]: https://www.anaconda.com/download
[openvino-buildingforlinux]: https://github.com/openvinotoolkit/openvino/wiki/BuildingForLinux
[onnx-runtime]: https://onnxruntime.ai
[tensorflow-lite]: https://www.tensorflow.org/lite
[mxnet]: https://mxnet.apache.org/versions/1.9.1
[opencv-dnn]: https://docs.opencv.org/4.7.0/d2/d58/tutorial_table_of_content_dnn.html
[pytorch]: https://pytorch.org
[tvm]: https://tvm.apache.org
[dgl-pytorch]: https://www.dgl.ai
[spektral]: https://graphneural.network
[rknn]: https://github.com/rockchip-linux/rknn-toolkit2
[ncnn]: https://github.com/Tencent/ncnn
[tensorflow-onnx]: https://github.com/onnx/tensorflow-onnx
[spektral]: https://graphneural.network
[paddlepaddle]: https://www.paddlepaddle.org.cn/en
[executorch]: https://pytorch.org/executorch-overview
