Model preparing
-----------------

**Intel® Distribution of OpenVINO™ Toolkit**

To prepare models and data for benchmarking, please, follow instructions.

1. Create `<working_dir>` directory which will contain models and datasets.

   ```bash
   mkdir <working_dir>
   ```  

1. Download models to the `<working_dir>` directory using
   the OpenVINO model downloader tool:

   ```bash
   omz_downloader --all --output_dir <working_dir> --cache_dir <cache_dir>
   ``` 

1. Convert models using OpenVINO model converter tool to
   the `<working_dir>` directory:

   ```bash
   omz_converter --output_dir <working_dir> --download_dir <working_dir>
   ```

**Intel® Optimization for Caffe**

[TBD]

**Intel® Optimization for TensorFlow**

[TBD]
