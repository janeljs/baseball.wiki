- Game
  - Team
    - Player

- Game
  - id
  - myTeamId (user가 선택한 팀의 id)
  - counterTeamId
  - home (boolean: user가 선택한 팀이 home팀이냐)

- Team
  - id 
  - name 
  - teamScore (List)

- TeamGameScore
  - id
  - teamId
  - inning
  - score (int)

- Player
  - id
  - name
  - teamId
  
- PlayerGameInfo
  - playerId
  - average (타율: 안타/타석(뇌피셜))
  - battingOrder
  - pa(타석, plate appearance)
  - hits
  - out

게임첫화면: teamList만 보내드리면 됨.
`List<Team>`형태로
선수가 교체되는지/안되는지 - 백
스트라이크/볼/안타 확률 - 프론트에서 연산 -> 결과 백에 저장
사용자가 핏치 클릭하면 스트라이크/볼/안타 결과(각 1/3확률) 프론트에서 계산해서 백에 보내고 화면에 보여줌(프론트에서 계산하면 렌더될때 빠른 장점)


---

# API 설계

## 메인페이지
- url: game
- request: 
```json
{
"myteamId":1,
"counterTeamId": 3,
"home": false
}
```

## 게임진행(수비)
- url: game/pitch
- method: GET

### pitch
- url: game/pitch
- method: POST
- request:
- response:

## 게임진행(공격)
- url: game/attack
- method: GET

### attack
- url: game/attack
- method: POST
- request:
- response:

## 상세점수 팝업
- url: game/detailScore

## 선수명단 팝업
- url: game/playerList

