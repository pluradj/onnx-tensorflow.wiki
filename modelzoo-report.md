Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
1 | ./text/machine_comprehension/bert-squad
2 | ./text/machine_comprehension/bidirectional_attention_flow
3 | ./text/machine_comprehension/gpt-2
4 | ./text/machine_comprehension/roberta
5 | ./text/machine_comprehension/t5
6 | ./vision/body_analysis/arcface
7 | ./vision/body_analysis/emotion_ferplus
8 | ./vision/classification/alexnet
9 | ./vision/classification/caffenet
10 | ./vision/classification/densenet-121
11 | ./vision/classification/efficientnet-lite4
12 | ./vision/classification/inception_and_googlenet/googlenet
13 | ./vision/classification/inception_and_googlenet/inception_v1
14 | ./vision/classification/inception_and_googlenet/inception_v2
15 | ./vision/classification/mnist
16 | ./vision/classification/mobilenet
17 | ./vision/classification/rcnn_ilsvrc13
18 | ./vision/classification/resnet
19 | ./vision/classification/shufflenet
20 | ./vision/classification/squeezenet
:x: | 1 ./vision/classification/squeezenet/model/squeezenet1.0-3.onnx | 5M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 2 ./vision/classification/squeezenet/model/squeezenet1.0-6.onnx | 5M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 3 ./vision/classification/squeezenet/model/squeezenet1.0-7.onnx | 5M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4 ./vision/classification/squeezenet/model/squeezenet1.0-8.onnx | 5M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5 ./vision/classification/squeezenet/model/squeezenet1.0-9.onnx | 5M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 6 ./vision/classification/squeezenet/model/squeezenet1.1-7.onnx | 5M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
21 | ./vision/classification/vgg
22 | ./vision/classification/zfnet-512
23 | ./vision/object_detection_segmentation/duc
24 | ./vision/object_detection_segmentation/faster-rcnn
25 | ./vision/object_detection_segmentation/mask-rcnn
26 | ./vision/object_detection_segmentation/retinanet
27 | ./vision/object_detection_segmentation/ssd
28 | ./vision/object_detection_segmentation/ssd-mobilenetv1
:x: | 1 ./vision/object_detection_segmentation/ssd-mobilenetv1/model/ssd_mobilenet_v1_10.onnx | 28M | 5 | 10 | :heavy_check_mark: | KeyError: 'const_slice__133'
29 | ./vision/object_detection_segmentation/tiny-yolov2
30 | ./vision/object_detection_segmentation/tiny-yolov3
:x: | 1 ./vision/object_detection_segmentation/tiny-yolov3/model/tiny-yolov3-11.onnx | 34M | 6 | 11 | :heavy_check_mark: | AssertionError: Tried to export a function which references untracked object Tensor("11898:0", shape=(), dtype=resource).TensorFlow objects (e.g. tf.Variable) captured by functions must be tracked by assigning them to an attribute of a tracked object or assigned to an attribute of the main object directly.
31 | ./vision/object_detection_segmentation/yolov2-coco
32 | ./vision/object_detection_segmentation/yolov3
33 | ./vision/object_detection_segmentation/yolov4
34 | ./vision/style_transfer/fast_neural_style
:x: | 1 ./vision/style_transfer/fast_neural_style/model/candy-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | TypeError: unsupported operand type(s) for *: 'NoneType' and 'float'
:ok: | 2 ./vision/style_transfer/fast_neural_style/model/candy-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:x: | 3 ./vision/style_transfer/fast_neural_style/model/mosaic-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | TypeError: unsupported operand type(s) for *: 'NoneType' and 'float'
:ok: | 4 ./vision/style_transfer/fast_neural_style/model/mosaic-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:x: | 5 ./vision/style_transfer/fast_neural_style/model/pointilism-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | TypeError: unsupported operand type(s) for *: 'NoneType' and 'float'
:ok: | 6 ./vision/style_transfer/fast_neural_style/model/pointilism-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:x: | 7 ./vision/style_transfer/fast_neural_style/model/rain-princess-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | TypeError: unsupported operand type(s) for *: 'NoneType' and 'float'
:ok: | 8 ./vision/style_transfer/fast_neural_style/model/rain-princess-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
:x: | 9 ./vision/style_transfer/fast_neural_style/model/udnie-8.onnx | 6M | 4 | 8 | :heavy_check_mark: | TypeError: unsupported operand type(s) for *: 'NoneType' and 'float'
:ok: | 10 ./vision/style_transfer/fast_neural_style/model/udnie-9.onnx | 6M | 4 | 9 | :heavy_check_mark: | :heavy_check_mark:
35 | ./vision/super_resolution/sub_pixel_cnn_2016

Name | Value
---- | -----
Model count | 35
Total count | 117
ONNX version | 1.7.0
ONNX-TF version | 1.6.0
TF version | 2.3.0
