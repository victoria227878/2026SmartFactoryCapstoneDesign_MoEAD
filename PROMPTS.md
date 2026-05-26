# PROMPTS.md

## 과제 정보

- 논문 제목: MoEAD: A Parameter-efficient Model for Multi-class Anomaly Detection
- 사용 AI 코딩 툴: Codex
- GitHub 주소: https://github.com/victoria227878/2026SmartFactoryCapstoneDesign_MoEAD
- 목적: AI 코딩 툴을 활용하여 타겟 논문의 오픈소스 구현 구조를 분석하고, 실행 매뉴얼과 모델 분석 보고서를 작성한다.

---

## Prompt Log 01 - 논문 및 저장소 개요 파악

**Prompt**

```text
MoEAD: A Parameter-efficient Model for Multi-class Anomaly Detection 논문과 공식 GitHub 저장소를 기준으로, 이 프로젝트의 목적, 핵심 아이디어, 코드 실행 흐름을 한국어로 요약해줘. 캡스톤디자인 과제 보고서에 넣을 수 있게 작성해줘.
```

**AI Tool**: Codex

**Output Summary**

- MoEAD는 다중 클래스 산업 이미지 이상 탐지를 하나의 통합 모델로 수행하는 방법이다.
- 기존 클래스별 모델 방식은 학습 시간과 저장 공간이 커지는 문제가 있으므로, MoEAD는 parameter sharing decoder와 sparse Mixture of Experts 구조를 사용해 파라미터 효율성을 높인다.
- 공식 구현은 MVTec-AD와 VisA 데이터셋을 대상으로 학습 및 평가 스크립트를 제공한다.

**Reflection**

Codex의 요약을 바탕으로 보고서의 “과제 개요”와 “논문 핵심 내용 요약” 부분을 작성하였다. 단, 논문 수치와 실행 명령어는 공식 README와 논문 내용을 다시 확인하여 정리하였다.

---

## Prompt Log 02 - 환경 구축 절차 정리

**Prompt**

```text
MoEAD GitHub 저장소를 실행하려고 한다. Python 3.8 환경에서 requirements.txt, fastmoe, MVTec-AD 데이터셋을 설치하고 배치하는 절차를 단계별 매뉴얼 형태로 작성해줘. 오류가 날 수 있는 부분도 같이 알려줘.
```

**AI Tool**: Codex

**Output Summary**

- Python 3.8 기반 가상환경 생성이 필요하다.
- requirements.txt 설치 후 fastmoe를 별도로 clone하여 python setup.py install 방식으로 설치해야 한다.
- MVTec-AD 데이터셋은 `./data/MVTec-AD` 하위에 배치하고, `train.json`, `test.json`이 존재해야 한다.
- CUDA, PyTorch, GPU driver 버전 불일치가 주요 오류 원인이다.

**Reflection**

이 결과를 보고서의 “구현 및 실행 매뉴얼”과 “오류 해결 체크리스트”에 반영하였다.

---

## Prompt Log 03 - 코드 구조 분석

**Prompt**

```text
MoEAD 오픈소스 저장소의 일반적인 폴더 구조(data, datasets, experiments, models, tools, utils)를 기준으로 각 폴더가 어떤 역할을 하는지 분석해줘. 학습과 평가가 어떤 순서로 진행되는지도 설명해줘.
```

**AI Tool**: Codex

**Output Summary**

- `data/`는 데이터셋과 split json 파일을 저장한다.
- `datasets/`는 데이터 로딩과 전처리를 담당한다.
- `experiments/`는 데이터셋별 실행 스크립트와 실험 설정을 포함한다.
- `models/`는 backbone, decoder, MoE 계층 등 모델 구조를 정의한다.
- `tools/`는 train/eval 실행 진입점 역할을 한다.
- `utils/`는 metric, logger, config 등 보조 기능을 담당한다.

**Reflection**

저장소 구조를 처음 보는 사람이 이해할 수 있도록 보고서에 표 형태로 정리하였다.

---

## Prompt Log 04 - 모델 동작 원리 분석

**Prompt**

```text
MoEAD의 모델 구조를 캡스톤디자인 보고서 수준으로 설명해줘. EfficientNet-b4 backbone, feature reconstruction, parameter sharing decoder, Neighbor Masked Attention, Sparse Mixture of Experts, anomaly map 계산 과정을 포함해줘.
```

**AI Tool**: Codex

**Output Summary**

- EfficientNet-b4 백본은 입력 이미지에서 feature map을 추출하며, 학습 중 frozen 상태로 사용된다.
- feature token에 perturbation을 추가하고 decoder가 정상 특징을 재구성하도록 학습한다.
- parameter sharing decoder는 반복되는 transformer block의 주요 파라미터를 공유하여 모델 크기를 줄인다.
- Neighbor Masked Attention은 주변 토큰을 가려 이상 영역이 그대로 복원되는 문제를 완화한다.
- SMoE 계층은 Top-K routing을 통해 일부 expert만 활성화한다.
- 입력 feature와 재구성 feature의 L2 차이를 anomaly map으로 계산한다.

**Reflection**

이 내용을 보고서의 “논문 핵심 내용 요약”과 “모델 분석” 부분에 사용하였다.

---

## Prompt Log 05 - 장점과 한계 분석

**Prompt**

```text
MoEAD를 스마트팩토리 캡스톤디자인에 적용한다고 가정하고, 장점과 한계를 분석해줘. 제조 불량 검출, 다중 제품군 처리, edge device 배포, 데이터셋 분포 차이, 환경 구축 난이도를 포함해줘.
```

**AI Tool**: Codex

**Output Summary**

- 장점: 통합 모델 기반 다중 제품군 처리, 파라미터 효율성, anomaly map 기반 위치 설명 가능성, 제조 현장 적용 가능성.
- 한계: fastmoe와 CUDA 환경 구축 난이도, 실제 공정 데이터와 공개 데이터셋의 분포 차이, threshold calibration 필요, 정상 데이터 오염 가능성.

**Reflection**

캡스톤디자인 적용 방안을 구체화하는 데 활용하였다.

---

## Prompt Log 06 - 실행 오류 대응 체크리스트 작성

**Prompt**

```text
MoEAD 구현을 실행하면서 발생할 수 있는 오류를 정리해줘. fastmoe 설치 실패, ModuleNotFoundError, dataset path 오류, CUDA out of memory, 성능 재현 불일치에 대한 원인과 해결 방법을 표로 작성해줘.
```

**AI Tool**: Codex

**Output Summary**

| 문제 | 대응 방법 |
|---|---|
| fastmoe 설치 실패 | CUDA toolkit, gcc/g++, PyTorch CUDA 버전 확인 후 동일 환경에서 재설치 |
| ModuleNotFoundError | 가상환경 활성화 여부와 requirements.txt 설치 여부 확인 |
| dataset path 오류 | `./data/MVTec-AD` 구조와 `train.json`, `test.json` 확인 |
| CUDA out of memory | batch size 축소, GPU memory 사용량 정리 |
| 성능 재현 불일치 | checkpoint, seed, split, metric 계산 방식 확인 |

**Reflection**

보고서의 오류 해결 체크리스트에 반영하였다.

---

## Prompt Log 07 - 보고서 초안 작성

**Prompt**

```text
지금까지 정리한 내용을 바탕으로 AI 코딩 툴을 활용한 MoEAD 오픈소스 구현 및 분석 보고서를 작성해줘. 항목은 과제 개요, 논문 요약, Codex 활용 방식, 구현 매뉴얼, 코드 구조 분석, 모델 분석, 캡스톤디자인 적용 방안, 오류 해결 체크리스트, 결론, 참고자료로 구성해줘.
```

**AI Tool**: Codex

**Output Summary**

- 보고서 목차와 각 절의 본문 초안이 생성되었다.
- 실행 매뉴얼, 분석 내용, 캡스톤디자인 적용 방안이 포함되었다.
- 최종 제출물은 보고서 파일과 본 PROMPTS.md 파일로 정리하였다.

**Reflection**

최종 보고서 작성 시 문장 표현을 다듬고, 공식 논문 및 README에서 확인한 내용을 기준으로 보완하였다.

---

## Final Notes

본 프롬프트 로그는 AI 코딩 툴을 활용하여 논문 구현을 분석하고 보고서를 작성하는 과정을 기록한 것이다. 실제 실행 환경에서는 GPU, CUDA, PyTorch, fastmoe 설치 상태에 따라 명령어와 결과가 달라질 수 있으므로, 최종 GitHub 제출 전 본인 환경에서 실행 가능한 명령어와 오류 내용을 추가로 보완하는 것이 좋다.
