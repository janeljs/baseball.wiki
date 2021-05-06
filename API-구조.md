## POST /game/exchange
### 한 선수가 끝났을 때 request (한 선수가 끝났다는 정보)
```json
{
{
    "playerBattingOrder": 1,
    "teamId": 1,
    "playerName": "jung",
    "historyList": [
        {
        "actionName": "H",
        "strike": 2,
        "ball": 2,
        "out": 1
        }
    ]
}
```
### response: 다음 선수의 정보 + 전체
- 2회초 수비 정보 추가해야 함
```json
{
    "nextHitter": {
        "playerBattingOrder": 2,
        "teamId": 1,
        "playerName": "류현진",
        "historyList": [
        ]
     }
    "pitcher": {
        "role": "Pitcher",
        "name": "최동원",
        "pitchCount": 39,
        "plateAppearances(필요없음)": 1,
        "hits(필요없음)": 0
    },
    "hitter": {
        "role": "Hitter",
        "name": "류현진",
        "pitchCount(필요없음)": 0,
        "plateAppearances(타석)": 1,
        "hits(안타)": 0
    },
    "teamLog": {
        "playerHistory": [
            {
                "playerBattingOrder": 1,
                "teamId": 1,
                "playerName": "eve",
                "historyList": [
                    {
                        "id": 1,
                        "actionName": "S",
                        "strike": 2,
                        "ball": 2,
                        "out": 1
                    },
                    {
                        "id": 2,
                        "actionName": "H",
                        "strike": 2,
                        "ball": 2,
                        "out": 1
                    }
                ]
            },
            {
                "playerBattingOrder": 2,
                "teamId": 1,
                "playerName": "jung",
                "historyList": [
                    {
                        "id": 3,
                        "actionName": "H",
                        "strike": 2,
                        "ball": 2,
                        "out": 1
                    }
                ]
            }
        ]
    },
    "rightTeam": {
        "name": "Twins",
        "totalScore": 5
    },
    "leftTeam": {
        "name": "Captain",
        "totalScore": 5
    }
}

```
