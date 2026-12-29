# 02회차. 리액트 핵심 요소 깊게 살펴보기

## 2.2 가상 DOM과 리액트 Fiber

일반적인 브라우저 렌더링 방식

HTML Parsing → CSS Parsing → Render Tree → Layout → Paint → Composite

### 가상 DOM의 탄생 배경

- SPA가 복잡해지며 개발자가 직접 DOM 변경을 관리하기 어려워짐
- UI의 변경 사항을 JS 수준에서 계산하고 필요한 DOM 변경을 적용하기 위한 방식
- 가상 DOM이 실제 DOM보다 항상 빠른 것은 아님

⇒ 가상 DOM의 목적은 무조건적인 성능 향상이 아닌, 복잡한 UI 업데이트를 선언적이고 효율적으로 관리하는 것

### 리액트 Fiber

리액트가 컴포넌트의 상태와 렌더링 작업을 관리하기 위해 사용하는 자바스크립트 객체

| 주요 속성 | 역할 |
| --- | --- |
| `child` | 첫 번째 자식 Fiber |
| `sibling` | 다음 형제 Fiber |
| `return` | 부모 Fiber |
| `type` | 컴포넌트 또는 요소의 유형 |
| `stateNode` | DOM 또는 클래스 인스턴스 등의 참조 |
| `pendingProps` | 새롭게 처리할 props |
| `memoizedProps` | 이전에 처리한 props |
| `memoizedState` | 처리된 상태 정보 |
| `updateQueue` | 업데이트 작업 정보 |
| `alternate` | 대응하는 다른 Fiber |
| `lanes` | 업데이트 우선순위 정보 |

Fiber 아키텍처의 주요 특징

- 렌더링 작업을 작은 단위로 분할할 수 있다.
- 작업에 우선순위를 부여할 수 있다.
- 동시성 렌더링에서 작업을 중단하거나 재개할 수 있다.
- 더 이상 필요하지 않은 렌더링 작업을 폐기할 수 있다.

**더블 버퍼링**

- Current Tree : 현재 커밋된 Fiber 트리
- Work In Progress Tree : 다음 업데이트를 위해 작업 중인 Fiber 트리
- 작업이 완료되고 커밋되면 Work In Progress Tree가 새로운 Current Tree가 된다.

하나의 트리만 사용하면서 작업 도중 기존 정보를 변경한다면, 렌더링을 중단하거나 취소했을 때 기존 정보를 유지하기 어려움.

두 트리를 활용해서 현재 화면과 커밋된 상태를 유지하면서 다음 렌더링을 진행하고, 필요에 따라 작업을 중단하거나 폐기할 수 있다.

⇒ 가상 DOM은 UI를 자바스크립트로 표현하는 개념, Fiber는 이러한 UI의 업데이트 작업을 관리하는 내부 자료구조이자 아키텍처

## 2.4 렌더링은 어떻게 일어나는가

props와 state 등을 기반으로 어떤 UI를 반환할지 계산하는 과정

리액트의 렌더링과 브라우저의 렌더링은 다른 개념. 컴포넌트가 리렌더링되어도 실제 DOM이 반드시 변경되는 것은 아님.

⇒ 리액트에서의 리렌더링은 컴포넌트가 UI를 다시 계산한다는 것이지, 실제 DOM을 다시 생성한다는 것은 아니다.

컴포넌트 실행을 통해 React Element를 얻고, 기존 Fiber를 기반으로 재조정하여 어떤 요소를 유지하고 수정하고 제거할지 결정. 같은 부모 아래에서 요소의 type과 key, 위치는 기존 컴포넌트의 정체성을 유지할지 결정하는 중요한 기준

- Render Phase → 컴포넌트 실행, React Element 생성, 재조정 등 변경 사항 계산
- Commit Phase → 계산된 변경 사항을 실제 DOM에 적용하고 ref 및 Layout Effect 등을 처리

## 2.5 메모이제이션

이전 연산의 결과나 참조를 기억하고 재사용하여 불필요한 작업을 줄이는 최적화 기법

⇒ 메모이제이션 자체에도 비용이 있다. (의존성 비교, 메모리 사용, 코드 복잡도 증가 등)

---

# React Fiber Deep Dive

React 18.2.0 기준. 아래 코드는 내부 동작을 이해하기 위해 단순화한 형태.

## 1. Fiber 탄생 배경

### 1.1 기존 Stack Reconciler의 한계

React 16 이전에는 Stack Reconciler 사용

```tsx
function reconcile(node) {
  updateComponent(node);

  node.children.forEach(child => {
    reconcile(child);
  });
}
```

⇒ 재귀적으로 처리하는 구조. 한번 작업을 시작하면 재귀 작업이 끝날 때까지 메인 스레드를 점유한다.

컴포넌트가 많거나 연산이 오래 걸리는 경우 사용자 입력에 즉시 대응하기 어렵다.

### 1.2 Fiber Reconciler의 등장

Fiber는 실행 중인 자바스크립트 함수를 강제로 중단하는 것이 아닌, 작업을 작은 단위로 나누고 단위 작업 사이에 제어권을 양보할 수 있도록 하는 구조.

```mermaid
flowchart LR
    A[작업 A] --> B[작업 B]
    B --> Y[메인 스레드 양보]
    Y --> I[사용자 입력 처리]
    I --> C[작업 C]
    C --> D[작업 D]
```

React 16부터 Fiber 아키텍처가 도입되었고, 이를 기반으로 React 18에서는 동시성 렌더링 기능이 본격적으로 제공되었다.

동시성 렌더링은 여러 작업을 실제로 동시에 실행하는 병렬 처리와는 다르다. 렌더링 작업을 중단하거나 재개하고, 우선순위에 따라 다른 작업을 먼저 처리할 수 있는 방식.

예를 들어 검색 결과를 렌더링하는 도중 새로운 사용자 입력이 들어오면, 메인 스레드를 양보한 뒤 긴급한 입력을 먼저 처리하고 필요 없어진 렌더링을 폐기할 수 있다.

⇒ Fiber는 컴포넌트의 정보를 담는 객체임과 동시에, 리액트가 관리하는 렌더링 작업의 단위

## 2. Fiber의 자료구조

### 2.1 Fiber 객체의 역할

```tsx
interface Fiber {
  // 컴포넌트 식별
  tag: WorkTag;
  key: string | null;
  elementType: any;
  type: any;
  stateNode: any;

  // 트리 구조
  return: Fiber | null;
  child: Fiber | null;
  sibling: Fiber | null;
  index: number;

  // 상태 관리
  pendingProps: any;
  memoizedProps: any;
  memoizedState: any;
  updateQueue: any;
  dependencies: any;

  // 변경 사항 관리
  flags: Flags;
  subtreeFlags: Flags;
  deletions: Fiber[] | null;

  // 작업 우선순위
  lanes: Lanes;
  childLanes: Lanes;

  // 더블 버퍼링
  alternate: Fiber | null;
}
```

Fiber는 단순하게 컴포넌트의 정보만 가지고 있는 객체가 아닌, 렌더링 작업에 필요한 정보를 관리하는 객체

- 컴포넌트 식별 및 트리 구조 관리
- 상태와 props 관리
- 업데이트 작업 및 우선순위 관리
- 커밋 단계에서 처리해야 하는 작업 관리

모든 Fiber가 함수형 컴포넌트를 의미하는 것은 아님. DOM 요소, Fragment, Suspense 등도 Fiber로 표현되며 `tag`를 통해 구분한다.

| WorkTag | 값 | 의미 |
| --- | ---: | --- |
| FunctionComponent | 0 | 함수형 컴포넌트 |
| ClassComponent | 1 | 클래스형 컴포넌트 |
| HostRoot | 3 | 렌더링 트리의 루트 |
| HostComponent | 5 | div, button 등의 DOM 요소 |
| HostText | 6 | 텍스트 노드 |
| Fragment | 7 | Fragment |
| SuspenseComponent | 13 | Suspense |
| MemoComponent | 14 | 메모이제이션 컴포넌트 |

`stateNode` 또한 Fiber의 유형에 따라 다른 값을 참조한다.

- HostComponent → 실제 DOM 객체
- ClassComponent → 클래스 인스턴스
- FunctionComponent → 일반적으로 null
- HostRoot → FiberRoot 객체

⇒ Fiber 트리와 실제 DOM 트리가 일대일로 대응하는 것은 아니다.

## 3. Fiber의 트리 순회 방식

### 3.1 Linked List 기반의 트리 구조

일반적인 트리 자료구조는 자식 요소들을 배열로 관리할 수 있다.

```tsx
const node = {
  name: 'A',
  children: [B, C, D],
};
```

Fiber는 첫 번째 자식, 다음 형제, 부모에 대한 참조를 통해 트리를 구성한다.

```tsx
A.child = B;

B.sibling = C;
C.sibling = D;

B.return = A;
C.return = A;
D.return = A;
```

```mermaid
flowchart TD
    A -->|child| B
    B -->|sibling| C
    C -->|sibling| D
    B -.->|return| A
    C -.->|return| A
    D -.->|return| A
```

재귀 호출의 경우 자바스크립트의 Call Stack을 통해 이전 작업 위치를 기억하지만, Fiber는 객체의 참조를 통해 다음 작업 위치를 파악할 수 있다.

⇒ 재귀 호출 스택에만 의존하지 않고 리액트가 직접 작업 위치와 실행 흐름을 관리할 수 있다.

### 3.2 beginWork와 completeWork

Fiber의 렌더링 작업은 크게 두 가지로 구분

| 함수 | 역할 |
| --- | --- |
| `beginWork` | 현재 Fiber를 처리하고 자식 Fiber를 준비 |
| `completeWork` | 현재 Fiber의 작업을 마무리하고 변경 사항을 정리 |

**beginWork**

- 컴포넌트 실행 및 Hooks 처리
- 새로운 React Element를 얻고 기존 자식 Fiber와 재조정
- 다음에 처리할 자식 Fiber 반환

**completeWork**

- DOM 객체 생성 및 업데이트 준비
- 커밋 단계에서 필요한 변경 사항 정리
- 하위 Fiber의 작업 정보를 상위 Fiber로 전파

```mermaid
flowchart TD
    A --> B
    A --> C
    B --> D
    B --> E
```

```text
beginWork(A)
  beginWork(B)
    beginWork(D)
    completeWork(D)
    beginWork(E)
    completeWork(E)
  completeWork(B)
  beginWork(C)
  completeWork(C)
completeWork(A)
```

자식 작업이 존재하는 경우 아래로 이동하고, 자식의 작업이 완료되면 `sibling`을 확인. 더 이상 형제가 없다면 `return`을 통해 부모로 이동한다.

⇒ 전체 트리를 순회하는 경우 깊이 우선 탐색(DFS)과 유사한 구조를 가진다.

### 3.3 Work Loop

실제 리액트의 동시성 렌더링 작업 루프를 단순화한 코드

```tsx
function workLoopConcurrent() {
  while (workInProgress !== null && !shouldYield()) {
    performUnitOfWork(workInProgress);
  }
}
```

```tsx
function performUnitOfWork(fiber) {
  const current = fiber.alternate;
  const next = beginWork(current, fiber, renderLanes);

  fiber.memoizedProps = fiber.pendingProps;

  if (next === null) {
    completeUnitOfWork(fiber);
  } else {
    workInProgress = next;
  }
}
```

- `shouldYield()` : 메인 스레드의 제어권을 양보해야 하는지 확인
- `workInProgress` : 다음에 처리할 Fiber를 참조하는 변수

재귀적으로 모든 작업을 끝낼 필요 없이, 다음 작업 위치를 기억하고 반복문을 종료할 수 있다.

⇒ 동시성 렌더링에서 작업을 중단하고 이후에 재개하거나, 더 높은 우선순위의 작업을 먼저 처리할 수 있는 이유

단, 모든 렌더링이 중단 가능한 것은 아니며, 이미 실행 중인 컴포넌트 함수 내부의 연산을 강제로 중단하는 것도 아니다.

## 4. Double Buffering의 실제 구현

### 4.1 alternate

Current Fiber와 Work In Progress Fiber는 `alternate`라는 속성을 통해 서로를 참조한다.

```mermaid
flowchart LR
    subgraph Current
        A[App] --> B[Counter] --> C[button]
    end
    subgraph WIP[Work In Progress]
        A2[App] --> B2[Counter] --> C2[button]
    end
    A <-.->|alternate| A2
    B <-.->|alternate| B2
    C <-.->|alternate| C2
```

`createWorkInProgress`를 통해 기존 Fiber에 대응하는 Fiber를 생성하거나 재사용한다.

```tsx
function createWorkInProgress(current, pendingProps) {
  let wip = current.alternate;

  if (wip === null) {
    wip = createFiber(
      current.tag,
      pendingProps,
      current.key,
      current.mode
    );

    wip.alternate = current;
    current.alternate = wip;
  } else {
    wip.pendingProps = pendingProps;
    wip.flags = NoFlags;
    wip.subtreeFlags = NoFlags;
    wip.deletions = null;
  }

  wip.memoizedState = current.memoizedState;
  wip.memoizedProps = current.memoizedProps;
  wip.updateQueue = current.updateQueue;

  return wip;
}
```

리액트는 렌더링할 때마다 전체 Fiber 객체를 새롭게 생성하는 것이 아닌, `alternate`에 대응하는 객체가 있다면 재사용하는 구조. 모든 정보를 깊은 복사하는 것도 아니다.

### 4.2 커밋 이후의 Fiber 트리

```tsx
root.current = finishedWork;
```

커밋 과정에서 FiberRoot의 current 참조를 변경한다.

| 시점 | Fiber A | Fiber B |
| --- | --- | --- |
| 렌더링 전 및 진행 중 | Current (count: 0) | Work In Progress (count: 1) |
| 커밋 이후 | 다음 작업에 재사용 가능 | Current (count: 1) |
| 다음 렌더링 | Work In Progress | Current |

기존 Current Fiber는 다음 렌더링에서 Work In Progress Fiber로 재사용될 수 있다.

⇒ 두 Fiber의 역할을 번갈아 변경하며 현재 상태를 보존하고 다음 렌더링을 준비하는 구조

## 5. Fiber와 Hooks의 관계

### 5.1 useState의 상태는 어디에 저장되는가

함수형 컴포넌트는 렌더링이 발생할 때마다 함수 자체가 다시 실행된다. 하지만 `useState`의 값은 초기화되지 않는다.

```tsx
function Counter() {
  const [count, setCount] = useState(0);
  const [name, setName] = useState('React');
  const ref = useRef(null);

  return <div>{count}</div>;
}
```

실제 상태는 컴포넌트 함수의 지역 변수가 아닌, Fiber의 `memoizedState`에 연결된 Hook 객체를 통해 관리된다.

```tsx
interface Hook {
  memoizedState: any;
  baseState: any;
  baseQueue: Update | null;
  queue: UpdateQueue | null;
  next: Hook | null;
}
```

```mermaid
flowchart TD
    F[Counter Fiber] -->|memoizedState| H1["Hook 1: useState / 0"]
    H1 -->|next| H2["Hook 2: useState / React"]
    H2 -->|next| H3["Hook 3: useRef / current: null"]
    H3 -->|next| N[null]
```

Fiber의 `memoizedState`는 Hook 연결 리스트의 첫 번째 노드를 참조하고, 각각의 Hook은 `next`를 통해 다음 Hook을 참조한다.

⇒ 함수가 다시 실행되더라도 기존 Fiber에 연결된 상태를 기반으로 Hook의 값을 가져올 수 있다.

### 5.2 Hooks를 조건문에서 사용할 수 없는 이유

```tsx
function App({ visible }) {
  const [count] = useState(0);

  if (visible) {
    const [name] = useState('React');
  }

  const [age] = useState(26);
}
```

| 호출 순서 | 최초 렌더링 (visible = true) | 다음 렌더링 (visible = false) |
| --- | --- | --- |
| Hook 1 | count | count |
| Hook 2 | name | age |
| Hook 3 | age | 호출 누락 |

리액트는 변수명을 기준으로 Hook의 상태를 구분하는 것이 아닌, Hook의 호출 순서를 기준으로 이전 상태를 찾는다.

조건문에 의해 Hook 호출 순서가 달라지는 경우 기존 Hook과 정상적으로 대응할 수 없으며, 리액트에서 오류가 발생할 수 있다.

⇒ React 18에서 일반적인 Hooks의 호출 순서가 항상 일정해야 하는 이유는 내부적으로 연결 리스트 등을 기반으로 상태를 관리하기 때문

## 6. 상태 업데이트와 스케줄링

### 6.1 setState의 동작 방식

```tsx
function Counter() {
  const [count, setCount] = useState(0);

  return (
    <button onClick={() => setCount(count + 1)}>
      {count}
    </button>
  );
}
```

`setCount`를 호출한다고 해서 현재 렌더링의 count 값을 직접 변경하는 것은 아니다.

새로운 상태에 대한 업데이트 작업을 등록하고, 리액트가 해당 업데이트를 처리할 수 있도록 스케줄링한다.

```mermaid
flowchart TD
    A[setCount 호출] --> B[dispatchSetState: Update 생성 및 Lane 결정]
    B --> C[enqueueConcurrentHookUpdate: 업데이트 등록]
    C --> D[scheduleUpdateOnFiber: 루트에 작업 예약]
    D --> E[ensureRootIsScheduled: 작업 스케줄링]
    E --> F[Render Phase: 상태 계산 및 재조정]
    F --> G[Commit Phase: 변경 사항 반영]
```

일반적인 상태 업데이트의 처리 과정이며, 동일한 상태에 대한 eager bailout 등에서는 일부 과정이 생략될 수 있다.

### 6.2 Update Queue

```tsx
setCount(count => count + 1);
setCount(count => count + 1);
setCount(count => count + 1);
```

각각의 상태 업데이트는 큐에 등록되고 렌더링 과정에서 처리된다.

Update Queue의 pending 업데이트들은 원형 연결 리스트 형태로 관리된다.

```mermaid
flowchart LR
    U1["Update 1: c + 1"] --> U2["Update 2: c + 1"]
    U2 --> U3["Update 3: c + 1"]
    U3 --> U1
    P[pending] -.-> U3
```

초기값이 0이라면 등록된 업데이트를 순서대로 처리하여 새로운 상태를 계산한다.

`0 → 1 → 2 → 3`

업데이트의 우선순위에 따라 현재 렌더링에서 처리하지 않는 작업은 이후에 처리할 수 있도록 보존한다.

⇒ setState는 상태를 직접 변경하는 함수라기보다는, 상태를 업데이트하기 위한 작업을 요청하는 함수
