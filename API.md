# API 문서

## 위치 확인

### 설명

- 요청 위치를 확인해 좌표를 제공하는 API입니다.
- error 발생 기본 위치는 광화문

### 요청

**HTTP 메서드**: GET

**URL**: `/api/geolocation`

#### 매개변수

- 없음

#### 예시

```
GET /api/geolocation
```

### 응답

#### 성공 응답

**HTTP 상태 코드**: 200 OK

**응답 본문**:

```json
{
  "status": 200,
  "massage": "success",
  "data": {
    "lat": 37.575843,
    "lng": 126.97738
  }
}
```

#### 실패 응답

**HTTP 상태 코드**: 500 Internal Server Error

**응답 본문**:

```json
{
  "status": 500,
  "massage": "외부 API 요청 중 오류가 발생했습니다.",
  "data": {
    "lat": 37.575843,
    "lng": 126.97738
  }
}
```

---

## 주변 장소 리스트

### 설명

- 사용자 주변의 장소정보 리스트를 제공하는 API입니다.

### 요청

**HTTP 메서드**: GET

**URL**: `/api/place/list`

#### 매개변수

| 매개변수 | 타입   | 설명                                |
| -------- | ------ | ----------------------------------- |
| type[]   | number | 조회 장소 유형, (all)               |
| lngLT    | number | 사용자 지도 좌상단 경도 (126.97738) |
| latLT    | number | 사용자 지도 좌상단 위도 (37.575843) |
| lngRB    | number | 사용자 지도 우하단 경도 (126.97738) |
| latRB    | number | 사용자 지도 우하단 위도 (37.575843) |
| size     | number | 장소 최소 노출 개수 (10)            |

#### 예시

```
GET /api/place/list?type[]=&lngLT=&latLT=&lngRB=&latRB=&size=
```

### 응답

#### 성공 응답

**HTTP 상태 코드**: 200 OK

**응답 본문**:

```json
{
  "status": 200,
  "massage": "Success",
  "count": 3,
  "data": [
    {
      "id": 0,
      "type": { "code": 1, "msg": "공원" },
      "name": "",
      "content": "",
      "lng": 0,
      "lat": 0,
      "image": [],
      "detail": {
        "directions": "",
        "address": "",
        "tel": "",
        "area": "",
        "mainEquip": "",
        "mainPlants": "",
        "distance": null,
        "leadTime": null,
        "relateSubway": null,
        "path": null,
        "homepage": null
      }
    },
    {
      "id": 325,
      "type": { "code": 2, "msg": "둘레길" },
      "name": "",
      "content": "",
      "lng": 0,
      "lat": 0,
      "image": [],
      "detail": {
        "directions": "",
        "path": [{ "lng": 0, "lat": 0 }],
        "distance": "",
        "leadTime": 0,
        "relateSubway": "",
        "address": null,
        "tel": null,
        "area": null,
        "mainEquip": null,
        "mainPlants": null,
        "homepage": null
      }
    },
    {
      "id": 0,
      "type": { "code": 3, "msg": "미술관" },
      "name": "",
      "content": "",
      "lng": 0,
      "lat": 0,
      "image": [],
      "detail": {
        "address": "",
        "tel": "",
        "homepage": "",
        "directions": null,
        "path": null,
        "distance": null,
        "leadTime": null,
        "relateSubway": null,
        "area": null,
        "mainEquip": null,
        "mainPlants": null
      }
    }
  ]
}
```

**참고사항**: data.detail.\*의 경우 값이 없으면 `null`

#### 실패 응답

**HTTP 상태 코드**: 400 Bad Request

**응답 본문**:

```json
{
  "status": 400,
  "massage": "유효하지 않은 위치 입니다."
}
```

---

## 검색 장소 리스트

### 설명

- 검색어를 통한 지도 주변의 장소정보 리스트를 제공하는 API입니다.

### 요청

**HTTP 메서드**: GET

**URL**: `/api/endpoint1`

#### 매개변수

| 매개변수 | 타입   | 설명                                |
| -------- | ------ | ----------------------------------- |
| q        | string | 사용자 입력 검색어                  |
| lng      | number | 사용자 지도 중심의 경도 (126.97738) |
| lat      | number | 사용자 지도 중심의 위도 (37.575843) |
| page     | number | 검색 결과 페이지 (1)                |
| size     | number | 페이지 내 장소 수 (10)              |

#### 예시

```
GET /api/place/search?q=&lng=&lat&page=&size=
```

### 응답

#### 성공 응답

**HTTP 상태 코드**: 200 OK

**응답 본문**:

```json
(주변 장소 리스트와 동일)
```

#### 실패 응답

**HTTP 상태 코드**: 200 OK

**응답 본문**:

```json
{
  "status": 200,
  "massage": "검색 결과가 없습니다"
}
```

---

## 장소 상세 정보

### 설명

- 장소 id를 바탕으로 상세 정보를 제공하는 API입니다.

### 요청

**HTTP 메서드**: GET

**URL**: `/api/place/detail`

#### 매개변수

| 매개변수 | 타입   | 설명                   |
| -------- | ------ | ---------------------- |
| id       | number | 리스트 내 장소의 id 값 |

#### 예시

```
GET /api/place/detail?id=
```

### 응답

#### 성공 응답

**HTTP 상태 코드**: 200 OK

**응답 본문**:

```json
{
  "code": 200,
  "msg": "Success",
  "data": {
    "id": 0,
    "type": { "code": 0, "msg": "" },
    "name": "",
    "content": "",
    "lng": 0,
    "lat": 0,
    "image": [],
    "detail": {
      "area": "",
      "mainEquip": "",
      "mainPlants": "",
      "directions": "",
      "address": "",
      "tel": "",
      "distance": 0,
      "leadTime": 0,
      "relateSubway": "",
      "path": [{ "lng": 0, "lat": 0 }],
      "homepage": ""
    }
  }
}
```

**참고사항**: data.detail.\*의 경우 값이 없으면 `null`

#### 실패 응답

**HTTP 상태 코드**: 400 Bad Request

**응답 본문**:

```json
{
  "status": 404,
  "massage": "결과를 찾을 수 없습니다"
}
```

---

## 날씨확인

### 설명

- 지역정보를 바탕으로 기상 정보를 제공하는 API입니다.

### 요청

**HTTP 메서드**: GET

**URL**: `/api/weather`

#### 매개변수

| 매개변수 | 타입 | 설명                                |
| -------- | ---- | ----------------------------------- |
| lng      | int  | 사용자 지도 중심의 경도 (126.97738) |
| lat      | int  | 사용자 지도 중심의 위도 (37.575843) |

#### 예시

```
GET /api/weather?lng=&lat=
```

### 응답

#### 성공 응답

**HTTP 상태 코드**: 200 OK

**응답 본문**:

```json
{
  "status": 200,
  "massage": "Success",
  "data": [
    {
      "date": "yyyy/mm/dd",
      "sky": { "code": 1, "msg": "맑음" },
      "pty": { "code": 0, "msg": "없음" },
      "airGrade": { "code": 0, "msg": "좋음" },
      "airMaxIndex": 0
    },
    {
      "date": "yyyy/mm/dd",
      "sky": { "code": 1, "msg": "맑음" },
      "pty": { "code": 0, "msg": "없음" },
      "airGrade": { "code": 0, "msg": "좋음" },
      "airMaxIndex": 0
    },
    {
      "date": "yyyy/mm/dd",
      "sky": { "code": 1, "msg": "맑음" },
      "pty": { "code": 0, "msg": "없음" },
      "airGrade": { "code": 0, "msg": "좋음" },
      "airMaxIndex": 0
    }
  ]
}
```

**참고 사항**:

```
- 하늘상태(SKY) 코드 : 맑음(1), 구름많음(3), 흐림(4)
- 강수형태(PTY) 코드 : 없음(0), 비(1), 비/눈(2), 눈(3), 소나기(4) , 빗방울(5), 빗방울눈날림(6), 눈날림(7)
- 강수확률
- 통합대기환경지수(airMaxIndex): 0~50: 좋음, 51~100: 보통, 101~250: 나쁨, 251이상: 매우나쁨
- 통합대기환경지수 등급(airGrade): 0 좋음, 1 보통, 2 나쁨, 3 매우나쁨
```

#### 실패 응답

**HTTP 상태 코드**: 400 Bad Request

**응답 본문**:

```json
{
  "status": 400,
  "massage": "유효하지 않은 요청입니다"
}
```

---

20230512 최초작성
