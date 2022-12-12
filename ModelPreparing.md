Model preparing
-----------------

**Intel® Distribution of OpenVINO™ Toolkit**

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

**Intel® Optimization for Caffe**

[TBD]

**Intel® Optimization for TensorFlow**

[TBD]
