:octocat: *This page is automatically generated via GitHub Actions. Please do not edit manually.*

## Environment
Package | Version
---- | -----
onnx | 1.7.0
onnx-tf | 1.6.0
tensorflow | 2.3.1

## 1. bert-squad
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1 ./text/machine_comprehension/bert-squad/model/bertsquad-10.onnx | 416M | 5 | 10 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2 ./text/machine_comprehension/bert-squad/model/bertsquad-8.onnx | 416M | 5 | 8 | :heavy_check_mark: | :heavy_check_mark:

## 2. bidirectional_attention_flow
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:x: | 1 ./text/machine_comprehension/bidirectional_attention_flow/model/bidaf-9.onnx | 42M | 4 | 9 | :heavy_check_mark: | BackendIsNotSupposedToImplementIt: CategoryMapper is not implemented.

## 3. gpt-2
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1 ./text/machine_comprehension/gpt-2/model/gpt2-10.onnx | 523M | 6 | 10 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2 ./text/machine_comprehension/gpt-2/model/gpt2-lm-head-10.onnx | 634M | 6 | 10 | :heavy_check_mark: | :heavy_check_mark:

## 4. roberta
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1 ./text/machine_comprehension/roberta/model/roberta-base-11.onnx | 476M | 6 | 11 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2 ./text/machine_comprehension/roberta/model/roberta-sequence-classification-9.onnx | 476M | 6 | 9 | :heavy_check_mark: | :heavy_check_mark:

## 5. t5
Status | Model | Size | IR | Opset | Validated | Converted
------ | ----- | ---- | -- | ----- | --------- | ---------
:ok: | 1 ./text/machine_comprehension/t5/model/t5-decoder-with-lm-head-12.onnx | 620M | 6 | 12 | :heavy_check_mark: | :heavy_check_mark:
:ok: | 2 ./text/machine_comprehension/t5/model/t5-encoder-12.onnx | 418M | 6 | 12 | :heavy_check_mark: | :heavy_check_mark:

## Summary
Value | Count
---- | -----
Models | 35
Total | 117
:ok: Passed | 8
:x: Failed | 1
:heavy_minus_sign: Skipped | 108
