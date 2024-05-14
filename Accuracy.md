Accuracy
-----------------

<table>
  <tbody>
     <tr>
        <th>Framework</th>
        <th>Version</th>
        <th>Architecture</th>
        <th>Archive</th>
        <th>HTML</th>
        <th>XLSX</th>
        <th>Comments</th>
     </tr>
     <tr>
        <td><b>Intel® Distribution of OpenVINO™ Toolkit</b></td>
        <td>2023.3</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2023.3.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino-2023.3.tar.gz">TAR.GZ</a></td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/OpenVINO-2023.3-public_models-14-05-2024.html">HTML</a></td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/OpenVINO-2023.3-public_models-14-05-2024.xlsx">XLSX</a></td>
        <td align=center>&mdash;</td>
     </tr>
     <tr>
        <td><b>TFLite</b></td>
        <td>2.14</td>
        <td>RISC-V</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.tar.gz">TAR.GZ</a></td>
        <td align=center>&mdash;</td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/TFLite-2.14-riscv-1000images-public_models-05-04-2024.xlsx">XLSX</a></td>
        <td> Parameters:<br><ul><li>Models downloaded and converted to .tflite by script <a title="" href="https://github.com/itlab-vision/dl-benchmark/commit/2f95fde8bff977b1687432bd8e0334243d94f263">convert_models_to_tflite.sh</a></li><li>Accuracy calculated on the first 1000 images of the ImageNet validation dataset</li></ul> </td>
     </tr>
     <tr>
        <td><b>Apache TVM</b></td>
        <td>0.15</td>
        <td>RISC-V</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.tar.gz">TAR.GZ</a></td>
        <td align=center>&mdash;</td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/TVM-0.15-ol2-riscv-1000images-public_models-2024-03-19.xlsx">XLSX</a></td>
        <td> Parameters:<br><ul><li>Models downloaded and converted to .json by script <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/convert_models_to_tvm.sh">convert_models_to_tvm.sh</a> and compiled to .tar by script <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/compile_tvm_models.sh">compile_tvm_models.sh</a></li><li>opt_level=2</li><li>Accuracy calculated on the first 1000 images of the ImageNet validation dataset</li></ul> </td>
     </tr>
     <tr>
        <td><b>OpenVINO™ toolkit</b></td>
        <td>2023.3.0</td>
        <td>RISC-V</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/openvino_riscv.tar.gz">TAR.GZ</a></td>
        <td align=center>&mdash;</td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/OpenVINO-2023.3-riscv-1000images-3_public_models_for_paper-28-02-2024.xlsx">XLSX</a></td>
        <td><ul><li>Guide to build the OpenVINO toolkit is available <a title="" href="https://github.com/itlab-vision/dl-benchmark/tree/master/src/build_scripts/openvino/riscv64">here</a></li><li>Accuracy calculated on the first 1000 images of the ImageNet validation dataset</li></ul> </td>
     </tr>
     <tr>
        <td><b>Apache TVM</b></td>
        <td>0.14</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.tar.gz">TAR.GZ</a></td>
        <td align=center>&mdash;</td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/TVM-0.14-ol2-public_models-2024-02-19.xlsx">XLSX</a></td>
        <td> Parameters:<br><ul><li>Models downloaded and converted to .json by script: <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/convert_models_to_tvm.sh">convert_models_to_tvm.sh</a></li><li>opt_level=2</li></ul> </td>
     </tr>
     <tr>
        <td><b>Apache TVM</b></td>
        <td>0.14.dev264</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.dev264.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/tvm-0.14.dev264.tar.gz">TAR.GZ</a></td>
        <td align=center>&mdash;</td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/TVM-0.14-ol0-public_models-2023-12-20.xlsx">XLSX</a></td>
        <td> Parameters:<br><ul><li>Models downloaded and converted to .json by script: <a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/docker/TVM/convert_models_to_tvm.sh">convert_models_to_tvm.sh</a></li><li>opt_level=0</li></ul> </td>
     </tr>
     <tr>
        <td><b>Intel® Distribution of OpenVINO™ Toolkit</b></td>
        <td>2022.3</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.3.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.3.tar.gz">TAR.GZ</a></td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/OpenVINO-2022.3-public_models-19-10-2023.html">HTML</a></td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/OpenVINO-2022.3-public_models-19-10-2023.xlsx">XLSX</a></td>
        <td align=center>&mdash;</td>
     </tr>
     <tr>
        <td><b>Intel® Distribution of OpenVINO™ Toolkit</b></td>
        <td>2022.2</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.2.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.2.tar.gz">TAR.GZ</a></td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/OpenVINO-2022.2-public_models-18-06-2023.html">HTML</a></td>
        <td><a title="" href="https://github.com/itlab-vision/dl-benchmark/blob/master/results/accuracy/OpenVINO-2022.2-public_models-18-06-2023.xlsx">XLSX</a></td>
        <td align=center>&mdash;</td>
     </tr>
     <tr>
        <td><b>Intel® Distribution of OpenVINO™ Toolkit</b></td>
        <td>2022.1</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.1_2022.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2022.1_2022.tar.gz">TAR.GZ</a></td>
        <td><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/accuracy/OpenVINO-2022.1-public_models-27-12-2022.html">HTML</a></td>
        <td><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/accuracy/OpenVINO-2022.1-public_models-27-12-2022.xlsx">XLSX</a></td>
        <td align=center>&mdash;</td>
     </tr>
     <tr>
        <td><b>Intel® Distribution of OpenVINO™ Toolkit</b></td>
        <td>2021.4</td>
        <td>x86</td>
        <td align=center><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2021.4_2022.zip">ZIP</a><br><a title="" href="https://github.com/itlab-vision/dl-benchmark/archive/refs/tags/2021.4_2022.tar.gz">TAR.GZ</a></td>
        <td><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/accuracy/OpenVINO-2021.4-public_models-20-04-2022.html">HTML</a></td>
        <td><a title="" href="https://itlab-vision.github.io/dl-benchmark/results/accuracy/OpenVINO-2021.4-public_models-20-04-2022.xlsx">XLSX</a></td>
        <td align=center>&mdash;</td>
     </tr>
  </tbody>
</table>
