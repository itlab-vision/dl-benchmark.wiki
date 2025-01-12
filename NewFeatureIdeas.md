Ideas
-----------------

New features:

1. Extend the set of inference frameworks and models in regular benchmarks:
   [TensorRT](https://developer.nvidia.com/tensorrt) (Python API),
   [ExecuTorch (Python API)](https://pytorch.org/executorch/stable/runtime-python-api-reference.html),
   [JAX/Flax](https://jax.readthedocs.io/en/latest/quickstart.html) (for Google TPUs).
1. Benchmarking ExecuTorch on RISC-V.
1. Study of methods for predicting inference performance (using machine learning).
1. Extend the set of hardware platforms for regular performance measurements
   (RISC-V, RaspberryPi 4 8GB) (if we will have access to hardware).
1. Update GUI application to create configuration files for benchmarking.
1. PyTorch quantization support.
1. ONNX Runtime quantization support.
1. [Intel Extension for PyTorch (for iGPU) support](https://intel.github.io/intel-extension-for-pytorch/xpu/latest/tutorials/introduction.html).
1. Enabling collection of layer-by-layer performance statistics for models.

   − Study the internal capabilities of frameworks (OpenVINO – Benchmark Tool,
     TVM – [Performance Application Programming Interface (PAPI)](https://tvm.apache.org/docs/how_to/profile/papi.html),
     PyTorch, ONNX Runtime, TensorFlow, TensorFlow Lite).
   − Provide support for the main frameworks whose output is supported in the benchmarking system.

1. Implement Python wrappers for the C++ version of the benchmark (for example, using pybind11).
1. An application (first a script) for visualizing the results of inference performance.

   − Input data: models, a set of frameworks, a set of batch sizes, other parameters.
   − Output data: inference performance graphs built using the matplotlib Python-package.

