:octocat: *This page is automatically generated via [GitHub Actions](https://github.com/pluradj/onnx-tensorflow/actions) ([362377539](https://github.com/pluradj/onnx-tensorflow/actions/runs/362377539)). Please do not edit manually.*

## Environment
Package | Version
---- | -----
Platform | Linux-5.4.0-1031-azure-x86_64-with-debian-buster-sid
Python | 3.6.12 (default, Oct 28 2020, 13:48:18)  [GCC 7.5.0]
onnx | 1.7.0
onnx-tf | 1.6.0 ([ed4f068](https://github.com/pluradj/onnx-tensorflow/commit/ed4f06868f57989fca4d46d6840278ed1ca31998))
tensorflow | 2.3.1

## Summary
Value | Count
---- | -----
Models | 4
Total | 6
:heavy_check_mark: Passed | 3
:warning: Limitation | 2
:x: Failed | 1
:heavy_minus_sign: Skipped | 0

## Details

### 1. bidirectional_attention_flow
text/machine_comprehension/bidirectional_attention_flow

Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:warning: | 1. bidaf-9.onnx | 42M | 4 | 9 | :ok: | BackendIsNotSupposedToImplementIt: CategoryMapper is not implemented.

### 2. mnist
vision/classification/mnist

Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:heavy_check_mark: | 1. mnist-1.onnx | 27K | 3 | 1 | :ok: | :ok:
:heavy_check_mark: | 2. mnist-7.onnx | 26K | 3 | 7 | :ok: | :ok:
:heavy_check_mark: | 3. mnist-8.onnx | 26K | 3 | 8 | :ok: | :ok:

### 3. faster-rcnn
vision/object_detection_segmentation/faster-rcnn

Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:warning: | 1. FasterRCNN-10.onnx | 160M | 4 | 10 | :ok: | BackendIsNotSupposedToImplementIt: RoiAlign is not implemented.

### 4. yolov4
vision/object_detection_segmentation/yolov4

Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1. yolov4.onnx | 246M | 6 | 11 | :ok: | RuntimeError: Resize coordinate_transformation_mode=half_pixel and  mode=nearest is not supported in Tensorflow.

