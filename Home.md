Deep Learning Inference Benchmark Wiki
===========

General resources
-----------------

- [Getting started](GettingStarted)
- Official site ([RU](https://hpc-education.unn.ru/dli-ru), [ENG](https://hpc-education.unn.ru/en/dli))

How to build
-----------------

- [Linux Systems](BuildingForLinux)

How to deploy and run
-----------------

- [DL‐Benchmark system setup](DL%E2%80%90Benchmark-system-setup)
- [Model preparing](ModelPreparing)
- [Quick deployment guide](QuickDeploymentGuide)
- [Quick startup guide](QuickStartupGuide)
- [Step-by-step manual (from deployment to inference performance and deep model accuracy)](Manual)

How to infer deep models
-----------------
- [Examples of command lines](InferenceCommandLines)

Developer documentation
-----------------

- [Concept](Concept)
- [Architecture](Architecture)
- [Contribution guide](ContributionGuide)
- [Coding style guide](CodingStyleGuide)
- [Tests](Tests)
- [Papers](Papers)
- [New feature ideas](NewFeatureIdeas)

Benchmarking results
-----------------

Datasets:

- Image classification: [ImageNet][ImageNet]
- Object detection: [MS COCO][MSCOCO], [PASCAL VOC][PASCALVOC]
- Semantic segmentation: [MS COCO][MSCOCO], [PASCAL VOC][PASCALVOC]
- Instance segmentation: [MS COCO][MSCOCO]
- Semantic segmentation of on-road scenes: [Cityscapes][Cityscapes]
- Face detection: [LFW][LFW], [VGGFace2][VGGFace2], [Wider Face][WiderFace]
- Other tasks: public images from the Internet

Checked models for supported frameworks:

- Checked models inferring by Intel® Distribution of OpenVINO™ toolkit ([public models][openvino-public-models], [Intel models][openvino-intel-models])
- [Checked models][caffe-models] inferring by Caffe
- [Checked models][tensorflow-models] inferring by TensorFlow
- [Checked models][tensorflowlite-models] inferring by TensorFlow Lite
- [Checked models][onnxruntime-models] inferring by ONNX Runtime
- [Checked models][mxnet-models] inferring by MXNet (Gluon API)
- [Checked models][opencv-dnn-models] inferring by OpenCV DNN
- [Checked models][pytorch-models] inferring by PyTorch
- [Checked models][tvm-models] inferring by Apache TVM
- [Checked models][ncnn-models] inferring by ncnn
- [Checked models][paddle-models] inferring by PaddlePaddle
- [Checked models][iree-models] inferring by IREE

Parameters:

- [List of parameters](Parameters)

Metrics:

- [Performance metrics](PerformanceMetrics)
- [Accuracy metrics](AccuracyMetrics)

Results:

- [Performance](Performance)
- [Accuracy](Accuracy)


<!-- LINKS -->
[ImageNet]: https://www.image-net.org
[MSCOCO]: http://cocodataset.org/#home
[PASCALVOC]: http://host.robots.ox.ac.uk/pascal/VOC
[Cityscapes]: https://www.cityscapes-dataset.com
[LFW]: http://vis-www.cs.umass.edu/lfw/index.html
[VGGFace2]: http://www.robots.ox.ac.uk/~vgg/data/vgg_face2
[WiderFace]: http://shuoyang1213.me/WIDERFACE
[openvino-public-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_openvino_public_models.md
[openvino-intel-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_openvino_intel_models.md
[caffe-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_caffe.md
[tensorflow-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_tensorflow.md
[tensorflowlite-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_tflite.md
[mxnet-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_mxnet_gluon_modelzoo.md
[opencv-dnn-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_opencv.md
[onnxruntime-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_onnxruntime.md
[pytorch-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_pytorch.md
[tvm-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/validation/validation_results_tvm.md
[ncnn-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/ncnn_models_checklist.md
[paddle-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/paddlepaddle_models_checklist.md
[iree-models]: https://github.com/itlab-vision/dl-benchmark/blob/master/results/iree_models_checklist.md
