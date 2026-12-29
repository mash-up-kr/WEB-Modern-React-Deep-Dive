# 03회차. 리액트 훅 깊게 살펴보기

## 3.1 리액트의 모든 훅 파헤치기

### useState

```tsx
const [count, setCount] = useState(0);

function handleClick() {
  setCount(count + 1);
  setCount(count + 1);

  console.log(count); // 0
}
```

최초 렌더링 이후 버튼을 한 번 클릭했을 때 화면에 노출되는 값은 1

`setCount`를 두 번 호출했는데 왜 2가 아닌 1일까?

현재 렌더링에서의 count는 0이므로 위 코드를 풀어보면 아래와 같다.

```tsx
setCount(1);
setCount(1);
```

그렇다면 함수로 전달하는 경우는?

```tsx
setCount(prev => prev + 1);
setCount(prev => prev + 1);
```

- 첫 번째 업데이트 → 0 + 1 = 1
- 두 번째 업데이트 → 1 + 1 = 2

두 경우 모두 한 번의 렌더링에서 처리할 수 있다. 차이는 두 번째 업데이트에서 첫 번째 업데이트의 결과를 가지고 연산하느냐에 있다.

⇒ 배치 처리로 인해 두 번째 setCount가 무시되는 것은 아님

**게으른 초기화**

```tsx
const [items] = useState(getItems());
const [items2] = useState(() => getItems());
```

리렌더링 시 초기값을 사용하지 않는데 두 코드의 차이가 있을까?

첫 번째의 경우 `useState`를 호출하기 위해 인자로 전달할 `getItems()`부터 실행해야 한다. 두 번째의 경우 함수 자체를 넘겨주기 때문에 리액트가 초기 상태를 구할 때 호출한다.

⇒ 초기값을 구하는 데 많은 연산이 필요한 경우 활용 가능

### useEffect

```tsx
useEffect(() => {
  const connection = connect(roomId);

  return () => connection.disconnect();
}, [roomId]);
```

roomId가 1에서 2로 변경된 경우

1. roomId가 1인 방에 연결
2. roomId가 2로 변경되어 리렌더링 및 커밋
3. 이전 useEffect의 클린업 함수 실행 → 1번 방 연결 해제
4. 새로운 useEffect의 콜백 함수 실행 → 2번 방 연결

이미 roomId가 2로 변경됐는데 어떻게 1번 방의 연결을 해제할 수 있을까?

1장에서 정리했던 클로저와 동일하다. 이전 렌더링에서 반환한 클린업 함수는 당시 생성한 `connection`을 참조하고 있다.

⇒ 클린업 함수는 언마운트 시점 외에도 의존성이 변경되어 다음 콜백 함수를 실행하기 전에 호출된다.

| 의존성 | 일반적인 실행 조건 |
| --- | --- |
| 생략 | 매 커밋 이후 |
| `[]` | 마운트 이후 |
| `[value]` | 마운트 및 의존성 변경 이후 |

의존성 배열의 각 값을 `Object.is`로 비교한다. 개발 환경에서 Strict Mode를 적용한 경우 최초 마운트 시 연결 → 해제 → 연결 과정이 추가로 확인될 수 있다.

**아래의 경우에도 useEffect가 필요할까?**

```tsx
const [filteredItems, setFilteredItems] = useState<Item[]>([]);

useEffect(() => {
  setFilteredItems(items.filter(item => item.checked));
}, [items]);
```

items가 변경되어 렌더링 → 커밋 → useEffect 실행 → setFilteredItems 호출 → 다시 렌더링

```tsx
const filteredItems = items.filter(item => item.checked);
```

이미 렌더링 과정에서 구할 수 있는 값인데 굳이 상태를 추가하고 렌더링을 한 번 더 진행할 필요가 있을까?

⇒ 위와 같이 구독을 연결하고 해제하는 경우에는 useEffect를 사용하고, 기존 props나 state로 계산 가능한 값은 렌더링 시점에 계산하면 된다.

### useMemo와 useCallback

```tsx
const filteredItems = useMemo(() => items.filter(item => item.checked), [items]);
const handleSave = useCallback(() => save(id), [id]);
```

- useMemo → 연산 결과를 메모이제이션
- useCallback → 함수 자체를 메모이제이션

```tsx
useCallback(() => save(id), [id]);
useMemo(() => () => save(id), [id]);
```

위 두 코드는 동일한 역할을 한다.

useCallback을 사용하는 경우에도 컴포넌트가 실행될 때 인자로 전달하는 함수는 새롭게 생성된다. 다만 의존성이 동일하다면 이전에 저장해 둔 함수의 참조를 반환한다.

⇒ memo가 적용된 자식 컴포넌트에 함수를 props로 전달하는 경우 등 참조값의 변경으로 인해 불필요한 작업이 발생하는지 확인해 볼 필요가 있다.

### useRef

```tsx
const count = useRef(0);

function handleClick() {
  count.current += 1;
  console.log(count.current);
}
```

버튼을 3번 클릭하면 콘솔에는 1, 2, 3이 순서대로 노출된다. 중간에 리렌더링이 발생하더라도 동일한 ref 객체를 참조하기 때문에 값이 유지된다.

DOM에 접근하거나 타이머 ID와 같이 화면에 노출할 필요가 없는 값을 저장할 때 사용한다.

⇒ useState와 마찬가지로 리렌더링 시에도 값을 유지하지만 current의 변경 자체가 리렌더링을 발생시키지는 않음

### 그 외의 훅

| 훅 | 역할 |
| --- | --- |
| useContext | 상위 컴포넌트 중 가장 가까운 해당 Provider의 값을 구독. 값이 변경되면 memo를 적용한 컴포넌트도 리렌더링될 수 있다. |
| useReducer | 현재 상태와 action을 인자로 받아 다음 상태를 반환하는 reducer로 상태 변경 로직을 분리 |
| useImperativeHandle | 부모 컴포넌트에서 ref를 통해 접근할 수 있는 값이나 메서드를 직접 지정 |
| useLayoutEffect | DOM 변경 이후 브라우저가 Paint하기 전에 동기적으로 실행. DOM의 크기를 측정하고 위치를 보정하는 경우 등에 사용 |
| useDebugValue | 사용자 정의 훅의 디버깅 정보를 React DevTools에 노출 |

### 훅의 규칙

- 리액트 함수형 컴포넌트 혹은 사용자 정의 훅에서 호출
- 조건문, 반복문 내부나 조건부 return 이후에 훅을 호출하지 않고 최상위에서 호출

## 3.2 사용자 정의 훅과 고차 컴포넌트

```tsx
function useToggle() {
  const [isOpen, setIsOpen] = useState(false);

  return [isOpen, () => setIsOpen(prev => !prev)] as const;
}

function Header() {
  const [isMenuOpen, toggleMenu] = useToggle();
  const [isModalOpen, toggleModal] = useToggle();

  // ...
}
```

동일한 컴포넌트에서 동일한 사용자 정의 훅을 두 번 호출했다. 이때 toggleMenu를 실행하면 모달도 같이 열릴까?

useToggle 내부의 useState도 결국 Header에서 두 번 호출한 것과 동일하다. 각각 별개의 상태를 가지게 된다.

⇒ 사용자 정의 훅을 통해 공통으로 사용할 수 있는 부분은 상태를 변경하는 로직

고차 컴포넌트는 컴포넌트를 인자로 받아 새로운 컴포넌트를 반환하는 함수. 로그인 여부에 따라 전달받은 컴포넌트를 노출하거나 로그인 페이지를 노출하는 등 렌더링 로직까지 공통으로 처리하는 경우 활용할 수 있다.

---

# React Hooks Deep Dive

React 19.2.0 기준

## 1. Fiber와 Hook

2장에서 Fiber의 `memoizedState`에 Hook이 연결 리스트 형태로 관리되는 것을 확인했다.

그렇다면 위에서 작성한 Header의 경우 어떤 형태로 저장될까?

```mermaid
flowchart LR
    F[Header Fiber] -->|memoizedState| H1["Hook 1 (isMenuOpen)"]
    H1 -->|next| H2["Hook 2 (isModalOpen)"]
    H2 -->|next| N[null]
```

useToggle에 대한 Fiber가 별도로 생성되는 것도 아니고 useToggle 자체가 하나의 Hook 노드로 추가되는 것도 아니다. 내부에서 호출한 두 개의 useState가 Header의 Fiber에 연결된다.

| Hook 객체 속성 | 역할 |
| --- | --- |
| `memoizedState` | 해당 훅이 기억하는 데이터 |
| `baseState` | 상태 업데이트 재계산의 기준값 |
| `baseQueue` | 재계산에 필요한 업데이트 목록 |
| `queue` | 새로운 상태 업데이트 요청 등을 관리 |
| `next` | 다음 Hook 객체 참조 |

**Fiber에도 memoizedState가 있고 Hook에도 memoizedState가 있다.**

- 함수형 컴포넌트의 Fiber.memoizedState → 첫 번째 Hook 객체
- 각각의 Hook.memoizedState → 해당 Hook에서 관리하는 값

| Hook | memoizedState |
| --- | --- |
| useState | 현재 상태값 |
| useMemo | [연산 결과, 의존성 배열] |
| useCallback | [함수, 의존성 배열] |
| useRef | { current } 객체 |
| useEffect | Effect 객체 |

useContext와 같이 별도의 Hook 노드를 추가하지 않는 경우도 있다.

## 2. 이전 렌더링의 Hook을 어떻게 가져올까?

### 2.1 Dispatcher

```tsx
const [isOpen, setIsOpen] = useState(false);
```

최초 렌더링과 리렌더링 시 호출하는 함수는 동일한데 언제 초기값을 사용하고 언제 기존 값을 가져올까?

리액트는 `renderWithHooks`에서 함수형 컴포넌트를 실행하기 전에 렌더링 상황에 맞는 Dispatcher를 설정한다.

| 공개 API | 최초 마운트 | 일반적인 업데이트 |
| --- | --- | --- |
| `useState` | `mountState` | `updateState` |
| `useEffect` | `mountEffect` | `updateEffect` |
| `useMemo` | `mountMemo` | `updateMemo` |
| `useRef` | `mountRef` | `updateRef` |

### 2.2 Current Fiber와 Work In Progress Fiber

메뉴를 열기 위해 toggleMenu를 호출한 경우

```mermaid
flowchart TD
    C[Current Fiber] <-->|alternate| W[Work In Progress Fiber]
    C -->|memoizedState| C1["isMenuOpen = false"] -->|next| C2["isModalOpen = false"]
    W -->|memoizedState| W1["isMenuOpen = true"] -->|next| W2["isModalOpen = false"]
```

- `currentlyRenderingFiber` → 현재 작업 중인 Work In Progress Fiber
- `currentHook` → Current Fiber에서 참조 중인 Hook
- `workInProgressHook` → Work In Progress Fiber에서 작업 중인 Hook

리렌더링 시 `currentlyRenderingFiber.alternate`를 통해 Current Fiber에 접근할 수 있다.

첫 번째 useState 호출 시 Current Fiber의 memoizedState를 통해 첫 번째 Hook을 가져오고, 두 번째 useState 호출 시 이전 Hook의 next를 통해 다음 Hook을 가져온다. 이를 기반으로 Work In Progress Fiber의 Hook 리스트를 구성한다.

만약 첫 번째 useToggle만 조건문으로 감싸고 다음 렌더링에서 호출하지 않는다면?

| 호출 순서 | 최초 렌더링 | 리렌더링 |
| --- | --- | --- |
| 첫 번째 useState | isMenuOpen | isModalOpen |
| 두 번째 useState | isModalOpen | 호출 누락 |

⇒ 리액트 입장에서는 첫 번째로 호출한 useState가 메뉴에 대한 상태인지 모달에 대한 상태인지 알 수 없다. 따라서 사용자 정의 훅도 호출 순서가 동일해야 한다.

## 3. Update Queue

### 3.1 setState는 어떤 Hook의 상태를 변경해야 하는지 어떻게 알까?

Hook은 호출 순서대로 가져온다고 했는데 이벤트 핸들러에서 toggleModal만 실행하는 경우에는 첫 번째 Hook을 거치지 않고 어떻게 두 번째 Hook에 접근할 수 있을까?

```tsx
// mountState
const dispatch = dispatchSetState.bind(null, currentlyRenderingFiber, queue);
queue.dispatch = dispatch;
```

최초 마운트 시점에 이미 Fiber와 해당 Hook의 queue를 바인딩해서 반환한다.

```mermaid
flowchart LR
    H1["Hook 1 (메뉴)"] -->|next| H2["Hook 2 (모달)"]
    H1 -->|queue| Q1[Queue 1]
    H2 -->|queue| Q2[Queue 2]
    S1[메뉴 setIsOpen] --> Q1
    S2[모달 setIsOpen] --> Q2
```

⇒ 리렌더링 시에도 기존 queue에 저장된 dispatch를 반환하기 때문에 setState 함수의 참조값이 유지된다.

### 3.2 Hook의 next와 Update의 next

```tsx
setCount(prev => prev + 1);
setCount(prev => prev + 1);
setCount(prev => prev + 1);
```

- useState를 3번 호출 → Hook 객체 3개
- 하나의 useState에서 반환한 setCount를 3번 호출 → 해당 Hook의 queue에 Update 객체 3개 등록

```mermaid
flowchart LR
    H[Hook] -->|queue| Q[Update Queue]
    Q -->|pending| C[Update 3]
    C -->|next| A[Update 1] -->|next| B[Update 2] -->|next| C
```

pending은 마지막에 추가된 Update를 참조한다. 원형 연결 리스트이므로 `pending.next`를 통해 첫 번째 Update에 바로 접근할 수 있다.

각각의 Update에는 전달한 값 혹은 함수인 action과 해당 작업의 우선순위를 구분하기 위한 lane 등이 저장된다.

```tsx
function basicStateReducer(state, action) {
  return typeof action === 'function' ? action(state) : action;
}
```

처음 useState에서 살펴본 예제를 위 함수에 대입해 보면

```tsx
basicStateReducer(0, 1); // 1
basicStateReducer(1, 1); // 1

basicStateReducer(0, prev => prev + 1); // 1
basicStateReducer(1, prev => prev + 1); // 2
```

이전 상태와 다음 상태가 `Object.is`로 동일한 경우 리액트는 렌더링을 생략할 수도 있다.

## 4. Lane

```tsx
function handleChange(e) {
  const value = e.target.value;

  setInput(value);

  startTransition(() => {
    setQuery(value);
  });
}
```

검색어를 입력할 때마다 검색 결과가 노출되는 경우를 생각해 보자.

검색 결과를 렌더링하는 데 오래 걸린다고 해서 input에 입력한 값까지 늦게 노출될 필요가 있을까?

- setInput → 사용자가 입력한 값을 바로 노출
- setQuery → 검색 결과를 렌더링하는 도중 새로운 입력이 발생하면 해당 렌더링을 중단하고 입력에 대한 작업을 먼저 처리할 수 있음

이때 startTransition에 전달한 콜백 함수 자체는 바로 실행된다. 콜백 내부에서 오래 걸리는 자바스크립트 연산을 실행한다고 해서 해당 연산을 리액트가 나누어 처리해 주지는 않는다.

### 4.1 Lane은 언제 결정되는가

동일한 setCount를 클릭 이벤트에서 호출할 수도 있고 startTransition 내부에서 호출할 수도 있다.

⇒ useState를 선언하는 시점에는 해당 상태가 어떤 우선순위로 업데이트될지 알 수 없다. setCount를 호출하는 시점에 실행 환경에 따라 Lane이 결정된다.

| 상황 | 대표 Lane (실행 문맥에 따라 달라짐) |
| --- | --- |
| 클릭, 키보드 입력 | SyncLane |
| 스크롤, 마우스 이동 | InputContinuousLane |
| 일반적인 타이머·비동기 응답 | DefaultLane |
| `startTransition` 내부의 업데이트 | Transition 계열 Lane |
| Suspense 재시도 | Retry 계열 Lane 등 |

Lane은 Hook 외에도 클래스 컴포넌트의 setState, Suspense 재시도 등에서도 사용된다.

| 속성 | 역할 |
| --- | --- |
| `Update.lane` | 개별 업데이트의 Lane |
| `Fiber.lanes` / `childLanes` | 해당 Fiber / 하위 트리에 남은 작업 집합 |
| `root.pendingLanes` | Root에 대기 중인 작업 집합 |
| `renderLanes` | 이번 렌더링에서 처리할 작업 집합 |

### 4.2 왜 비트 연산을 사용할까?

하나의 Fiber에 처리해야 할 작업이 여러 개 있는 경우 각각의 Lane을 어떻게 저장할까?

리액트에서는 31개의 비트를 사용해 여러 Lane을 하나의 숫자로 관리한다.

```ts
// 비트 위치는 임의로 지정
const SyncLane = 0b0001;
const TransitionLane = 0b0100;

const lanes = SyncLane | TransitionLane; // 0101
lanes & SyncLane; // 0001
lanes & ~SyncLane; // 0100
lanes & -lanes; // 0001
```

- OR 연산 → 두 작업을 모두 추가
- AND 연산 → 해당 작업의 포함 여부 확인
- NOT과 AND 연산 → 처리한 작업 제거
- `lanes & -lanes` → 1로 설정된 비트 중 가장 오른쪽 비트만 추출

⇒ 여러 작업이 있더라도 배열을 순회하지 않고 비트 연산을 통해 어떤 작업이 남아 있는지 확인할 수 있다.

실제 다음 렌더링에서 처리할 Lane을 결정할 때는 작업의 중단 여부나 만료 여부, 함께 처리해야 하는 작업 등도 고려한다.

## 5. 우선순위가 높은 작업부터 처리하면 상태값이 달라지지 않을까?

2장에서 살펴본 예제는 모두 이전 값에 1을 더하는 형태였다. 더하기만 하는 경우에는 순서를 변경해도 결과가 동일하다.

그렇다면 중간에 곱하기가 들어가는 경우는?

```tsx
// count의 초기값은 10
setCount(prev => prev + 5); // A

startTransition(() => {
  setCount(prev => prev * 2); // B
  setCount(prev => prev + 4); // C
});

setCount(prev => prev + 3); // D

startTransition(() => {
  setCount(prev => prev * 2); // E
});
```

등록된 순서대로 처리했을 때 기대하는 결과값은 74이다.

`10 → 15 → 30 → 34 → 37 → 74`

### 5.1 첫 번째 렌더링

우선순위가 높은 A, D만 먼저 처리한다고 가정

| Update | 연산 | Lane | 첫 렌더링 |
| --- | --- | --- | --- |
| A | +5 | 높음 | 10 → 15 |
| B | ×2 | 낮음 | 건너뜀 (15 유지) |
| C | +4 | 낮음 | 건너뜀 (15 유지) |
| D | +3 | 높음 | 15 → 18 |
| E | ×2 | 낮음 | 건너뜀 (18 유지) |

첫 번째 렌더링 결과가 커밋되면 화면에 노출되는 값은 18이다.

이제 남아 있는 B, C, E만 처리하면 되지 않을까?

`18 → 36 → 40 → 80`

원래 B에서 15에 2를 곱해야 하는데 D까지 더해진 18에 2를 곱하면서 결과가 달라진다.

### 5.2 baseState와 baseQueue

처음 Hook 객체를 살펴봤을 때 memoizedState 외에도 baseState와 baseQueue가 존재했다.

- memoizedState → 이번 렌더링에서 계산한 값인 18
- baseState → 최초로 건너뛴 작업인 B 직전까지 계산한 값인 15
- baseQueue → B, C, D, E

**이미 처리한 D가 왜 baseQueue에 포함되어 있을까?**

다음 렌더링에서 계산을 시작할 값은 18이 아닌 15이다. 15에는 D에서 더한 3이 포함되어 있지 않기 때문에 D도 기존 순서에 맞게 다시 처리해야 한다.

이때 복사한 D의 lane은 `NoLane`(0)으로 설정하여 이후 우선순위 비교 시 건너뛰지 않도록 한다.

### 5.3 두 번째 렌더링

추가로 등록된 업데이트가 없고 남은 작업을 모두 처리하는 경우

```mermaid
flowchart LR
    A["A (+5) → 15"] --> D1["D (+3) → 18"]
    A -->|baseState| B["B (×2) → 30"]
    B --> C["C (+4) → 34"] --> D2["D (+3) → 37"] --> E["E (×2) → 74"]
```

| 속성 | 첫 커밋 이후 | 모든 업데이트 처리 후 |
| --- | --- | --- |
| `memoizedState` | 18 | 74 |
| `baseState` | 15 | 74 |
| `baseQueue` | B, C, D, E | null |

새롭게 등록된 업데이트가 있다면 기존 baseQueue 뒤에 pending 업데이트를 연결해서 처리한다.

⇒ 먼저 처리한 작업이라도 중간에 건너뛴 작업이 있다면 해당 시점부터 기존 순서대로 다시 계산한다. 이를 Rebasing이라고 한다.

위 예제에서 D를 한 번만 등록했지만 상태를 계산하는 함수는 다시 실행될 수 있다. 만약 해당 함수 내부에서 API를 호출한다면 어떻게 될까?

⇒ setState에 전달하는 함수 역시 순수 함수로 작성해야 하는 이유

## 6. useEffect는 언제 실행되는가

### 6.1 Hook의 queue와 Fiber의 updateQueue

```tsx
const [roomId, setRoomId] = useState(1);

useEffect(() => {
  const connection = connect(roomId);

  return () => connection.disconnect();
}, [roomId]);
```

useState의 업데이트는 해당 Hook의 queue에서 관리한다. 그렇다면 useEffect의 콜백 함수도 해당 Hook의 queue에 저장될까?

```mermaid
flowchart TD
    F[Function Component Fiber] -->|memoizedState| S[useState Hook]
    S -->|queue| Q[State Update Queue]
    S -->|next| H[useEffect Hook]
    H -->|memoizedState| E[Effect]
    F -->|updateQueue| U[Function Component Update Queue]
    U -->|lastEffect| E
    E -->|next| E
```

useEffect Hook의 memoizedState가 참조하는 Effect 객체는 Fiber의 updateQueue에서도 참조한다. Effect 역시 원형 연결 리스트로 관리되므로 위와 같이 하나만 존재하는 경우 next는 자기 자신을 참조한다.

| Effect 속성 | 의미 |
| --- | --- |
| `tag` | 종류 및 실행 필요 여부를 나타내는 비트 플래그 |
| `create` / `deps` | setup 함수와 의존성 배열 |
| `inst.destroy` | 이전 setup이 반환한 cleanup 함수 |
| `next` | 다음 Effect 참조 |

### 6.2 의존성 배열이 동일한 경우

roomId가 동일한 상태에서 부모 컴포넌트에 의해 리렌더링이 발생했다고 가정해 보자.

이때 useEffect 자체가 호출되지 않을까?

컴포넌트 함수가 다시 실행되므로 useEffect도 호출된다. 이전 Hook을 통해 기존 의존성 배열을 가져오고 현재 의존성 배열의 각 항목과 비교한다.

| 구분 | Effect의 tag | 연결 관련 동작 |
| --- | --- | --- |
| 최초 마운트 | `Passive \| HasEffect` | 1번 방 연결 |
| roomId가 1로 동일 | Passive | 기존 연결 유지 |
| roomId가 2로 변경 | `Passive \| HasEffect` | 1번 방 연결 해제 후 2번 방 연결 |

⇒ 의존성이 동일한 경우에도 Effect 객체는 리스트에 추가된다. 다만 해당 콜백을 실행해야 한다는 표시인 HasEffect가 빠진다.

### 6.3 렌더링 과정에서 바로 연결하면 안 될까?

현재 1번 방에 접속해 있는 상태에서 2번 방에 대한 렌더링을 진행하던 도중 해당 작업이 폐기된다면?

렌더링 과정에서 바로 연결을 변경하는 경우 화면에는 여전히 1번 방이 노출되고 있지만 실제로는 2번 방에 연결되어 있는 상황이 발생할 수 있다.

- Render Phase → 다음 상태 계산, 의존성 비교 및 Effect 등록, 자식 Fiber 재조정
- Commit Phase → 필요한 DOM 변경, Current Tree 전환 및 useLayoutEffect 처리
- Passive Effect 처리 → 이전 클린업 함수 실행 후 새로운 useEffect 콜백 함수 실행

useLayoutEffect는 브라우저의 Paint 이전에 동기적으로 실행되므로 작업이 오래 걸리면 화면 노출이 늦어질 수 있다. useEffect도 상황에 따라 Paint 이전에 실행될 수 있다.

⇒ 2번 방에 대한 렌더링을 몇 번 시도했더라도 실제로 커밋되지 않았다면 기존 1번 방의 연결을 끊을 필요가 없다.
