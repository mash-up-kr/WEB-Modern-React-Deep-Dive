# 03회차: 리액트 훅 깊게 살펴보기

## 0. 훅은 왜 나왔을까?

### 0-1. 배경: 클래스형 컴포넌트의 한계 (책 2.3)

훅이 나오기 전 함수형 컴포넌트는 props를 받아서 **화면만 그리는** 용도였다. 값을 기억하려면 클래스를 써야 했는데, 클래스에는 이런 문제가 있었다.

| | 클래스의 한계 | 훅이 개선한 것 |
| --- | --- | --- |
| **재사용** | 기능을 떼어내도 컴포넌트라서, 값을 받으려면 **감싸야** 한다 | 기능을 떼면 함수라서 **불러 쓰면** 된다 |
| **코드 위치** | 한 기능의 등록과 해제가 **서로 다른 메서드**에 흩어진다 | `useEffect` 하나에 **같이 모인다** |
| **`this`** | 다른 언어와 다르게 동작해서 헷갈린다 | `this` 없이 **변수를 그냥 쓴다** |

> 책은 이 밖에 컴포넌트가 커지기 쉽고, 번들 크기를 줄이기 어렵고, 핫 리로딩에 불리하다는 점도 든다.

창 너비를 알려주는 기능으로 비교해 보자.

**Before: 클래스**

```jsx
class PageA extends React.Component {
  state = { width: window.innerWidth } // ① 값

  handleResize = () => this.setState({ width: window.innerWidth })

  componentDidMount() {
    window.addEventListener('resize', this.handleResize) // ② 등록
  }

  componentWillUnmount() {
    window.removeEventListener('resize', this.handleResize) // ③ 해제
  }

  render() {
    return <p>{this.state.width}</p>
  }
}
```

`PageB`에서도 너비가 필요하다면? ①②③을 다시 쓰거나, 이 기능을 가진 컴포넌트로 감싸야 한다.

```jsx
// 기능이 늘어날수록 겹겹이 싸인다 → 래퍼 지옥(wrapper hell)
withLogin(withTheme(withWidth(PageB)))
```

**After: 훅**

```jsx
function useWidth() {
  const [width, setWidth] = useState(window.innerWidth) // ① 값

  useEffect(() => {
    const handleResize = () => setWidth(window.innerWidth)
    window.addEventListener('resize', handleResize) // ② 등록
    return () => window.removeEventListener('resize', handleResize) // ③ 해제
  }, [])

  return width
}

function PageA() {
  const width = useWidth()
  return <p>{width}</p>
}

function PageB() {
  const width = useWidth()
  return <p>{width > 768 ? 'PC' : '모바일'}</p>
}
```

등록과 해제를 하는 건 똑같다. 차이는 ①②③이 **함수 하나에 모여서 통째로 떼어낼 수 있다**는 것.

→ **감싸서 쓰던 걸 불러 쓰게 됐다.**

그래서 **React 16.8**에서 훅이 나왔다. 클래스에서만 되던 state, ref 같은 핵심 기능을 **함수에서도 쓸 수 있게** 한 것이다.

### 0-2. 함수로 바꾸면서 생긴 전제

> **함수형 컴포넌트는 렌더링할 때마다 함수 전체가 다시 실행된다.**

클래스는 인스턴스가 값을 들고 있지만, 함수는 실행이 끝나면 안의 변수가 사라진다. 그 사이에서 **값을 기억하게 해주는 게 훅**이다. 아래 원칙도 전부 여기서 나온다.

### 0-3. 세 가지 원칙

| 원칙 | 왜? | 그래서 |
| --- | --- | --- |
| **① 렌더링은 순수한 계산이다** | 함수는 언제든 여러 번 다시 실행될 수 있음 | 부수 효과는 `useEffect`나 이벤트 핸들러로 분리 |
| **② 의존성을 속이지 않는다** | 리액트는 의존성 배열만 보고 다시 실행할지 정함 | ESLint 경고를 끄지 말고 코드를 고침 |
| **③ 호출 순서를 지킨다** | 리액트는 훅을 이름이 아니라 순서로 구분함 | 훅은 항상 최상위에서 호출 |

### 0-4. 한눈에 보기

| 훅 | 한 줄 설명 | 바뀌면 리렌더링? | 책 |
| --- | --- | --- | --- |
| [`useState`](#1-usestate-책-311) | 상태를 정의하고 관리 | O | 3.1.1 |
| [`useEffect`](#2-useeffect-책-312) | 렌더링 이후 부수 효과 실행 | - | 3.1.2 |
| [`useMemo`](#3-usememo-책-313) | 계산 결과(**값**)를 기억 | - | 3.1.3 |
| [`useCallback`](#4-usecallback-책-314) | **함수**를 기억 | - | 3.1.4 |
| [`useRef`](#5-useref-책-315) | 렌더링과 무관한 값 저장, DOM 접근 | **X** | 3.1.5 |
| [`useContext`](#6-usecontext-책-316) | 상위에서 내려준 값을 props 없이 사용 | O | 3.1.6 |
| [`useReducer`](#7-usereducer-책-317) | 복잡한 상태를 정해진 시나리오로 관리 | O | 3.1.7 |
| [`useImperativeHandle`](#8-useimperativehandle-책-318) | 부모에게 넘길 ref의 내용을 정의 | - | 3.1.8 |
| [`useLayoutEffect`](#9-uselayouteffect-책-319) | 화면에 그려지기 **전에** 부수 효과 실행 | - | 3.1.9 |
| [`useDebugValue`](#10-usedebugvalue-책-3110) | 개발자 도구에 디버깅 정보 표시 | - | 3.1.10 |

---

## 1. `useState` (책 3.1.1)

**왜 나왔을까?**

값 바꾸고 화면도 따로 고치다 보면 꼭 하나씩 빼먹는다. 그래서 리액트는 "값만 바꿔, 화면은 내가 맞출게"라고 한다. 근데 함수는 한 번 실행되고 나면 값을 다 까먹는다. 그럼 누가 기억하지? **리액트가 대신 기억해 주는 것**, 그게 `useState`다. 대신 값을 바꿀 땐 `setState`로 꼭 알려줘야 한다. 말없이 바꾸면 리액트도 모른다.

**사용법**

```jsx
import { useState } from 'react'

const [state, setState] = useState(initialState)
```

- 인수로 **초깃값**을 넘긴다. 안 넘기면 `undefined`다.
- 배열을 반환한다. 첫 번째는 state 값, 두 번째는 그 값을 바꾸는 `setState` 함수다.

### 1-1. 그냥 변수 쓰면 안 되나?

**시도 1. 변수만 바꾸기**

```jsx
function Component() {
  let state = 'hello'

  function handleButtonClick() {
    state = 'hi'
  }

  return (
    <>
      <h1>{state}</h1>
      <button onClick={handleButtonClick}>hi</button>
    </>
  )
}
```

→ 안 바뀐다. 리렌더링을 일으키는 조건이 하나도 없다.

**시도 2. 렌더링까지 강제로 일으키기**

```jsx
function Component() {
  const [, triggerRender] = useState()

  let state = 'hello'

  function handleButtonClick() {
    state = 'hi'
    triggerRender()
  }

  return (
    <>
      <h1>{state}</h1>
      <button onClick={handleButtonClick}>hi</button>
    </>
  )
}
```

→ 그래도 안 바뀐다. 렌더링될 때마다 함수가 새로 실행되고, `state`는 매번 `'hello'`로 **다시 초기화**된다.

> 사실 `triggerRender()`는 `undefined`를 또 넣는 거라 리렌더링 자체를 건너뛴다. `triggerRender({})`처럼 다른 값을 넘기면 렌더링은 되지만, `state`가 초기화되니 결과는 같다.

결국 필요한 건 두 가지다.

1. 값이 바뀌면 **렌더링을 일으킬 것**
2. 함수가 다시 실행돼도 **값이 유지될 것**

### 1-2. 그럼 값은 어떻게 유지될까? 클로저

`useState`를 직접 흉내 내보면 알 수 있다.

**1단계. 단순하게 만들기 → 실패**

```js
function useState(initialValue) {
  let internalState = initialValue

  function setState(newValue) {
    internalState = newValue
  }

  return [internalState, setState]
}

const [value, setValue] = useState(0)
setValue(1)
console.log(value) // 0
```

`value`는 구조 분해 할당으로 **이미 꺼내 놓은 값**이라, 안쪽 `internalState`가 바뀌어도 그대로다.

**2단계. `state`를 함수로 바꾸기 → 1이 나온다**

```js
function useState(initialValue) {
  let internalState = initialValue

  function state() {
    return internalState
  }

  function setState(newValue) {
    internalState = newValue
  }

  return [state, setState]
}

const [value, setValue] = useState(0)
setValue(1)
console.log(value()) // 1
```

부를 때마다 지금 값을 다시 읽으니 1이 나온다. 근데 우리가 쓰는 건 `value()`가 아니라 `value`다.

**3단계. 값은 바깥에 두고, 클로저로 자리 기억하기 → 실제 `useState`와 비슷해진다**

`value`를 그대로 쓰려면 컴포넌트를 다시 실행해서 새 값을 받아야 한다. 그러려면 값이 함수 바깥에 남아 있어야 한다. `setState`는 **클로저** 덕분에 `useState` 실행이 끝난 뒤에도 자기 값의 자리를 기억한다.

<details>
<summary>[코드 3.16] <code>useState</code> 작동 방식을 흉내 낸 코드 펼치기</summary>

**[코드 3.16] `useState` 작동 방식을 흉내 낸 코드**

```js
const MyReact = (function () {
  const global = {}
  let index = 0

  function useState(initialState) {
    if (!global.states) {
      // 애플리케이션 전체의 states 배열을 초기화한다.
      // 최초 접근이라면 빈 배열로 초기화한다.
      global.states = []
    }

    // states 정보를 조회해서 현재 상태값이 있는지 확인하고,
    // 없다면 초깃값으로 설정한다.
    const currentState = global.states[index] || initialState
    // states의 값을 위에서 조회한 현재 값으로 업데이트한다.
    global.states[index] = currentState

    // 즉시 실행 함수로 setter를 만든다.
    const setState = (function () {
      // 현재 index를 클로저로 가둬놔서 이후에도 계속해서 동일한 index에
      // 접근할 수 있도록 한다.
      let currentIndex = index
      return function (value) {
        global.states[currentIndex] = value
        // 컴포넌트를 렌더링한다. 실제로 렌더링하는 코드는 생략했다.
      }
    })()

    // useState를 쓸 때마다 index를 하나씩 추가한다.
    // 즉, 하나의 state마다 index가 할당돼 있다.
    index = index + 1

    return [currentState, setState]
  }

  return { useState }
})()
```

</details>

여기서 볼 건 두 가지다.

- 값은 컴포넌트 함수 **바깥**(`global.states`)에 있다. 그래서 함수가 다시 실행돼도 남아 있다.
- 어떤 state인지는 이름이 아니라 **호출 순서(`index`)** 로 구분한다. 뒤에 나올 [훅의 규칙](#11-훅의-규칙-책-3111)이 있는 이유다.

> **실제 리액트는?** 전역 배열이 아니라 **파이버의 `memoizedState`** 에 훅 객체를 **연결 리스트**로 저장한다. 그래도 값이 함수 바깥에 있고, 순서로 구분한다는 핵심은 같다.

### 1-3. 게으른 초기화 (lazy initialization)

`useState`에 값 대신 **함수**를 넘기는 방식이다.

```js
// 일반적인 useState 사용: 바로 값을 집어넣는다.
const [count, setCount] = useState(
  Number.parseInt(window.localStorage.getItem(cacheKey)),
)

// 게으른 초기화: 함수를 실행해 값을 반환한다.
const [count, setCount] = useState(() =>
  Number.parseInt(window.localStorage.getItem(cacheKey)),
)
```

| | 최초 렌더링 | 리렌더링 |
| --- | --- | --- |
| 값을 바로 넘김 | 계산함 | **매번 계산하고 결과는 버림** |
| 함수를 넘김 | 계산함 | 실행하지 않음 |

**초깃값 계산이 무거울 때** 쓰면 된다.

- `localStorage`, `sessionStorage` 접근
- `map`, `filter`, `find` 같은 배열 접근
- 초깃값 계산을 위해 함수 호출이 필요할 때

### 1-4. 헷갈리기 쉬운 부분

- `setState`를 불러도 **지금 실행 중인 코드의 state는 안 바뀐다.** 다음 렌더링부터 새 값이다.
- 객체는 안의 값을 직접 바꾸지 말고 **새 객체**를 넘긴다. `setUser({ ...user, name: '경일' })`
- 한 이벤트 안의 `setState` 여러 개는 **모아서 한 번에** 처리된다(배칭). 이전 값에 이어서 계산하려면 `setCount((prev) => prev + 1)`처럼 쓴다.

---

## 2. `useEffect` (책 3.1.2)

**왜 나왔을까?**

컴포넌트 함수는 리렌더링될 때마다 통째로 다시 실행된다. 화면 계산만 하면 괜찮은데, 여기에 타이머를 넣으면? 실행될 때마다 타이머가 하나씩 늘어난다. 그래서 **화면 그리는 일과 바깥일을 따로 떼어놓은 것**, 그게 `useEffect`다. 쓸 때는 "언제 실행되지?"보다 **"어떤 값이 바뀌면 다시 해야 하지?"** 를 떠올리면 된다. 그 값을 의존성 배열에 적는다.

### 2-1. 흔한 설명은 절반만 맞다

보통 `useEffect`를 이렇게 설명한다. 틀린 건 아닌데 정확하지도 않다.

- 의존성 배열의 값이 변경되면 콜백을 실행한다.
- 빈 배열을 넣으면 마운트될 때만 실행된다.
- 클린업 함수는 언마운트될 때 실행된다.

> 책의 정의: 컴포넌트의 여러 값들을 활용해 동기적으로 부수 효과를 만드는 메커니즘. '언제' 일어나는지보다 **어떤 상태값과 함께 실행되는지**가 중요하다.

생명주기 메서드를 대체하려고 만든 훅이 아니다.

공식 문서는 **컴포넌트를 외부 시스템과 동기화하는 훅**이라고 설명한다. 타이머, 이벤트 구독, 네트워크처럼 리액트가 관리하지 않는 것들이다. 동기화할 외부 시스템이 없다면? 애초에 effect가 필요 없을 가능성이 크다.

### 2-2. 의존성이 바뀐 걸 어떻게 알까?

```jsx
function Component() {
  const counter = 1

  useEffect(() => {
    console.log(counter) // 1, 2, 3, 4....
  })

  return (
    <>
      <h1>{counter}</h1>
      <button onClick={handleClick}>+</button>
    </>
  )
}
```

- 함수형 컴포넌트는 **렌더링마다 고유의 state와 props**를 가진다. 위 코드는 `counter`가 1인 렌더링의 모습이다.
- `useEffect`는 proxy나 옵저버로 값을 **감시하는 게 아니다.**
- 렌더링할 때마다 의존성을 보고, 이전과 다른 게 하나라도 있으면 실행하는 **평범한 함수**다.

### 2-3. 의존성 배열 세 가지

| 형태 | 실행 시점 |
| --- | --- |
| `useEffect(fn, [a, b])` | 최초 렌더링 직후 + `a`나 `b`가 바뀐 렌더링 이후 |
| `useEffect(fn, [])` | 최초 렌더링 직후에만 |
| `useEffect(fn)` | 렌더링될 때마다 |

**그럼 의존성 배열이 없으면 `useEffect` 없이 쓰는 거랑 같은 거 아닌가?**

```jsx
// 1
function Component() {
  console.log('렌더링됨')
}

// 2
function Component() {
  useEffect(() => {
    console.log('렌더링됨')
  })
}
```

| | 1. 직접 실행 | 2. `useEffect` |
| --- | --- | --- |
| 실행 시점 | 렌더링 **도중** | 렌더링 완료 **이후** |
| 서버 사이드 렌더링 | 서버에서도 실행 | **클라이언트에서만** 실행 (`window` 접근 가능) |
| 무거운 작업이면 | 컴포넌트 반환을 지연시킴 | 렌더링 자체는 막지 않음 |

### 2-4. 클린업 함수는 "이전 값"을 청소한다

컴포넌트가 사라져도 **바깥에 켜둔 건 저절로 꺼지지 않는다.** 물을 틀어놓고 집을 나온 것과 같다. 클린업은 나가면서 수도꼭지를 잠그는 일이다.

**클린업을 안 하면?**

```jsx
function ChatRoom({ roomId }) {
  useEffect(() => {
    // X: 켜기만 하고 끄지 않는다
    setInterval(() => console.log(`${roomId} 방 새 메시지 확인`), 1000)
  }, [roomId])

  // ...
}
```

용훈 방에서 보경 방으로 옮긴 뒤, 채팅 화면을 닫으면 1초마다 이렇게 찍힌다.

| | 클린업 없음 | 클린업 있음 |
| --- | --- | --- |
| 용훈 방 | 용훈 방 확인 | 용훈 방 확인 |
| 보경 방으로 이동 | **용훈 방 확인**, 보경 방 확인 | 보경 방 확인 |
| 채팅 화면 닫음 | **용훈 방 확인, 보경 방 확인** | 없음 |

방을 옮길 때마다 타이머가 하나씩 늘고, 화면을 닫아도 계속 돈다. 켠 코드 바로 아래에 끄는 코드를 적으면 해결된다.

```jsx
useEffect(() => {
  const id = setInterval(() => console.log(`${roomId} 방 새 메시지 확인`), 1000)

  return () => clearInterval(id) // O: 클린업
}, [roomId])
```

**꼭 해야 하는 경우**

| 켠 것 | 끄는 법 | 안 끄면 |
| --- | --- | --- |
| 타이머 `setInterval` | `clearInterval` | 타이머가 계속 쌓인다 |
| 이벤트 `addEventListener` | `removeEventListener` | 한 번 클릭했는데 여러 번 실행된다 |
| 채팅, 웹소켓 연결 | `disconnect`, `close` | 나간 방의 메시지가 온다 |
| 서버 요청 `fetch` | `abort` 또는 결과 무시 | 늦게 온 옛날 응답이 화면을 덮어쓴다 |

→ **그냥 두면 계속 돌아가거나, 뒤늦게 뭔가 일어나는 일**이면 클린업을 쓴다.

**클린업은 언제, 어떤 값으로 실행될까?**

`counter`를 출력하는 클릭 이벤트를 effect에서 등록하고 클린업에서 지우는 예제다. 의존성은 `[counter]`.

<details>
<summary>클릭 이벤트를 등록하고 지우는 예제 펼치기</summary>

```jsx
export default function App() {
  const [counter, setCounter] = useState(0)

  function handleClick() {
    setCounter((prev) => prev + 1)
  }

  useEffect(() => {
    function addMouseEvent() {
      console.log(counter)
    }

    window.addEventListener('click', addMouseEvent)

    // 클린업 함수
    return () => {
      console.log('클린업 함수 실행!', counter)
      window.removeEventListener('click', addMouseEvent)
    }
  }, [counter])

  return (
    <>
      <h1>{counter}</h1>
      <button onClick={handleClick}>+</button>
    </>
  )
}
```

</details>

버튼을 누를 때마다 이렇게 찍힌다.

```
클린업 함수 실행! 0
1

클린업 함수 실행! 1
2

클린업 함수 실행! 2
3
```

클린업은 **새로운 값으로 렌더링된 뒤에** 실행되지만, 읽는 값은 **함수가 만들어질 때의 이전 값**이다.

![렌더링, 클린업, effect의 실행 순서](./images/effect-cleanup.svg)

→ 이벤트를 추가하기 전에 이전 핸들러를 지우니, 핸들러가 무한히 쌓이지 않는다.

언마운트라기보다 **이전 상태를 청소해 주는 개념**으로 보는 게 맞다.

> 컴포넌트가 화면에서 **제거될 때도** 한 번 더 실행된다. 개발 모드의 Strict Mode에서는 클린업이 잘 됐는지 보려고 처음에 `실행 → 클린업 → 실행`을 한다.

### 2-5. 비교는 어떻게 할까?

의존성 배열의 **이전 값과 현재 값을 얕은 비교**한다. 각 항목을 `Object.is`로 비교하기 때문에, 객체나 함수를 컴포넌트 안에서 매번 새로 만들어 넣으면 **내용이 같아도 다르다고** 본다.

<details>
<summary><code>useEffect</code>를 흉내 낸 코드 펼치기</summary>

```js
function useEffect(callback, dependencies) {
  const hooks = global.hooks

  // 이전 훅 정보가 있는지 확인한다.
  let previousDependencies = hooks[index]

  // 이전 값이 있다면 얕은 비교로 변경이 일어났는지 확인한다.
  // 이전 값이 없다면 최초 실행이므로 변경이 일어난 것으로 간주한다.
  let isDependenciesChanged = previousDependencies
    ? dependencies.some(
        (value, idx) => !Object.is(value, previousDependencies[idx]),
      )
    : true

  // 변경이 일어났다면 첫 번째 인수인 콜백 함수를 실행한다.
  if (isDependenciesChanged) {
    callback()
  }

  // 현재 의존성을 훅에 다시 저장한다.
  hooks[index] = dependencies

  // 다음 훅이 일어날 때를 대비하기 위해 index를 추가한다.
  index++
}
```

> 비교 원리만 보여주는 코드다. 실제로는 콜백을 렌더링 중에 바로 부르지 않고, 커밋 이후에 실행한다. 클린업 처리도 빠져 있다.

</details>

### 2-6. 사용할 때 주의할 점

#### ① `eslint-disable-line react-hooks/exhaustive-deps` 주석은 최대한 자제하라

```jsx
function Component({ log }) {
  useEffect(() => {
    logging(log)
  }, []) // eslint-disable-line react-hooks/exhaustive-deps
}
```

- `log`가 아무리 바뀌어도 부수 효과는 실행되지 않는다. effect와 `props.log`의 흐름이 어긋난다.
- 차라리 `log`를 넘겨주는 **부모 컴포넌트**에서 하는 게 맞을 수도 있다.
- `[]`를 쓰기 전에 **정말 상태와 별개로 작동해야 하는지** 다시 생각해 본다.

> 최신 값을 **읽기만 하고** 그 값 때문에 다시 실행되지는 않아야 한다면? React 19.2의 `useEffectEvent`를 쓴다. 단, 의존성을 숨기는 용도로 쓰면 안 된다.

#### ② 첫 번째 인수에 함수명을 부여하라

```jsx
useEffect(
  function logActiveUser() {
    logging(user.id)
  },
  [user.id],
)
```

effect가 많아지면 뭘 하는 코드인지 파악하기 어렵다. 이름을 붙이면 **목적이 드러나고 책임도 좁아진다.**

#### ③ 거대한 `useEffect`를 만들지 마라

- 의존성이 많아지면 **언제 실행되는지 알 수 없게** 된다.
- 커질 것 같으면 의존성이 적은 **여러 개의 `useEffect`로 나눈다.**

#### ④ 불필요한 외부 함수를 만들지 마라

effect에서만 쓰는 함수는 **안으로 옮기는 게** 낫다. 의존성도 줄고 `useCallback`도 필요 없어진다.

```jsx
function Component({ id }) {
  const [info, setInfo] = useState(null)

  useEffect(() => {
    const controller = new AbortController()

    ;(async () => {
      const result = await fetchInfo(id, { signal: controller.signal })
      setInfo(await result.json())
    })()

    return () => controller.abort()
  }, [id])

  return <div>{/* 렌더링 */}</div>
}
```

> `abort()`로 취소하면 `fetch`가 `AbortError`로 **거부(reject)** 된다. 실제로 쓸 때는 `try...catch`가 필요하다.

### 2-7. 콜백에 비동기 함수를 바로 넣으면 왜 안 될까?

```jsx
// 이렇게 쓰면 안 된다
useEffect(async () => {
  const response = await fetch('http://some.data.com')
  const result = await response.json()
  setData(result)
}, [])
```

**경쟁 상태(race condition)** 가 생길 수 있어서다.

```
이전 state 기반 요청 ──────────────────── 10초 ──▶ 응답 (나중에 도착해서 화면을 덮어씀 ❌)
바뀐 state 기반 요청 ── 1초 ──▶ 응답
```

비동기 함수를 **안에서 선언하고 실행하는 건 괜찮다.** 대신 클린업에서 이전 요청을 처리해야 한다.

```jsx
useEffect(() => {
  let shouldIgnore = false

  async function fetchData() {
    const response = await fetch('http://some.data.com')
    const result = await response.json()
    if (!shouldIgnore) {
      setData(result)
    }
  }

  fetchData()

  return () => {
    // setData 실행을 막는 것뿐만 아니라
    // AbortController로 직전 요청 자체를 취소하는 것도 좋은 방법이다.
    shouldIgnore = true
  }
}, [])
```

> 이유가 하나 더 있다. `async` 함수는 항상 **Promise를 반환**하는데, `useEffect`의 콜백은 **클린업 함수만** 반환할 수 있다. 그리고 안으로 옮기기만 해서는 경쟁 상태가 안 풀린다. 진짜로 막아주는 건 `shouldIgnore` 같은 **클린업 처리**다.

---

## 3. `useMemo` (책 3.1.3)

> **왜 나왔을까?** 함수가 다시 실행되면 비싼 계산도 매번 다시 한다.
>
> **원칙** **최적화일 뿐**이다. 빼도 똑같이 동작해야 한다.

비용이 큰 연산의 결과를 저장해 두고, 저장된 값을 반환하는 훅이다.

```js
import { useMemo } from 'react'

const memoizedValue = useMemo(() => expensiveComputation(a, b), [a, b])
```

- 첫 번째 인수는 **값을 반환하는 생성 함수**, 두 번째는 **의존성 배열**.
- 의존성이 그대로면 다시 계산하지 않고 **기억해 둔 값**을 반환한다.
- 의존성이 바뀌면 다시 계산하고, 그 값을 새로 기억한다.

**[코드 3.17] 컴포넌트도 메모이제이션할 수 있다**

```jsx
// 컴포넌트의 props를 기준으로 컴포넌트 자체를 메모이제이션했다.
const MemoizedComponent = useMemo(
  () => <ExpensiveComponent value={value} />,
  [value],
)
```

<details>
<summary>[코드 3.17] 전체 예제 펼치기</summary>

```jsx
function ExpensiveComponent({ value }) {
  useEffect(() => {
    console.log('rendering!')
  })
  return <span>{value + 1000}</span>
}

function App() {
  const [value, setValue] = useState(10)
  const [, triggerRendering] = useState(false)

  // 컴포넌트의 props를 기준으로 컴포넌트 자체를 메모이제이션했다.
  const MemoizedComponent = useMemo(
    () => <ExpensiveComponent value={value} />,
    [value],
  )

  function handleChange(e) {
    setValue(Number(e.target.value))
  }

  function handleClick() {
    triggerRendering((prev) => !prev)
  }

  return (
    <>
      <input value={value} onChange={handleChange} />
      <button onClick={handleClick}>렌더링 발생!</button>
      {MemoizedComponent}
    </>
  )
}
```

</details>

`value`가 그대로면 다른 이유로 렌더링이 일어나도 `MemoizedComponent`는 리렌더링되지 않는다. 다만 컴포넌트를 감쌀 거면 **`React.memo`가 더 낫다.**

> **"비싼 연산"은 어느 정도일까?** 공식 문서 기준으로 객체 수천 개를 만들거나 순회하는 게 아니면 보통 비싸지 않다. `console.time`으로 재보고 `1ms` 이상 나오면 그때 고려하면 된다.

---

## 4. `useCallback` (책 3.1.4)

> **왜 나왔을까?** 함수도 매번 새로 만들어져서, 내용이 같아도 자식에게는 "바뀐 props"로 보인다.
>
> **원칙** **참조를 유지해야 할 이유가 있을 때만** 쓴다.

`useMemo`가 값을 기억한다면, `useCallback`은 **콜백 자체**를 기억한다.

### 4-1. `memo`를 썼는데 왜 전부 리렌더링될까?

`memo`로 감싼 `ChildComponent` 두 개에 `name`, `value`, `onChange`를 각각 넘기는 예제다.

<details>
<summary>[코드 3.18] 전체 예제 펼치기</summary>

```jsx
const ChildComponent = memo(({ name, value, onChange }) => {
  // 렌더링이 수행되는지 확인하기 위해 넣었다.
  useEffect(() => {
    console.log('rendering!', name)
  })

  return (
    <>
      <h1>
        {name} {value ? '켜짐' : '꺼짐'}
      </h1>
      <button onClick={onChange}>toggle</button>
    </>
  )
})

function App() {
  const [status1, setStatus1] = useState(false)
  const [status2, setStatus2] = useState(false)

  const toggle1 = () => {
    setStatus1(!status1)
  }

  const toggle2 = () => {
    setStatus2(!status2)
  }

  return (
    <>
      <ChildComponent name="1" value={status1} onChange={toggle1} />
      <ChildComponent name="2" value={status2} onChange={toggle2} />
    </>
  )
}
```

</details>

1번 버튼만 눌러도 1번과 2번이 **모두** 렌더링된다.

1. `status1`이 바뀌어 `App`이 리렌더링된다.
2. `toggle1`, `toggle2`가 **둘 다 새로 만들어진다.**
3. 2번의 `onChange`도 이전과 다른 함수가 돼서, `memo`가 "props가 바뀌었다"고 본다.

### 4-2. `useCallback`으로 해결

**[코드 3.19]**

```jsx
const toggle1 = useCallback(
  function toggle1() {
    setStatus1(!status1)
  },
  [status1],
)

const toggle2 = useCallback(
  function toggle2() {
    setStatus2(!status2)
  },
  [status2],
)
```

이제 1번을 누르면 `toggle1`만 재생성되고, **1번만** 렌더링된다.

> 기명 함수를 넘긴 건 크롬 메모리 탭에서 디버깅하기 쉽게 하려는 것이다. 익명 함수는 이름이 없어서 추적하기 어렵다.

`useCallback`은 리렌더링을 막는 훅이 아니라 **함수의 참조를 유지하는 훅**이다. 자식이 `memo`로 감싸져 있거나, 그 함수가 다른 훅의 의존성일 때만 효과가 있다.

### 4-3. `useMemo`와의 차이

기억하는 대상이 **값이냐 함수냐**, 그 차이뿐이다. `useCallback`은 `useMemo`로도 만들 수 있다.

<details>
<summary><code>useMemo</code>로 구현한 <code>useCallback</code> 펼치기</summary>

```js
// [코드 3.20] Preact에서의 useCallback 구현
export function useCallback(callback, args) {
  currentHook = 8
  return useMemo(() => callback, args)
}
```

```js
// 아래 두 함수의 작동은 동일하다.
const handleClick1 = useCallback(() => {
  setCounter((prev) => prev + 1)
}, [])

const handleClick2 = useMemo(() => {
  return () => setCounter((prev) => prev + 1)
}, [])
```

</details>

다만 `useMemo`로 하면 함수를 반환하는 함수를 써야 해서 헷갈린다. 함수에는 그냥 `useCallback`을 쓰자.

> **React Compiler** 1.0이 2025년 10월에 나왔다. 빌드할 때 **자동으로 메모이제이션**해줘서 `useMemo`, `useCallback`, `memo`를 직접 쓸 일이 줄어든다.

---

## 5. `useRef` (책 3.1.5)

> **왜 나왔을까?** 기억은 해야 하는데 화면과는 상관없는 값이 있다. DOM에 직접 접근해야 할 때도 있다.
>
> **원칙** **화면에 보일 값은 state, 아닌 값은 ref.**

`useState`처럼 렌더링이 일어나도 유지되는 값을 저장한다. 차이는 이렇다.

| | `useState` | `useRef` |
| --- | --- | --- |
| 값 접근 | `state` | `ref.current` |
| 값 변경 | `setState(값)` | `ref.current = 값` |
| 바뀌면 렌더링 | **발생** | **발생하지 않음** |

```jsx
// [코드 3.21]
function RefComponent() {
  const count = useRef(0)

  function handleClick() {
    count.current += 1
  }

  // 버튼을 아무리 눌러도 변경된 count 값이 렌더링되지 않는다.
  return <button onClick={handleClick}>{count.current}</button>
}
```

### 5-1. 그냥 컴포넌트 밖에 변수를 두면 안 되나?

```jsx
let value = 0

function Component() {
  function handleClick() {
    value += 1
  }
  // ...
}
```

두 가지 문제가 있다.

1. 컴포넌트가 렌더링되지 않아도 `value`가 **메모리에 남아 있다.**
2. 컴포넌트를 여러 개 만들면 **모두 같은 `value`** 를 본다. 보통은 인스턴스마다 값이 하나씩 필요하다.

`useRef`는 컴포넌트가 렌더링될 때 생성되고, 인스턴스가 여러 개여도 **각자 자기 값**을 본다.

### 5-2. 가장 일반적인 사용: DOM 접근

```jsx
// [코드 3.22]
function RefComponent() {
  const inputRef = useRef()

  // 이때는 렌더링이 실행되기 전(반환되기 전)이므로 undefined를 반환한다.
  console.log(inputRef.current) // undefined

  useEffect(() => {
    console.log(inputRef.current) // <input type="text"></input>
  }, [inputRef])

  return <input ref={inputRef} type="text" />
}
```

처음 값은 DOM이 아니라 **`useRef()`에 넘긴 인수**다. 아직 `return`으로 DOM이 만들어지기 전이라서다.

### 5-3. 이전 값을 기억하는 `usePrevious`

```jsx
function usePrevious(value) {
  const ref = useRef()
  useEffect(() => {
    ref.current = value
  }, [value]) // value가 변경되면 그 값을 ref에 넣어둔다.
  return ref.current
}
```

<details>
<summary>[코드 3.23] 사용 예제까지 펼치기</summary>

```jsx
// [코드 3.23]
function usePrevious(value) {
  const ref = useRef()
  useEffect(() => {
    ref.current = value
  }, [value]) // value가 변경되면 그 값을 ref에 넣어둔다.
  return ref.current
}

function SomeComponent() {
  const [counter, setCounter] = useState(0)
  const previousCounter = usePrevious(counter)

  function handleClick() {
    setCounter((prev) => prev + 1)
  }

  // 0 (undefined)
  // 1, 0
  // 2, 1
  // 3, 2
  return (
    <button onClick={handleClick}>
      {counter} {previousCounter}
    </button>
  )
}
```

</details>

`return ref.current`가 먼저 실행되고 effect는 나중에 실행된다. 그래서 렌더링하는 동안에는 **한 박자 늦은 값**이 보인다.

> 공식 문서는 렌더링 중에 `ref.current`를 **읽거나 쓰지 말라**고 한다(초기화는 예외). `usePrevious`도 `counter`와 상관없는 이유로 한 번 더 렌더링되면 **현재 값과 같은 값**이 나온다. 이전 값을 화면에 보여줘야 하면 state로 관리하는 게 안전하다.

### 5-4. 왜 바뀌어도 렌더링되지 않을까?

`useRef`는 매번 **같은 객체**를 돌려준다. 안의 값을 바꿔도 객체의 주소는 그대로라 렌더링에 영향이 없다.

<details>
<summary>[코드 3.24] Preact의 <code>useRef</code> 구현 펼치기</summary>

```js
// [코드 3.24] Preact에서의 useRef 구현
export function useRef(initialValue) {
  currentHook = 5
  return useMemo(() => ({ current: initialValue }), [])
}
```

</details>

---

## 6. `useContext` (책 3.1.6)

> **왜 나왔을까?** 멀리 있는 컴포넌트에 값을 주려면, 중간 컴포넌트가 쓰지도 않는 props를 계속 넘겨야 했다.
>
> **원칙** 상태 관리가 아니라 **주입**이다. 범위는 최대한 좁게 잡는다.

### 6-1. Context가 필요한 이유: prop 내려주기

```jsx
<A props={something}>
  <B props={something}>
    <C props={something}>
      <D props={something} />
    </C>
  </B>
</A>
```

A의 데이터를 D에서 쓰려면 B와 C는 **쓰지도 않는 값**을 받아서 넘겨야 한다. 이게 **prop 내려주기(props drilling)** 다. 콘텍스트를 쓰면 중간을 거치지 않고 바로 꺼내 쓸 수 있다.

### 6-2. 기본 사용법

```tsx
const Context = createContext<{ hello: string } | undefined>(undefined)

function ParentComponent() {
  return (
    <>
      <Context.Provider value={{ hello: 'react' }}>
        <Context.Provider value={{ hello: 'javascript' }}>
          <ChildComponent />
        </Context.Provider>
      </Context.Provider>
    </>
  )
}

function ChildComponent() {
  const value = useContext(Context)

  // react가 아닌 javascript가 반환된다.
  return <>{value ? value.hello : ''}</>
}
```

Provider가 여러 개면 **가장 가까운 Provider**의 값을 가져온다.

> React 19부터는 `<Context.Provider value={...}>` 대신 **`<Context value={...}>`** 로 써도 된다.

### 6-3. 별도 함수로 감싸서 안전하게 쓰기

```tsx
const MyContext = createContext<{ hello: string } | undefined>(undefined)

function ContextProvider({
  children,
  text,
}: PropsWithChildren<{ text: string }>) {
  return (
    <MyContext.Provider value={{ hello: text }}>{children}</MyContext.Provider>
  )
}

function useMyContext() {
  const context = useContext(MyContext)
  if (context === undefined) {
    throw new Error(
      'useMyContext는 ContextProvider 내부에서만 사용할 수 있습니다.',
    )
  }
  return context
}
```

- 타입이 확실해져서 쓰는 쪽에서 `undefined`를 확인하지 않아도 된다.
- 상위에 Provider가 없으면 **바로 에러로** 알 수 있다.

### 6-4. 주의할 점

**① 컴포넌트 재활용이 어려워진다.** `useContext`를 쓰는 순간 눈에 안 보이는 Provider 의존성이 생긴다. 그렇다고 전부 최상위에 두는 것도 답은 아니다. 범위는 **최대한 좁게** 잡는다.

**② 상태 관리가 아니라 상태 "주입" API다.** 상태 관리 라이브러리라면 최소한 이 두 가지는 돼야 하는데, 콘텍스트는 둘 다 못 한다.

1. 어떠한 상태를 기반으로 다른 상태를 만들어 낼 수 있어야 한다.
2. 필요에 따라 이러한 상태 변화를 최적화할 수 있어야 한다.

**③ 렌더링을 최적화해 주지 않는다.**

`ParentComponent`에 `input`의 state가 있고, 아래로 이렇게 이어진다. 콘텍스트 값은 **손자만** 쓴다.

```
ParentComponent (state: text)
└─ ContextProvider
   └─ ChildComponent          콘텍스트를 쓰지 않음
      └─ GrandChildComponent  useMyContext() 사용
```

<details>
<summary>콘텍스트 렌더링 예제 펼치기</summary>

```jsx
function GrandChildComponent() {
  const { hello } = useMyContext()

  useEffect(() => {
    console.log('렌더링 GrandChildComponent')
  })

  return <h3>{hello}</h3>
}

function ChildComponent() {
  useEffect(() => {
    console.log('렌더링 ChildComponent')
  })

  return <GrandChildComponent />
}

function ParentComponent() {
  const [text, setText] = useState('')

  function handleChange(e) {
    setText(e.target.value)
  }

  useEffect(() => {
    console.log('렌더링 ParentComponent')
  })

  return (
    <>
      <ContextProvider text="react">
        <input value={text} onChange={handleChange} />
        <ChildComponent />
      </ContextProvider>
    </>
  )
}
```

</details>

`input`에 입력하면 콘텍스트를 안 쓰는 `ChildComponent`까지 **전부** 렌더링된다. 2장에서 본 "부모가 렌더링되면 자식도 렌더링된다"가 그대로 적용된 것이다. 막으려면 `ChildComponent`를 `memo`로 감싼다.

```jsx
const ChildComponent = memo(() => {
  useEffect(() => {
    console.log('렌더링 ChildComponent')
  })

  return <GrandChildComponent />
})
```

**근데 `memo`만으로는 `GrandChildComponent`가 멈추지 않는다.** 직접 돌려보니 이렇게 나왔다.

| 입력했을 때 | Parent | Child | GrandChild |
| --- | --- | --- | --- |
| 그대로 | 렌더링 | 렌더링 | 렌더링 |
| `ChildComponent`에 `memo` | 렌더링 | - | **렌더링** |
| `memo` + Provider의 `value`에 `useMemo` | 렌더링 | - | - |

`value={{ hello: text }}`가 렌더링마다 **새 객체**라서 값이 바뀌었다고 보는 것이다. `value`도 기억해 두면 해결된다.

```jsx
const value = useMemo(() => ({ hello: text }), [text])
```

---

## 7. `useReducer` (책 3.1.7)

> **왜 나왔을까?** state가 복잡해지면 바꾸는 코드가 여기저기 흩어져서 추적하기 어렵다.
>
> **원칙** **바꾸는 방법을 한곳에** 정의하고, 정해진 action으로만 바꾼다.

`useState`의 심화 버전이다. 복잡한 상태를 **미리 정해둔 시나리오대로** 관리한다.

```js
const [state, dispatcher] = useReducer(reducer, initialState, init)
```

| 이름 | 역할 |
| --- | --- |
| `state` | 현재 값 |
| `dispatcher` | state를 업데이트하는 함수. 값이 아니라 **action**을 넘긴다 |
| `reducer` | action에 따라 state를 어떻게 바꿀지 정의한 함수 |
| `initialState` | 초깃값 |
| `init` | (선택) 게으른 초기화 함수. `initialState`를 인수로 받아 실행된다 |

```js
// state를 바꾸는 방법은 컴포넌트 밖의 reducer에 모아 두고
function reducer(state, action) {
  switch (action.type) {
    case 'up':
      return { count: state.count + 1 }
    // ...
  }
}

// 컴포넌트에서는 action만 보낸다.
dispatcher({ type: 'up' })
```

<details>
<summary>카운터 전체 예제 펼치기</summary>

```tsx
type State = {
  count: number
}

// 꼭 type과 payload라는 네이밍을 지킬 필요도 없으며, 굳이 객체일 필요도 없다.
// 다만 이러한 네이밍이 가장 널리 쓰인다.
type Action = { type: 'up' | 'down' | 'reset'; payload?: State }

// 무거운 연산이 포함된 게으른 초기화 함수
function init(count: State): State {
  return count
}

const initialState: State = { count: 0 }

function reducer(state: State, action: Action): State {
  switch (action.type) {
    case 'up':
      return { count: state.count + 1 }
    case 'down':
      return { count: state.count - 1 > 0 ? state.count - 1 : 0 }
    case 'reset':
      return init(action.payload || { count: 0 })
    default:
      throw new Error(`Unexpected action type ${action.type}`)
  }
}

export default function App() {
  const [state, dispatcher] = useReducer(reducer, initialState, init)

  return (
    <div className="App">
      <h1>{state.count}</h1>
      <button onClick={() => dispatcher({ type: 'up' })}>+</button>
      <button onClick={() => dispatcher({ type: 'down' })}>-</button>
      <button
        onClick={() => dispatcher({ type: 'reset', payload: { count: 1 } })}
      >
        reset
      </button>
    </div>
  )
}
```

</details>

**목적은 간단하다.** state를 바꾸는 방법을 컴포넌트 **밖에** 정의해 두고, `dispatcher`로만 바꾸게 제한하는 것. 그래서 state가 어떻게 바뀔 수 있는지 한눈에 보인다.

| 이럴 때 | 추천 |
| --- | --- |
| `number`, `boolean`처럼 단순한 값 | `useState` |
| 값이 복잡하고 수정하는 경우의 수가 많을 때 | `useReducer` |
| 성격이 비슷한 state 여러 개를 묶어 관리할 때 | `useReducer` |

### 7-1. 사실 둘은 서로를 구현할 수 있다

<details>
<summary>서로를 구현한 코드 펼치기</summary>

```js
// useReducer로 만든 useState
function reducer(prevState, newState) {
  return typeof newState === 'function' ? newState(prevState) : newState
}

function init(initialArg) {
  return typeof initialArg === 'function' ? initialArg() : initialArg
}

function useState(initialArg) {
  return useReducer(reducer, initialArg, init)
}
```

```js
// useState로 만든 useReducer
const useReducer = (reducer, initialArg, init) => {
  const [state, setState] = useState(
    // 초기화 함수가 있으면 초깃값과 초기화 함수를 실행하고, 그렇지 않으면 초깃값을 넣는다.
    init ? () => init(initialArg) : initialArg,
  )

  // 값을 업데이트하는 dispatch를 넣어준다.
  const dispatch = useCallback(
    (action) => setState((prev) => reducer(prev, action)),
    [reducer],
  )

  // 이 값을 메모이제이션한다.
  return useMemo(() => [state, dispatch], [state, dispatch])
}
```

</details>

쓰임만 다를 뿐이니 **필요에 맞게 골라 쓰면 된다.** 실제 리액트도 `useState`의 업데이트를 내부에서 reducer로 처리한다.

---

## 8. `useImperativeHandle` (책 3.1.8)

> **왜 나왔을까?** 부모가 자식의 DOM을 통째로 만지게 하지 않고, **허용한 동작만** 열어주려고.
>
> **원칙** props로 표현할 수 있으면 ref를 쓰지 않는다. 포커스, 스크롤처럼 명령이 꼭 필요할 때만 쓴다.

자주 볼 일은 없는 훅이다. 부모에게서 받은 `ref`에 뭘 담을지 자식이 정한다.

<details>
<summary>[코드 3.26] 사용 예제 펼치기</summary>

```jsx
// [코드 3.26]
const Input = forwardRef((props, ref) => {
  // useImperativeHandle을 사용하면 ref의 동작을 추가로 정의할 수 있다.
  useImperativeHandle(
    ref,
    () => ({
      alert: () => alert(props.value),
    }),
    // useEffect의 deps와 같다.
    [props.value],
  )

  return <input ref={ref} {...props} />
})

function App() {
  const inputRef = useRef()
  const [text, setText] = useState('')

  function handleClick() {
    // inputRef에 추가한 alert라는 동작을 사용할 수 있다.
    inputRef.current.alert()
  }

  function handleChange(e) {
    setText(e.target.value)
  }

  return (
    <>
      <Input ref={inputRef} value={text} onChange={handleChange} />
      <button onClick={handleClick}>Focus</button>
    </>
  )
}
```

</details>

부모는 `inputRef.current.alert()`처럼 자식이 정의한 동작을 호출할 수 있다.

> **"추가"보다는 "교체"에 가깝다.** 예제를 돌려보면 `inputRef.current`에는 **`alert`만** 있고 DOM 메서드는 없다. `focus`도 필요하면 직접 열어줘야 한다.

> **`forwardRef`는 React 19부터 필요 없다.** 18까지는 `ref`가 예약어라 `forwardRef`로 감싸야 했는데, 이제 `function Input({ ref })`처럼 **일반 props로** 받는다.

---

## 9. `useLayoutEffect` (책 3.1.9)

> **왜 나왔을까?** `useEffect`는 보통 화면이 그려진 뒤 실행돼서, 위치를 재고 고치는 작업은 깜빡일 수 있다.
>
> **원칙** 화면을 막으니 **기본은 `useEffect`**. 깜빡임이 문제일 때만 쓴다.

`useEffect`와 쓰는 법은 같은데, 모든 DOM의 변경 후에 **동기적으로** 실행된다.

```jsx
// [코드 3.27]
function App() {
  const [count, setCount] = useState(0)

  useEffect(() => {
    console.log('useEffect', count)
  }, [count])

  useLayoutEffect(() => {
    console.log('useLayoutEffect', count)
  }, [count])

  // ...
}
```

`useEffect`를 먼저 선언했는데도 **항상 `useLayoutEffect`가 먼저** 실행된다.

![useLayoutEffect와 useEffect의 실행 시점](./images/effect-timing.svg)

| | `useEffect` | `useLayoutEffect` |
| --- | --- | --- |
| 실행 시점 | 화면에 반영된 뒤 | 화면에 반영되기 **전** |
| 화면을 막나? | 보통 막지 않음 | **막음** (성능 문제 가능) |
| 쓰는 곳 | 대부분의 경우 | DOM 기반 애니메이션, 스크롤 위치 제어처럼 **화면에 보이기 전에** 끝내야 하는 작업 |

**DOM은 계산됐지만 화면에 반영되기 전에 하고 싶은 작업이 있을 때**, 꼭 필요할 때만 쓴다.

**언제 쓸까?**

- **채팅방 스크롤**: 열자마자 맨 아래 메시지가 보이게 할 때
- **툴팁, 드롭다운**: 크기를 재서 화면 밖으로 안 나가게 위치를 잡을 때
- **애니메이션**: 움직이기 전 시작 위치를 잡을 때

```jsx
function MessageList({ messages }) {
  const listRef = useRef(null)

  useLayoutEffect(() => {
    // 화면에 보이기 전에 맨 아래로 내린다
    listRef.current.scrollTop = listRef.current.scrollHeight
  }, [messages])

  return (
    <ul ref={listRef} style={{ height: 300, overflowY: 'auto' }}>
      {messages.map((message) => (
        <li key={message.id}>{message.text}</li>
      ))}
    </ul>
  )
}
```

`useEffect`로 하면? 맨 위가 잠깐 보였다가 아래로 튈 수 있다.

> 클릭 같은 상호작용으로 생긴 `useEffect`는 **화면을 그리기 전에** 실행될 수도 있다. 그래도 `useLayoutEffect`가 먼저인 건 같다.

---

## 10. `useDebugValue` (책 3.1.10)

사용자 정의 훅 안의 값을 **리액트 개발자 도구에 표시**하는 디버깅용 훅이다. **다른 훅 내부에서만** 작동하고, 공통 훅을 제공하는 라이브러리에서 쓸 만하다.

```js
useDebugValue(date, (date) => `현재 시간: ${date.toISOString()}`)
```

---

## 11. 훅의 규칙 (책 3.1.11)

공식 규칙은 딱 두 개다.

**① 최상위에서만 부른다.** 조건문, 반복문, 이벤트 핸들러 안에서는 안 된다. 중간에 `return`하는 코드가 있다면 훅은 그보다 위에 둔다.

**② 컴포넌트나 사용자 정의 훅(커스텀 훅, Custom Hook) 안에서만 부른다.** 쉽게 말해 아무 함수에서나 쓰지 말라는 것. 훅은 리액트가 컴포넌트를 렌더링하는 중에만 동작한다.

```jsx
function getUser() {
  const [user, setUser] = useState(null) // X: 그냥 일반 함수
}

function useUser() {
  const [user, setUser] = useState(null) // O: 사용자 정의 훅
}
```

ESLint의 `react-hooks/rules-of-hooks`가 검사해준다.

**함께 지킬 원칙**

| 원칙 | 쉽게 말하면 |
| --- | --- |
| **이름은 `use`로 시작** | 그래야 ESLint가 훅인지 알아보고 검사해준다 |
| **의존성은 빠짐없이** | effect에서 쓴 값은 배열에 다 적는다 |
| **state와 props는 직접 바꾸지 않기** | state는 `setState`로 바꾸고, 객체는 새로 만들어 넘긴다 |
| **렌더링 중에는 화면 계산만** | 바깥일은 `useEffect`나 이벤트 핸들러로 보낸다 |

### 11-1. 왜 순서가 중요할까?

훅은 파이버 객체에 **연결 리스트**로, **호출 순서대로** 저장된다.

```jsx
function Component() {
  const [count, setCount] = useState(0)
  const [required, setRequired] = useState(false)

  useEffect(() => {
    // do something...
  }, [count, required])
}
```

<details>
<summary>파이버에 저장된 모습 펼치기</summary>

```js
{
  memoizedState: 0, // setCount 훅
  baseState: 0,
  queue: { /* ... */ },
  baseUpdate: null,
  next: { // setRequired 훅
    memoizedState: false,
    baseState: false,
    queue: { /* ... */ },
    baseUpdate: null,
    next: { // useEffect 훅
      memoizedState: {
        tag: 192,
        create: () => {},
        destroy: undefined,
        deps: [0, false],
        next: { /* ... */ },
      },
      baseState: null,
      queue: null,
      baseUpdate: null,
    },
  },
}
```

</details>

어디에도 `count`, `required` 같은 **이름이 없다.** 리액트는 "첫 번째 훅, 두 번째 훅"으로만 구분한다.

### 11-2. 순서가 깨지면

```jsx
function Form() {
  const [name, setName] = useState('Mary')

  // 잘못된 예: 조건문 안의 훅
  if (name !== '') {
    useEffect(function persistForm() {
      localStorage.setItem('formData', name)
    })
  }

  const [surname, setSurname] = useState('Poppins')

  useEffect(function updateTitle() {
    document.title = name + ' ' + surname
  })
}
```

`setName('')`으로 `name`이 빈 값이 되면 이렇게 된다.

![훅의 호출 순서가 어긋나는 과정](./images/hook-order.svg)

실제로 돌려보면 훅의 순서가 바뀌었다는 경고와 함께 에러가 난다. 조건문이 필요하면 **훅 안에서** 쓴다.

```jsx
useEffect(function persistForm() {
  if (name !== '') {
    localStorage.setItem('formData', name)
  }
})
```

> **조건부 `return` 뒤에서 훅을 호출하는 것도** 같은 이유로 안 된다.
> 예외는 **`use`** 하나다. React 19에서 정식 API가 됐고, 조건문과 반복문 안에서도 호출할 수 있다.

---

## 12. 사용자 정의 훅과 고차 컴포넌트 (책 3.2)

> **왜 나왔을까?** 둘 다 **중복 로직을 재사용**하려는 방법이다. 클래스 시절에는 고차 컴포넌트를 많이 썼는데, 그 한계(래퍼 지옥)를 풀려고 나온 게 사용자 정의 훅이다. [0-1의 배경](#0-1-배경-클래스형-컴포넌트의-한계-책-23)이 여기로 이어진다.
>
> **원칙** 값과 동작이 필요하면 훅, **렌더링 결과까지** 바꿔야 하면 고차 컴포넌트.

### 12-1. 사용자 정의 훅 (책 3.2.1)

흔히 말하는 **커스텀 훅(Custom Hook)** 이다. 여러 컴포넌트에서 **같은 로직을 공유**할 때 쓴다. 이름은 반드시 **`use`로 시작**해야 한다.

`fetch` 요청을 감싼 `useFetch`를 보자. 쓰는 쪽은 요청 과정을 몰라도 결과만 받으면 된다.

```tsx
const { isLoading, result, status, ok } = useFetch<Array<Todo>>(
  'https://jsonplaceholder.typicode.com/todos',
  { method: 'GET' },
)
```

<details>
<summary>[코드 3.29] <code>useFetch</code> 구현과 사용 예제 펼치기</summary>

```tsx
// [코드 3.29] HTTP 요청을 하는 사용자 정의 훅
function useFetch<T>(
  url: string,
  { method, body }: { method: string; body?: XMLHttpRequestBodyInit },
) {
  // 응답 결과
  const [result, setResult] = useState<T | undefined>()
  // 요청 중 여부
  const [isLoading, setIsLoading] = useState<boolean>(false)
  // 2xx로 정상 응답인지 여부
  const [ok, setOk] = useState<boolean | undefined>()
  // HTTP status
  const [status, setStatus] = useState<number | undefined>()

  useEffect(() => {
    const abortController = new AbortController()

    ;(async () => {
      setIsLoading(true)

      const response = await fetch(url, {
        method,
        body,
        signal: abortController.signal,
      })

      setOk(response.ok)
      setStatus(response.status)

      if (response.ok) {
        const apiResult = await response.json()
        setResult(apiResult)
      }

      setIsLoading(false)
    })()

    return () => {
      abortController.abort()
    }
  }, [url, method, body])

  return { ok, result, isLoading, status }
}
```

```tsx
export default function App() {
  // 사용자 정의 훅 사용
  const { isLoading, result, status, ok } = useFetch<Array<Todo>>(
    'https://jsonplaceholder.typicode.com/todos',
    { method: 'GET' },
  )

  return (
    <div>
      {ok
        ? (result || []).map(({ userId, title }, index) => (
            <div key={index}>
              <p>{userId}</p>
              <p>{title}</p>
            </div>
          ))
        : null}
    </div>
  )
}
```

</details>

훅으로 안 뺐다면? API를 호출하는 **컴포넌트마다** state 4개와 `useEffect`를 반복해야 한다.

**왜 `use`로 시작해야 할까?** 안에서 리액트 훅을 쓰니 훅의 규칙을 따라야 하고, ESLint가 **이름을 보고** 훅인지 판단하기 때문이다. `useFetch`를 `fetch`로 바꾸면 바로 에러가 난다.

> 사용자 정의 훅은 **로직만 공유하고 state는 공유하지 않는다.** 두 컴포넌트가 `useFetch`를 각각 쓰면 state도 따로 생긴다.

### 12-2. 고차 컴포넌트 (HOC, 책 3.2.2)

**고차 함수**는 함수를 인수로 받거나 결과로 반환하는 함수다. `Array.prototype.map`도 고차 함수다.

```js
function add(a) {
  return function (b) {
    return a + b
  }
}

const result = add(1) // 여기서 result는 앞서 반환한 함수를 가리킨다.
const result2 = result(2) // 비로소 a와 b를 더한 3이 반환된다.
```

**고차 컴포넌트**도 같은 원리다. **컴포넌트를 받아서 새로운 컴포넌트를 반환**한다.

#### 가장 유명한 고차 컴포넌트: `React.memo`

props가 이전과 같으면 렌더링을 건너뛰고, 기억해 둔 컴포넌트를 반환한다. 예제에서는 부모에 `input`의 state가 있고, 자식에는 항상 `value="hello"`만 넘긴다.

<details>
<summary><code>memo</code> 예제 펼치기</summary>

```tsx
const ChildComponent = memo(({ value }: { value: string }) => {
  useEffect(() => {
    console.log('렌더링!')
  })

  return <>안녕하세요! {value}</>
})

function ParentComponent() {
  const [state, setState] = useState(1)

  function handleChange(e: ChangeEvent<HTMLInputElement>) {
    setState(Number(e.target.value))
  }

  return (
    <>
      <input type="number" value={state} onChange={handleChange} />
      <ChildComponent value="hello" />
    </>
  )
}
```

</details>

부모의 `state`가 바뀌어도 자식의 props는 그대로라 **렌더링을 생략**한다. `useMemo`로도 되지만 JSX 대신 `{}`로 넣어야 해서 헷갈린다. 그냥 `memo`를 쓰는 게 낫다.

#### 직접 만들어 보기: 로그인 확인

컴포넌트를 감싸서, `loginRequired`가 `true`면 "로그인이 필요합니다."를, 아니면 원래 컴포넌트를 보여준다.

```jsx
const Component = withLoginComponent((props) => <h3>{props.value}</h3>)
```

<details>
<summary><code>withLoginComponent</code> 구현 펼치기</summary>

```tsx
interface LoginProps {
  loginRequired?: boolean
}

function withLoginComponent<T>(Component: ComponentType<T>) {
  return function (props: T & LoginProps) {
    const { loginRequired, ...restProps } = props

    if (loginRequired) {
      return <>로그인이 필요합니다.</>
    }

    return <Component {...(restProps as T)} />
  }
}

// 원래 구현하고자 하는 컴포넌트를 만들고, withLoginComponent로 감싸기만 하면 끝이다.
const Component = withLoginComponent((props: { value: string }) => {
  return <h3>{props.value}</h3>
})

export default function App() {
  const isLogin = true
  return <Component value="text" loginRequired={isLogin} />
}
```

</details>

> 예제는 `loginRequired`에 `isLogin`을 그대로 넘겨서, 로그인했는데도 "로그인이 필요합니다."가 나온다. 의도대로면 `loginRequired={!isLogin}`이 맞다. 고차 함수를 이해하는 용도로만 보자.

#### 만들 때 주의할 점

1. 이름은 **`with`로 시작**한다. 강제는 아니고 관습이다. (예: `withRouter`)
2. 받은 컴포넌트의 **props를 임의로 수정, 추가, 삭제하지 않는다.** 정보가 더 필요하면 별도 props로 내려준다.
3. **여러 겹으로 감싸지 않는다.** 많아질수록 결과를 예측하기 어렵다.

### 12-3. 그래서 뭘 써야 할까? (책 3.2.3)

| | 사용자 정의 훅 | 고차 컴포넌트 |
| --- | --- | --- |
| 이름 | `use~` | `with~` |
| 주는 것 | **값과 동작** | **감싼 컴포넌트** |
| 렌더링 결과에 영향 | 직접 주지 않음. 쓰는 쪽이 결정 | **직접 줌** |
| 예측하기 | 쉬움 | 안을 보기 전에는 어려움 |

```jsx
// 사용자 정의 훅: 값만 받고, 어떻게 그릴지는 컴포넌트가 정한다.
function HookComponent() {
  const { loggedIn } = useLogin()

  if (!loggedIn) {
    return <LoginComponent />
  }

  return <>안녕하세요.</>
}

// 고차 컴포넌트: loggedIn에 따른 제어는 고차 컴포넌트에서 해줄 것이다.
const HOCComponent = withLoginComponent(() => {
  return <>안녕하세요.</>
})
```

- **사용자 정의 훅**: `useEffect`, `useState`처럼 리액트 훅만으로 공통 로직을 격리할 수 있을 때
- **고차 컴포넌트**: 로그인 화면이나 에러 화면으로 바꾸는 것처럼 **렌더링 결과물에도 영향을 미치는** 공통 로직일 때

> 요즘 리액트 코드에서 고차 컴포넌트는 흔히 쓰이지 않는다. 먼저 사용자 정의 훅으로 풀어보고, 렌더링 결과까지 공통으로 다뤄야 할 때 고려하면 된다.

---

## 13. 훅 쓸 때 체크할 것

| 질문 | 왜 봐야 하나 | 원칙 |
| --- | --- | --- |
| 이 `useEffect`가 **정말 필요한가?** | 외부 시스템과 맞출 게 없다면 대개 필요 없음 | ① |
| 의존성 경고를 **주석으로 끄지 않았나?** | 값이 바뀌어도 effect가 옛날 값에 머묾 | ② |
| **클린업**이 빠지지 않았나? | 구독이 쌓이거나, 늦게 온 응답이 화면을 덮어씀 | effect |
| 조건부 `return` **뒤에** 훅이 있지 않나? | 호출 순서가 바뀌어 에러가 남 | ③ |
| **이유 없이** `useMemo`, `useCallback`을 붙이지 않았나? | 효과 없이 코드만 복잡해질 수 있음 | 최적화 |

제일 많이 놓치는 건 첫 번째다. 계산으로 끝날 일을 effect로 처리하면 **렌더링이 한 번 더** 일어난다.

```jsx
// 불필요한 effect: 이전 값으로 한 번, 새 값으로 또 한 번 렌더링한다
const [fullName, setFullName] = useState('')
useEffect(() => {
  setFullName(lastName + firstName)
}, [lastName, firstName])

// 렌더링 중에 계산하면 충분하다
const fullName = lastName + firstName
```

---

## 14. 요약

1. **훅이 나온 이유**: 클래스에서는 기능을 재사용하려면 감싸야 했고, 관련 코드도 흩어졌다. 훅은 한 함수에 모아서 **불러 쓰면 된다.**
2. **전제**: 함수형 컴포넌트는 렌더링마다 **전체가 다시 실행**된다. 그래서 값은 리액트가 대신 기억해 준다.
3. **`useState`**: 값만 바꾸면 화면은 리액트가 맞춘다. 대신 `setState`로 꼭 알려줘야 한다.
4. **`useEffect`**: 화면 그리는 일과 **바깥일을 따로 떼어놓은 것.** 켰으면 클린업으로 끈다.
5. **`useLayoutEffect`**: 화면에 **보이기 전에** 끝내야 할 때만 쓴다. 기본은 `useEffect`다.
6. **`useMemo`는 값, `useCallback`은 함수, `memo`는 컴포넌트**를 기억한다. 셋 다 최적화용이다.
7. **`useRef`**: 바뀌어도 화면을 다시 그리지 않는다. 화면에 보일 값은 state에 둔다.
8. **`useReducer`는 상태를 관리하고, `useContext`는 전달한다.**
9. **훅의 규칙 두 가지**: 최상위에서, 컴포넌트나 커스텀 훅 안에서만 부른다. 리액트가 훅을 **순서로** 구분하기 때문이다.
10. 값과 동작을 공유하면 **커스텀 훅**, 보여줄 화면까지 바꾸면 **고차 컴포넌트**.

### 책(React 18)과 달라진 점

| 주제 | 책 | 지금 (React 19) |
| --- | --- | --- |
| ref 전달 | `forwardRef` 필요 | `ref`를 일반 props로 받음 |
| Provider | `<Context.Provider>` | `<Context>`로도 가능 |
| 조건부 호출 | `use`는 실험 버전 | `use` 정식 API |
| effect에서 최신 값 읽기 | - | `useEffectEvent` (19.2) |
| 메모이제이션 | 직접 작성 | React Compiler로 자동화 가능 |
