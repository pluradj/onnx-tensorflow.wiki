:octocat: *This page is automatically generated via [GitHub Actions](https://github.com/pluradj/onnx-tensorflow/actions). Please do not edit manually.*

## Environment
Package | Version
---- | -----
Platform | Linux-5.4.0-1031-azure-x86_64-with-debian-buster-sid
Python | 3.6.12 (default, Oct 28 2020, 13:48:18)  [GCC 7.5.0]
onnx | 1.7.0
onnx-tf | 1.6.0 ([e0acee6](https://github.com/pluradj/onnx-tensorflow/commit/e0acee61b2ec0279cf1b8ed93c55ee937e74a865))
tensorflow | 2.3.1

## Summary
Value | Count
---- | -----
Models | 35
Total | 117
:ok: Passed | 100
:x: Failed | 17
:heavy_minus_sign: Skipped | 0

## Details
### 1. bert-squad
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. text/machine_comprehension/bert-squad/model/bertsquad-10.onnx | 416M | 5 | 10 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. text/machine_comprehension/bert-squad/model/bertsquad-8.onnx | 416M | 5 | 8 | :heavy_check_mark: | :heavy_check_mark:
### 2. bidirectional_attention_flow
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. text/machine_comprehension/bidirectional_attention_flow/model/bidaf-9.onnx | 42M | 4 | 9 | :heavy_check_mark: | BackendIsNotSupposedToImplementIt: CategoryMapper is not implemented.
### 3. gpt-2
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. text/machine_comprehension/gpt-2/model/gpt2-10.onnx | 523M | 6 | 10 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. text/machine_comprehension/gpt-2/model/gpt2-lm-head-10.onnx | 634M | 6 | 10 | :heavy_check_mark: | :heavy_check_mark:
### 4. roberta
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. text/machine_comprehension/roberta/model/roberta-base-11.onnx | 476M | 6 | 11 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. text/machine_comprehension/roberta/model/roberta-sequence-classification-9.onnx | 476M | 6 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 5. t5
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. text/machine_comprehension/t5/model/t5-decoder-with-lm-head-12.onnx | 620M | 6 | 12 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. text/machine_comprehension/t5/model/t5-encoder-12.onnx | 418M | 6 | 12 | :heavy_check_mark: | :heavy_check_mark:
### 6. arcface
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/body_analysis/arcface/model/arcfaceresnet100-8.onnx | 249M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
### 7. emotion_ferplus
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/body_analysis/emotion_ferplus/model/emotion-ferplus-2.onnx | 33M | 3 | 2 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 2. vision/body_analysis/emotion_ferplus/model/emotion-ferplus-7.onnx | 33M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/body_analysis/emotion_ferplus/model/emotion-ferplus-8.onnx | 33M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
### 8. alexnet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/classification/alexnet/model/bvlcalexnet-3.onnx | 233M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 2. vision/classification/alexnet/model/bvlcalexnet-6.onnx | 233M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 3. vision/classification/alexnet/model/bvlcalexnet-7.onnx | 233M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/alexnet/model/bvlcalexnet-8.onnx | 233M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/alexnet/model/bvlcalexnet-9.onnx | 233M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 9. caffenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/classification/caffenet/model/caffenet-3.onnx | 233M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 2. vision/classification/caffenet/model/caffenet-6.onnx | 233M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 3. vision/classification/caffenet/model/caffenet-7.onnx | 233M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/caffenet/model/caffenet-8.onnx | 233M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/caffenet/model/caffenet-9.onnx | 233M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 10. densenet-121
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/densenet-121/model/densenet-3.onnx | 31M | 3 | 3 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/densenet-121/model/densenet-6.onnx | 31M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/densenet-121/model/densenet-7.onnx | 31M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/densenet-121/model/densenet-8.onnx | 31M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/densenet-121/model/densenet-9.onnx | 31M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 11. efficientnet-lite4
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/efficientnet-lite4/model/efficientnet-lite4-11.onnx | 50M | 6 | 11 | :heavy_check_mark: | :heavy_check_mark:
### 12. googlenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/inception_and_googlenet/googlenet/model/googlenet-3.onnx | 27M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/inception_and_googlenet/googlenet/model/googlenet-6.onnx | 27M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/inception_and_googlenet/googlenet/model/googlenet-7.onnx | 27M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/inception_and_googlenet/googlenet/model/googlenet-8.onnx | 27M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/inception_and_googlenet/googlenet/model/googlenet-9.onnx | 27M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 13. inception_v1
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/classification/inception_and_googlenet/inception_v1/model/inception-v1-3.onnx | 27M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 2. vision/classification/inception_and_googlenet/inception_v1/model/inception-v1-6.onnx | 27M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 3. vision/classification/inception_and_googlenet/inception_v1/model/inception-v1-7.onnx | 27M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/inception_and_googlenet/inception_v1/model/inception-v1-8.onnx | 27M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/inception_and_googlenet/inception_v1/model/inception-v1-9.onnx | 27M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 14. inception_v2
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/inception_and_googlenet/inception_v2/model/inception-v2-3.onnx | 43M | 3 | 3 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/inception_and_googlenet/inception_v2/model/inception-v2-6.onnx | 43M | 3 | 6 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/inception_and_googlenet/inception_v2/model/inception-v2-7.onnx | 43M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/inception_and_googlenet/inception_v2/model/inception-v2-8.onnx | 43M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/inception_and_googlenet/inception_v2/model/inception-v2-9.onnx | 43M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 15. mnist
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/mnist/model/mnist-1.onnx | 27K | 3 | 1 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/mnist/model/mnist-7.onnx | 26K | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/mnist/model/mnist-8.onnx | 26K | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
### 16. mobilenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/mobilenet/model/mobilenetv2-7.onnx | 14M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
### 17. rcnn_ilsvrc13
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/classification/rcnn_ilsvrc13/model/rcnn-ilsvrc13-3.onnx | 220M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 2. vision/classification/rcnn_ilsvrc13/model/rcnn-ilsvrc13-6.onnx | 220M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 3. vision/classification/rcnn_ilsvrc13/model/rcnn-ilsvrc13-7.onnx | 220M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/rcnn_ilsvrc13/model/rcnn-ilsvrc13-8.onnx | 220M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/rcnn_ilsvrc13/model/rcnn-ilsvrc13-9.onnx | 220M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 18. resnet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/resnet/model/resnet101-v1-7.onnx | 171M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/resnet/model/resnet101-v2-7.onnx | 170M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/resnet/model/resnet152-v1-7.onnx | 231M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/resnet/model/resnet152-v2-7.onnx | 230M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/resnet/model/resnet18-v1-7.onnx | 45M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 6. vision/classification/resnet/model/resnet18-v2-7.onnx | 45M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 7. vision/classification/resnet/model/resnet34-v1-7.onnx | 83M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 8. vision/classification/resnet/model/resnet34-v2-7.onnx | 83M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 9. vision/classification/resnet/model/resnet50-caffe2-v1-3.onnx | 98M | 3 | 3 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 10. vision/classification/resnet/model/resnet50-caffe2-v1-6.onnx | 98M | 3 | 6 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 11. vision/classification/resnet/model/resnet50-caffe2-v1-7.onnx | 98M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 12. vision/classification/resnet/model/resnet50-caffe2-v1-8.onnx | 98M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 13. vision/classification/resnet/model/resnet50-caffe2-v1-9.onnx | 98M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 14. vision/classification/resnet/model/resnet50-v1-7.onnx | 98M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 15. vision/classification/resnet/model/resnet50-v2-7.onnx | 98M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
### 19. shufflenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/shufflenet/model/shufflenet-3.onnx | 5M | 3 | 3 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/shufflenet/model/shufflenet-6.onnx | 5M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/shufflenet/model/shufflenet-7.onnx | 5M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/shufflenet/model/shufflenet-8.onnx | 5M | 3 | 6 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/shufflenet/model/shufflenet-9.onnx | 5M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 6. vision/classification/shufflenet/model/shufflenet-v2-10.onnx | 9M | 6 | 10 | :heavy_check_mark: | :heavy_check_mark:
### 20. squeezenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/classification/squeezenet/model/squeezenet1.0-3.onnx | 5M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 2. vision/classification/squeezenet/model/squeezenet1.0-6.onnx | 5M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 3. vision/classification/squeezenet/model/squeezenet1.0-7.onnx | 5M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/squeezenet/model/squeezenet1.0-8.onnx | 5M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/squeezenet/model/squeezenet1.0-9.onnx | 5M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 6. vision/classification/squeezenet/model/squeezenet1.1-7.onnx | 5M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
### 21. vgg
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/vgg/model/vgg16-7.onnx | 528M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/vgg/model/vgg16-bn-7.onnx | 528M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/vgg/model/vgg19-7.onnx | 548M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/vgg/model/vgg19-bn-7.onnx | 548M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:x: | 5. vision/classification/vgg/model/vgg19-caffe2-3.onnx | 548M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 6. vision/classification/vgg/model/vgg19-caffe2-6.onnx | 548M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 7. vision/classification/vgg/model/vgg19-caffe2-7.onnx | 548M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 8. vision/classification/vgg/model/vgg19-caffe2-8.onnx | 548M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 9. vision/classification/vgg/model/vgg19-caffe2-9.onnx | 548M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 22. zfnet-512
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/classification/zfnet-512/model/zfnet512-3.onnx | 333M | 3 | 3 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/classification/zfnet-512/model/zfnet512-6.onnx | 333M | 3 | 6 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/classification/zfnet-512/model/zfnet512-7.onnx | 333M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/classification/zfnet-512/model/zfnet512-8.onnx | 333M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/classification/zfnet-512/model/zfnet512-9.onnx | 333M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 23. duc
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/duc/model/ResNet101-DUC-7.onnx | 249M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
### 24. faster-rcnn
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/object_detection_segmentation/faster-rcnn/model/FasterRCNN-10.onnx | 160M | 4 | 10 | :heavy_check_mark: | BackendIsNotSupposedToImplementIt: RoiAlign is not implemented.
### 25. mask-rcnn
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/object_detection_segmentation/mask-rcnn/model/MaskRCNN-10.onnx | 170M | 4 | 10 | :heavy_check_mark: | BackendIsNotSupposedToImplementIt: RoiAlign is not implemented.
### 26. retinanet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/retinanet/model/retinanet-9.onnx | 218M | 6 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 27. ssd
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/ssd/model/ssd-10.onnx | 77M | 4 | 10 | :heavy_check_mark: | :heavy_check_mark:
### 28. ssd-mobilenetv1
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/ssd-mobilenetv1/model/ssd_mobilenet_v1_10.onnx | 28M | 5 | 10 | :heavy_check_mark: | :heavy_check_mark:
### 29. tiny-yolov2
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/tiny-yolov2/model/tinyyolov2-7.onnx | 61M | 5 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/object_detection_segmentation/tiny-yolov2/model/tinyyolov2-8.onnx | 61M | 5 | 8 | :heavy_check_mark: | :heavy_check_mark:
### 30. tiny-yolov3
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/tiny-yolov3/model/tiny-yolov3-11.onnx | 34M | 6 | 11 | :heavy_check_mark: | :heavy_check_mark:
### 31. yolov2-coco
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/yolov2-coco/model/yolov2-coco-9.onnx | 195M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 32. yolov3
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/object_detection_segmentation/yolov3/model/yolov3-10.onnx | 236M | 5 | 10 | :heavy_check_mark: | :heavy_check_mark:
### 33. yolov4
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. vision/object_detection_segmentation/yolov4/model/yolov4.onnx | 246M | 6 | 11 | :heavy_check_mark: | RuntimeError: Resize coordinate_transformation_mode=half_pixel and  mode=nearest is not supported in Tensorflow.
### 34. fast_neural_style
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/style_transfer/fast_neural_style/model/candy-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2. vision/style_transfer/fast_neural_style/model/candy-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 3. vision/style_transfer/fast_neural_style/model/mosaic-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4. vision/style_transfer/fast_neural_style/model/mosaic-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5. vision/style_transfer/fast_neural_style/model/pointilism-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 6. vision/style_transfer/fast_neural_style/model/pointilism-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 7. vision/style_transfer/fast_neural_style/model/rain-princess-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 8. vision/style_transfer/fast_neural_style/model/rain-princess-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 9. vision/style_transfer/fast_neural_style/model/udnie-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 10. vision/style_transfer/fast_neural_style/model/udnie-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
### 35. sub_pixel_cnn_2016
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1. vision/super_resolution/sub_pixel_cnn_2016/model/super-resolution-10.onnx | 234K | 4 | 10 | :heavy_check_mark: | :heavy_check_mark:
