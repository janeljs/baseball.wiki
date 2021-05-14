# front-end

## 상태관리

매일 고민함.. 어디에 어떻게 상태를 선언해줘야 하는가..

끝도 답도 없는 고민 끝에(?) **일단 전역으로 둬보기로!**

이를 위해 Context, Reducer를 사용 


## Router
- `react-router-dom`
- `/` 에서는 팀 고르기
- `/baseballGame` 에서 게임 시작~


### Context API
```jsx
export const GlobalContext = React.createContext();

function App() {
  const [globalState, dispatch] = useReducer(reducer, initialValue);

  const baseballState = {
    teamInfo: {
      globalState,
      dispatch,
    },
  };
  return (
    <GlobalContext.Provider value={baseballState.teamInfo}>
      <Router>
        <Switch>
          <Route exact path="/">
            <Main />
          </Route>
          <Route path="/baseballGame">
            <Game />
          </Route>
        </Switch>
      </Router>
    </GlobalContext.Provider>
  );
}
```

### Reducer

### 1. initialValue
- 야구 게임에 필요한 모든 상태를 모아두었다.

```js
const initialValue = {
  myTeam: null,
  counterTeam: null,
  homeTeam: null,
  expeditionTeam: null,
  currInning: null,
  currPitcher: null,
  currHitter: null,
  currTeamLog: null,
  currS: 0,
  currB: 0,
  currH: 0,
  currO: 0,
  isResponseDone: false,
  currAttackTeam: null,
  diamondQueue: [],
};
```

### 2. reducer
- 야구 게임에서 상태가 변하면? 모두 dispatch 함수를 부르게 했다.
```js
function reducer(state, action) {
  switch (action.type) {
    case "myTeam":
      return { ...state, myTeam: { id: action.id, name: action.name } };
    case "counterTeam":
      return { ...state, counterTeam: { id: action.id, name: action.name } };
    case "homeTeam":
      return { ...state, homeTeam: action.team };
    case "expeditionTeam":
      return { ...state, expeditionTeam: action.team };
    case "currInning":
      return { ...state, currInning: action.currInning };
    case "currPitcher":
      return {
        ...state,
        currPitcher: {
          role: action.role,
          name: action.name,
          pitchCount: action.pitchCount,
        },
      };
    case "currHitter":
      return {
        ...state,
        currHitter: {
          role: action.role,
          playerBattingOrder: action.playerBattingOrder,
          teamId: action.teamId,
          historyList: action.historyList,
          name: action.name,
          plateAppearances: action.plateAppearances,
          hits: action.hits,
          lastAction: action.lastAction,
        },
      };
    case "currTeamLog":
      return { ...state, currTeamLog: action.currTeamLog };
    case "currS":
      return { ...state, currS: action.init ? 0 : state.currS + action.payload };
    case "currB":
      return { ...state, currB: action.init ? 0 : state.currB + action.payload };
    case "currH":
      return { ...state, currH: action.init ? 0 : state.currH + action.payload };
    case "currO":
      return { ...state, currO: action.init ? 0 : state.currO + action.payload };
    case "isResponseDone":
      return { ...state, isResponseDone: true };
    case "currAttackTeam":
      return { ...state, currAttackTeam: action.team };
    case "diamondQueue":
      return { ...state, diamondQueue: action.diamondQueue };
  }
}
```


## 이번 미션 구현에서 중요하게 생각한 부분

### 1. 로직 > UI

- UI보다는 야구 게임 로직을 구현하는데에 더 집중하자고 다짐!
- 덕분에 백엔드와 API 통신 부분에서 소통을 엄청 자주 많이 원활히 함 

### 2. 풀페어
- 상태 관리, 컴포넌트 설계, 구현 등 모든 작업을 풀페어로 진행!
- 프로젝트의 모든 프론트엔드 코드를 알고 있기!
- 네 코드 === 내 코드 


## 좋았던 점 
- 두말 할 필요 없이 마음이 느므느므 잘맞았다 ㅜㅜ 
- 새로운 구현 방식을 아델라에게 배울 수 있었다.
  (localStorage로 액션들 저장, Queue로 주자 관리)
- 삽질을 줄일 수 있었다.
- 계속 풀페어로 하다보니 미션 구현 시간에 딱 집중하고 할 수 있었다.
   - (이브)분업으로 하다보면 살짝 긴장이 풀어짐

## 아쉬운 점 

- 가장 UI에 신경을 안 쓴 미션이었던 점 
    - UI 작업에 소홀했다.
- 상태관리 설계에 큰 어려움을 느껴 결국 모두 전역으로 선언해버린 점 
    - 좋은 설계라고 생각하지 않는다.  
- 데드라인을 엄격하게 세우지 않아서 개발 시간이 부족했던 점 
    - 무거운 컴포넌트도 많고, 아직 제대로 모듈화 안된 부분도 여전히 많다.
    - 리팩토링을 할 수 있는 시간이 부족했다.
    - 라우터도 개발 못했다.