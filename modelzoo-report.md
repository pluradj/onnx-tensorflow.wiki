## Environment

Package | Version
---- | -----
ONNX | 1.7.0
ONNX-TF | 1.6.0
TF | 2.3.0

## 1. bert-squad
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 2. bidirectional_attention_flow
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 3. gpt-2
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 4. roberta
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 5. t5
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 6. arcface
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 7. emotion_ferplus
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 8. alexnet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 9. caffenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 10. densenet-121
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 11. efficientnet-lite4
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 12. googlenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 13. inception_v1
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 14. inception_v2
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 15. mnist
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 16. mobilenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 17. rcnn_ilsvrc13
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 18. resnet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 19. shufflenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 20. squeezenet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1 ./vision/classification/squeezenet/model/squeezenet1.0-3.onnx | 5M | 3 | 3 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:x: | 2 ./vision/classification/squeezenet/model/squeezenet1.0-6.onnx | 5M | 3 | 6 | :heavy_check_mark: | TypeError: dropout_v2() missing 1 required positional argument: 'rate'
:ok: | 3 ./vision/classification/squeezenet/model/squeezenet1.0-7.onnx | 5M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 4 ./vision/classification/squeezenet/model/squeezenet1.0-8.onnx | 5M | 3 | 8 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 5 ./vision/classification/squeezenet/model/squeezenet1.0-9.onnx | 5M | 3 | 9 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 6 ./vision/classification/squeezenet/model/squeezenet1.1-7.onnx | 5M | 3 | 7 | :heavy_check_mark: | :heavy_check_mark:

## 21. vgg
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 22. zfnet-512
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 23. duc
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 24. faster-rcnn
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 25. mask-rcnn
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 26. retinanet
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 27. ssd
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 28. ssd-mobilenetv1
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1 ./vision/object_detection_segmentation/ssd-mobilenetv1/model/ssd_mobilenet_v1_10.onnx | 28M | 5 | 10 | :heavy_check_mark: | KeyError: 'const_slice__133'

## 29. tiny-yolov2
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 30. tiny-yolov3
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1 ./vision/object_detection_segmentation/tiny-yolov3/model/tiny-yolov3-11.onnx | 34M | 6 | 11 | :heavy_check_mark: | AssertionError: Tried to export a function which references untracked object Tensor("11898:0", shape=(), dtype=resource).TensorFlow objects (e.g. tf.Variable) captured by functions must be tracked by assigning them to an attribute of a tracked object or assigned to an attribute of the main object directly.

## 31. yolov2-coco
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 32. yolov3
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 33. yolov4
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## 34. fast_neural_style
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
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

## 35. sub_pixel_cnn_2016
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------

## Results
Value | Count
---- | -----
Models | 35
Total | 117
Passed | 9
Failed | 9
Skipped | 99
