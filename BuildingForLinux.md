Building for Linux
-----------------

To install software requirements, please follow instructions.
This manual is for Ubuntu 20.04, for other OS it may be different.

DLI supports several inference frameworks:

- [Intel® Distribution of OpenVINO™ Toolkit][openvino-toolkit] (C++ and Python APIs).
- [Intel® Optimization for Caffe][intel-caffe] (Python API).
- [Intel® Optimizations for TensorFlow][intel-tensorflow] (Python API).
- [TensorFlow Lite][tensorflow-lite] (C++ and Python APIs).
- [ONNX Runtime][onnx-runtime] (C++ and Python APIs).
- [MXNet][mxnet] (Python Gluon API).
- [OpenCV DNN][opencv-dnn] (C++ and Python APIs).
- [PyTorch][pytorch] (C++ and Python APIs).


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

## Intel-caffe pre-requisites

If you prefer [Intel® Optimization for Caffe][intel-caffe] to infer deep neural networks, please, install [Miniconda][miniconda] or [Anaconda][anaconda] and corresponding package `intel-caffe`.

```bash
conda install -c intel-caffe
```

## Intel-tensorflow pre-requisites

If you would like to infer deep models using the [Intel® Optimization for TensorFlow][intel-tensorflow], please, install package `intel-tensorflow` using `pip`.

```bash
pip install intel-tensorflow
```

## TensorFlow lite pre-requisites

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

[TBD]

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


<!-- LINKS -->
[openvino-toolkit]: https://software.intel.com/en-us/openvino-toolkit
[openvino-benchmark-app-build]: https://github.com/openvinotoolkit/openvino/tree/master/samples/cpp/benchmark_app
[openvino-download-page]: https://storage.openvinotoolkit.org/repositories/openvino/packages
[intel-caffe]: https://github.com/intel/caffe
[intel-tensorflow]: https://www.intel.com/content/www/us/en/developer/articles/guide/optimization-for-tensorflow-installation-guide.html
[miniconda]: https://conda.io/miniconda.html
[anaconda]: https://www.anaconda.com/download
[openvino-buildingforlinux]: https://github.com/openvinotoolkit/openvino/wiki/BuildingForLinux
[onnx-runtime]: https://onnxruntime.ai
[tensorflow-lite]: https://www.tensorflow.org/lite
[mxnet]: https://mxnet.apache.org/versions/1.9.1
[opencv-dnn]: https://docs.opencv.org/4.7.0/d2/d58/tutorial_table_of_content_dnn.html
[pytorch]: https://pytorch.org
