Ideas
-----------------

New features:

1. Extend the set of inference frameworks and models in regular benchmarks. Support for inference using [OpenCV][OpenCV] (DNN module, with / without Inference Engine backend), [MXNet][MXNet], [PyTorch][PyTorch].
1. Check models for the following frameworks: [TensorFlow lite][TensorFlow-lite] and [ONNXRuntime][ONNXRuntime].
1. Develop docker containers for [TensorFlow lite][TensorFlow-lite] and [ONNXRuntime][ONNXRuntime].
1. Check docker containers for the following frameworks: [Intel® Optimization for Caffe][Intel-Caffe], [Intel® Optimization for TensorFlow][Intel-TensorFlow].
1. Provide collecting the performance metrics and the accuracy metrics for the following frameworks: [Intel® Optimization for Caffe][Intel-Caffe], [Intel® Optimization for TensorFlow][Intel-TensorFlow], [TensorFlow lite][TensorFlow-lite] and [ONNXRuntime][ONNXRuntime].
1. Test prepared step-by-step [manual][manual].
1. Automate the regular testing of the main scenario correctness, the final collecting of the performance metrics and the accuracy of the available deep models using generally accepted CI/CD tools.
1. Develop a demo to demonstrate the main scenario of the benchmarking system DLI.
1. Develop and/or integrate utilities for converting models from one storage format to another one. Providing the ability to convert models between framework formats supported by the benchmarking system DLI, or to the ONNX format.
1. Extend the set of hardware platforms for regular performance measurements (RaspberryPi 4 8GB) (if we will have access to hardware).

Papers:

1. An overview of frameworks for inferring deep neural network models and comparing their functionality.


<!-- LINKS -->
[OpenCV]: https://opencv.org
[MXNet]: https://mxnet.apache.org
[PyTorch]: https://pytorch.org
[ONNXRuntime]: https://onnxruntime.ai
[TensorFlow-lite]: https://www.tensorflow.org/lite
[Intel-Caffe]: https://github.com/intel/caffe
[Intel-TensorFlow]: https://www.intel.com/content/www/us/en/developer/articles/guide/optimization-for-tensorflow-installation-guide.html
[manual]: https://github.com/itlab-vision/dl-benchmark/wiki/Manual
