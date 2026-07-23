# Unity Industry Spring Camp 세미나 보고서

## 1. 개요

본 문서는 **Unity Industry Spring Camp**에서 소개된 Unity의 산업 분야 기술과 AI 활용 사례를 정리한 세미나 보고서이다.

세미나에서는 산업용 3D 데이터를 Unity 환경에 맞게 변환하고 관리하는 방법부터 웹 기반 3D 콘텐츠 제작 도구, Unity Editor와 생성형 AI의 연동 구조, 온디바이스 AI 추론 기술까지 다양한 내용이 소개되었다.

주요 내용은 다음과 같다.

* Unity Industry

  * Asset Transformer
  * Asset Manager
* Unity Studio
* Unity AI

  * MCP Server 연동
  * AI Assistant 모드
  * Unity AI Skills
  * 산업 분야 활용 사례
* 딥러닝 모델 추론 환경

  * Cloud Inference
  * On-Device Inference
  * Unity Sentis
  * ONNX Runtime

---

## 2. Unity Industry

Unity Industry는 제조, 건설, 자동차, 설비, 디지털 트윈 및 산업 시뮬레이션 분야에서 사용되는 대용량 3D 데이터를 Unity 환경에서 활용할 수 있도록 지원하는 기술과 서비스로 구성된다.

이번 세미나에서는 산업용 데이터를 Unity 프로젝트에 적용하기 위한 기술로 **Asset Transformer**와 **Asset Manager**가 소개되었다.

---

## 3. Asset Transformer

### 3.1 Asset Transformer란?

Asset Transformer는 CAD, BIM, Mesh, Point Cloud 등의 산업용 데이터를 Unity에서 사용할 수 있는 3D Asset으로 변환하고 최적화하는 도구이다.

산업 현장에서 사용하는 CAD 데이터는 정밀한 설계 정보와 복잡한 내부 구조를 포함하고 있다. 이러한 데이터는 정확도가 높지만 폴리곤 수와 데이터 용량이 매우 크기 때문에 실시간 렌더링 환경에서 그대로 사용하기 어렵다.

Asset Transformer는 산업용 원본 데이터를 Unity에서 사용할 수 있는 형태로 변환하여 실시간 3D 콘텐츠, 시뮬레이션 및 디지털 트윈 프로젝트에 적용할 수 있도록 지원한다.

<img width="1020" height="574" alt="image" src="https://github.com/user-attachments/assets/b18c7703-35e5-451a-aabf-cd5e4f39e099" />


### 3.2 Asset Transformer의 필요성

산업용 CAD 및 BIM 데이터는 다음과 같은 특성을 가진다.

* 매우 높은 폴리곤 수
* 복잡한 계층 구조
* 불필요한 내부 Mesh 포함
* Unity에서 직접 사용하기 어려운 데이터 형식
* UV 및 LOD 정보 부족
* 실시간 렌더링에 부적합한 구조

Asset Transformer는 이러한 데이터를 Unity 환경에 맞게 최적화하기 위해 다음과 같은 작업을 수행한다.

* Mesh 데이터 변환
* 폴리곤 감소
* UV 생성
* LOD 생성
* Mesh 병합
* 불필요한 데이터 제거
* 실시간 렌더링에 적합한 Asset 제작

이를 통해 고용량의 산업용 설계 데이터를 Unity 기반의 시뮬레이션, 교육 콘텐츠 및 디지털 트윈 환경에서 활용할 수 있다.

---

## 4. Asset Manager

### 4.1 Asset Manager란?

Asset Manager는 Unity Cloud 기반의 디지털 Asset 관리 솔루션이다.

3D 모델, 텍스처, 머티리얼, 프리팹 및 문서 등의 데이터를 클라우드에 업로드하고 검색, 관리, 공유할 수 있도록 지원한다.

프로젝트의 규모가 커질수록 Asset의 종류와 수량이 증가하기 때문에 파일 이름과 폴더 구조만으로 모든 데이터를 관리하기 어렵다.

Asset Manager를 사용하면 Asset의 버전, 상태, 권한 및 변경 이력을 체계적으로 관리할 수 있다.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/be2d2228-5444-4408-bc8a-c4acf536397b" />

### 4.2 Asset Manager 주요 기능

#### 에셋 탐색

검색, 필터, 태그 및 메타데이터를 기반으로 프로젝트에 필요한 Asset을 빠르게 찾을 수 있다.

#### 에셋 관리

Asset의 버전, 상태, 권한 및 협업 정보를 관리하여 데이터의 변경 이력을 체계적으로 유지할 수 있다.

#### 에셋 변환

업로드된 Asset을 Unity 프로젝트에서 사용하기 쉬운 형태로 변환하거나 프로젝트와 연결할 수 있다.

#### 저장 및 보안

Unity Cloud 저장소와 접근 제어 기능을 사용하여 프로젝트 Asset을 안전하게 관리할 수 있다.

#### 3D Data Streaming

대용량 3D Asset 전체를 한 번에 다운로드하지 않고 필요한 데이터를 스트리밍 방식으로 확인하거나 활용할 수 있다.

#### Pipeline Automation

반복적으로 수행되는 Asset 변환, 업데이트 및 배포 작업을 자동화하여 작업 효율성을 높일 수 있다.

---

## 5. Unity Studio

### 5.1 Unity Studio란?

Unity Studio는 웹 브라우저에서 동작하는 노코드 기반의 3D 콘텐츠 제작 도구이다.

Unity Editor를 직접 사용하지 않더라도 웹 환경에서 3D 모델을 배치하고 UI를 구성하거나 간단한 상호작용을 제작할 수 있다.

프로그래밍 경험이 없는 사용자도 비교적 빠르게 3D 프로토타입을 제작할 수 있도록 설계되었다.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/bddf1b9e-a026-4d1d-ab23-95c91432698e" />


Unity Studio는 다음과 같은 작업에 활용할 수 있다.

* 간단한 3D 콘텐츠 제작
* 제품 및 공간 시각화
* 산업용 시뮬레이션 프로토타입 제작
* UI 배치
* 기본 상호작용 구성
* 애니메이션 제작
* 콘텐츠 공유

---

## 6. Unity Studio 주요 기능

### 6.1 웹 기반 노코드 제작

별도의 Unity Editor 설치 없이 웹 브라우저에서 3D 콘텐츠를 제작할 수 있다.

코드를 직접 작성하는 대신 블록 형태의 Logic을 연결하여 오브젝트의 동작과 상호작용을 구성할 수 있다.

<img width="485" height="240" alt="image" src="https://github.com/user-attachments/assets/960b1373-502b-45ce-a4f8-78acc79db052" />


### 6.2 GameObject 편집

Scene에 배치된 GameObject의 위치, 회전, 크기 및 계층 구조 등을 웹 환경에서 편집할 수 있다.

### 6.3 Asset 가져오기

외부에서 제작한 3D 모델과 Asset을 가져와 Unity Studio의 Scene에 배치할 수 있다.

### 6.4 Material 편집

3D 모델에 적용된 Material의 색상과 기본 속성을 편집할 수 있다.

### 6.5 Logic

블록 코드 기반으로 오브젝트의 이벤트와 동작을 구성할 수 있다.

예를 들어 버튼 클릭, 오브젝트 이동, 애니메이션 실행 등의 기능을 코드 작성 없이 제작할 수 있다.

### 6.6 UI Creator

버튼, 텍스트, 이미지 등 콘텐츠에 필요한 UI 요소를 구성할 수 있다.

Unity AI를 활용하면 명령어를 통해 UI를 생성하거나, Figma에서 제작한 UI 디자인을 Unity 환경으로 가져오는 작업도 수행할 수 있다.

<img width="428" height="240" alt="image" src="https://github.com/user-attachments/assets/ee1d45dd-19ba-474b-830c-76a8659541d2" />


### 6.7 Animation

Scene에 배치된 3D 모델과 GameObject를 이용하여 간단한 애니메이션을 제작할 수 있다.

<img width="437" height="243" alt="image" src="https://github.com/user-attachments/assets/8fcb778b-de62-40a6-ac9f-300b8655cd5d" />


### 6.8 AI 기능

Unity AI와 연동하여 프롬프트 기반의 Asset 생성 및 콘텐츠 제작 기능을 활용할 수 있다.

### 6.9 Publish & Share

제작한 콘텐츠를 배포하거나 다른 사용자와 공유할 수 있다.

### 6.10 Unity Editor 연동

Unity Studio에서 제작한 프로젝트를 Unity Editor와 연결하는 기능이 개발 중인 것으로 소개되었다.

---

## 7. Unity AI

### 7.1 Unity AI란?

Unity AI는 Unity 개발 환경에 다양한 AI 도구와 생성형 모델을 연결하여 콘텐츠 제작과 개발 작업을 보조하는 통합형 AI 활용 구조이다.

Unity AI를 활용하면 다음과 같은 작업을 지원받을 수 있다.

* 코드 작성
* 코드 수정
* 오류 분석
* 3D 모델 생성
* Scene 생성
* 애니메이션 제작
* Material 생성
* Texture 생성
* Sound 및 BGM 제작
* UI 제작
* 지형 생성
* 프로젝트 최적화
* 디버깅
* 버전 관리

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/442d49d4-cf63-40e3-bf4a-61e783b168c9" />


Unity AI의 목적은 개발자를 완전히 대체하는 것이 아니라 반복적인 작업을 줄이고 개발자가 원하는 결과를 더욱 빠르게 제작할 수 있도록 지원하는 것이다.

---

## 8. Unity AI와 MCP Server 연동

### 8.1 Unity MCP란?

Unity MCP는 AI 클라이언트가 Unity Editor의 기능을 안전하게 호출할 수 있도록 연결해 주는 서버 구조이다.

Codex, Claude Code, Gemini 및 Cursor와 같은 AI 클라이언트는 Unity Editor를 직접 제어하지 않는다.

AI 클라이언트와 Unity Editor 사이에 MCP Server가 위치하며, AI가 요청한 명령을 Unity Editor에서 실행할 수 있도록 중간 연결 계층 역할을 수행한다.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/fbd938a8-62d6-4358-acd2-ab033e75ce7f" />


### 8.2 MCP 연동 구조

```text
사용자
  ↓
AI 클라이언트
  ↓
MCP Server
  ↓
Unity Editor
  ↓
Scene, GameObject, Script 및 Asset 수정
```

MCP Server를 활용하면 AI에게 자연어 명령을 입력하여 다음과 같은 작업을 수행할 수 있다.

* GameObject 생성
* Scene 구성
* Component 추가
* Script 생성 및 수정
* Material 변경
* Asset 배치
* 프로젝트 파일 확인
* 반복 작업 자동화

다만 Agent가 프로젝트 파일을 직접 수정하는 경우 기존 코드나 Scene에 영향을 줄 수 있으므로 변경 사항을 확인하고 버전 관리 시스템을 함께 사용하는 것이 중요하다.

---

## 9. Unity AI Assistant 모드

Unity AI Assistant는 작업 목적에 따라 세 가지 모드로 구분된다.

<img width="1672" height="941" alt="image" src="https://github.com/user-attachments/assets/176f097e-aba4-4ebf-b4b8-936d7d36c078" />


### 9.1 Ask Mode

Ask Mode는 Unity 개발과 관련된 질문에 대한 설명을 제공하는 모드이다.

주요 활용 사례는 다음과 같다.

* Unity 기능 설명
* 코드 분석
* 오류 원인 확인
* API 사용 방법 확인
* 개발 개념 학습
* 최적화 방법 질문

Ask Mode는 프로젝트를 직접 수정하기보다는 질문에 대한 답변과 해결 방향을 제시하는 데 적합하다.

### 9.2 Plan Mode

Plan Mode는 기능을 실제로 구현하기 전에 작업 구조와 순서를 정리하는 모드이다.

주요 활용 사례는 다음과 같다.

* 기능 구현 순서 작성
* 시스템 구조 설계
* 필요한 Script와 Component 정리
* 작업 범위 분석
* 구현 전 위험 요소 확인
* 단계별 개발 계획 수립

복잡한 기능을 바로 구현하기 전에 Plan Mode를 사용하면 전체 구조를 먼저 확인할 수 있다.

### 9.3 Agent Mode

Agent Mode는 실제 Unity 프로젝트에 직접 영향을 주는 작업을 수행하는 모드이다.

주요 활용 사례는 다음과 같다.

* 코드 생성 및 수정
* 파일 생성
* Scene 수정
* GameObject 및 Component 설정
* 반복 작업 자동화
* 프로젝트 구조 변경

Agent Mode는 작업 효율성이 높지만 프로젝트 파일을 직접 수정하기 때문에 실행 전후로 변경 내용을 검토해야 한다.

---

## 10. Unity AI Skills

Unity AI는 특정 제작 작업을 수행하기 위한 다양한 Skill을 제공한다.

### 10.1 Scene Generation

사용자가 원하는 Scene의 형태를 프롬프트로 입력하면 AI가 Scene 구성 작업을 지원한다.

세미나에서는 간단한 레이싱 게임 맵을 제작하기 위해 명령 프롬프트를 입력하고 Scene을 생성하는 과정이 소개되었다.

<img width="545" height="247" alt="image" src="https://github.com/user-attachments/assets/763c65e7-5f58-4c61-94aa-c2f46578919b" />


### 10.2 UI Toolkit

명령어를 이용하여 UI를 제작하거나 기존 디자인 데이터를 Unity 프로젝트로 가져올 수 있다.

Figma에서 제작된 UI를 AI를 활용하여 Unity Editor로 가져오는 활용 사례가 소개되었다.

<img width="402" height="234" alt="image" src="https://github.com/user-attachments/assets/b4c30981-a544-42fa-a025-d18b6991b032" />


### 10.3 Sound

사용자가 원하는 효과음이나 배경음악에 대한 내용을 프롬프트로 입력하면 Sound 및 BGM 제작을 지원한다.

<img width="398" height="222" alt="image" src="https://github.com/user-attachments/assets/f1801d1f-0494-4493-abd3-4e7c3a92b2f0" />


### 10.4 Animation

사용자가 원하는 동작을 프롬프트로 입력하여 애니메이션을 제작할 수 있다.

영상 데이터를 레퍼런스로 활용하여 영상 속 움직임을 기반으로 애니메이션을 제작하는 방식도 소개되었다.

<img width="400" height="221" alt="image" src="https://github.com/user-attachments/assets/75ce567b-a5df-4aca-9c93-c4ac0d9617ba" />


### 10.5 기타 AI Skills

이외에도 Unity AI는 다음과 같은 개발 작업을 지원한다.

* 프로젝트 최적화
* 버전 관리
* 디버깅
* Asset 생성
* 코드 생성 및 분석
* 반복 작업 자동화

---

## 11. Unity AI 활용 사례

### 11.1 차량용 HID

Unity AI를 차량 시뮬레이션 기능과 융합하여 사용자의 명령에 따라 차량 기능을 작동시키는 사례이다.

사용자는 자연어 명령을 통해 다음과 같은 차량 기능을 제어할 수 있다.

* 차량 에어컨 제어
* 인포테인먼트 시스템 제어
* 차량 내부 기능 실행

<img width="348" height="209" alt="image" src="https://github.com/user-attachments/assets/2c71f2d0-8044-48ab-913f-cfa187d85ece" />


이 사례는 Unity 기반 차량 시뮬레이션과 AI 명령 인식 기능을 결합한 형태이다.

### 11.2 AI-Based Simulation Prediction

공학 해석 결과를 AI가 추론하고, 해당 결과를 Unity 환경에서 시각화하는 사례이다.

<img width="400" height="252" alt="image" src="https://github.com/user-attachments/assets/803a4ee6-b415-494b-9229-5644fff87c3d" />


AI가 기존 시뮬레이션 결과와 데이터를 분석하고 Unity가 결과를 실시간 3D 화면으로 표현하는 구조로 활용할 수 있다.

예를 들어 다음과 같은 분야에 적용할 수 있다.

* 설비 이상 상태 예측
* 공학 해석 결과 시각화
* 시뮬레이션 결과 비교
* 산업 안전 위험 분석
* 설비 상태 모니터링
* 디지털 트윈 기반 예측

---

## 12. 딥러닝 모델 추론 환경

Unity 프로젝트에서 딥러닝 모델을 실행하는 방식은 크게 Cloud Inference와 On-Device Inference로 구분할 수 있다.

<img width="805" height="412" alt="image" src="https://github.com/user-attachments/assets/6bd24a6a-b38e-4db2-ab51-dcde71294ab4" />


---

## 13. Cloud Inference

Cloud Inference는 AI 모델을 외부 클라우드 서버에서 실행하는 방식이다.

Unity 애플리케이션이 서버에 데이터를 전송하면 서버가 AI 모델을 실행하고 처리 결과를 다시 Unity로 반환한다.

### 장점

* 복잡한 자연어 처리에 유리
* 생성형 AI 모델 실행 가능
* 대규모 비전 모델 실행 가능
* 사용자 기기의 성능 영향을 비교적 적게 받음
* 서버에서 AI 모델을 통합 관리할 수 있음

### 단점

* 네트워크 연결 필요
* 네트워크 상태에 따라 응답 속도가 달라질 수 있음
* 요청량이 증가할수록 서버 비용 증가
* 외부 서버로 데이터를 전송해야 함
* 오프라인 환경에서 사용하기 어려움

Cloud Inference는 대형 언어 모델이나 높은 연산 성능이 필요한 AI 기능에 적합하다.

---

## 14. On-Device Inference

On-Device Inference는 사용자의 PC, 모바일 기기 또는 XR 기기 내부에서 AI 모델을 직접 실행하는 방식이다.

서버에 데이터를 전송하지 않고 기기 내부에서 입력 데이터와 AI 추론 결과를 처리한다.

### 장점

* 네트워크 없이 동작 가능
* 오프라인 환경에서 활용 가능
* 네트워크 지연 감소
* 서버 운영 비용 절감
* 사용자 데이터를 외부 서버로 전송하지 않아도 됨
* 모바일 및 XR 환경에 활용 가능

### 단점

* 기기 성능에 따라 추론 속도가 달라짐
* 대형 AI 모델 실행에 제약이 있음
* 기기의 메모리와 GPU 성능을 고려해야 함
* 모델 최적화 과정이 필요할 수 있음

On-Device Inference는 네트워크 연결이 제한된 산업 현장, 모바일 기기 및 XR 훈련 콘텐츠에 적합하다.

---

## 15. Unity Sentis와 ONNX Runtime

### 15.1 Unity Sentis

Sentis는 Unity 환경에 최적화된 온디바이스 AI 추론 패키지이다.

ONNX 형식의 AI 모델을 Unity 프로젝트 내부에서 직접 실행할 수 있도록 지원한다.

<img width="687" height="456" alt="image" src="https://github.com/user-attachments/assets/023b0ac6-a517-46f5-a303-087e085d9b5c" />


Unity 프로젝트와의 통합을 중심으로 설계되었기 때문에 별도의 외부 서버 없이 AI 모델을 실행해야 하는 경우 활용할 수 있다.

### 15.2 ONNX Runtime

ONNX Runtime은 Microsoft에서 제공하는 범용 AI 추론 런타임이다.

다양한 하드웨어 가속 Backend와 운영 환경을 지원하지만 Unity에서 사용하려면 별도의 Plugin 또는 Native Library 연동이 필요할 수 있다.

### 15.3 비교

| 구분       | Unity Sentis         | ONNX Runtime                 |
| -------- | -------------------- | ---------------------------- |
| 개발 목적    | Unity 프로젝트 내부 AI 추론  | 범용 AI 모델 추론                  |
| Unity 연동 | Unity 환경에 맞게 구성      | 별도 Plugin 연동이 필요할 수 있음       |
| 모델 형식    | ONNX 기반              | ONNX 기반                      |
| 활용 환경    | Unity, 모바일, XR       | 서버, PC, 모바일 등 다양한 환경         |
| 주요 특징    | Unity 프로젝트와 통합하기 편리함 | 다양한 하드웨어 가속 Backend 지원       |
| 고려 사항    | 기기 성능 및 지원 연산 확인 필요  | Unity 연동 구조를 별도로 구성해야 할 수 있음 |

Unity 프로젝트 내부에서 비교적 안정적으로 AI 모델을 실행하려는 경우 Sentis를 고려할 수 있다.

반면 다양한 하드웨어 환경과 고성능 범용 추론 구조가 필요한 경우 ONNX Runtime을 고려할 필요가 있다.

---

## 16. 딥러닝 모델 활용 사례

### 16.1 Edge AI 및 On-Device AI

Unity Sentis와 Edge 기반 AI 모델을 활용하면 사용자 기기 내부에서 AI 기능을 실행할 수 있다.

주요 활용 사례는 다음과 같다.

* 객체 감지
* 이미지 인식
* 음성 처리
* 포즈 추정
* 이미지 세그멘테이션

<img width="507" height="286" alt="image" src="https://github.com/user-attachments/assets/9e1388fd-ee30-4d5e-b6cb-84148443db41" />


### 16.2 객체 감지

카메라 영상 또는 이미지 안에 존재하는 객체의 종류와 위치를 감지하는 기능이다.

산업용 시뮬레이션에서는 작업자, 설비, 보호구 및 위험 요소를 확인하는 데 활용할 수 있다.

[사진 위치]

### 16.3 포즈 추정

카메라 영상에서 사람의 관절 위치와 신체 자세를 추정하는 기능이다.

작업자의 자세 분석, 안전 동작 확인 및 XR 훈련 평가 등에 활용할 수 있다.

<img width="516" height="277" alt="image" src="https://github.com/user-attachments/assets/3567b21d-d855-4b3f-bec9-cac585ee21f8" />


### 16.4 이미지 세그멘테이션

이미지의 각 영역을 객체 또는 종류에 따라 구분하는 기능이다.

산업 현장 영상에서 설비, 바닥, 작업자 및 위험 영역 등을 분리하는 데 활용할 수 있다.

<img width="481" height="269" alt="image" src="https://github.com/user-attachments/assets/9367a216-db82-4612-b01a-3c1619e7bb98" />


### 16.5 Unity Sentis Samples

Unity Sentis 공식 Sample을 통해 다음과 같은 AI 기능의 적용 사례를 확인할 수 있다.

* 이미지 인식
* 객체 감지
* 포즈 추정
* 세그멘테이션
* 기기 내부 AI 모델 실행

<img width="408" height="287" alt="image" src="https://github.com/user-attachments/assets/90cf8dea-4a8d-4353-9374-9a627cb6f55b" />


---

## 17. 세미나 핵심 내용

이번 Unity Industry Spring Camp 세미나에서는 산업용 데이터의 변환부터 AI 기반 Unity 개발까지 다음과 같은 기술 흐름을 확인할 수 있었다.

```text
산업용 CAD·BIM 데이터
        ↓
Asset Transformer를 통한 변환 및 최적화
        ↓
Asset Manager를 통한 저장·검색·버전 관리
        ↓
Unity Studio 또는 Unity Editor에서 콘텐츠 제작
        ↓
Unity AI와 MCP Server를 활용한 개발 자동화
        ↓
Cloud 또는 On-Device 방식으로 AI 모델 실행
        ↓
산업 시뮬레이션·XR·디지털 트윈에 적용
```

Asset Transformer와 Asset Manager는 대용량 산업용 3D 데이터를 Unity 프로젝트에서 사용할 수 있도록 변환하고 관리하는 역할을 한다.

Unity Studio는 비개발자도 웹 환경에서 빠르게 3D 콘텐츠를 제작할 수 있도록 지원한다.

Unity AI와 MCP Server는 자연어 명령을 기반으로 코드, Scene, UI 및 Asset 제작 작업을 보조하거나 자동화하는 역할을 한다.

또한 Unity Sentis를 활용하면 객체 감지, 이미지 인식, 포즈 추정 및 음성 처리 등의 AI 기능을 사용자 기기 내부에서 실행할 수 있다.

---

## 18. 결론

Unity의 산업 분야 기술은 단순한 3D 화면 제작을 넘어 산업용 데이터 변환, Asset 관리, 콘텐츠 제작, AI 개발 자동화 및 딥러닝 모델 추론까지 하나의 작업 흐름으로 확장되고 있다.

특히 산업용 시뮬레이션과 XR 콘텐츠에서는 다음 기술을 함께 활용할 수 있다.

* Asset Transformer를 이용한 CAD 데이터 최적화
* Asset Manager를 이용한 대용량 Asset 관리
* Unity Studio를 이용한 빠른 프로토타입 제작
* Unity AI를 이용한 개발 작업 보조
* MCP Server를 이용한 외부 AI 클라이언트 연동
* Unity Sentis를 이용한 온디바이스 AI 추론

이러한 기술을 산업 안전 교육, 설비 모니터링, 디지털 트윈 및 XR 시뮬레이션에 적용하면 콘텐츠 제작 시간을 줄이고 더욱 지능적인 상호작용 시스템을 구성할 수 있다.
