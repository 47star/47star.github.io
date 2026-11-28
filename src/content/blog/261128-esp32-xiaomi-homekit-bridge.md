---
icon: "🌀"
title: "ESP32로 샤오미 가전을 Apple Home에 직접 연결"
description: "Home Assistant, Homebridge 없이 ESP32-C3 한 대로 판매 지역이 다른 샤오미 공기청정기와 선풍기를 Apple Home에 등록한 과정"
pubDate: "2026-11-28T00:00:00+09:00"
---

## 프롤로그
샤오미 공기청정기와 선풍기를 사용하고 있고, Apple Home 허브로는 HomePod mini를 사용하고 있습니다. 
샤오미 기기를 Apple Home에 연결하는 방법으로는 대부분 Home Assistant나 Homebridge를 사용합니다. 
두 방법 모두 상시 실행되는 서버가 필요하고, 중계 서버를 하나 더 관리해야 합니다.

두 기기는 판매 지역도 달랐습니다. 공기청정기는 중국 내수판, 선풍기는 한국판입니다. 
샤오미 기기는 판매 지역에 맞는 Mi Home 서버 지역에서만 등록되는 지역락이 있어서, 한 지역에서는 다른 쪽 기기를 등록할 수 없었습니다. 

목표는 다음과 같았습니다.

* Home Assistant, Homebridge 없이 Apple Home에 직접 등록
* 판매 지역이 다른 기기를 한곳에서 제어
* 샤오미 기기 분해, 펌웨어 개조 없음
* 샤오미 클라우드 의존 최소화
* USB 전원만 꽂으면 동작하는 작은 장치

지금은 ESP32-C3 한 대가 HomeKit 브리지가 되어 샤오미 공기청정기와 선풍기를 Apple Home에 노출하고 있습니다. 
이 글에서는 방식을 고른 과정과 실제로 기기를 연결한 과정을 정리했습니다.

## 환경
* 공기청정기: Mi Air Purifier Pro(`AC-M3-CA`, `zhimi.airpurifier.v6`, 펌웨어 `1.2.9_9059`, Wi-Fi 모듈 MW300), 중국 내수판
* 선풍기: Xiaomi Smart Standing Fan 2 Pro(`dmaker.fan.p33`, SDK 펌웨어 `2.1.3`, Wi-Fi 모듈 ESP8266), 한국판
* 브리지: LOLIN C3 Mini(ESP32-C3, 플래시 4MB)
* Apple Home 허브: HomePod mini

## 방식 선택
처음에는 샤오미 기기 자체를 HomeKit 기기로 만들 생각이었습니다. 검토한 방식은 다음과 같습니다.

| 방식 | 내용 | 판단 |
|---|---|---|
| Wi-Fi 모듈 펌웨어 교체 | [esphome-miot](https://github.com/dhewg/esphome-miot)처럼 기기 내부 ESP32를 교체 펌웨어로 플래싱 | 분해, UART 연결, 부트 핀 조작 필요 |
| OTA 펌웨어 교체 | 구형 Mi Air Purifier 2(`1.2.4_59`)의 HTTP OTA 사례[^ssd] | 현재 모델 적용 근거 없음 |
| 버튼, 디스플레이 신호 연결 | 별도 ESP32로 버튼 접점을 대신 누름 | 토글 버튼은 상태를 알 수 없음 |
| 외부 ESP32 브리지 | 순정 기기에 로컬 프로토콜로 명령 전송 | 선택 |

기기 내부를 건드리는 방식은 모두 하드웨어 작업이 필요했고, Wi-Fi만으로 펌웨어를 강제로 바꿀 수 있는 최신 사례는 찾지 못했습니다. 
대신 샤오미 기기는 같은 네트워크에서 토큰만 있으면 로컬로 제어할 수 있습니다. 기기는 순정 그대로 두고, 별도 ESP32가 두 프로토콜 사이를 번역하는 구조를 선택했습니다.

```text
Apple Home ── HAP over IP ── ESP32-C3 ── miIO(UDP 54321) ── 샤오미 기기
```

지역락은 Mi Home 앱과 클라우드의 등록 단계에서 걸리는 제한이고, 로컬 miIO 명령에는 서버 지역 개념이 없습니다. 
토큰만 있으면 중국판과 한국판 기기를 같은 브리지에서 같은 방식으로 제어할 수 있습니다.

ESP32에서 HomeKit 액세서리를 구현하는 부분은 [HomeSpan](https://github.com/HomeSpan/HomeSpan)을 사용했습니다.

## miIO 로컬 프로토콜
샤오미 Wi-Fi 기기는 대부분 miIO 프로토콜로 로컬 명령을 받습니다. 구형 기기는 `get_prop`, `set_mode` 같은 모델별 명령을, 신형 기기는 같은 miIO 외피 위에서 MIoT의 `siid`/`piid` 기반 명령을 사용합니다.

* 전송: UDP `54321`
* 패킷 시작 값: `0x2131`
* Hello 패킷으로 DID와 기기 시간 확인
* 기기별 16바이트 토큰으로 암호화
* 명령 본문: JSON

패킷은 32바이트 헤더 뒤에 암호화된 JSON이 붙는 구조입니다.

| 오프셋 | 길이 | 내용 |
|---|---|---|
| 0 | 2 | `0x2131` |
| 2 | 2 | 전체 패킷 길이 |
| 4 | 8 | DID |
| 12 | 4 | 기기 시간(stamp) |
| 16 | 16 | 체크섬(Hello 응답에서는 토큰) |
| 32 | 가변 | AES-128-CBC로 암호화한 JSON, PKCS#7 패딩 |

Hello는 길이 32, 나머지를 `0xFF`로 채운 헤더만 보냅니다. 기기는 DID와 기기 시간을 담아 응답하고, 초기 설정 상태의 기기는 16–31바이트에 토큰을 그대로 담아 보냅니다. 
펌웨어에서는 이 토큰 캡처를 등록 과정에서만 허용하고, 평소 탐색에서는 저장된 토큰을 덮어쓰지 않게 했습니다. 기기 시간은 Hello 응답을 받은 시점부터 경과 시간을 더해 사용하고, 60초가 지나면 Hello를 다시 보냅니다.

```cpp
uint8_t probe[32];
memset(probe, 0xff, sizeof(probe));
probe[0] = 0x21;
probe[1] = 0x31;
probe[2] = 0;
probe[3] = 32;
```

```text
key      = MD5(token)
iv       = MD5(key + token)
payload  = AES-128-CBC(key, iv, JSON)
checksum = MD5(header + token + payload)
```

응답 패킷은 길이, 헤더, DID, 체크섬, 패딩, JSON `id`를 모두 확인한 뒤에만 사용합니다. 암호화에는 ESP32에 포함된 mbedTLS의 AES, MD5를 사용했습니다.

제어 명령의 인증 수단은 샤오미 계정이 아니라 기기별 토큰 하나입니다. 
토큰만 확보하면 이후 제어는 클라우드를 거치지 않습니다. 남은 문제는 토큰을 얻는 방법입니다.

```json
{
  "id": 1,
  "method": "set_properties",
  "params": [{ "did": "fan", "siid": 2, "piid": 1, "value": true }]
}
```

샤오미 공식 [ha_xiaomi_home](https://github.com/XiaoMi/ha_xiaomi_home)의 `miot_lan.py`에서도 같은 구조를 확인할 수 있습니다.

## 신규 등록 흐름
토큰을 얻는 가장 쉬운 방법은 Xiaomi 계정에 로그인해 클라우드에서 가져오는 것입니다. 
이번에는 계정을 거치지 않고, 초기화된 기기를 ESP32가 직접 등록하면서 토큰을 확보하는 방향을 먼저 시도했습니다.

초기화된 기기는 설정용 AP를 열고, 등록하는 쪽은 그 AP에 접속해 집 Wi-Fi 정보를 전달합니다. Mi Home 앱 없이 이 과정을 진행하는 방법은 [miio 관리 문서](https://github.com/aholstenson/miio/blob/master/docs/management.md)에도 정리되어 있습니다.

1. 기기의 설정용 AP에 접속하고 Hello로 토큰 확보
2. 토큰으로 암호화한 `miIO.info`로 모델과 펌웨어 확인
3. `miIO.config_router`로 집 Wi-Fi 정보 전달
4. 기기가 재부팅 후 집 Wi-Fi에 접속
5. 집 네트워크에서 같은 토큰으로 인증되는지 확인

최근 기기 중에는 키 교환을 거치는 보안 등록 방식을 요구하고, 등록 과정에서 클라우드가 발급하는 값을 확인하는 기기도 있습니다. 
이런 기기까지 지원하지는 않았습니다. `miIO.config_router`를 시도하고, 기기가 받아들이면 등록, 거부하면 지원하지 않는 기기로 처리하는 단순한 규칙을 사용했습니다.

클라우드 접속을 피하기 위해 등록 시 `country_domain=zz`를 함께 보내는 방법[^cloudfree]도 시험했습니다. 존재하지 않는 지역 서버를 지정해 기기가 클라우드에 바인딩되지 않게 하는 방법입니다.

## 공기청정기 등록
공기청정기는 상단 전원 버튼과 뒷면 화면 버튼을 동시에 약 5초간 누르면 Wi-Fi가 초기화됩니다. 
알림음 이후 ESP32에서 `zhimi-airpurifier-v6_miapXXXX` 형식의 설정용 AP가 바로 보였습니다.

ESP32가 이 AP에 접속해 Hello 응답에서 토큰을 확보하고, 그 토큰으로 암호화한 `miIO.info` 조회에 성공했습니다. 응답의 모델은 `zhimi.airpurifier.v6`, 하드웨어는 `MW300`, 펌웨어는 `1.2.9_9059`였습니다. 
이어서 `config_router`로 집 Wi-Fi 정보와 `country_domain=zz`를 전달했고, 기기는 `{"result":["ok"],"id":2}`로 응답했습니다.

공기청정기가 재부팅 후 집 Wi-Fi에 접속했고, 초기 AP에서 얻은 토큰으로 집 네트워크에서도 인증이 유지되었습니다. 
전원, Auto/Manual, 풍량, LED, 잠금, 알림음 제어와 PM2.5, 온도, 습도, 필터 수명 조회를 모두 확인했습니다. Xiaomi 계정과 Mi Home 앱은 한 번도 사용하지 않았습니다.
한국 지역 Mi Home에서는 등록할 수 없던 중국 내수판이지만, 앱과 서버 지역을 거치지 않아 지역락은 문제가 되지 않았습니다.

## HomeSpan 브리지
HomeSpan은 Apple의 HomeKit Accessory Protocol(HAP)을 ESP32에서 구현한 라이브러리입니다.

* `_hap._tcp` mDNS로 액세서리 광고
* 설정 코드 기반 SRP 페어링
* 페어링 이후 암호화된 HAP 세션으로 통신
* 브리지 모드에서 한 번의 페어링으로 여러 액세서리 노출

브리지 이름은 `ESP32Bridge`로 두고, 그 아래에 기기마다 `SpanAccessory`를 추가했습니다.

| 액세서리 | AID | HomeKit 서비스 |
|---|---|---|
| ESP32Bridge | 1 | 브리지 정보 |
| Mi Air Pro | 2 | `AirPurifier`, `FilterMaintenance`, `AirQualitySensor`, `TemperatureSensor`, `HumiditySensor` |
| Mi Fan 2 Pro | 3 | `Fan`, `Switch`(Natural Wind), `Switch`(좌우 회전) |

기기 정보는 NVS 슬롯 8개에 DID, 모델, IP, 토큰을 분리해 저장합니다. AID는 슬롯 번호에 2를 더한 값으로 고정했습니다. HomeKit은 AID와 IID가 바뀌면 다른 액세서리로 인식하기 때문입니다.

## 선풍기 등록
선풍기는 공기청정기보다 까다로웠습니다.
Standing Fan 2 Pro는 Standby 버튼과 Speed/Mode 버튼을 함께 길게 눌러 초기화하고, `dmaker-fan-p33_miapXXXX` 형식의 설정용 AP를 엽니다.

### 토큰이 바뀌는 문제
등록 과정은 공기청정기와 같았습니다. 설정용 AP에서 토큰을 얻고 `miIO.info` 조회까지 성공했고, `config_router`도 받아들여져 선풍기가 집 Wi-Fi에 접속했습니다. 
문제는 그다음이었습니다. 집 네트워크에서 Hello에는 응답하고 DID도 같았지만, 초기 AP에서 얻은 토큰으로 보낸 `miIO.info`, `get_prop`, `get_properties`에는 전혀 응답하지 않았습니다. 
`country_domain=zz`도 이 모델에서는 효과가 없었습니다. 집 Wi-Fi에 접속한 이후 토큰이 바뀌는 것으로 보입니다.

선풍기는 Mi Home 앱에 한 번 등록하고, Mac에서 Xiaomi 계정으로 직접 로그인해 현재 토큰을 추출했습니다. 
한국판이라 한국 지역에서 정상적으로 등록할 수 있었습니다. 계정을 거친 것은 토큰을 얻는 한 번뿐입니다. 
토큰을 USB로 ESP32에 넣은 뒤부터는 공기청정기와 마찬가지로 로컬 UDP로만 제어합니다. 
기기마다 펌웨어 동작이 달라서 "계정 없이 신규 등록" 규칙을 모든 기기에 적용할 수는 없었습니다.

토큰을 넣는 과정은 프로필 파일을 USB로 가져오는 방식으로 정리했습니다.

```json
{
  "did": "123456789",
  "model": "dmaker.fan.p33",
  "ip": "192.0.2.10",
  "token": "0123456789abcdef0123456789abcdef",
  "name": "Example Fan"
}
```

```shell
.venv/bin/python import_device.py profiles/device.json --port PORT
.venv/bin/python serial_rpc.py --port PORT home
```

브리지는 토큰으로 기기 인증에 성공한 경우에만 프로필을 저장합니다. 같은 DID는 기존 슬롯을 그대로 쓰고, 새 DID는 빈 슬롯을 사용합니다. 다른 기기가 쓰고 있는 슬롯은 덮어쓰지 않습니다.

| 기기 | 판매 지역 | 초기 AP 토큰 | 집 Wi-Fi 이후 | 토큰 확보 |
|---|---|---|---|---|
| `zhimi.airpurifier.v6` | 중국 | 확보 | 유지 | 계정 없이 신규 등록 |
| `dmaker.fan.p33` | 한국 | 확보 | 변경 | Xiaomi 계정(한국 지역)에서 1회 추출 |

## 공기청정기 Auto 모드 풍량
Auto 모드에서는 홈 앱에 마지막 수동 풍량이 그대로 표시되었습니다. 
공기청정기는 Auto에서도 모터 RPM을 알려주기 때문에, 최대 풍량으로 60초간 관찰한 약 496 RPM을 기준으로 500 RPM을 100%로 환산해 표시했습니다. 327 RPM이면 약 65%입니다.

```cpp
// Reference value from one 60-second observation at favorite level 17.
constexpr int PurifierReferenceRpm = 500;
```

Auto에서는 풍량 변경 명령을 보내지 않고, Manual로 전환해야 조절할 수 있게 했습니다. Manual에서는 0–100%를 즐겨찾기 풍량 0–17단계로 변환합니다. 
홈 앱의 슬라이더 자체를 잠글 수는 없어서, Auto에서 슬라이더를 움직이면 브리지가 요청을 거절합니다. 같은 요청에 모드나 전원 변경이 함께 들어오면 그 변경만 적용하고 풍량 값은 무시합니다.

## 케이스
브리지 보드용 케이스는 실측값을 바탕으로 직접 설계해 Bambu Lab H2D에서 ASA+로 출력했습니다.

* 보드: 23 × 18mm, GPIO 핀 포함 높이 12.5mm
* 내부: 23.3 × 18.3 × 12.8mm
* 벽, 바닥, 뚜껑: 1.5mm
* USB-C 개구부: 폭 9mm
* 서포트 없이 출력, 공구 없이 여닫는 스냅핏 뚜껑
* 수축 보정: 100.5%

USB-C 단자는 PCB 끝에서 1.5mm 돌출되어 있어서, PCB를 벽 안쪽에 맞추면 단자 끝이 외벽과 거의 일치합니다.

## 프로토콜 비교
HomeSpan은 HAP over IP를 사용합니다. 함께 검토한 Matter, MQTT와 비교하면 다음과 같습니다.

| 항목 | Matter | MQTT | HAP over IP |
|---|---|---|---|
| 목적 | 여러 스마트홈 플랫폼 간 호환 | 메시지 전달 | Apple HomeKit 연결 |
| 기기 기능 표준 | 있음 | 없음(토픽, 형식 직접 설계) | 있음(서비스, 특성) |
| 보안 | 표준에 포함 | TLS, 인증 별도 구성 | 표준에 포함 |
| Apple Home 직접 등록 | 가능 | 불가능(변환 브리지 필요) | 가능 |
| 브로커 | 불필요 | 필요 | 불필요 |

Apple Home만 사용하고 별도 서버를 두지 않는다면 HAP가 가장 단순합니다.

## 에필로그
Mi Home 앱이 기기를 등록하는 순서대로 ESP32가 요청을 보내면, ESP32도 앱처럼 기기를 등록하고 토큰을 받을 수 있다는 점이 신기했습니다. 
설정용 AP에 접속하고 집 Wi-Fi 정보를 전달하는 간단한 과정만으로 앱 없이도 기기를 연결할 수 있었습니다.

토큰을 받은 뒤의 제어는 모두 집 안 네트워크에서 이루어집니다. 
판매 지역이 달라 Mi Home에서는 함께 등록할 수 없던 두 기기가, 지금은 Apple Home 화면에 나란히 표시되고 있습니다.

선풍기처럼 등록 이후 다르게 동작하는 기기도 있어 같은 방식이 모든 기기에 통하지는 않았지만, 기기마다 등록 과정에서 보이는 차이도 흥미로웠습니다. 
앞으로 다른 샤오미 기기를 들이게 되면 같은 브리지에 하나씩 추가해 보려고 합니다.

---

[^ssd]: [SSD Advisory – Xiaomi Air Purifier 2 Firmware Update Process Vulnerability](https://ssd-disclosure.com/ssd-advisory-xiaomi-air-purifier-2-firmware-update-process-vulnerability/)
[^cloudfree]: [SahajJain01/miio-cloudfree](https://github.com/SahajJain01/miio-cloudfree), 원 작성자는 `chuangmi.plug.m1` 플러그에서 검증
