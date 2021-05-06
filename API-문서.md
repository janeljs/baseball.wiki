# API 문서
## 게임 세팅
### 팀 선택
- url: ""
- method: GET
- request: X
- response:
```json

```
## 게임 시작 이후
### 게임 시작
- url: ""
- method: POST
- request:
```json=
{
"myTeamId":1,
"counterTeamId": 2,
"isHome": false
}
```
- response
```json=
    화면 전체~
```

### 선수 교체 시
- url: ""
- method: POST


### 상세 점수 팝업
- url: "/game/{matchId}/detailScore"
- method: GET
- request: X
- response
```json=

```

### 선수 명단 팝업
- url: "/game/{matchId}/detailScore"
- method: GET
- request: X
- response
```json=

```