# useState와 클로저 - 함수가 다시 호출돼도 state는 어떻게 남아있을까?

- 3.1.1 useState (p.189\~195)를 읽다가 "클로저로 구현돼 있다"는 말이 잘 와닿지 않아서, 직접 돌아가는 코드로 정리해봄
- useState가 값을 기억하는 원리 → 실제 리액트와 다른 점 → 실무에서 조심할 것 순서로 이해할 수 있음

## 들어가기 전에,, 지역 변수로는 왜 안 될까?

**`let`으로 만든 안 되는 예시**

```ts
function Component() {
  let state = 'hello';

  function handleButtonClick() {
    state = 'hi';
  }

  return (
    <>
      <h1>{state}</h1>
      <button onClick={handleButtonClick}>hi</button>
    </>
  );
}
```

- 버튼을 눌러도 화면은 그대로 hello임 → 변수만 바꾼 거라 리액트가 렌더를 하지 않음 (p.190\~192)
- 억지로 리렌더링을 일으켜도 마찬가지 → 함수가 **다시 호출**되면서 `state`가 다시 'hello'로 만들어짐

  | **시점** | **변수 `state`** | **화면** | **`Component` 호출 횟수** |
  | --- | --- | --- | --- |
  | 첫 화면 | hello | hello | 1번 |
  | 버튼 클릭 | **hi** | hello | 1번 |
  | 억지로 다시 렌더 | hello (새로 만들어진 변수) | hello | 2번 |

즉, 값을 **함수 밖**에 두고 다시 호출됐을 때 꺼내 와야 함 → 이걸 해 주는 게 `useState`임

이번에 주로 정리하고자 했던 내용은 결국

<b>"state 값은 컴포넌트 함수 밖에 저장돼 있어서 함수가 다시 호출돼도 남아 있다. useState는 그 값을 꺼내 주고, setState는 그 값을 바꾼다"</b>는 것

- 두 함수가 컴포넌트 밖에 있는 값을 계속 쓸 수 있는 건 클로저 덕분임 → 아래에서 직접 만들어보면서 확인함

### 앞서 우리가 학습한 것과 어떻게 연계를 하면 좋을까?

| useState의 내용 | 설명해주는 기존 개념 |
| --- | --- |
| 다시 호출하면 지역 변수는 새로 만들어짐 | **JS DD 23장 실행 컨텍스트** |
| 함수가 끝났는데도 그 안의 변수를 계속 기억함 | **JS DD 24장 클로저**, 1장 1.4 클로저 |
| state가 실제로 저장되는 곳 | **2장 2.2 파이버**의 `memoizedState` |
| 같은 값을 넣으면 다시 렌더하지 않음 | **1장 1.1** `Object.is` |

## useState를 직접 만들어보자

책의 코드 3.16 (p.193)은 렌더하는 부분이 생략돼 있어서 그대로는 안 돌아감 → 그 부분만 채워서 직접 돌려봄

```javascript
const MyReact = (function () {
  const states = [];   // 모든 state가 저장되는 곳 (컴포넌트 함수 바깥)
  let index = 0;       // 이번 렌더에서 몇 번째 useState인지

  function useState(initialState) {
    const currentIndex = index;            // 내 자리 번호
    if (!(currentIndex in states)) {
      states[currentIndex] = initialState; // 첫 렌더에만 초깃값 저장
    }

    function setState(value) {
      states[currentIndex] = value;        // 자기 자리 번호를 기억하고 있음
    }

    index++;                               // 다음 useState는 다음 자리
    return [states[currentIndex], setState];
  }

  function render(Component) {
    index = 0;                             // 렌더할 때마다 0번 자리부터 다시 셈
    return Component();
  }

  return { useState, render };
})();
```

```javascript
function Counter() {
  const [count, setCount] = MyReact.useState(0);
  const [name, setName] = MyReact.useState('kim');
  console.log('render:', count, name);

  return {
    increase: () => {
      setCount(count + 1);
      console.log('핸들러 안의 count:', count);
    },
    rename: () => setName('lee'),
  };
}

let ui = MyReact.render(Counter);  // render: 0 kim
ui.increase();                     // 핸들러 안의 count: 0
ui = MyReact.render(Counter);      // render: 1 kim
ui.rename();
ui = MyReact.render(Counter);      // render: 1 lee
```

자리로 보면 요런 느낌

```javascript
states   [ 0번 자리: count ][ 1번 자리: name ]     ← Counter 함수 밖에 있음
                 ↑                  ↑
           setCount가 기억      setName이 기억

1번째 렌더   Counter() → 0번에서 0, 1번에서 'kim'을 꺼냄
increase()   0번 자리에 1을 넣음
2번째 렌더   Counter() → 0번에서 1, 1번에서 'kim'을 꺼냄   ← 새로 호출했는데 1이 남아있음
```

### 그러면 어디가 클로저인 걸까?

세 군데임

|  | 누가 | 무엇을 기억하나 | 그래서 |
| --- | --- | --- | --- |
| ① | `useState` | `MyReact` 안의 `states`, `index` | `Counter`를 새로 호출해도 값이 남아있음 |
| ② | `setState` | 자기 자리 번호 `currentIndex` | `setName`은 1번 자리만 바꾸고 `count`는 안 건드림 |
| ③ | 핸들러 `increase` | 자기가 만들어진 렌더의 `count` | `setCount` 직후에도 옛 값이 찍힘 |

- ①, ②는 리액트 쪽 클로저이고 ③은 내가 짠 컴포넌트 쪽 클로저임
- `MyReact` 함수는 한 번 실행되고 끝났는데도 `useState`가 그 안의 변수를 계속 쓰고 있음 → 밖에서는 `states`를 직접 건드릴 수 없음

> 💡 **엥 setCount 했는데 왜 바로 안 바뀌지?**
>
> ```javascript
> increase: () => {
>   setCount(count + 1);
>   console.log(count); // 0
> }
> ```
>
> - `count`는 그 렌더에서 꺼내 온 **값**이지, 저장된 자리를 가리키는 게 아님
> - `setCount`는 저장된 자리의 값을 바꿀 뿐이고, 바뀐 값은 **다음 렌더**에서 꺼내 올 수 있음
>
> → 공식 문서는 이걸 "state는 스냅샷"이라고 설명함 → [State as a Snapshot](https://react.dev/learn/state-as-a-snapshot)

## 실제 리액트도 이렇게 생겼을까?

원리는 같고 수단이 다름. 책도 "흉내 낸 코드"라고 밝히고 있음 (p.193) `[책 밖, React 19.3 소스]`

|  | 직접 만든 코드 | 실제 리액트 |
| --- | --- | --- |
| 저장하는 곳 | `states` 배열 + `index` | 파이버의 `memoizedState`에서 시작하는 연결 리스트 |
| setter가 자리를 기억하는 방법 | 클로저로 `currentIndex`를 기억 | `bind`로 파이버와 큐를 묶어 둠 |
| setter가 하는 일 | 값을 바로 덮어씀 | 큐에 넣고 다시 렌더를 예약함 |

```javascript
// react-dom 19.3의 mountState (단순화)
dispatch = dispatchSetState.bind(null, currentlyRenderingFiber, queue);
return [hook.memoizedState, dispatch];
```

- 2장에서 본 Counter 파이버의 `memoizedState: 0`이 바로 이 자리였음
- state가 파이버에 있으니까 → 리마운트돼서 파이버가 새로 만들어지면 state도 초기화됨
- 배열이든 연결 리스트든 <b>"몇 번째로 호출된 훅인지"</b>로 자기 자리를 찾는 건 같음
- ③(핸들러가 그 렌더의 값을 기억하는 것)은 실제 리액트에서도 그대로 클로저임

> 💡 **만약 조건문 안에서 훅을 호출한다면?**
>
> ```javascript
> // first → 첫 렌더에는 true, 그다음 렌더부터는 false
> function Bad() {
>   let a = 'skip';
>   if (first) {
>     [a] = useState('A');   // 첫 렌더에만 호출됨
>   }
>   const [b] = useState('B');
>   console.log(a, b);
> }
> ```
>
> 직접 만든 코드로 돌려보면
>
> - 첫 렌더: `A B`
> - 둘째 렌더: `skip A` → `b`가 0번 자리를 읽어서 남의 값이 나옴
>
> 자리로 보면 요런 느낌
>
> ```javascript
> 저장된 값   [ 0번 자리: 'A' ][ 1번 자리: 'B' ]
>
> 첫 렌더 (first = true)
>   1번째 훅  useState('A') → 0번 자리에 'A' 저장
>   2번째 훅  useState('B') → 1번 자리에 'B' 저장
>   결과: A B
>
> 둘째 렌더 (first = false)
>   useState('A')는 건너뜀 → a는 'skip' 그대로
>   1번째 훅  useState('B') → 0번 자리에서 'A'를 꺼냄   ← 순서가 밀림. 이미 값이 있어서 초깃값 'B'는 무시됨
>   결과: skip A
> ```
>
> 실제 리액트는 이 경우 "Rendered fewer hooks than expected" 에러를 던짐
>
> → 훅을 항상 같은 순서로, 컴포넌트 최상단에서만 호출해야 하는 이유 (3.1.11 훅의 규칙, p.236\~238)

## 실무에서는 뭘 조심하면 될까?

위의 ①②③에서 그대로 나오는 것들만 모아봄 (결과는 React 19.3에서 직접 돌려본 것)

### 1. 이전 값으로 계산할 때는 함수를 넘기기

```ts
setCount(count + 1);
setCount(count + 1);            // 결과: 1 (둘 다 0 + 1)

setCount((prev) => prev + 1);
setCount((prev) => prev + 1);   // 결과: 2
```

- 함수를 넘기면 내가 기억하고 있는 옛 값(③)이 아니라 **리액트가 저장해 둔 최신 값**을 받아서 계산함 → [공식 문서](https://react.dev/reference/react/useState#updating-state-based-on-the-previous-state)

### 2. 타이머나 비동기 콜백 안의 state는 옛 값임

```ts
useEffect(() => {
  const id = setInterval(() => {
    setCount(count + 1);   // count는 계속 0 → 화면이 1에서 멈춤
  }, 1000);
  return () => clearInterval(id);
}, []);
```

- 콜백이 첫 렌더의 `count`(0)를 기억하고 있어서 매번 `0 + 1`을 넣음
- `setCount((prev) => prev + 1)`로 바꾸면 정상적으로 올라감
- 클릭한 뒤 `setTimeout` 안에서 읽는 state도 마찬가지로 클릭했을 때의 값임

### 3. 객체 · 배열은 새로 만들어서 넣기

```ts
list.push('b');
setList(list);             // 화면 안 바뀜 (렌더도 안 됨)

setList([...list, 'b']);   // 화면 바뀜
```

- 리액트는 지난 값과 새 값을 `Object.is`로 비교해서 같으면 건너뜀 → 같은 배열을 고쳐서 넣으면 "안 바뀌었다"고 판단함 → [공식 문서](https://react.dev/reference/react/useState#updating-objects-and-arrays-in-state)

### 4. 초깃값은 첫 렌더에만 쓰임

```ts
function Profile({ name }) {
  const [value, setValue] = useState(name);   // name이 바뀌어도 value는 그대로
}
```

- 직접 만든 코드에서도 초깃값은 자리가 비어 있을 때만 넣었음 → 둘째 렌더부터는 인수를 무시함
- props를 따라가야 하는 값이면 state로 두지 말고 그냥 계산하기
- 통째로 초기화하고 싶으면 `key`를 바꾸기 → `<Profile key={userId} />` → [공식 문서](https://react.dev/reference/react/useState#resetting-state-with-a-key)

### 5. 무거운 초깃값은 함수로 넘기기 (게으른 초기화, p.195\~196)

```ts
useState(readFromStorage());   // 렌더할 때마다 호출됨 (3번 렌더 → 3번)
useState(readFromStorage);     // 첫 렌더에만 호출됨 (3번 렌더 → 1번)
```

- 초깃값은 어차피 첫 렌더에만 쓰이는데(4번), 값을 직접 넘기면 계산은 매번 하게 됨
- 책 기준으로는 `localStorage` · `sessionStorage` 접근, `map` · `filter` · `find` 같은 배열 계산, 함수 호출이 필요한 초깃값일 때 씀
- 기준은 간단하게 → 초깃값 자리에 <b>함수 호출이나 <code>new</code></b>가 보이면 함수로 감싸고, `0` · `[]` · `props.name` 같은 리터럴이나 변수면 그냥 넘기면 됨 (감싸는 비용은 거의 없어서 애매하면 감싸도 손해 없음)

#### 그러면 "무거운 연산"은 어느 정도일까?

공식 문서는 **수천 개의 객체를 만들거나 순회할 때**, 또는 `console.time`으로 재서 **1ms 이상**일 때를 기준으로 봄 `[책 밖]` → [공식 문서](https://react.dev/reference/react/useMemo#how-to-tell-if-a-calculation-is-expensive)

내 맥북에서 Node로 한 번 계산하는 시간을 재보면 요런 느낌 (기기마다 다름)

| 초깃값 | 한 번 계산 |
| --- | --- |
| `0`, `''`, `[]`, `new Map()` | 0에 가까움 |
| 50개짜리 배열 만들기 | 0.001ms |
| localStorage에서 200개 읽어서 `JSON.parse` | 0.02ms |
| 10,000개 filter + map | 0.11ms |
| 10,000개 정렬 | 0.7ms |
| 400KB `JSON.parse` | 1.0ms |

한 번은 작아 보여도 **렌더마다 반복**되는 게 문제임. 정렬된 10,000개를 초깃값으로 둔 폼에 100글자를 입력해보면

|  | 계산 횟수 | 걸린 시간 |
| --- | --- | --- |
| `useState(build())` | 100번 | 77ms |
| `useState(build)` | 1번 | 7ms |

#### 언제 쓰면 될까?

```ts
// 1. 저장소에서 읽어 올 때
const [cart, setCart] = useState(() => JSON.parse(localStorage.getItem('cart') ?? '[]'));

// 2. 큰 배열을 가공해서 초깃값을 만들 때
const [rows, setRows] = useState(() => [...items].sort(byPrice));

// 3. 객체를 한 번만 만들어야 할 때
const [queryClient] = useState(() => new QueryClient());
```

- 3번은 TanStack Query의 SSR 문서에 나오는 패턴 → 속도보다는 렌더마다 새 인스턴스를 만들지 않는 게 목적임 → [SSR 가이드](https://tanstack.com/query/latest/docs/framework/react/guides/ssr)

#### 대안은 뭐가 있을까?

| 상황 | 방법 |
| --- | --- |
| props나 브라우저에 의존하지 않는 값 | 컴포넌트 밖 상수로 빼기 → `const INITIAL = build()` |
| props가 바뀌면 따라 바뀌어야 하는 값 | state로 두지 않고 `useMemo`나 그냥 계산 |
| 화면에 안 쓰는 인스턴스 | `useRef(null)`로 두고 `if (ref.current === null)`일 때만 만들기 |
| `useReducer`를 쓸 때 | 세 번째 인수로 초기화 함수 넘기기 (3.1.7) |
| 서버 렌더가 있는데 브라우저 값이 필요할 때 | `useEffect`에서 읽어서 넣기 |

- **헷갈림주의)** 게으른 초기화는 **처음 한 번만** 계산하고, `useMemo`는 **의존성이 바뀔 때마다** 다시 계산함 → props 배열을 2개에서 4개로 바꿔보니 state는 2에 머물고 `useMemo`는 4가 됨
- 게으른 초기화를 써도 **첫 렌더는 빨라지지 않음** → 한 번은 어차피 계산함

> 💡 **엥 함수로 감쌌는데 Next.js에서는 왜 에러가 나지?**
>
> ```ts
> const [v] = useState(() => localStorage.getItem('k'));
> // 서버 렌더: ReferenceError: localStorage is not defined
> ```
>
> - 초기화 함수는 "나중에" 실행되는 게 아니라 **첫 렌더 중에** 실행됨 → 서버에서 렌더할 때도 실행됨
> - 서버에는 `localStorage`가 없으니까 → `useEffect`에서 읽어서 넣어야 함 (대신 첫 화면은 기본값으로 그려지고 렌더가 한 번 더 일어남)
> - 같은 이유로 초기화 함수는 순수해야 함 → 그 안에서 요청이나 구독을 하면 안 됨 (StrictMode에서는 두 번 호출됨)

### 여기서 알아두면 좋을 것들

- 한 핸들러에서 `setState`를 여러 번 불러도 렌더는 한 번만 일어남 (배치) → 10장 자동 배치에서 다시 나옴
- 개발 모드의 StrictMode에서는 초기화 함수와 업데이트 함수가 **두 번씩** 호출됨 → 두 번 불려도 결과가 같도록 써야 함 `[책 밖]` → [공식 문서](https://react.dev/reference/react/useState#my-initializer-or-updater-function-runs-twice)
- 책 코드 3.16의 `global.states[index] || initialState`는 state가 `0`, `''`, `false`면 초깃값으로 되돌아감 → 원리만 보는 용도

<details>
<summary>나올 만한 질문</summary>

1. **state는 어디에 저장되나?**
   - 컴포넌트 함수 안이 아니라 그 자리의 파이버에 저장됨. 그래서 함수가 다시 호출돼도 남고, 리마운트되면 사라짐
2. **setState 직후에 찍으면 왜 옛 값인가?**
   - 변수 `count`는 그 렌더에서 꺼낸 값이라 안 바뀜. 새 값은 다음 렌더에서 꺼내 옴
3. **setCount(count + 1)을 세 번 부르면?**
   - 1만 늘어남. 세 번 다 같은 `count`로 계산해서임 → 함수를 넘기면 3이 늘어남
4. **왜 훅은 조건문 안에서 못 쓰나?**
   - 호출된 순서로 자기 자리를 찾기 때문임. 순서가 바뀌면 다른 훅의 값을 읽게 됨

</details>

---

# useEffect - "언제"가 아니라 "어떤 값과 함께"

- 3.1.2 useEffect (p.196\~207)에서 책이 내린 정의가 한 번에 와닿지 않아서 풀어서 정리해봄
- 정의가 무슨 뜻인지 → 예시로 보면 뭐가 달라지는지 → 흔한 설명 세 가지 고쳐 읽기 → 본문에 쓰는 것과의 차이 → 쓸 때 조심할 것 순서로 이해할 수 있음

## 책의 정의는 무슨 뜻일까?

> useEffect는 애플리케이션 내 컴포넌트의 여러 값들을 활용해 동기적으로 부수 효과를 만드는 메커니즘이다. 그리고 이 부수 효과가 '언제' 일어나는지보다 어떤 상태값과 함께 실행되는지 살펴보는 것이 중요하다.

`3.1.2 useEffect, p.197`

- 책은 이 문장 바로 앞에서 흔히 하는 설명 세 가지를 꺼낸 뒤 "어느 정도 옳지만 완전히 정확하지는 않다"고 함 → 이 문장이 그걸 고쳐 쓴 정의임
- "생명주기 메서드를 대체하기 위해 만들어진 훅도 아니다"라는 말도 같이 나옴

표현을 하나씩 풀어보면

| 책의 표현 | 뜻 |
| --- | --- |
| 컴포넌트의 여러 값들을 활용해 | 그 렌더의 props와 state를 써서 |
| 동기적으로 | 그 값에 **맞춰서** → 값이 바뀌면 부수 효과도 다시 맞춤 |
| 부수 효과를 만드는 | 화면 계산 말고 바깥에 영향을 주는 일을 함 (구독, 타이머, 서버 연결, `document.title`) |
| '언제'보다 '어떤 상태값과 함께' | "마운트 때 뭘 하지?"가 아니라 "이 일은 어떤 값에 맞춰져 있어야 하지?"를 먼저 생각하라는 것 |

이번에 주로 정리하고자 했던 내용은 결국

<b>"useEffect를 쓸 때는 '언제 실행되지?'가 아니라 '이 effect는 어떤 값에 맞춰져 있어야 하지?'를 먼저 물어야 한다"</b>는 것

> 💡 **엥 "동기적으로"면 렌더를 멈추고 실행한다는 뜻인가?**
>
> - 아님. `useEffect`는 렌더와 커밋이 끝난 뒤에 실행됨 (보통 화면이 그려진 뒤)
> - 여기서는 "차례대로 막고 실행한다(synchronous)"가 아니라 "값에 맞춘다(synchronize)"로 읽어야 앞뒤가 맞음
> - 공식 문서도 `useEffect`를 "컴포넌트를 외부 시스템과 동기화(synchronize)하는 훅"이라고 정의함 → [useEffect](https://react.dev/reference/react/useEffect)
>
> `[책 밖] 책에는 이 단어에 대한 설명이 따로 없어서, 공식 문서 정의에 맞춰 읽은 것`

## 예시로 보면

```ts
function ChatRoom({ roomId }) {
  useEffect(() => {
    const connection = createConnection(roomId);
    connection.connect();
    return () => connection.disconnect();
  }, [roomId]);

  return <h1>{roomId}</h1>;
}
```

"언제"로 생각하면

- 마운트될 때 연결하고 언마운트될 때 끊으면 되겠네 → 의존성 배열을 `[]`로 둠
- 그런데 `roomId`가 바뀌는 경우를 놓치게 됨

"어떤 값과 함께"로 생각하면

- 이 연결은 `roomId`에 맞춰져 있어야 함 → 의존성 배열에 `[roomId]`
- `roomId`가 바뀌면 → 이전 방 연결을 끊고(클린업) 새 방에 연결함

직접 돌려본 결과 (React 19.3)

|  | `[roomId]`일 때 | `[]`일 때 |
| --- | --- | --- |
| 마운트 (general) | general 연결 | general 연결 |
| roomId → travel | general 해제 → travel 연결 | 아무 일도 없음 → **화면은 travel인데 연결은 general** |
| 같은 roomId로 다시 렌더 | 아무 일도 없음 | 아무 일도 없음 |
| 언마운트 | travel 해제 | general 해제 |

- `[roomId]`일 때는 마운트 · 업데이트 · 언마운트를 따로 생각하지 않았는데도 세 경우가 다 처리됨
- 클래스였다면 `componentDidMount` · `componentDidUpdate` · `componentWillUnmount` 세 군데에 나눠 써야 했던 일임 → 값 기준으로 한 군데에 쓰는 게 useEffect
- 클린업이 언마운트 때만이 아니라 **값이 바뀔 때마다 이전 값으로** 실행되는 것도 여기서 보임 (p.199\~201)

## 그러면 흔히 하는 설명은 어디가 부정확할까?

| 흔한 설명 (p.196\~197) | 고쳐 읽기 |
| --- | --- |
| 의존성 배열의 값이 변경되면 콜백을 실행한다 | 값을 감시하는 게 아니라 **렌더할 때마다** 지난 렌더의 배열과 비교함 → 렌더가 없으면 비교도 없음 |
| 빈 배열을 넣으면 마운트될 때만 실행된다 | "마운트 때"가 아니라 <b>"맞출 값이 없다"</b>는 뜻 → effect 안에서 props나 state를 쓰는데 `[]`면 위 예시처럼 어긋남 |
| 클린업 함수는 언마운트될 때 실행된다 | **다음 effect가 실행되기 전에도** 실행되고, 이전 렌더의 값을 봄 |

하나씩 직접 돌려봄 (React 19.3)

### 1. "값이 변경되면 실행한다" → 렌더할 때 비교하는 것임

`useEffect`는 값이 바뀌는 순간을 알아채는 게 아니라, 컴포넌트 함수가 다시 실행될 때 `useEffect(...)`도 같이 다시 호출되니까 **그때 지난번 배열과 비교**하는 것임

→ 책이 "함수형 컴포넌트는 매번 함수를 실행해 렌더링을 수행한다"를 먼저 꺼낸 이유 (p.197)

| 일어난 일 | 이번에 넘어온 배열 | 파이버에 저장돼 있던 배열 | 콜백 |
| --- | --- | --- | --- |
| 첫 렌더 → `Component()` 호출 | `[0]` | 없음 | 실행 |
| `setCounter(1)` → 다시 호출 | `[1]` | `[0]` | 다르니까 실행 |
| 부모만 렌더 → 다시 호출 | `[1]` | `[1]` | 같으니까 건너뜀 |

- `[counter]`는 렌더마다 새로 만들어지는 배열이고, 리액트는 지난 렌더의 배열을 파이버에 저장해 뒀다가 비교함 → useState가 값을 자리에 저장해 두는 것과 같은 구조

여기서 따라 나오는 것들

```ts
const option = { size: 10 };          // 렌더할 때마다 새 객체
useEffect(() => { /* ... */ }, [option]);   // 렌더 3번 → 3번 실행
useEffect(() => { /* ... */ }, [size]);     // 렌더 3번 → 1번 실행
```

- 리액트가 값을 지켜보고 있는 게 아님 → 책 표현으로는 proxy · 데이터 바인딩 · 옵저버 같은 게 아니라 "렌더링할 때마다 의존성에 있는 값을 보는 평범한 함수" (p.197\~198)
- 비교는 지난 렌더의 배열과 `Object.is`로 하나씩 함 (p.201\~203, 1장 1.1) → 내용이 같아도 새로 만든 객체면 다르다고 봄
- 반대로 `ref.current`처럼 렌더를 일으키지 않는 값은 바꿔도 effect가 실행되지 않음 → 다음 렌더 때 비교해서 그제서야 실행됨

| 의존성 배열 | 실행되는 때 |
| --- | --- |
| 없음 | 렌더될 때마다 |
| `[]` | 첫 렌더 뒤 한 번 → 비교할 값이 없어서 |
| `[a, b]` | 첫 렌더 뒤, 그리고 `a`나 `b`가 바뀐 렌더 뒤 |

⇒ effect가 실행되려면 **렌더가 일어나고**, 그 렌더에서 **의존성이 달라져야** 함. "effect = 리렌더링"은 아님

### 2. "빈 배열이면 마운트될 때만 실행된다" → 맞출 값이 없다는 뜻임

```ts
const [count, setCount] = useState(0);

useEffect(() => {
  const id = setInterval(() => console.log(count), 1000);
  return () => clearInterval(id);
}, []);   // count를 7로 바꿔도 계속 0이 찍힘
```

- 실행 횟수만 보면 "한 번"이 맞음. 그런데 effect 안에서 쓰는 값이 **첫 렌더의 값**에 묶여버림 (useState 절의 실무 2번과 같은 현상)
- 책도 `[]`로 "마운트 때만 뭔가 하겠다"는 건 `componentDidMount`에 기반한 접근법이라 가급적 쓰지 말라고 함 (p.204)

> 💡 **엥 빈 배열인데 개발 모드에서는 왜 두 번 실행되지?**
>
> - StrictMode를 켜고 돌려보니 마운트 직후에 `effect → cleanup → effect` 순서로 찍힘
> - 클린업을 제대로 썼는지 확인하려고 리액트가 개발 모드에서만 일부러 한 번 더 실행하는 것 → 10장 엄격 모드에서 다시 나옴
>
> → "빈 배열 = 딱 한 번"이라고 믿고 짜면 안 되고, 두 번 실행돼도 괜찮게 클린업을 써야 함

### 3. "클린업은 언마운트될 때 실행된다" → 이전 값을 정리하는 함수임

```ts
useEffect(() => {
  console.log('effect', count);
  return () => console.log('cleanup', count);
}, [count]);

// count 0 → 1 :  cleanup 0 → effect 1
// 언마운트     :  cleanup 1
```

- 새 값(1)으로 렌더된 뒤에 실행되는데 찍히는 건 0임 → 클린업도 자기가 만들어진 렌더의 값을 기억하는 클로저 (useState 절의 ③)
- 그래서 이벤트 리스너를 등록했으면 클린업에서 지워야 함 → 안 지우면 값이 바뀔 때마다 핸들러가 계속 쌓임 (p.200\~201)
- 책도 "언마운트라기보다는 이전 상태를 청소해 주는 개념"으로 보는 게 옳다고 정리함

> 💡 **만약 클린업에서 리스너를 안 지운다면?**
>
> ```ts
> useEffect(() => {
>   function handleClick() {
>     console.log(count);
>   }
>   window.addEventListener('click', handleClick);
>
>   return () => window.removeEventListener('click', handleClick);   // 이 줄이 없다면?
> }, [count]);
> ```
>
> 화면을 한 번 클릭했을 때 찍히는 값 (React 19.3)
>
> | 클릭한 시점 | 클린업 없음 | 클린업 있음 |
> | --- | --- | --- |
> | count 0 | 0 | 0 |
> | count 1 | 0, 1 | 1 |
> | count 2 | 0, 1, 2 | 2 |
> | 언마운트 뒤 | 0, 1, 2 | 안 찍힘 |
>
> - `handleClick`은 렌더마다 새로 만들어지는 다른 함수라서, effect가 실행될 때마다 따로 등록됨
> - 리액트는 다음 effect를 실행하기 직전에 지난 클린업을 불러 줌 → 클린업은 자기 렌더의 `handleClick`을 기억하고 있어서 정확히 그걸 지움 (등록 0 → 삭제 0 → 등록 1 → 삭제 1 → …)

## 그냥 컴포넌트 안에 쓰는 것과는 뭐가 다를까?

의존성 배열이 없는 `useEffect`는 렌더할 때마다 실행됨 → 그러면 그냥 컴포넌트 안에 써도 되는 거 아닐까? 책은 두 가지가 다르다고 함 (3.1.2 "의존성 배열" 절)

```ts
function Component() {
  console.log('렌더링됨');      // 1. 본문에 직접 → 렌더 도중에 실행됨

  useEffect(() => {
    console.log('렌더링됨');    // 2. useEffect → 렌더가 끝난 뒤에 실행됨
  });
}
```

직접 돌려본 결과 (React 19.3)

|  | 서버 렌더 | 브라우저 (하이드레이션) |
| --- | --- | --- |
| 컴포넌트 본문 | 실행됨 | 다시 실행됨 |
| `useLayoutEffect`, `useEffect` | 실행 안 됨 | 실행됨 |

- `useEffect`는 클라이언트에서만 실행됨 → 안에서 `window`를 써도 됨 (본문에서 쓰면 서버에서 `ReferenceError: window is not defined`)
- 본문은 렌더 도중에 실행됨 → 서버에서도 실행되고, 무거우면 컴포넌트 반환이 늦어짐

즉, **부수 효과는 본문이 아니라 렌더가 끝난 뒤에 실행되는 곳에 둬야 함** → 책 표현으로는 "컴포넌트가 렌더링된 후에 어떠한 부수 효과를 일으키고 싶을 때 사용하는 훅"

### 그러면 부수 효과는 어디에 둬야 할까?

책은 본문과 `useEffect`만 비교하는데, 공식 문서는 이벤트 핸들러까지 넣어서 기준을 줌 `[책 밖]` → [공식 문서](https://react.dev/learn/synchronizing-with-effects)

| 이 코드가 실행돼야 하는 이유 | 둘 곳 |
| --- | --- |
| 화면에 그릴 값을 계산하려고 | 본문 (부수 효과 아님) |
| 사용자가 특정 버튼을 눌러서 | 이벤트 핸들러 |
| 컴포넌트가 화면에 보이기 때문에 | `useEffect` |

- 채팅 메시지 전송은 버튼을 눌러서 일어나는 일 → 이벤트 핸들러 / 채팅 서버 연결은 화면에 보이는 동안 유지돼야 하는 일 → `useEffect`
- 본문에 부수 효과를 쓰면 안 되는 건 서버 때문만이 아님 → StrictMode에서는 본문이 2번 실행됨 (렌더는 여러 번 불릴 수 있어서 본문은 계산만 해야 함)
- 아래 1번에서 책이 말하는 "부수 효과가 실행될 위치가 잘못됐을 가능성"도 이 표로 보면 됨 → 이벤트 핸들러나 부모로 옮길 수 있는지 먼저 보기

> 💡 **엥 그러면 typeof window로 확인하고 본문에서 쓰면 되는 거 아닌가?**
>
> ```ts
> function Where() {
>   const isBrowser = typeof window !== 'undefined';
>   return <p>{isBrowser ? '브라우저' : '서버'}</p>;
> }
> ```
>
> - 서버 에러는 안 나지만, 서버 HTML과 브라우저 첫 렌더가 달라져서 하이드레이션 에러가 남 → "Hydration failed because the server rendered text didn't match the client"
> - `useEffect`에서 state로 넣으면 에러 없음 → 대신 순서가 `렌더(서버 값) → effect → 렌더(브라우저 값)`이라 첫 화면은 기본값으로 보이고 한 번 더 렌더됨
> - 공식 문서도 이 패턴은 아껴 쓰라고 함 → 느린 네트워크에서는 초기 화면이 몇 초씩 보일 수 있어서, CSS로 해결되면 CSS로 → [공식 문서](https://react.dev/reference/react/useEffect#displaying-different-content-on-the-server-and-the-client)
>
> → useState 절 5번의 "함수로 감쌌는데 Next.js에서는 왜 에러가 나지?"와 같은 이유 (서버에서도 렌더되니까). 4장 서버 사이드 렌더링에서 다시 나옴

## useEffect를 쓸 때는 뭘 조심하면 될까?

책은 다섯 가지를 드는데 (p.204\~208), 실제 버그로 이어지는 두 가지를 먼저 봄

### 1. eslint-disable로 의존성을 숨기지 않기 (p.204\~205)

```ts
function Component({ log }) {
  useEffect(() => {
    logging(log);
  }, []); // eslint-disable-line react-hooks/exhaustive-deps
}
```

- `log`가 바뀌어도 effect는 다시 실행되지 않음 → effect의 흐름과 props의 흐름이 끊어짐 (위 2번과 같은 문제)
- 정말 `[]`가 필요하다고 느껴지면 → 이 부수 효과를 **여기서 실행하는 게 맞는지**부터 의심하기 → `log`를 넘겨주는 부모에서 실행하는 게 맞을 수도 있음
- 빈 배열이 아닐 때도 마찬가지 → 값은 쓰는데 그 값이 바뀌는 시점을 피하고 싶은 거라면, 메모이제이션으로 값이 바뀌는 걸 막거나 실행 위치를 다시 고민하기

### 2. async 함수를 바로 넘기지 않기 (p.207\~208)

```ts
useEffect(() => {
  let shouldIgnore = false;

  async function fetchData() {
    const result = await fetchUser(id);
    if (!shouldIgnore) {
      setData(result);
    }
  }
  fetchData();

  return () => {
    shouldIgnore = true;   // 다음 effect가 실행되기 전에, 이전 요청의 결과는 무시하게 함
  };
}, [id]);
```

- `useEffect(async () => { ... })`처럼 바로 넘기면 effect가 반환하는 게 클린업 함수가 아니라 Promise가 됨 → 리액트가 경고를 내고, 19.3에서는 언마운트할 때 `TypeError: destroy is not a function`이 났음
- effect 안에서 async 함수를 만들어서 호출하는 건 괜찮음
- `fetch`라면 `AbortController`로 이전 요청 자체를 취소하는 방법도 있음

> 💡 **만약 응답이 요청한 순서와 다르게 도착한다면?**
>
> id 1을 요청(느림)한 직후에 id 2를 요청(빠름)하도록 돌려보면
>
> | 클린업 | 화면 |
> | --- | --- |
> | 없음 | `id=2 data=user1` → 늦게 온 옛 응답이 덮어씀 |
> | `shouldIgnore = true` | `id=2 data=user2` |
>
> - 이걸 경쟁 상태(race condition)라고 함
> - 클린업이 "이전 값으로 걸어 둔 것을 정리한다"는 게 여기서도 그대로 쓰임

### 나머지 세 가지는 가볍게 (p.205\~207)

- 첫 번째 인수에 함수 이름 붙이기 → `useEffect(function logActiveUser() { ... }, [user.id])` → 무슨 일을 하는 effect인지 드러남
- 거대한 useEffect 만들지 않기 → 의존성이 적은 여러 개로 나누기
- 불필요한 외부 함수 만들지 않기 → effect 안에서만 쓰는 함수는 effect 안에 선언하기 → 의존성 배열과 `useCallback`이 줄어듦

### useEffect에서 알아두면 좋을 것들

- React 19.2부터 `useEffectEvent`가 생김 → effect 안에서 최신 props · state를 읽되, 그 값이 바뀌어도 effect를 다시 실행하지 않게 해 줌 `[책 밖]` → [공식 문서](https://react.dev/reference/react/useEffectEvent)
- 다만 공식 문서는 "의존성을 빼려고 쓰지 말 것"이라고 못박고 있음 → effect에서 일어나는 **이벤트 성격의 로직**(연결됐을 때 알림 띄우기 같은 것)에만 쓰라는 것

---

# 나머지 훅 - 꼼꼼히 읽을 다섯 군데

- 3.1.3부터 3.2까지 (p.208\~251) 중에서 꼼꼼히 읽을 곳만 책 내용 기준으로 추려봄
- 기억하는 훅(useMemo · useCallback) → 렌더 없이 보관하는 훅(useRef) → 주입하는 훅(useContext) → 실행 시점이 다른 훅(useLayoutEffect) → 공통 로직을 빼는 방법(3.2.3) 순서로 이해할 수 있음 → 나머지 절은 맨 끝에 가볍게 정리함

## 들어가기 전에,, 앞서 학습한 것과 어떻게 연계를 하면 좋을까?

| 이번에 읽을 내용 | 설명해주는 기존 개념 |
| --- | --- |
| useMemo · useCallback이 의존성 배열을 비교하는 방식 | **useEffect 절** → 렌더할 때 지난 배열과 `Object.is`로 비교 (같은 방식) |
| 렌더마다 새로 만들어지는 함수 | **useEffect 절**의 이벤트 리스너 `handleClick` |
| useRef가 값을 보관하는 곳 | **useState 절** → 컴포넌트 함수 밖(파이버)에 저장 |
| useContext 예제에서 트리 전체가 렌더되는 이유 | **2장 2.4** 부모가 렌더되면 하위 컴포넌트도 모두 렌더 |
| useLayoutEffect가 실행되는 순서 | **2장** 렌더 → 커밋 → 브라우저 반영 |

## useMemo와 useCallback은 뭐가 다를까? (p.208\~216)

```ts
// 코드 3.18 → 자식을 memo로 감쌌는데도 버튼 하나를 누르면 자식이 전부 렌더됨
const toggle1 = () => setStatus1(!status1);

// 코드 3.19 → status1이 바뀔 때만 함수가 다시 만들어짐
const toggle1 = useCallback(() => setStatus1(!status1), [status1]);
```

- `useMemo`는 **값**을, `useCallback`은 **함수**를 기억함 → 책은 둘의 차이가 기억하는 대상뿐이라고 정리함
- 의존성 배열이 그대로면 지난번에 기억해 둔 걸 돌려주고, 바뀌었으면 다시 만들어서 기억함
- 자식을 `memo`로 감쌌는데도 전부 렌더되는 이유 → `App`이 렌더될 때마다 `onChange`로 넘기는 함수가 새로 만들어지기 때문
- `useCallback`은 `useMemo`로 구현할 수 있음 (Preact 구현) → 함수를 기억할 때는 코드가 더 간단한 `useCallback`을 쓰라고 함
- `useMemo`로 컴포넌트도 감쌀 수 있지만, 그 용도로는 `React.memo`가 더 낫다고 함

> 💡 **엥 그러면 useCallback만 쓰면 리렌더링이 줄어드나?**
>
> 직접 돌려보니 둘 다 있어야 했음 (React 19.3) `[책 밖]`
>
> | `useCallback` | 자식에 `memo` | 부모가 리렌더될 때 자식 |
> | --- | --- | --- |
> | 없음 | 없음 | 렌더됨 |
> | 있음 | 없음 | 렌더됨 |
> | 없음 | 있음 | 렌더됨 |
> | 있음 | 있음 | 렌더 안 됨 |
>
> - 책 예제는 자식이 `memo`로 감싸져 있다는 전제가 깔려 있음
> - "함수를 재생성하지 않는다"도 정확히는 → 인수로 넘기는 함수는 렌더마다 만들어지고, 리액트가 지난번에 저장해 둔 함수를 대신 돌려주는 것

## useRef는 왜 컴포넌트 밖 변수로 대신할 수 없을까? (p.216\~219)

```ts
let value = 0;   // 컴포넌트 밖 변수

function Component() {
  const count = useRef(0);

  function handleClick() {
    count.current += 1;   // 값은 바뀌지만 렌더는 안 일어남
  }
}
```

- `useState`처럼 렌더가 일어나도 값이 유지됨. 다른 점은 두 가지 → `current`로 읽고 바꿈 / 바꿔도 **렌더가 일어나지 않음**
- 컴포넌트 밖 변수로 두면 → 컴포넌트가 렌더되지 않아도 값이 메모리에 있고, 컴포넌트가 여러 개여도 전부 같은 값을 봄
- `useRef`는 컴포넌트가 렌더될 때만 만들어지고 인스턴스마다 값을 따로 가짐 → 두 개를 띄워서 1씩 올려보니 ref는 각자 1, 밖 변수는 1 · 2가 됨 (React 19.3)
- 가장 흔한 용도는 DOM 접근 → 처음 값은 DOM이 아니라 `useRef()`에 넘긴 인수임
- 렌더 없이 값을 보관할 수 있어서 이전 값을 저장하는 `usePrevious()` 같은 훅에 씀

```javascript
// Preact의 useRef 구현 (코드 3.24, 단순화)
export function useRef(initialValue) {
  return useMemo(() => ({ current: initialValue }), []);
}
```

- 빈 배열이라 렌더마다 **같은 객체**가 나옴 → 객체 안의 값을 바꿔도 주소는 그대로라서 렌더와 무관하게 값을 보관할 수 있음

즉, **Preact 기준으로는 useCallback도 useRef도 useMemo로 만들 수 있음 → 셋 다 "렌더가 다시 일어나도 지난번에 만든 것을 그대로 돌려주는" 훅**

> 💡 **엥 그러면 실제 리액트는 ref를 어디에 두고, 왜 화면이 안 바뀌지?**
>
> 첫 렌더에 `{ current: 초깃값 }` 객체를 만들어서 파이버에 저장함 → 다음 렌더부터는 그 객체를 그대로 돌려줌
>
> |  | `useState` | `useRef` |
> | --- | --- | --- |
> | 값을 바꾸는 방법 | `setCount(1)` → 리액트가 렌더를 예약함 | `ref.current = 1` → 객체의 속성만 바뀌고 리액트는 모름 |
> | 화면 | 새 값으로 다시 그려짐 | 그대로 → 다른 이유로 렌더될 때 그제서야 새 값이 보임 |
> | 바꾼 값을 읽을 수 있는 때 | 다음 렌더 | 바로 |
>
> - DOM에 연결한 ref는 첫 렌더 중에는 `null`(초깃값) → 커밋 단계에서 DOM 노드가 들어감 → `useLayoutEffect`, `useEffect`부터 읽을 수 있음 → 언마운트되면 다시 `null`
>
> `[책 밖] React 19.3 소스와 직접 돌려본 결과`

### 그러면 "ref에 대해 설명해주세요"라고 하면 뭐라고 할까?

> ref는 화면을 그리는 데 쓰지 않는 값을 보관하는 객체예요. `useRef`를 호출하면 리액트가 `{ current: 초깃값 }` 객체를 만들어 컴포넌트 함수 밖에 저장해 두고, 렌더될 때마다 같은 객체를 돌려줘요. 그래서 함수가 다시 호출돼도 값이 남아 있어요.
>
> 여기까지는 state와 같은데, 화면에 반영되는지가 달라요. state는 `setState`로 바꾸면 리액트가 다시 렌더하지만, ref는 객체의 속성을 직접 바꾸는 거라 리액트가 바뀐 걸 몰라요. 그래서 화면에 보여줄 값은 state에, 타이머 id처럼 기억만 하면 되는 값이나 DOM 노드는 ref에 둬요.

- 짧게 답하면 → **"렌더가 다시 일어나도 유지되지만, 바꿔도 렌더를 일으키지 않는 값"** (앞부분은 지역 변수와의 차이, 뒷부분은 state와의 차이)
- **헷갈림주의)** "함수 밖에 있어서 다시 호출돼도 사라지지 않는 값"까지만 말하면 useState 설명과 똑같아짐 → **바꿔도 화면이 다시 그려지지 않는다**까지 말해야 함

화면에 `count.current`를 그려 놓고 돌려보면 (React 19.3)

| 일어난 일 | `count.current` | 화면 |
| --- | --- | --- |
| 첫 렌더 | 0 | 0 |
| `count.current = 5` | 5 | **0** |
| 다른 state가 바뀌어 다시 렌더 | 5 | 5 |

- 값은 바로 바뀌었는데 화면은 다음 렌더 때 따라옴 → 공식 문서도 렌더 중에는 `ref.current`를 읽거나 쓰지 말라고 함 `[책 밖]` → [공식 문서](https://react.dev/reference/react/useRef)

## useContext는 왜 상태 관리가 아닐까? (p.222\~)

- 콘텍스트는 상태를 관리하는 API가 아니라 **주입**하는 API임
- 상태 관리라면 ① 어떤 상태로 다른 상태를 만들 수 있어야 하고 ② 상태 변화를 최적화할 수 있어야 하는데 → 콘텍스트는 둘 다 못 함
- 예제에서 부모의 `text`가 바뀌면 `useContext`를 쓰는 손자만이 아니라 트리 전체가 렌더됨 → 2.4절의 "부모가 렌더되면 하위 컴포넌트는 모두 렌더" 그대로임
- 중간의 `ChildComponent`가 렌더되지 않게 하려면 `React.memo`를 써야 함 → `useContext` 자체는 렌더링 최적화에 도움이 안 됨
- `useContext`를 쓰는 컴포넌트는 `Provider`에 의존하게 돼서 재활용이 어려워짐 → 최대한 작은 컴포넌트에서 쓰고, 콘텍스트 범위도 필요한 곳에 좁게 잡기

> 💡 **엥 그러면 memo로 감싸면 콘텍스트 값이 바뀌어도 안 그려지나?**
>
> - 아님. `useContext`를 쓰는 컴포넌트는 `memo`로 감싸도 값이 바뀌면 다시 렌더됨 → `memo`가 막는 건 중간 컴포넌트뿐임
> - `Provider`의 `value`에 매번 새 객체를 넘기면, 무관한 state가 바뀔 때도 다시 렌더됨 → `useMemo`로 value를 고정하니 부모만 렌더됨
>
> `[책 밖] React 19.3에서 직접 돌려본 결과 → 5장 상태 관리에서 다시 나옴`

## useLayoutEffect는 useEffect와 언제가 다를까? (p.232\~234)

리액트가 DOM을 업데이트 → `useLayoutEffect` 실행 → 브라우저에 변경 사항 반영 → `useEffect` 실행

- 쓰는 방법은 `useEffect`와 같고, **DOM이 바뀐 뒤 브라우저 화면에 반영되기 전에** 실행됨
- 코드에서 `useEffect`를 먼저 선언해도 `useLayoutEffect`가 항상 먼저 실행됨
- 리액트는 `useLayoutEffect`가 끝날 때까지 기다렸다가 화면을 그림 → 작업이 무거우면 화면이 늦게 그려짐
- 그래서 화면에 반영되기 전에 꼭 해야 하는 작업에만 씀 → DOM 요소를 기반으로 한 애니메이션, 스크롤 위치 제어
- **헷갈림주의)** `useEffect`가 항상 화면 반영 뒤에 실행되는 건 아님 → 클릭 같은 상호작용으로 생긴 업데이트는 반영 전에 실행될 수 있음 `[책 밖]` → [공식 문서](https://react.dev/reference/react/useEffect#caveats)

## 사용자 정의 훅과 고차 컴포넌트 중 무엇을 써야 할까? (p.248\~251)

```ts
// 사용자 정의 훅 → 값만 줌. 어떻게 그릴지는 쓰는 쪽이 정함
const { loggedIn } = useLogin();

// 고차 컴포넌트 → 로그인을 안 했으면 다른 컴포넌트를 대신 그림
const Page = withLoginComponent(MyPage);
```

|  | 사용자 정의 훅 | 고차 컴포넌트 |
| --- | --- | --- |
| 언제 쓰나 | 리액트 훅만으로 공통 로직을 빼낼 수 있을 때 | 공통 로직이 렌더링 결과물까지 바꿔야 할 때 |
| 렌더링에 주는 영향 | 못 줌 → 값만 돌려주고 쓰는 쪽이 정함 | 줌 → 다른 컴포넌트를 대신 보여줄 수 있음 |
| 주의할 점 | 같은 분기를 쓰는 곳마다 반복해야 할 수 있음 | 직접 보기 전에는 뭘 하는지 알기 어렵고, 많아질수록 복잡해짐 |

⇒ **공통 로직이 렌더링 결과물까지 바꾸면 고차 컴포넌트, 아니면 사용자 정의 훅**

## 나머지는 가볍게

### useReducer (3.1.7)

```ts
const [state, dispatcher] = useReducer(reducer, initialState, init);
```

- `useState`의 심화 버전 → 복잡한 state를 미리 정의해 둔 `dispatcher`로만 바꿀 수 있게 제한함
- state를 바꾸는 방법은 컴포넌트 밖 `reducer`에 정의함 → state를 쓰는 로직과 관리하는 로직이 나뉨
- 세 번째 인수 `init`은 게으른 초기화 함수 (없어도 됨) → useState 절 5번과 같은 이점
- Preact의 `useState`는 `useReducer`로 구현돼 있고 반대로도 만들 수 있음 → 둘 다 결국 클로저로 값을 가둬서 관리함

### useImperativeHandle (3.1.8)

```ts
useImperativeHandle(ref, () => ({ alert: () => alert(props.value) }), [props.value]);

inputRef.current.alert();   // 부모에서 자식이 정의한 동작을 호출함
```

- 잘 안 쓰는 훅 → 부모에게서 넘겨받은 `ref`에 원하는 값이나 동작을 정의할 수 있음
- 원래 `ref`에는 `HTMLElement`만 들어가는데, 이 훅을 쓰면 부모가 자식이 정의한 값과 함수에도 접근할 수 있음
- `forwardRef`는 `ref`를 하위 컴포넌트로 넘길 때 이름을 `ref`로 통일해 주는 API → 다른 이름의 props로도 넘길 수 있지만 일관성을 위해 만들어짐
- **헷갈림주의)** 책의 "`ref`는 props로 쓸 수 없다"는 React 18 기준임 → 19.3에서는 `forwardRef` 없이 `function Input({ ref })`로 받아도 경고 없이 동작함 `[책 밖]`

### useDebugValue (3.1.10, p.234\~236)

- 개발할 때만 쓰는 훅 → 넣어 둔 값을 리액트 개발자 도구에서 볼 수 있음
- 사용자 정의 훅 **안에서만** 동작함 → 컴포넌트에서 바로 쓰면 동작하지 않음
- 두 번째 인수로 포매팅 함수를 넘기면 값이 바뀔 때만 호출됨

### 훅의 규칙 (3.1.11, p.236\~238)

- 최상위에서만 호출하기 → 반복문 · 조건문 · 중첩된 함수 안에서는 호출할 수 없음
- 함수형 컴포넌트와 사용자 정의 훅 안에서만 호출하기 → 일반 자바스크립트 함수에서는 쓸 수 없음
- 이유는 useState 절의 "만약 조건문 안에서 훅을 호출한다면?"에 정리해 둠 → 훅 정보가 파이버에 호출 순서대로 저장되기 때문
- 조건문이 필요하면 훅 안에서 처리하기

### 사용자 정의 훅 (3.2.1, p.239\~242)

- 서로 다른 컴포넌트에서 같은 로직을 공유할 때 씀 → 리액트에서만 쓸 수 있는 방식
- 이름은 반드시 `use`로 시작해야 함 → 안에서 리액트 훅을 쓰니까 훅의 규칙을 따라야 하고, ESLint의 `react-hooks/rules-of-hooks`도 이름을 보고 훅인지 판단함
- 예제 `useFetch` → `fetch`에 필요한 state 4개와 `useEffect`를 훅 안에 넣어서, 쓰는 쪽에서 같은 코드를 반복하지 않게 함

### 고차 컴포넌트 (3.2.2, p.242\~248)

- 컴포넌트를 인수로 받아서 컴포넌트를 반환하는 함수 → 고차 함수의 일종이라 리액트가 아니어도 쓸 수 있는 기법
- 가장 유명한 고차 컴포넌트는 `React.memo` → props가 이전과 같으면 렌더를 생략하고 기억해 둔 컴포넌트를 반환함
- 고차 함수는 함수를 인수로 받거나 결과로 반환하는 함수 → `map` · `forEach` · `reduce`가 대표적이고, `add(1)(2)`가 1을 기억하는 건 useState와 같은 클로저 원리
- 만들 때 주의할 점 세 가지 → 이름은 `with`로 시작하기 (관습) / 인수로 받은 컴포넌트의 기존 props를 임의로 바꾸지 않기 / 여러 겹으로 감싸면 복잡해지니 최소한으로 쓰기
