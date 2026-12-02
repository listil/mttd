# ETOR 시세(정규·하드코어) → TTD 형식 변환 가이드

2026-12-02

ETOR 공개 API에서 정규 시즌과 하드코어 시즌 시세를 받아 TTD의 `ttd_price.json` 과 같은 형식으로 바꾸는 방법을 정리한 문서입니다. 두 시즌은 시즌 ID만 다르고 API·응답·변환 방식은 같습니다. 인증 없는 GET 한 번에 protobuf 응답을 받고, 아이템 ID별 가격을 이름표와 합쳐 JSON으로 내보내면 됩니다.

## 전체 흐름

1. **시즌 탐색:** 원하는 체인의 시즌 ID(정규 1501, 하드코어 1531부터 100씩)를 올려 가며 ETOR API에 요청하고, 가격이 있는 가장 높은 시즌을 고릅니다.
2. **디코딩:** protobuf 응답에서 아이템별 `id` 와 `price` 를 꺼냅니다.
3. **이름 매핑:** 아이템 ID로 한국어 이름표를 찾아 `name` 과 `type` 을 붙입니다.
4. **기준 보정:** 최초의 불꽃 결정(`100300`) 가격을 1.0으로 고정합니다.
5. **출력:** `{ id: { name, type, price } }` JSON으로 씁니다.

## ETOR API

엔드포인트는 GET 하나이고, 인증 헤더나 키 없이 200을 줍니다.

```
GET https://etor-zero.981001.xyz/etor-api/api/prices-snapshot/{seasonId}?format=protobuf
```

| 항목 | 값 |
| --- | --- |
| 메서드 | GET (커스텀 헤더 불필요, WAF 없음) |
| 경로 변수 | `seasonId`: 4자리 시즌 ID 문자열 (예: 정규 `1501`, 하드코어 `1531`) |
| 쿼리 | `format=protobuf` 필수 |
| 응답 | `PriceResponse` protobuf 바이너리 (아래 구조) |

같은 서버의 `/prices-t15/{seasonId}`(시계열)와 `/prices/{seasonId}`(구버전, 가격 자리에 쓰레기 값)는 쓰지 않습니다. 현재 시세는 `prices-snapshot`만 씁니다.

## protobuf 응답 구조

필요한 필드는 `items[].id`(필드 1, 문자열)와 `items[].price`(필드 3, float32) 두 개뿐입니다. 스키마는 다음과 같습니다(proto3).

```proto
message PriceItem {
  string id           = 1; // 아이템 ID (숫자 문자열, 예: "112310")
  string seasonId     = 2; // 거의 비어 있음
  float  price        = 3; // 가격 (최초의 불꽃 결정 기준 단위)
  string updatedAt    = 4; // ISO8601
  repeated sint32 t15 = 5 [packed = true]; // prices-snapshot 에서는 비어 있음
}

message PriceResponse {
  string seasonId          = 1;
  repeated PriceItem items = 2;
  string mode              = 3; // 전체 스냅샷이면 "full"
  string version           = 4; // 변경 감지용 해시
  uint32 totalCount        = 5;
}
```

이 스키마로 protobuf 라이브러리(protobufjs, protobuf-java 등)를 써도 되고, 직접 디코딩해도 됩니다. 직접 디코딩할 때 규칙은 이렇습니다.

1. 태그를 varint로 읽고 `field = tag >>> 3`, `wireType = tag & 7` 로 나눕니다.
2. `PriceResponse` 에서 field 2(wireType 2)는 길이(varint) 뒤의 바이트를 `PriceItem` 으로 디코딩합니다.
3. `PriceItem` 에서 field 1(wireType 2)은 UTF-8 문자열, field 3(wireType 5)은 리틀엔디언 float32입니다.
4. 나머지 필드는 wireType에 따라 건너뜁니다(0: varint, 1: 8바이트, 2: 길이만큼, 5: 4바이트).

mTTD의 참고 구현은 이 방식의 수제 디코더(약 60줄)이고, 실제 응답 1,586개 아이템에서 protobufjs 결과와 완전히 일치하는 것을 확인했습니다. price는 float32라 JSON으로 내보내면 `1.0110000371932983` 처럼 끝자리가 붙습니다. TTD 쪽에서 필요하면 반올림하면 됩니다.

## 시즌 ID 규칙과 최신 시즌 탐색

정규와 하드코어는 서로 별개인 시즌 ID 체인입니다. 정규는 1501, 하드코어는 1531에서 시작해 시즌마다 100씩 오릅니다. 각 체인 안에서 위로 올라가며 유효한 가장 높은 시즌을 찾으면, 새 시즌이 열려도 코드를 고칠 필요가 없습니다.

| 세대 | 정규 시즌 ID | 하드코어 시즌 ID |
| --- | --- | --- |
| S12 | 1401 | 1431 |
| S13 | 1501 | 1531 |
| S14 (예상) | 1601 | 1631 |

하드코어 ID는 같은 세대 정규 ID에 30을 더한 값입니다(2026-08-22 실측, 게임 내 확인). 탐색 순서는 다음과 같습니다.

1. 시작점(정규 1501, 하드코어 1531)부터 100씩 올리며 요청합니다. 유효하면 기억하고 계속 올리고, 유효하지 않은 시즌을 만나면 멈춥니다.
2. 시작점 자체가 유효하지 않으면 100씩 내려가며(정규 1401, 1301… / 하드코어 1431, 1331…) 처음 유효한 시즌을 씁니다.
3. 하한 1001, 상한 3001을 넘으면 멈추고 오류로 처리합니다.
4. 한 체인의 결과를 다른 체인의 시작점으로 재사용하지 마세요. 항상 그 체인의 고정 시작점에서 탐색해야 엉뚱한 체인의 시즌을 잡지 않습니다.

**유효한 시즌**은 아이템이 2개 이상이고, 그중 가격이 0보다 큰 아이템도 2개 이상인 응답입니다. 정상 상태라면 요청은 두 번입니다(현재 시즌 유효 → 다음 시즌 비어 있음 → 중단).

## TTD 형식으로 변환

출력은 TTD의 `ttd_price.json` 과 같은 flat map입니다. 키는 아이템 ID, 값은 `name`, `type`, `price` 세 필드입니다.

```json
{
  "5011": { "name": "망각의 비약", "type": "공용 아이템", "price": 1.0110000371932983 },
  "5028": { "name": "이계의 메아리", "type": "공용 아이템", "price": 0.04800000041723251 }
}
```

| 출력 필드 | 출처 | 비고 |
| --- | --- | --- |
| 키 | `PriceItem.id` | ETOR와 TTD가 같은 아이템 ID 체계를 씁니다 |
| `name` | 이름표 `[id].name` | 없으면 빈 문자열 |
| `type` | 이름표 `[id].type` | 없으면 빈 문자열 |
| `price` | `PriceItem.price` | 응답에 있는 아이템은 가격이 0이어도 그대로 넣습니다 |

ETOR 응답에는 이름이 없어서 한국어 이름표가 따로 필요합니다. mTTD는 `{ "<id>": { "name", "type", "img" } }` 형식의 `item_names_ko.json` 을 씁니다. TTD는 이미 같은 ID의 이름을 갖고 있으니, 기존 정규 시즌 데이터의 이름을 그대로 써도 됩니다. 이름표에 없는 ID는 신규 또는 하드코어 전용 아이템으로 보입니다.

가격 단위는 **최초의 불꽃 결정**(ID `100300`)입니다. 이 아이템은 응답에 있으면 가격을 `1.0` 으로 고정합니다.

## 운영 시 주의사항

- **없는 시즌도 HTTP 200을 줍니다.** 아이템 없이 `seasonId`/`mode`/`version` 만 담긴 약 40바이트 응답이 옵니다. 상태 코드가 아니라 위의 유효성 기준(아이템 2개 이상, 가격 있는 아이템 2개 이상)으로 판단해야 합니다.
- **`100300` 보정은 유효성 판단 뒤에 합니다.** 먼저 넣으면 빈 시즌도 가격 있는 아이템이 1개로 보여 판단이 흔들립니다.
- **갱신 주기:** mTTD는 10분마다 갱신했고, 앱 쪽 캐시 TTL은 1시간이었습니다. 탐색 요청이 두 번뿐이라 서버 부담은 작습니다.
- **실패 처리:** 네트워크 오류나 유효한 시즌이 없으면 기존 JSON을 덮어쓰지 말고 그대로 둡니다. 빈 파일이나 일부만 담긴 파일이 나가면 모든 가격이 0으로 보입니다.
- **변경 감지:** `version` 이 직전 값과 같으면 갱신을 건너뛸 수 있습니다. 서버는 `?fromVersion=<hash>` 로 변경분만 받는 요청도 지원하지만, mTTD는 쓰지 않아 검증하지 않았습니다.
- **시즌 규칙이 바뀔 수 있습니다.** `+30` 오프셋과 100 단위 증가는 실측 값입니다. 새 시즌이 열릴 때 선택된 시즌 ID를 로그로 남겨 두면 확인하기 쉽습니다.

## 참고 구현

아래 파일은 mTTD 저장소(`listil/mttd`)에 있습니다. 스크립트와 워크플로는 정리 예정이라, 필요하면 커밋 `9af9ddc` 기준으로 보면 됩니다.

| 파일 | 내용 |
| --- | --- |
| `tools/generate-ttd-price-hardcore.js` | 하드코어 전체 파이프라인 (Node 18+, 의존성 없음, 약 150줄). 시작점을 1501로 바꾸면 정규 시즌용 |
| `app/src/main/proto/prices.proto` | protobuf 스키마와 엔드포인트 메모 |
| `app/src/main/assets/item_names_ko.json` | 아이템 ID → 한국어 이름/분류 |
| `app/src/main/kotlin/com/mttd/data/prices/PriceRepository.kt` | 앱의 정규/하드코어 시즌 탐색 (`sweepSeasonChain`)과 빈 시즌 처리 |
| `.github/workflows/update-ttd-price-hardcore.yml` | 10분 주기 실행 예시 (현재 비활성화) |
