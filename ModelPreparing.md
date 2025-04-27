Model preparing
-----------------

### Intel® Distribution of OpenVINO™ Toolkit

To prepare models and data for benchmarking, please, follow instructions.

1. Create `<working_dir>` directory which will contain models and datasets.

    ```bash
    mkdir <working_dir>
    ```  

1. Download models using the OpenVINO Model Downloader tool to
   the `<working_dir>` directory:

   ```bash
   omz_downloader --all --output_dir <working_dir> --cache_dir <cache_dir>
   ``` 

1. Convert models using the OpenVINO Model Converter tool to
   the `<working_dir>` directory:

   ```bash
   omz_converter --output_dir <working_dir> --download_dir <working_dir>
   ``` 

1. (Optional) Convert models to the INT8 precision:

   1. Prepare configuration files in accordance with
      `src/configs/quantization_configuration_file_template.xml`. Please, use 
      GUI application (`src/config_maker`).

   1. Quantize models to the INT8 precision using the script
      `src/quantization/quantization.py` in accordiance with 
      `src/quantization/README.md`.

      ```bash
      python3 ~/dl-benchmark/src/quantization/quantization.py -c <config_path>
      ``` 

### Intel® Optimization for Caffe

In the initial versions we used models as part of the 
[OpenVINO™ Toolkit](https://docs.openvino.ai/2023.0/index.html) - Open Model
Zoo repository.

### Intel® Optimizations for TensorFlow

We used OMZ-models for performance analysis. To download these models,
please, use the OpenVINO Model Downloader tool described earlier
and load TensorFlow-models by names.

```bash
omz_downloader --name <model_name> --output_dir <working_dir> --cache_dir <cache_dir>
```

Models stored in pb- or meta-format can be inferred directly.
Models stored in the h5-format should be converted to te pb-format
using `omz_converter`.

```bash
omz_converter --name <model_name> --output_dir <working_dir> \
              --download_dir <working_dir>
```
For several models its required to export `PYTHONPATH` before model convertation.

```bash
export PYTHONPATH=`pwd`:`pwd`/<model_name>/models/research/slim
```

### TensorFlow Lite

We used TensorFlow-models from the OpenVINO™ Toolkit Open Model Zoo.
These models we converted into tflite-format using the internal
conveter (`src/model_converters/tflite_conveter.py`).

```bash
python tflite_converter.py --model-path <model_path> \
                           --input-names <inputs> \
                           --output-names <outputs> \
                           --source-framework tf
```

Also we inferred several models from [TF hub][tf-hub].

### ONNX Runtime

`omz_converter` supports exporting of PyTorch-models to ONNX-format. 
For more info see [Exporting a PyTorch Model to ONNX Format](https://docs.openvino.ai/latest/openvino_docs_MO_DG_prepare_model_convert_model_Convert_Model_From_PyTorch.html).

1. Create `<working_dir>` directory which will contain models and datasets.

   ```bash
   mkdir <working_dir>
   ```

1. Download models using the OpenVINO Model Downloader tool to
   the `<working_dir>` directory:

   ```bash
   omz_downloader --all --output_dir <working_dir> \
                  --cache_dir <cache_dir>
   ```
   or
   ```bash
   omz_downloader --name <model_name> --output_dir <working_dir> \
                  --cache_dir <cache_dir>
   ```

1. Convert models using the OpenVINO Model Converter tool to
   the `<working_dir>` directory:

   ```bash
   omz_converter --output_dir <working_dir> --download_dir <working_dir>
   ```

   `output_dir` will contain model converted to ONNX-format. 

### MXNet

To infer MXNet-models it is required to install GluonCV Python package.

```bash
pip install gluoncv[full]
```

### OpenCV DNN

We used TensorFlow, Caffe and ONNX models from the OpenVINO™ Toolkit Open Model Zoo.

### PyTorch

To infer PyTorch-models it is required to install the `torchvision` Python package
or to download models from the OpenVINO™ Toolkit Open Model Zoo.

```bash
pip install torchvision
```

### Apache TVM

We used Caffe, TensorFlow, PyTorch and ONNX models from the OpenVINO™ Toolkit Open Model Zoo.

### DGL

To infer DGL-models it is required to install the
[PyTorch](https://github.com/itlab-vision/dl-benchmark/wiki/BuildingForLinux#pytorch-pre-requisites)
and [DGL](https://github.com/itlab-vision/dl-benchmark/wiki/BuildingForLinux#dgl-pre-requisites) Python packages.
From the model files, you have to download a file in the PyTorch format (`.pt`, `.pth`)
and a `.py` file with a description of the architecture.
[This repository](https://github.com/itlab-vision/itlab-vision-dl-benchmark-models/tree/main/dgl/models/classification/GCN)
provides an example of the described files.

### Spektral

Spektral uses keras save/load system implemented in newer versions of Tensorflow using special `.keras`
file format. Additionaly, the `.py` file of the class implementation of graph neural network is required.
Examples can be found in [here]( https://github.com/itlab-vision/itlab-vision-dl-benchmark-models/tree/main/spektral).

### RKNN

RKNN launcher supports models in .rknn formats. To obtain models in this format [RKNN Toolkit 2](https://github.com/rockchip-linux/rknn-toolkit2) must be used. It supports conversions from various frameworks (e.g. ONNX, TensorFlow Lite, PyTorch).

### ncnn

To infer ncnn-models it is required to install the `ncnn` Python package.

```bash
pip install ncnn
```

### PaddlePaddle

You can download models directly from the PaddleClas repository. The list
of models is available [here](https://github.com/PaddlePaddle/PaddleClas/blob/release/2.5.2/docs/en/models/index.rst).
To download and unpack model, please, use the following commands.

```bash
wget https://paddle-imagenet-models-name.bj.bcebos.com/dygraph/inference/<model_name>.tar
tar -xf <model_name>.tar
```

### ExecuTorch

[TBD]


<!-- LINKS -->
[tf-hub]: https://tfhub.dev
