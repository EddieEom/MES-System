<img width="100%" src="https://raw.githubusercontent.com/EddieEom/EddieEom/7623ac8a4d1613e55ea7992ad1c06f1e0c360a4d/assets/projects/mes.svg" alt="Digital Twin MES">

# 가상 프레스 제어와 생산 이력 관리

작업자가 HMI에서 가상 프레스를 운전하고, 제품 한 개의 이동과 검사 결과가 LOT 실적에 반영되는 과정을 조회하는 캡스톤 프로젝트입니다.

2026.09 – 2026.11 · 한국폴리텍대학 개인 캡스톤 · 2026 교내 캡스톤 경진대회 동상 · C# WinForms · ASP.NET Core · MQTT · SignalR · MX Component

[사용 순서](#사용-순서) · [구현 포인트](#구현-포인트) · [문제 해결 역량](#설비-제어-및-mqtt-발행-지연-문제-해결) · [실행 환경](#실행-방법) · [전체 프로젝트 ↗](https://github.com/EddieEom/EddieEom/blob/main/PORTFOLIO.md)

<img src="https://raw.githubusercontent.com/EddieEom/EddieEom/main/assets/screenshots/mes-hmi.jpg" alt="작업지시·생산 현황·설비 상태·알람을 표시하는 HMI" width="100%"/>

## 사용 순서

**제품 한 개가 생산 실적이 되기까지**

1. [26초 시연](docs/media/hmi-gemini-demo.mp4)에서 HMI의 작업지시와 가상 설비를 함께 봅니다. 로컬 재현에는 별도의 설비 모델과 PLC 시뮬레이터가 필요합니다.
2. 작업지시와 LOT를 확인하고 HMI에서 운전을 시작합니다. Gateway 로그와 PLC 신호에서 명령 전달과 설비 상태 변화를 각각 확인합니다.
3. 검사가 끝난 제품의 코드를 기준으로 이동 이력과 검사 결과를 조회합니다. 같은 시점의 서버 기록과 LOT 수량을 대조합니다.

## 구현 포인트

**명령과 실적은 서로 다른 길로 이동합니다**

제조 현장에서 접했던 작업지시, LOT, 생산수량, 수율을 C# WinForms HMI와 MSSQL의 기능으로 구현했습니다. HMI·서버·Gateway·PLC 시뮬레이터의 역할을 나누어 제어 명령과 생산 데이터의 흐름을 분리했습니다.

제어 명령은 HMI에서 서버와 SignalR을 거쳐 Gateway로 전달됩니다. Gateway는 MX Component를 통해 PLC 시뮬레이터의 디바이스를 제어하고 상태를 조회합니다.

| HMI 기능 | PLC 디바이스 | 처리 방식 |
| --- | --- | --- |
| 설비 시작 | M0 | 300ms 제어 펄스 |
| 설비 정지 | M1 | 300ms 제어 펄스 |
| 알람 초기화 | M2 | 300ms 제어 펄스 |
| 운전 상태·알람 코드 조회 | D110 · D111 | 상태값 읽기 |

반대 방향에서는 가상 설비의 이동·검사 이벤트를 Python과 MQTT로 발행하고 Gateway가 수신해 서버와 DB에 반영합니다. 별도 수신 시험에서 확인한 고유 ID 60,100건은 브로커에서 Gateway 수신부까지의 결과입니다.

[HMI 코드 · MainForm.cs](Mes.Hmi/Forms/MainForm.cs) · [PLC 디바이스 제어 코드](src/Mes.Gateway/Services/PlcControlService.cs) · [기능별 코드 호출 경로](docs/code-trace-guide.md)

M 디바이스는 PLC 내부 비트이며, 이 프로젝트의 주소 제어는 시뮬레이션 환경에서 확인했습니다. 실제 장비의 물리 I/O를 직접 연동한 시험은 아닙니다.

## 설비 제어 및 MQTT 발행 지연 문제 해결

**상황(S) · 제품 이동 시 가상 설비가 반복적으로 정지**

Python과 MQTT를 활용하여 가상 설비의 생산 데이터를 송수신하는 기능을 구현하던 중, 공정 실행 48.5초 지점에서 통신 지연 오류와 시뮬레이션 일시 정지가 반복되었습니다. PLC 갱신 주기를 50ms에서 1,000ms로 변경해도 동일한 증상이 발생했습니다.

**과제(T) · 공정 진행을 막는 통신 병목의 원인 분리**

가상 설비의 제어와 생산 이벤트 수집을 유지하면서 오류 발생 구간을 찾아 정상 공정 진행 및 데이터의 정합성을 확인해야 했습니다.

**행동(A) · 전송 요청 시간을 측정해 병목 구간 확인**

Python의 `publish_mqtt()` 함수에 시간 측정 코드를 추가하고 MQTT 전송 시점의 로그를 확인했습니다. 메시지를 보낼 때마다 `subprocess.run()`으로 외부 발행 프로그램을 실행하고 종료를 기다리고 있었으며, 두 토픽의 호출 시간이 각각 5,645.37ms와 5,504.06ms로 기록되었습니다. 이 블로킹 구간이 가상 설비의 통신 지연과 겹친다고 판단했습니다.

**행동(A) · 발행 프로세스를 유지하고 재사용**

확인한 증상과 실행 로그를 AI에 전달하여 수정안을 검토한 뒤, `mosquitto_pub.exe`를 토픽별로 유지하고 표준입력으로 다음 메시지를 전달하는 방식으로 변경했습니다. 재사용 후 발생한 `ResourceWarning`과 종료 시 프로세스가 남는 문제도 점검해 프로세스·표준입력 정리 처리를 보완했습니다.

| 측정 항목 | 변경 전 | 변경 후 |
| --- | ---: | ---: |
| 첫 번째 토픽의 Python 호출 | 5,645.37ms | 3.84ms |
| 두 번째 토픽의 Python 호출 | 5,504.06ms | 1.88ms |

기록된 값은 Python 발행 요청 호출 구간의 측정값입니다. 변경 전후 종료 조건이 달라 개선 배수를 계산하지 않았으며, 실제 Gateway 수신 지연과는 구분합니다.

**결과(R) 및 검증 · 공정 재실행과 생산 데이터 대조**

- 같은 조건에서 공정을 다시 실행해 기존 정지 구간을 통과하는 것을 확인했습니다.
- 개발 당시 작업지시 1건(5개 LOT·300EA)을 가상 생산하며 HMI 생산수량, 서버 로그, MSSQL에 저장된 데이터를 대조했습니다. 이 시험에서는 생산수량과 LOT 정보의 불일치를 발견하지 않았습니다.
- 300EA 시험은 개발 당시의 시험 회고이며 전량의 원본 로그·DB 결과는 현재 공개 저장소에 별도로 첨부되지 않았습니다. 실물 PLC와 실제 생산설비는 검증 범위에 포함되지 않았습니다.

[수정 전후 코드·당시 측정 기록](MES_Gemini_MQTT_통신최적화_트러블슈팅_2026-10-06.md#debugging-summary) · [개발 및 시험에서 본인이 맡은 역할](docs/project-ownership-and-communication.md)

## 설비·HMI 연동 시연

[![작업자 HMI와 Gemini 가상 설비를 함께 촬영한 시연 환경](docs/media/hmi-gemini-demo.jpg)](docs/media/hmi-gemini-demo.mp4)

**[▶ 시연 영상 보기 · 약 26초](docs/media/hmi-gemini-demo.mp4)** · [MP4 원본 열기](https://raw.githubusercontent.com/EddieEom/MES-System/main/docs/media/hmi-gemini-demo.mp4)

노트북의 WinForms HMI와 외부 모니터의 MELSOFT Gemini를 함께 촬영했습니다. 가상 설비의 움직임과 HMI 상태 변화를 볼 수 있습니다. 촬영 대상은 시뮬레이터 환경입니다.

## 구현 기능

LG이노텍에서 실물과 MES 생산 기록을 직접 대조하며 LOT 정보 누락을 발견하고 공정 이관을 보류·보고했던 경험을 바탕으로, 생산정보의 정확성과 설비 간 연동을 확인할 수 있는 생산 관리 화면을 만들고 싶었습니다. 해당 현장 사례는 [제조 현장 경력](https://github.com/EddieEom/EddieEom/blob/main/PORTFOLIO.md#experience)에 별도로 기록했습니다. 작업지시와 현재 LOT, 생산 수량·수율, 설비 움직임, 최근 공정 이벤트, 활성 알람을 필요한 기능으로 선정했습니다. 현장 작업지시를 참고해 1건당 5개 LOT·300EA를 생산하는 가상 공정을 구성했습니다. 실물 PLC가 없어서 WinForms 화면과 서버·DB를 구성한 뒤 PLC 시뮬레이터와 제공받은 가상 설비 모델을 연결했습니다.

| 구현 기능 | 처리 내용 |
| --- | --- |
| 설비 제어 | HMI의 시작·정지·초기화 요청을 PLC 시뮬레이터로 전달 |
| 데이터 수집 | MQTT로 설비 상태·제품 이동·검사 결과 수신 |
| 생산 이력 | 제품 이동과 검사 결과 저장, 품질·LOT 관련 변경의 트랜잭션 처리 |
| 화면 조회 | 작업지시·생산 수량·설비 상태·알람 표시 |

## 개발 과정과 사용한 자료

개인 프로젝트를 위해 **㈜퍼씨엠에 필요한 공정과 연동 조건을 전달하고, MELSOFT Gemini 가상 생산설비 모델을 제공받았습니다.** 이 모델을 사용해 PLC 시뮬레이터와 연동했습니다.

저는 시작·정지·초기화, 생산 현황, 제품 이동·검사 이력, 알람 등 작업자 화면에 필요한 기능과 처리 순서를 정리했습니다.

프로그램을 연결하고, 버튼 입력에 따른 설비 동작과 화면 표시, API 응답, 로그와 DB 저장 결과를 확인했습니다. 문제가 생기면 재현 조건과 관련 코드·로그를 정리해 원인 후보와 수정안을 점검했습니다.

| 구분 | 범위 |
| --- | --- |
| 제공받은 자료 | ㈜퍼씨엠의 MELSOFT Gemini 가상 생산설비 모델 |
| 직접 진행한 작업 | 기능·공정 요구사항 정의, 필요한 데이터 선별, 계층별 구조 방향 결정, 프로그램 연동, 오류 재현, 화면·로그·DB 결과 확인 |
| AI 활용 | DB 설계·정규화 및 개발 순서 보완, 코드 생성·수정, 오류 로그 분석과 수정안 제안 |

발행 프로세스 재사용과 종료 처리를 보완한 과정은 아래 트러블슈팅에 정리했습니다. 프로세스 종료와 표준입력 정리를 확인한 것으로, 메모리 누수 개선 성과를 측정한 것은 아닙니다.

- [개발 과정·모델 제공 범위](docs/project-ownership-and-communication.md)
- [기능별 코드 호출 경로](docs/code-trace-guide.md)

## MQTT 장애 복구와 부하 검증

- **연결 관리:** 고정 Client ID, 지속 세션, QoS 1 구독, 연결 실패 시 1초 간격 재시도와 종료 시 취소·정리.
- **재현 도구:** 실제 Gateway MQTT 수신 코드를 링크한 시험에서 수신측 TCP 연결을 차단하고 복구 후 메시지 ID 누락·중복을 확인합니다.
- **화면 갱신:** HMI는 수신 이벤트마다 다시 그리지 않고 서버 API를 비동기로 조회한 뒤 1초 대기합니다. 갱신 실패가 반복 조회를 끝내지 않도록 보완했습니다.

**실행 결과:** 수신 구간 60,000건/약 60초, 단절 중 발행한 100건까지 고유 ID 60,100개 수신. 이번 시험의 누락·중복은 0건이었습니다. 운영 Router·DB·HMI는 제외한 결과입니다.

[시험 조건·실행 방법·결과 및 한계](docs/validation/mqtt-reliability.md)

QoS 1은 MQTT 구간의 전달 방식입니다. 운영 Router·DB의 멱등 처리, 발행측 오프라인 저장, 실제 Windows HMI 부하 시험은 별도 검증 대상이며 종단 간 무유실·초당 수천 건 PLC 처리·UI 무정지를 주장하지 않습니다.

## 통신 구조

| 구간 | 흐름 |
| --- | --- |
| 제어 명령 | HMI → 서버 API → SignalR → Gateway → MX Component → PLC 시뮬레이터 → 가상 설비 |
| 생산 데이터 | 가상 설비 → MQTT Broker → Gateway → 서버 API → DB |
| 화면 조회 | HMI → 서버 API → DB 결과 표시 |

MQTT로 생산 데이터를 수신하고, SignalR와 PLC 통신으로 제어 명령을 전달했습니다. 두 방향의 흐름을 구성하면서 수신·처리·저장의 역할을 나누는 방법을 공부했습니다.

[전체 구성도](docs/images/system-architecture.svg)

## 추가 문제 해결

### 검사 결과만 저장해서는 처리가 끝나지 않았습니다

검사 결과를 저장할 때 제품 품질 상태와 LOT 완료 판단도 함께 처리해야 했습니다. 관련 정보가 일부만 반영되지 않도록 저장 프로시저에서 하나의 트랜잭션으로 묶었습니다.

<img src="https://raw.githubusercontent.com/EddieEom/EddieEom/main/assets/screenshots/mes-trace.jpg" alt="동일 제품 코드의 이동 기록과 검사 결과 조회" width="100%"/>

## 코드에서 확인할 부분

| 내용 | 코드 |
| --- | --- |
| MQTT 구독과 수신 | [MqttClientService](src/Mes.Gateway/Mqtt/MqttClientService.cs) |
| 메시지 종류에 따른 처리 분기 | [MqttMessageRouter](src/Mes.Gateway/Routing/MqttMessageRouter.cs) |
| 서버 제어 명령 수신 | [GatewaySignalRService](src/Mes.Gateway/Services/GatewaySignalRService.cs) |
| PLC 디바이스 제어 | [PlcControlService](src/Mes.Gateway/Services/PlcControlService.cs) |
| 테이블·저장 프로시저 | [database](database) |

제어 API의 `sent`는 서버가 명령을 보냈다는 뜻이므로, 실제 설비 동작과 PLC 상태를 함께 확인했습니다.

## 동작 확인

GX Simulator2와 MELSOFT Gemini에서 시작·정지·초기화, 동일 제품의 이동·검사 이력 저장, FAIL 경로, 알람 발생·표시·해제를 확인했습니다. 통신 장애 복구도 확인했습니다.

개발 당시 작업지시 1건(5개 LOT·300EA)을 가상으로 생산하며 HMI 수량과 서버 로그, MSSQL 기록을 대조했습니다. 해당 시험에서 생산 수량과 LOT 정보의 불일치를 발견하지 않았습니다. 이 결과는 당시 개발자의 시험 회고이며 300EA 전량의 원본 로그·DB 결과는 현재 공개 저장소에 별도 첨부되지 않았습니다. 재현 가능한 추가 반복 시험은 후속 검증 대상입니다.

확인 환경은 GX Simulator2와 MELSOFT Gemini입니다. **실물 생산설비 연동과 장시간 연속 운전은 검증하지 않았습니다.** MQTT 단절 복구·부하 시험의 조건과 제외 범위는 위 시험 문서에 별도로 정리했습니다.

<details>
<summary>가상 설비·알람 화면</summary>

<img src="https://raw.githubusercontent.com/EddieEom/EddieEom/main/assets/screenshots/mes-digital-twin.jpg" alt="㈜퍼씨엠에서 제공한 가상 생산설비 모델" width="100%"/>

<img src="https://raw.githubusercontent.com/EddieEom/EddieEom/main/assets/screenshots/mes-alarm.jpg" alt="HMI의 활성 알람 표시" width="100%"/>

</details>

## 실행 방법

Windows, .NET 8, Visual Studio, SQL Server, Mosquitto, GX Works2·GX Simulator2, MX Component, MELSOFT Gemini가 필요합니다. 가상 설비 모델·PLC 프로그램과 COM 연결 환경은 별도로 준비해야 합니다.

1. `database/`의 테이블·저장 프로시저와 서버의 `ConnectionStrings:MesDatabase`를 준비합니다.
2. Mosquitto, PLC 시뮬레이터, MX Component 연결을 준비합니다.
3. `MES_SYSTEM.sln`에서 서버 → Gateway → Gemini → HMI 순서로 실행합니다.
4. Gateway 로그·PLC 디바이스·DB 저장 결과를 확인합니다.

Gateway 서버 기본 주소는 `https://localhost:7075`이며 `MES_SERVER_BASE_URL`로 변경합니다. MQTT 기본값은 `127.0.0.1:1883`, 구독은 `dt/#`, MX Component 논리국 번호는 1입니다. HMI 주소와 COM 참조는 실행 환경에 맞춥니다.
