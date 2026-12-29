# VZZK 브이찍 오픈소스 고지

VZZK 브이찍의 채팅 읽기는 아래의 음성 모델과 오픈소스 라이브러리로 사용자의 PC에서 음성을 만듭니다. 이 문서는 각 구성요소의 저작권 표시와 라이선스를 밝힙니다. 서비스 이용 조건은 [이용약관](LICENSE.md)에 적혀 있습니다.

## 음성 모델 Supertonic 3

- 저작권: Copyright (c) 2026 Supertone Inc.
- 라이선스: BigScience Open RAIL-M License. 전문은 [licenses/Supertonic-3-OpenRAIL-M.txt](licenses/Supertonic-3-OpenRAIL-M.txt)에 있습니다.
- 출처: https://huggingface.co/Supertone/supertonic-3
- 배포 형태: VZZK는 sherpa-onnx 프로젝트가 원본 모델을 8비트 정수 형식의 ONNX 파일로 변환하여 공개한 묶음 `sherpa-onnx-supertonic-3-tts-int8-2026-05-11`의 파일을 고치지 않고 그대로 배포합니다.
- 사용 제한: 이 모델과 모델이 만든 음성은 라이선스 제5항과 별지 A의 사용 제한을 따릅니다. 사용 제한을 우리말로 옮긴 내용은 [이용약관](LICENSE.md) 제10조의2에 있습니다.

## sherpa-onnx

- 용도: 음성 모델을 실행하는 라이브러리입니다. 버전 2.0.4를 사용합니다.
- 저작권: sherpa-onnx 프로젝트의 저작자와 기여자
- 라이선스: Apache License 2.0. 전문은 [licenses/sherpa-onnx-Apache-2.0.txt](licenses/sherpa-onnx-Apache-2.0.txt)에 있습니다.
- 출처: https://github.com/k2-fsa/sherpa-onnx
- sherpa-onnx가 함께 묶어 배포하는 구성요소는 각자의 라이선스를 따릅니다.

## ONNX Runtime

- 용도: sherpa-onnx가 모델을 계산하는 데 쓰는 라이브러리입니다.
- 저작권: Copyright (c) Microsoft Corporation
- 라이선스: MIT License. 전문은 [licenses/onnxruntime-MIT.txt](licenses/onnxruntime-MIT.txt)에 있습니다.
- 출처: https://github.com/microsoft/onnxruntime
