# 03회차. 리액트 훅

함수형 컴포넌트는 렌더링할 때마다 처음부터 다시 실행된다. 그래서 함수 안의 변수는 매번 새로 만들어진다.

## 3.1 리액트의 모든 훅

### useState: 값을 남기고, 바뀌면 다시 렌더링한다

```jsx
function Counter() {
  const [count, setCount] = useState(0);

  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

- 값은 함수 안이 아니라, 리액트가 컴포넌트마다 두는 객체인 fiber에 저장된다. 그래서 함수가 다시 실행돼도 남는다.
- `count`는 **이번 렌더링의 스냅샷**이다. `setCount`를 불러도 지금 실행 중인 함수의 `count`는 바뀌지 않고, 다음 렌더링에서 새 값을 받는다.
- 이전 값을 바탕으로 바꿀 때는 함수를 넘긴다. 값을 넘기면 스냅샷으로 계산하지만, 함수를 넘기면 최신 값을 받아 계산한다.

```jsx
// count가 0일 때
setCount(count + 1);
setCount(count + 1); // 두 번 모두 "1로 바꿔라" → 1

setCount(c => c + 1);
setCount(c => c + 1); // 두 번 모두 "앞의 값에 1을 더해라" → 2
```

**초깃값을 구하는 계산이 무겁다면 함수로 넘긴다(게으른 초기화).**  
초깃값은 첫 렌더링에만 쓰인다. 하지만 계산식을 그대로 적으면 렌더링할 때마다 계산하고 버린다. 함수로 넘기면 첫 렌더링에만 실행된다.

```jsx
useState(JSON.parse(localStorage.getItem('todos')));       // 렌더링마다 실행
useState(() => JSON.parse(localStorage.getItem('todos'))); // 첫 렌더링에만 실행
```

### useEffect: 렌더링이 끝난 뒤에 할 일을 실행한다

데이터 요청, 타이머, 이벤트 등록처럼 화면을 그리는 일이 아닌 작업(부수 효과)을 렌더링이 끝난 뒤에 실행하는 훅이다.

**실행 시점은 보통 브라우저가 화면을 칠한(paint) 다음이다.**

```text
컴포넌트 실행(렌더) → DOM 반영(커밋) → 화면 칠하기(paint) → useEffect 실행
```

화면이 먼저 보이고 나서 실행되므로, effect 안의 작업이 화면이 나오는 것을 막지 않는다.
다만 클릭처럼 사용자의 동작으로 일어난 업데이트에서는 paint보다 먼저 실행될 수도 있다.

```jsx
useEffect(() => {
  const id = setInterval(tick, 1000); // 시작
  return () => clearInterval(id);     // 정리
}, [tick]);
```

**의존성 배열은 언제 다시 실행할지 정한다.**

- 배열이 없으면 렌더링할 때마다 실행한다.
- `[]`이면 처음 한 번만 실행한다.
- `[a, b]`이면 `a`나 `b`가 바뀌었을 때 실행한다. 이전 값과 `Object.is`로 비교한다. 둘이 같은 렌더링에서 함께 바뀌면 한 번만 실행한다.
- `[a, b]`인데 `a`가 바뀌어 실행된 effect 안에서 `b`를 바꾸면, **다시 렌더링된 뒤 effect가 한 번 더 실행된다.** 이번에는 `b`가 바뀌었기 때문이다. 두 번째 실행에서 `b`가 같은 값이면 거기서 멈추고, 실행할 때마다 `b`가 달라지면 무한히 반복된다.

```jsx
useEffect(() => {
  setB(a * 2);
}, [a, b]);

// a가 1 → 2로 바뀌면
// 1. a가 바뀌어 effect 실행 → b를 4로 바꿈 → 다시 렌더링
// 2. b가 바뀌어 effect 실행 → b는 이미 4 → 멈춤
//
// setB(b + 1)이었다면 b가 매번 달라져서 무한 반복
```

**정리 함수는 다음 effect를 실행하기 직전과, 컴포넌트가 사라질 때 실행된다.**  
리액트는 `return`한 함수를 보관해 두었다가 나중에 부른다. 정리 함수는 자기가 만들어진 렌더링의 값을 기억하므로, 시작과 정리가 같은 값으로 짝을 이룬다.

```jsx
useEffect(() => {
  console.log('시작', count);
  return () => console.log('정리', count);
}, [count]);

// 첫 화면 (count 0)       시작 0
// count가 0 → 1로 바뀜    정리 0 → 시작 1
// 컴포넌트가 사라짐       정리 1
```

> 헷갈렸던 점: `return`은 함수를 맡기기만 하고, 실행은 다음 차례에 리액트가 한다.

**책이 말하는 주의할 점**

- 린트의 의존성 경고(`exhaustive-deps`)를 끄지 않는다. 빠뜨린 값이 바뀌어도 effect가 옛 값을 계속 쓰게 된다.
- effect 함수에 이름을 붙이면 무엇을 하는 effect인지 바로 보인다.
- 하나의 effect에 여러 일을 넣지 않고, 하는 일마다 나눈다.
- effect에서만 쓰는 함수는 effect 안에 둔다. 의존성이 줄고 읽기 쉬워진다.

<details>
<summary>effect에 비동기 함수를 바로 넘기지 않는 이유</summary>

`async` 함수는 Promise를 돌려주는데, effect는 정리 함수를 돌려줘야 한다. 그래서 안에서 비동기 함수를 만들어 부른다.  
응답이 요청한 순서대로 온다는 보장도 없다. 늦게 온 옛 응답이 최신 화면을 덮어쓰지 않도록 정리 함수에서 막는다. 이렇게 순서에 따라 결과가 달라지는 문제를 race condition이라고 한다.

```jsx
useEffect(() => {
  let ignore = false;

  async function fetchUser() {
    const response = await fetch(`/api/users/${id}`);
    const user = await response.json();
    if (!ignore) setUser(user);
  }

  fetchUser();
  return () => {
    ignore = true;
  };
}, [id]);
```

</details>

### useMemo와 useCallback: 계산 결과와 함수를 남긴다

둘 다 의존성이 바뀌지 않으면 이전 것을 다시 쓴다. `useMemo`는 **값**을, `useCallback`은 **함수**를 남긴다.

```jsx
const sorted = useMemo(() => sortItems(items), [items]);
const handleToggle = useCallback(() => setOn(on => !on), []);
```

함수는 렌더링할 때마다 새로 만들어져서, 내용이 같아도 이전 함수와 다른 값이다. 그래서 `memo`로 감싼 자식에게 함수를 넘기면 props가 매번 바뀐 것으로 보여 자식이 다시 렌더링된다. `useCallback`은 이럴 때 같은 함수를 넘기려고 쓴다.

> React Compiler를 쓰면 이런 메모이제이션을 자동으로 해 주므로, 직접 쓸 일이 줄어든다.  
> — [React 공식 문서, useMemo](https://react.dev/reference/react/useMemo)

### useRef: 값을 남기지만, 바뀌어도 다시 렌더링하지 않는다

```jsx
const inputRef = useRef(null);  // DOM 요소에 접근
const timerRef = useRef(null);  // 화면에 보이지 않는 값을 기억

<input ref={inputRef} />;
inputRef.current.focus();
```

- 값은 `current`에 들어 있고, 바꿔도 화면은 그대로다. 화면에 보여야 하는 값이면 `useState`를 쓴다.
- DOM에 접근할 때만 쓰는 훅은 아니다. 타이머 번호나 이전 값처럼 **기억만 하면 되는 값**에도 쓴다.
- 컴포넌트 밖의 변수로 대신하기 어렵다. 밖의 변수는 같은 컴포넌트를 여러 개 놓으면 모두가 함께 쓰지만, ref는 컴포넌트마다 따로 생긴다.

### useContext: 멀리 있는 자식에게 값을 전달한다

props를 여러 단계 거쳐 넘기는 일(prop drilling)을 줄여 준다.

```jsx
const ThemeContext = createContext('light');

<ThemeContext.Provider value="dark">
  <Page />
</ThemeContext.Provider>;

// Page 아래의 어느 컴포넌트에서든
const theme = useContext(ThemeContext); // 'dark'
```

- **상태를 관리하는 훅이 아니라 전달하는 훅이다.** 상태를 만들고 바꾸는 일은 `useState`나 `useReducer`가 한다.
- 렌더링을 줄여 주지도 않는다. Provider의 값이 바뀌면 그 값을 읽는 컴포넌트가 모두 다시 렌더링된다.
- `useContext`를 쓰는 컴포넌트는 Provider가 있어야 제대로 동작하므로 재사용하기 어려워진다. 필요한 범위만 좁게 감싼다.

> React 19부터는 `<ThemeContext.Provider>` 대신 `<ThemeContext>`로 바로 쓸 수 있다.  
> — [React v19 블로그](https://react.dev/blog/2024/12/05/react-19)

### useReducer: 바꾸는 방법을 미리 정해 둔다

값을 바꾸는 방법을 컴포넌트 밖의 `reducer`에 모으고, 컴포넌트는 무엇을 할지만 `dispatch`로 알린다.

```jsx
function reducer(state, action) {
  switch (action.type) {
    case 'up':
      return { count: state.count + 1 };
    case 'reset':
      return { count: 0 };
    default:
      throw new Error(`알 수 없는 action: ${action.type}`);
  }
}

const [state, dispatch] = useReducer(reducer, { count: 0 });
dispatch({ type: 'up' });
```

`useState`로도 같은 일을 할 수 있다. 값이 여러 개로 얽혀 있거나 바꾸는 경우가 많을 때, 바뀌는 경로를 한곳에서 관리하려고 쓴다.

### 가볍게 알아 둘 훅

- **`useLayoutEffect`**: DOM이 바뀐 뒤, 브라우저가 화면을 칠하기 **전에** 실행된다. 요소의 크기를 재서 위치를 고칠 때처럼 깜빡임을 막아야 할 때 쓴다. 끝날 때까지 화면이 기다리므로 꼭 필요할 때만 쓴다.
- **`useImperativeHandle`**: 부모가 ref로 자식을 다룰 때, 무엇을 할 수 있게 할지 자식이 정한다.
- **`useDebugValue`**: 직접 만든 훅의 값을 React 개발자 도구에 표시한다.

> 책은 자식에게 ref를 넘길 때 `forwardRef`를 쓰지만, React 19부터는 `ref`를 일반 props처럼 받을 수 있다.  
> — [React v19 블로그](https://react.dev/blog/2024/12/05/react-19)

### 훅의 규칙: 늘 같은 순서로 부른다

1. 컴포넌트의 최상위에서만 부른다. 조건문, 반복문, 중첩 함수 안에서 부르지 않는다.
2. 함수형 컴포넌트나 사용자 정의 훅 안에서만 부른다.

**리액트는 훅을 이름이 아니라 부른 순서로 구분한다.**  
한 컴포넌트의 훅들은 연결 리스트(linked list)로 이어져 있고, 이 목록은 fiber마다 따로 있다. 렌더링할 때 훅은 늘 처음부터 순서대로 불리므로, 리액트가 "세 번째 훅"을 콕 집어 찾을 일이 없다. 그래서 `next`를 따라 한 칸씩 가는 연결 리스트로 충분하다.

```jsx
const [show] = useState(true);     // 첫 번째 칸: true
if (show) {
  const [name] = useState('정우'); // 두 번째 칸: '정우'
}
const [age] = useState(20);        // 세 번째 칸: 20
```

`show`가 `false`가 되어 가운데 훅을 건너뛰면, `age`가 두 번째로 불려서 `20`이 아니라 `'정우'`를 꺼낸다. 이렇게 훅의 개수가 줄면 리액트는 에러를 낸다.

**왜 이름을 붙이지 않고 순서로 구분했을까**  
이름을 붙이면 서로 다른 사용자 정의 훅이 우연히 같은 이름을 쓸 때 충돌한다. 순서로 구분하면 부를 때마다 새 칸이 생겨 충돌하지 않는다.  
훅을 설계한 Sebastian Markbåge도 순서에 기대지 않는 편이 더 낫다고 인정했다. 그래도 훅을 쉽게 만들어 나눠 쓰는 것을 더 중요하게 보고, 불편은 린트 규칙으로 막았다.

> It would be better not to have to rely on persistent order - all things being equal. However, there are tradeoffs.  
> — [Sebastian Markbåge, React Hooks RFC](https://github.com/reactjs/rfcs/pull/68#issuecomment-439314884)

## 3.2 사용자 정의 훅과 고차 컴포넌트

둘 다 여러 컴포넌트에서 겹치는 로직을 나눠 쓰는 방법이다.

### 사용자 정의 훅: 로직을 나눠 쓴다

리액트의 훅을 묶어 만든 함수로, 이름이 `use`로 시작한다. 그래야 린트가 훅으로 알아보고 규칙을 검사한다.

```jsx
function useToggle(initial = false) {
  const [on, setOn] = useState(initial);
  const toggle = useCallback(() => setOn(on => !on), []);

  return [on, toggle];
}
```

**나눠 쓰는 것은 값이 아니라 로직이다.** 두 컴포넌트가 `useToggle`을 함께 써도 `on`은 각자 따로 갖는다.

### 고차 컴포넌트: 컴포넌트를 감싸서 화면까지 바꾼다

컴포넌트를 받아 새 컴포넌트를 돌려주는 함수다. 이름은 보통 `with`로 시작한다. `React.memo`도 고차 컴포넌트다.

```jsx
function withLogin(Component) {
  return function WithLogin({ isLoggedIn, ...props }) {
    if (!isLoggedIn) return <p>로그인이 필요합니다.</p>;
    return <Component {...props} />;
  };
}
```

- 감싼 컴포넌트의 props를 마음대로 바꾸거나 지우지 않는다.
- 여러 겹으로 감싸면 어떤 결과가 나올지 알기 어려워지므로 적게 쓴다.

### 무엇을 써야 할까

- **사용자 정의 훅**: 값이나 동작만 나눠 쓸 때. 화면을 어떻게 그릴지는 쓰는 쪽이 정하므로 결과를 예측하기 쉽다.
- **고차 컴포넌트**: 로그인 확인이나 에러 화면처럼, **무엇을 보여 줄지까지** 함께 나눠 쓸 때.
