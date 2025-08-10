Performance
-----------------

<table>
  <tbody>
     <tr>
        <th>Framework</th>
        <th>Version</th>
        <th>Architecture</th>
        <th>Archive</th>
        <th>Mode</th>
        <th>HTML</th>
        <th>XLSX</th>
        <th>Comments</th>
     </tr>
     <tr>
        <td><b>Apache TVM</b></td>
        <td>0.16.0</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2024.3_and_tvm-0.16.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2024.3_and_tvm-0.16.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/TVM-v0.16.0-host-20.12.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Default number of threads</li><li>Models downloaded and converted to .json by script: <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/convert_models_to_tvm.sh">convert_models_to_tvm.sh</a></li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2024.3</td>
        <td>x86</td>
        <td align=center><a title="" href="">ZIP</a><br><a title="" href="">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO_2024.3.0-host-30.10.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2023.3</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2023.3.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2023.3.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2023.3-host-24.04.2024.html">LINK</a></td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2023.3-host-24.04.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>TFLite</b></td>
        <td>2.14.0</td>
        <td>RISC-V</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/TFLite-2.14-riscv-public_models-07.04.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Models downloaded and converted to .json by script <a title="" href="https://github.com/itlab-vision/dl-benchmark/pull/519/files#diff-7d969f1e39605e77e903e60d2d9cf277b2e9472e4d3351bcf5f510dfcd310840">convert_models_to_tflite.sh</a> </li></ul></td>
     </tr>
     <tr>
        <td><b>Apache TVM</b></td>
        <td>0.15</td>
        <td>RISC-V</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/TVM-0.15-riscv-public_models-23.03.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Models downloaded and converted to .json by script <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/convert_models_to_tvm.sh">convert_models_to_tvm.sh</a> and compiled to .tar by script <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/compile_tvm_models.sh">compile_tvm_models.sh</a></li></ul></td>
     </tr>
     <tr>
        <td><b>Apache TVM</b></td>
        <td>0.14.dev264</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/TVM-0.14.dev264-host-19.02.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Models downloaded and converted to .json by script: <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/convert_models_to_tvm.sh">convert_models_to_tvm.sh</a></li></ul></td>
     </tr>
     <tr>
        <td><b>Apache TVM</b></td>
        <td>0.14.dev264</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/TVM-0.14.dev264-docker-19.02.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Models downloaded and converted to .json by script: <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/convert_models_to_tvm.sh">convert_models_to_tvm.sh</a></li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2023.0</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2023.0.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2023.0.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2023.0-host-15.02.2024.html">LINK</a></td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2023.0-host-15.02.2024.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>MXNet</b></td>
        <td>1.9.1</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/mxnet-1.9.1.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/mxnet-1.9.1.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/MXNet-1.9.1-host-09.11.2023.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul></td>
     </tr>
     <tr>
        <td><b>MXNet</b></td>
        <td>1.9.1</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/mxnet-1.9.1.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/mxnet-1.9.1.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/MXNet-1.9.1-docker-09.11.2023.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul></td>
     </tr>
     <tr>
        <td><b>ONNX Runtime</b></td>
        <td>1.14.0</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/onnx-1.14.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/onnx-1.14.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/onnxruntime-python-1.14.0-host-30-10-2023.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul></td>
     </tr>
     <tr>
        <td><b>ONNX Runtime</b></td>
        <td>1.14.0</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/onnx-1.14.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/onnx-1.14.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center>&mdash;</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/onnxruntime-python-1.14.0-docker-30-10-2023.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2022.3</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.3.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.3.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2022.3-docker-10.10.2023.html">LINK</a></td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2022.3-docker-10.10.2023.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2022.2</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.2.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.2.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2022.2-docker-18.06.2023.html">LINK</a></td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2022.2-docker-18.06.2023.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>Batch FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2022.2</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.2.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.2.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2022.2-host-18.06.2023.html">LINK</a></td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/benchmarking/OpenVINO-2022.2-host-18.06.2023.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>Batch FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2022.1</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.1_2022.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.1_2022.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-2022.1-27-12-2022.html">LINK</a></td>
        <td align=center><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-2022.1-27-12-2022.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>Batch FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2021.4</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2021.4_2022.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2021.4_2022.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-2021.4-20-04-2022.html">LINK</a></td>
        <td align=center><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-2021.4-20-04-2022.xlsx">XLSX</a></td>
        <td>Python API<br>Metrics:<br><ul><li>Batch FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>2020.2</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/mmst21.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/mmst21.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-2020.2-public_models-24-05-2020.html">Public&nbsp;Models</a><br><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-2020.2-intel_models-24-05-2020.html">Intel&nbsp;Models</a></td>
        <td align=center>&mdash;</td>
        <td>Python API<br>Metrics:<br><ul><li>Batch FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the latency mode</li><li>Optimal number of streams in the throughput mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>R3</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/R3_2019.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/R3_2019.tar.gz">TAR.GZ</a></td>
        <td>Docker</td>
        <td align=center><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-R3-2019-28-04-2020.html">LINK</a></td>
        <td align=center>&mdash;</td>
        <td>Python API<br>Metrics:<br><ul><li>Batch FPS</li></ul>Parameters:<br><ul><li>Default number of threads in the sync mode</li><li>Optimal number of streams in the async mode, number of streams equals number of requests</li></ul></td>
     </tr>
     <tr>
        <td><b>Intel® Distribution<br>of OpenVINO™ Toolkit</b></td>
        <td>R5.01</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/R5.0.1_2018.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/R5.0.1_2018.tar.gz">TAR.GZ</a></td>
        <td>Host</td>
        <td align=center><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/benchmarking/OpenVINO-R5.0.1-2018-04-10-19.html">LINK</a></td>
        <td align=center>&mdash;</td>
        <td>Python API<br>Metrics:<br><ul><li>Latency (for the sync mode) and average time of the single pass (for the async mode)</li><li>Batch FPS</li></ul>Parameters:<br><ul><li>Number of threads in the sync mode is written in the table header ("Thread count")</li><li>Number of requests and streams in the async mode is written in the table header ("Async request count" and "Stream count")</li></ul></td>
     </tr>
  </tbody>
</table>

**Note:** DLI supports two execution modes. The first one is an execution in Docker container (it is named Docker in the table), and the second one is a direct execution on the host (it is named Host in the table).
