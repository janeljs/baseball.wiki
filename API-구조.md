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
```json
{
    "nextPitcher": {
        "playerBattingOrder": 2,
        "teamId": 1,
        "playerName": "Eve",
        "historyList": [
        ]
     }
    "pitcher": {
        "role": "Pitcher",
        "name": "Jung",
        "pitchCount": 39,
        "plateAppearances": 1,
        "hits": 0
    },
    "hitter": {
        "role": "Hitter",
        "name": "Jane",
        "pitchCount": 0,
        "plateAppearances": 1,
        "hits": 0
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
