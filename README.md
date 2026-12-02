# PotneR

식물의 환경을 측정하고, 필요한 관리 작업을 이동형 화분 로봇과 급수 스테이션이 수행하도록 연결한 IoT 식물 관리 서비스입니다.

2026.07–2026.08 · 6인 팀 · SSAFY 공통 프로젝트

<p align="center">
  <img src="docs/images/product-concept.png" width="360" alt="PotneR 완성형 콘셉트 이미지">
  <img src="docs/images/station-concept.png" width="360" alt="PotneR 급수 스테이션 이용 콘셉트 이미지">
</p>

> 위 이미지는 완성 형태를 정리한 콘셉트 이미지입니다. 실제 제작물과 시연 장면은 아래에서 확인할 수 있습니다.

## 프로젝트 개요

PotneR는 식물의 수분·조도·온도·습도를 수집하고, 사용자가 모바일 앱에서 현재 상태와 성장 기록을 확인할 수 있도록 만든 서비스입니다. 이동형 화분 로봇은 실내를 주행하고 급수가 필요할 때 스테이션으로 이동합니다. 스테이션은 정해진 위치에 주차한 로봇에 물을 공급합니다.

```text
Flutter App
    │ REST API
Spring Boot Server ── MySQL / 성장 사진 저장소
    │ MQTT
    ├─ Raspberry Pi 센서·급수 스테이션
    ├─ 이동형 화분 로봇
    └─ Jetson 인지 기능
```

## 주요 기능

| 기능 | 설명 |
|---|---|
| 환경 모니터링 | 수분, 조도, 온도, 습도를 앱에서 확인 |
| 식물 관리 | 식물 등록, 케어 설정, 사진과 일기 기반 성장 기록 |
| 상태 알림 | 환경 이상, 개화, 스테이션 물 부족 상태 안내 |
| 이동형 화분 | 실내 자율주행과 관리 위치 이동 |
| 자동 급수 | 스테이션 인식, 정밀 주차, 물 공급 |

## 실제 제작 및 시연

<p align="center">
  <img src="docs/images/prototype-front.jpg" width="48%" alt="PotneR 실제 프로토타입 전면">
  <img src="docs/images/watering-station.jpg" width="48%" alt="PotneR 급수 스테이션 프로토타입">
</p>

<p align="center">
  <img src="docs/images/station-docking-demo.gif" width="300" alt="스테이션 이동, 정밀 주차와 급수 시연">
  <img src="docs/images/prototype-overview.gif" width="300" alt="PotneR 프로토타입 전면 동작">
</p>

왼쪽은 스테이션 이동부터 정밀 주차와 급수까지의 전체 시연을 3배속으로 재생하며, 오른쪽은 프로토타입의 전면 동작을 보여 줍니다.

로봇 상단에는 2D LiDAR를 배치하고, 전면 화면에는 현재 상태를 표현했습니다. 급수 스테이션은 카메라와 위치 표식을 이용해 접근 경로와 정차 지점을 확인하도록 구성했습니다.

<p align="center">
  <img src="docs/images/hardware-design.png" width="100%" alt="PotneR 3D 프린팅 외관 및 부품 설계안">
</p>

LiDAR, 상부 커버, 화면 브래킷, 배터리 트레이와 전장 부품의 배치를 검토한 PotneR 3D 프린팅 외관·부품 설계안입니다.

## 모바일 앱

<p align="center">
  <img src="docs/images/app-home.png" width="23%" alt="PotneR 홈 화면">
  <img src="docs/images/app-growth.png" width="23%" alt="PotneR 성장 기록 화면">
  <img src="docs/images/app-diary.png" width="23%" alt="PotneR 식물 일기 화면">
  <img src="docs/images/app-alerts.png" width="23%" alt="PotneR 알림 화면">
</p>

홈에서는 현재 환경값과 케어 설정을 확인할 수 있습니다. 성장 기록에서는 식물 일기, 개화 기록, 포토 로그와 기간별 비교를 제공하며, 알림 화면에서는 관리가 필요한 상태와 이력을 구분해 보여 줍니다.

## 담당 영역

Flutter 앱의 공통 내비게이션, 홈 대시보드, 식물 등록과 주요 사용자 흐름을 담당했습니다.

- `go_router` 기반 중첩 라우트와 공용 화면 복귀 정책 설계
- 등록된 식물이 없는 첫 사용자용 빈 상태와 등록 흐름 구현
- 카메라·갤러리 사진 선택, 식물 생성, 사진 업로드 연결
- 식물 생성 성공 후 사진 업로드만 실패한 경우를 분리해 안내
- 급수·햇빛·송풍·휴식 상태를 표현할 수 있는 로봇 상태 UI 구조 설계
- 라우팅, 빈 응답, 사진 업로드 실패 상황을 위젯 테스트로 검증

### 식물 등록의 부분 성공 처리

식물 생성과 사진 업로드는 서로 다른 요청입니다. 사진 업로드 실패를 전체 등록 실패로 표시하면 이미 생성된 식물을 다시 등록할 수 있습니다. 식물 생성 결과는 유지하고 사진 업로드 실패만 별도로 안내해, 사용자가 실제 반영 상태를 이해할 수 있도록 처리했습니다.

### 여러 진입점의 복귀 경로 통일

장치 등록이나 성장 기록처럼 여러 화면에서 열리는 페이지는 단순한 `pop`만으로 원래 위치를 보장하기 어려웠습니다. 진입점과 안전한 복귀 경로를 전달하고, 로그인·스플래시 경로는 복귀 대상에서 제외했습니다. 홈, 마이페이지, 전체 메뉴, 딥링크 상황을 각각 테스트했습니다.

## 기술 구성

| 구분 | 기술 |
|---|---|
| Mobile | Flutter, Dart, Riverpod, go_router, Dio |
| Backend | Spring Boot, MySQL, MQTT |
| Robot | ROS 2, Jetson, Raspberry Pi, 2D LiDAR |
| App integration | Firebase Messaging, image_picker, flutter_secure_storage |
| Test | flutter_test, fake repository |

## 저장소 구성

이 저장소는 파트별 브랜치로 관리했습니다.

| 브랜치 | 내용 |
|---|---|
| `App-master` | Flutter 모바일 앱 |
| `Server-master` | Spring Boot 서버와 배포 구성 |
| `Robot-master` | 이동형 로봇, 주행 및 인지 기능 |
| `Raspberry-master` | 센서 수집과 스테이션 제어 |
