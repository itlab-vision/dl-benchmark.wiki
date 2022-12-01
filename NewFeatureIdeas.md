Ideas
-----------------

1. Extend the set of inference frameworks and models in regular benchmarks. Support for inference using [OpenCV][OpenCV] (DNN module, with / without Inference Engine backend), [MXNet][MXNet], [PyTorch][PyTorch], [ONNXRuntime][ONNXRuntime].
1. Automate the regular testing of the main scenario correctness, the final collecting of the performance metrics and the accuracy of the available deep models using generally accepted CI/CD tools.
1. Develop a demo to demonstrate the main scenario of the benchmarking system DLI.
1. Develop and/or integrate utilities for converting models from one storage format to another one. Providing the ability to convert models between framework formats supported by the benchmarking system DLI, or to the ONNX format.
1. Extend the set of hardware platforms for regular performance measurements (RaspberryPi 4 8GB) (if we will have access to hardware).


<!-- LINKS -->
[OpenCV]: https://opencv.org
[MXNet]: https://mxnet.apache.org
[PyTorch]: https://pytorch.org
[ONNXRuntime]: https://onnxruntime.ai
