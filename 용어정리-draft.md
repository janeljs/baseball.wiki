선수가 교체되는지/안되는지 - 백
스트라이크/볼/안타 확률 - 프론트에서 연산 -> 결과 백에 저장

- 사용자가 핏치 클릭하면 스트라이크/볼/안타 결과(각 1/3확률) 프론트에서 계산해서 백에 보내고 화면에 보여줌(프론트에서 계산하면 렌더될때 빠른 장점)

- Game
  - Team
    - Player

-Game
  - id
  - myTeamId (user가 선택한 팀의 id)
  - counterTeamId
  - home (boolean: user가 선택한 팀이 home팀이냐)

- Team
  - id 
  - name 

- Player
  - id
  - name
  - battingOrder
  - pa(타석, plate appearance)
  - hits
  - out
  - average (타율: 안타/타석(뇌피셜))

게임첫화면: teamList만 보내드리면 됨.
`List<Team>`형태로


---

# API 설계

## 메인페이지
- url: main
- request: 
```json
{
"myteam":{id: 1, home: true},
"counterTeam": {id: 1, home: true}
}
```












