Building for Linux
-----------------

To install software requirements, please follow instructions.
This manual is for Ubuntu 20.04, for other OS it may be different.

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

1. DLI supports several inference frameworks:

   - [Intel® Distribution of OpenVINO™ Toolkit][openvino-toolkit].
   - [Intel® Optimization for Caffe][intel-caffe].
   - [Intel® Optimization for TensorFlow][intel-tensorflow].

   If you would like to infer deep models using the [Intel® Distribution of OpenVINO™ Toolkit][openvino-toolkit] (Python API), please, install `openvino-dev` package using `pip`.

   ```bash
   pip install openvino-dev[caffe,mxnet,onnx,pytorch,tensorflow]==2022.1.0
   ```

   **Note:** there is no way to install `tensorflow` and `tensorflow2` packages to the single virtual environment, so to convert `tensorflow2` models, please, create another virtual environment and install `openvino-dev` package with the support of `tensorflow2`:

   ```bash
   pip install openvino-dev[tensorflow2]==2022.1.0`
   ```

   If you would like to infer deep models using the [Intel® Distribution of OpenVINO™ Toolkit][openvino-toolkit] (C++ API), please, [install the OpenVINO toolkit from sources][openvino-buildingforlinux] and use `benchmark_app` to gather inference performance metrics.

   If you prefer [Intel® Optimization for Caffe][intel-caffe] to infer deep neural networks, please, install [Miniconda][miniconda] or [Anaconda][anaconda] and corresponding package `intel caffe`.

   ```bash
   conda install -c intel caffe
   ```

   If you would like to infer deep models using the [Intel® Optimization for TensorFlow][intel-tensorflow], please, install package `intel-tensorflow` using `pip`.

   ```bash
   pip install intel-tensorflow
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


<!-- LINKS -->
[openvino-toolkit]: https://software.intel.com/en-us/openvino-toolkit
[intel-caffe]: https://github.com/intel/caffe
[intel-tensorflow]: https://www.intel.com/content/www/us/en/developer/articles/guide/optimization-for-tensorflow-installation-guide.html
[miniconda]: https://conda.io/miniconda.html
[anaconda]: https://www.anaconda.com/download
[openvino-buildingforlinux]: https://github.com/openvinotoolkit/openvino/wiki/BuildingForLinux
