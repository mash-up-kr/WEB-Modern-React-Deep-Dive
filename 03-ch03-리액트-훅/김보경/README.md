# 03장. 리액트 훅 깊게 살펴보기

## 3.1 리액트의 모든 훅 파헤치기

### 3.1.1 useState

#### useState 구현 살펴보기

- "클로저는 함수와 그 함수가 선언된 렉시컬 환경과의 조합이다"
  - JS DeepDive에서 나왔던 MDN에 작성된 클로저의 정의 입니다.
  - 클로저는 outer func 보다 오래 살아남은 inner func가, 생명주기가 이미 끝난 외부 함수의 변수를 계속 참조할 수 있는 현상 입니다.
  - 함수를 정의한 시점의 렉시컬 환경이 `[[Environment]]` 내부 슬롯에 저장되고 함수는 자신이 존재하는 동안 이 환경을 기억하므로, outer 함수의 실행 컨택스트가 제거되어도 그 렉시컬 환경은 GC되지 않고 있는것 입니다.
- 리액트에서도 useState에 클로저를 이용했습니다.
  - useState 내부에 선언된 함수가 useState가 호출된 이후에도 지역변수인 state를 계속 참조할 수 있다는 것을 의미합니다.

  ```ts
  const MyReact = (function () {
    // ReactFiberHooks.js의 모듈 전역 변수들
    let currentlyRenderingFiber = null; // 지금 렌더링 중인 컴포넌트(fiber)
    let workInProgressHook = null; // 훅 연결 리스트에서 지금 가리키는 훅
    let dispatcher = null; // ReactSharedInternals.H

    // setState(값) / setState(prev => 다음값) 둘 다 처리하는 기본 리듀서
    function basicStateReducer(state, action) {
      return typeof action === "function" ? action(state) : action;
    }

    // 첫 렌더: 훅 객체를 만들어 fiber.memoizedState 연결 리스트 끝에 붙인다
    function mountWorkInProgressHook() {
      const hook = { memoizedState: null, queue: null, next: null };
      if (workInProgressHook === null) {
        currentlyRenderingFiber.memoizedState = workInProgressHook = hook;
      } else {
        workInProgressHook = workInProgressHook.next = hook;
      }
      return hook;
    }

    // 리렌더: 이미 만든 연결 리스트를 순서대로 한 칸씩 따라간다
    // → 훅 호출 순서가 바뀌면 엉뚱한 훅을 읽게 되는 이유
    function updateWorkInProgressHook() {
      workInProgressHook =
        workInProgressHook === null
          ? currentlyRenderingFiber.memoizedState
          : workInProgressHook.next;
      return workInProgressHook;
    }

    function mountState(initialState) {
      const hook = mountWorkInProgressHook();
      if (typeof initialState === "function") {
        initialState = initialState(); // 게으른 초기화
      }
      hook.memoizedState = initialState;
      const queue = {
        pending: null, // 처리 대기 중인 업데이트(원형 연결 리스트의 마지막 노드)
        dispatch: null,
        lastRenderedReducer: basicStateReducer,
        lastRenderedState: initialState,
      };
      hook.queue = queue;
      // fiber와 queue를 묶어 둔 setter를 한 번만 만든다 → setState 참조가 변하지 않는다
      const dispatch = dispatchSetState.bind(
        null,
        currentlyRenderingFiber,
        queue,
      );
      queue.dispatch = dispatch;
      return [hook.memoizedState, dispatch];
    }

    // 실제 React의 updateState는 updateReducer(basicStateReducer)를 호출한다
    function updateState() {
      const hook = updateWorkInProgressHook();
      const queue = hook.queue;
      let newState = hook.memoizedState;

      const pending = queue.pending;
      if (pending !== null) {
        // 원형 리스트: pending.next가 첫 업데이트
        let update = pending.next;
        do {
          newState = update.hasEagerState
            ? update.eagerState // dispatch 때 미리 계산해 둔 값 재사용
            : queue.lastRenderedReducer(newState, update.action);
          update = update.next;
        } while (update !== pending.next);
        queue.pending = null;
      }

      hook.memoizedState = newState;
      queue.lastRenderedState = newState;
      return [newState, queue.dispatch];
    }

    // setState의 정체
    function dispatchSetState(fiber, queue, action) {
      const update = {
        action,
        hasEagerState: false,
        eagerState: null,
        next: null,
      };

      // 실제 React는 fiber.lanes로 "대기 중인 업데이트가 없는지" 본다. lane(우선순위)은 생략했다.
      if (queue.pending === null) {
        // 큐가 비어 있으면 렌더 전에 다음 상태를 미리 계산한다(eager state)
        const currentState = queue.lastRenderedState;
        const eagerState = queue.lastRenderedReducer(currentState, action);
        update.hasEagerState = true;
        update.eagerState = eagerState;
        if (Object.is(eagerState, currentState)) {
          return; // 값이 같으면 리렌더를 예약하지 않는다(bailout)
        }
      }

      // 원형 연결 리스트에 업데이트를 붙인다
      const pending = queue.pending;
      if (pending === null) {
        update.next = update;
      } else {
        update.next = pending.next;
        pending.next = update;
      }
      queue.pending = update;

      scheduleUpdateOnFiber(fiber);
    }

    // 여러 번 setState해도 한 번만 렌더링한다(배칭). 실제 React는 Scheduler와 lane을 쓴다.
    function scheduleUpdateOnFiber(fiber) {
      if (fiber.scheduled) return;
      fiber.scheduled = true;
      queueMicrotask(() => {
        fiber.scheduled = false;
        renderWithHooks(fiber);
      });
    }

    const HooksDispatcherOnMount = { useState: mountState };
    const HooksDispatcherOnUpdate = { useState: updateState };

    // 컴포넌트 함수를 호출하는 쪽. 첫 렌더인지에 따라 dispatcher를 갈아 끼운다.
    function renderWithHooks(fiber) {
      currentlyRenderingFiber = fiber;
      workInProgressHook = null;
      dispatcher =
        fiber.memoizedState === null
          ? HooksDispatcherOnMount
          : HooksDispatcherOnUpdate;

      const output = fiber.type();

      currentlyRenderingFiber = null;
      dispatcher = null;
      return output;
    }

    // packages/react/src/ReactHooks.js: 구현 없이 dispatcher에 위임만 한다
    function useState(initialState) {
      if (dispatcher === null) {
        throw new Error(
          "Invalid hook call. 훅은 컴포넌트 안에서만 호출할 수 있습니다.",
        );
      }
      return dispatcher.useState(initialState);
    }

    function render(Component) {
      const fiber = { type: Component, memoizedState: null, scheduled: false };
      renderWithHooks(fiber);
      return fiber;
    }

    return { useState, render };
  })();

  // 실제 useState를 사용하는 컴포넌트
  function Component() {
    const [count, setCount] = MyReact.useState(0);
    const [text, setText] = MyReact.useState(() => "hello");
    // ...
  }
  MyReact.render(Component);
  ```

  - 실제 리액트에 구현된 useState 코드의 흐름을 정리해본 예시입니다.

##### 책의 코드 3.16과 실제 React 구현의 차이

|                              | 책의 코드 3.16                              | 실제 React (`ReactFiberHooks.js`)                              |
| ---------------------------- | ------------------------------------------- | -------------------------------------------------------------- |
| 상태 저장소                  | 앱 전체가 공유하는 `global.states` **배열** | 컴포넌트마다 `fiber.memoizedState`에 달린 **훅 연결 리스트**   |
| 몇 번째 훅인지 구분하는 방법 | `index` 숫자                                | 리스트를 `next`로 한 칸씩 이동                                 |
| setter                       | 렌더할 때마다 IIFE로 **새로 생성**          | 첫 렌더에서 `bind`로 **한 번만 생성**하므로 참조가 변하지 않음 |
| `setState` 호출 시           | 값을 바로 덮어씀                            | 업데이트를 **큐에 쌓고**, 다음 렌더에서 순서대로 적용          |
| 첫 렌더와 리렌더             | 함수 하나가 `\|\|`로 분기                   | `mountState` / `updateState`를 **dispatcher로 교체**           |
| `setState(prev => ...)`      | 지원하지 않음                               | `basicStateReducer`가 처리                                     |
| 같은 값으로 `setState`       | 그대로 리렌더                               | `Object.is` 비교 후 bailout                                    |

##### 클로저는 어디에 쓰였나

- **책의 코드**: IIFE 안의 `currentIndex`가 클로저에 갇혀, setter가 나중에 호출되어도 자기 index를 기억한다.
- **실제 React**: `dispatchSetState.bind(null, fiber, queue)`로 `fiber`와 `queue`를 묶어 둔다. setter는 자신이 만들어진 시점의 fiber와 queue를 계속 참조한다.

##### 핵심 코드 비교

```js
// 책의 코드 3.16: 렌더할 때마다 setter를 새로 만든다
const setState = (function () {
  let currentIndex = index;
  return function (value) {
    global.states[currentIndex] = value;
  };
})();
```

```js
// 실제 React: 첫 렌더에서 한 번만 만들어 queue에 저장한다
const dispatch = dispatchSetState.bind(null, currentlyRenderingFiber, queue);
queue.dispatch = dispatch;
return [hook.memoizedState, dispatch];

// 리렌더에서는 저장해 둔 dispatch를 그대로 돌려준다
return [newState, queue.dispatch];
```

##### 훅 호출 순서가 바뀌면 안 되는 이유

리렌더할 때 `updateWorkInProgressHook`이 연결 리스트를 **처음부터 순서대로** 따라간다.
조건문 안에서 훅을 호출해 순서가 바뀌면, 다른 훅의 상태를 읽게 된다.

> 출처: [facebook/react@599f5cd — ReactFiberHooks.js](https://github.com/facebook/react/blob/599f5cd016e136d27f191af4312be13d20284397/packages/react-reconciler/src/ReactFiberHooks.js)

---

- 여기에서 함수의 실행이 끝났음에도 함수가 선언된 환경을 기억할 수 있는 방법이 바로 클로저 입니다.
- 매번 실행되는 함수형 컴포넌트에서 state의 값을 유지하고 사용하기 위해서 리액트는 클로저를 활용하고 있습니다.

#### 게으른 초기화

- useState에 변수 대신 함수를 넘기는 것을 게으른 초기화 라고 합니다.
- 리액트 공식문서에서 게으른 초기화는 useState의 초깃값이 복잡하거나 무거운 연산을 포함하고 있을 때 사용하라고 되어있습니다.
- 게으른 초기화 함수는 오로지 state가 처름 만들어질 때만 사용합니다.
- 만약 이후에 리렌더링이 발생한다면 이 함수의 실행은 무시됩니다.

> 실제로 개발환경에서 Devtools가 나오는게 좀 거슬려서 노출 상태를 localStorage와 연동해서 사용하고 있는데 이때 게으른 초기화를 통해 useState에 함수를 주입하면서 처음으로 게으른 초기화를 인지하고 써봤던 경험이 있네요

### 3.1.2 useEffect

- useEffect의 정의를 정확하게 내리자면 useEffect는 애플리케이션 내 컴포넌트의 여러 값들을 활용하여 동기적으로 부수 효과를 만드는 메커니즘 입니다.
- 그리고 이 부수 효과가 언제 일어나는지보다 어떤 상태값과 함께 실행되는지 살펴보는 것이 중요합니다.

#### useEffect란?

- 첫 번째 인수로는 실행할 부수 효과가 포함된 함수를, 두 번째 인수로는 의존성 배열을 전달합니다.
  - 의존성 배열은 값을 갖고있는 배열일수도, 빈 배열일수도, 배열 자체를 넣지 않고 생략할수도 있습니다.
- 의존성 배열이 변경될 때마다 useEffect의 첫 번째 인수인 콜백을 실행한다는 것은 널리 알려진 사실입니다.
- 하지만 useEffect는 어떻게 의존성 배열이 변경된 것을 알고 실행할까요?
  - 여기에서 한 가지 중요한 사실은 바로 함수형 컴포넌트는 매번 함수를 실행하여 렌더링을 수행한다는 것 입니다.
- useEffect는 자바스크립트의 proxy나 데이터 바인딩, 옵저버 같은 특별한 기능을 통해 값의 변화를 관찰하는 것이 아닌 렌더링할 때마다 의존성에 있는 값을 보면서 이 의존성 값이 이전과 다른게 하나라도 있으면 부수 효과를 실행하는 평범한 함수라고 볼 수 있습니다.
- 따라서 **useEffect는 state와 props의 변화 속에서 일어나는 렌더링 과정에서 실행되는 부수 효과 함수**라고 볼 수 있습니다.

#### 클린업 함수의 목적

- 그렇다면 이른바 클린업 함수라 불리는 useEffect 내에서 반환되는 함수는 정확히 무엇이고 어떤 일을 할까요?
- 일반적으로 클린업 함수는 이벤트를 등록하고 지울 때 사용해야 한다고 알려져 있습니다.

```ts
import { useState, useEffect } from 'react'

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

// 실행 결과
// 클린업 함수 실행! 0
// 1
//
// 클린업 함수 실행! 1
// 2
//
// 클린업 함수 실행! 2
// 3
//
// 클린업 함수 실행! 2
// 4
//
// ....
```

- 위 useEffect가 포함된 컴포넌트를 실행해보면 다음과 같은 결과를 얻을 수 있습니다.
  - 로그를 살펴보면 클린업 함수는 이전 conuter 값, 즉 이전 state를 참조하여 실행된다는 것을 알 수 있습니다.
  - 클린업 함수는 새로운 값과 함께 렌더링된 뒤에 실행되기 때문에 위와 같은 메세지가 나타납니다.
  - 여기서 중요한 것은, **클린업 함수는 비록 새로운 값을 기반으로 렌더링 뒤에 실행되지만 이 변경된 값을 읽는 것이 아니라 함수가 정의되었을 당시에 선언되었던 이전 값을 보고 실행된다는 것 입니다.**
- 이 사실을 종합해보면 왜 useEffect에 이벤트를 추가했을 때 클린업 함수에서 지워야 하는지를 알 수 있습니다.
  - 함수형 컴포넌트의 useEffect는 그 콜백이 실행될 때마다 이전의 클린업 함수가 존재한다면 그 클린업 함수를 실행한 뒤에 콜백을 실행합니다.
  - 따라서 이벤트를 추가하기 전에 등록했던 이벤트 핸들러를 삭제하는 코드를 클린업 함수에 추가하는 것 입니다.
  - 이렇게 함으로써 특정 이벤트의 핸들러가 무한히 추가되는 것을 방지할 수 있습니다.
- 이처럼 클린업 함수는 생명주기 메서드의 언마운트 개념과는 조금 차이가 있는 것을 볼 수 있습니다.
  - 언마운트는 특정 컴포넌트가 DOM에서 사라진다는 것을 의미하는 클래스형 컴포넌트의 용어입니다.
  - 클린업 함수는 언마운트라기 보다는 함수형 컴포넌트가 리렌더링 되었을 때 의존성 변화가 있었을 당시 이전의 값을 기준으로 실행되는, 말 그대로 이전 상태를 청소해 주는 개념으로 보는 것이 맞습니다.

#### useEffect의 구현

##### 실제 코드의 흐름

- useEffect는 렌더 중에는 이펙트를 기록만 하고, 화면을 그린 뒤에 실행합니다.

```mermaid
flowchart TD
  subgraph render["렌더 단계 · ReactFiberHooks.js"]
    A["useEffect(create, deps)"] -->|첫 렌더| B["mountEffect → mountEffectImpl"]
    A -->|리렌더| C["updateEffect → updateEffectImpl"]
    C --> D["deps 비교<br/>areHookInputsEqual"]
    B --> E["pushSimpleEffect<br/>fiber.updateQueue에 이펙트를 원형 리스트로 추가"]
    D -->|deps 바뀜: HookHasEffect 태그 붙임| E
    D -->|deps 같음: 태그 없이 추가 → 커밋 때 건너뜀| E
  end

  subgraph commit["커밋 이후 · ReactFiberWorkLoop.js"]
    F["scheduleCallback으로 비동기 예약"] --> G["flushPassiveEffectsImpl"]
    G --> H["1. commitPassiveUnmountEffects<br/>이전 클린업 함수(destroy)를 모두 실행"]
    H --> I["2. commitPassiveMountEffects<br/>새 create를 모두 실행하고 반환값을 destroy로 저장"]
  end

  E -.->|화면에 그린 뒤| F
```

##### 실제 코드를 기반으로 단순화된 코드로 구현해본다면?

- 자세한건 많이 복잡하니까 나중에 개인적으로 파악해보세요!

```ts
// ReactHookEffectTags.js
const HookHasEffect = 0b0001; // 이번 커밋에서 실행해야 하는 이펙트
const HookPassive = 0b1000; // useEffect (useLayoutEffect는 Layout = 0b0100)

function areHookInputsEqual(nextDeps, prevDeps) {
  if (prevDeps === null) return false;
  for (let i = 0; i < prevDeps.length && i < nextDeps.length; i++) {
    if (Object.is(nextDeps[i], prevDeps[i])) continue;
    return false;
  }
  return true;
}

// fiber.updateQueue.lastEffect에 이펙트를 원형 연결 리스트로 붙인다
function pushSimpleEffect(tag, inst, create, deps) {
  const effect = { tag, create, deps, inst, next: null };
  let componentUpdateQueue = currentlyRenderingFiber.updateQueue;
  if (componentUpdateQueue === null) {
    componentUpdateQueue = { lastEffect: null };
    currentlyRenderingFiber.updateQueue = componentUpdateQueue;
  }
  const lastEffect = componentUpdateQueue.lastEffect;
  if (lastEffect === null) {
    componentUpdateQueue.lastEffect = effect.next = effect;
  } else {
    const firstEffect = lastEffect.next;
    lastEffect.next = effect;
    effect.next = firstEffect;
    componentUpdateQueue.lastEffect = effect;
  }
  return effect;
}

function mountEffect(create, deps) {
  const hook = mountWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  // inst는 렌더가 바뀌어도 같은 객체를 쓴다. 클린업 함수(destroy)를 여기 보관한다.
  const inst = { destroy: undefined };
  hook.memoizedState = pushSimpleEffect(
    HookHasEffect | HookPassive,
    inst,
    create,
    nextDeps,
  );
}

function updateEffect(create, deps) {
  const hook = updateWorkInProgressHook();
  const nextDeps = deps === undefined ? null : deps;
  const prevEffect = hook.memoizedState;
  const inst = prevEffect.inst;

  if (nextDeps !== null && areHookInputsEqual(nextDeps, prevEffect.deps)) {
    // 의존성이 같다: 리스트에는 넣지만 HookHasEffect가 없어 커밋 때 건너뛴다
    hook.memoizedState = pushSimpleEffect(HookPassive, inst, create, nextDeps);
    return;
  }
  hook.memoizedState = pushSimpleEffect(
    HookHasEffect | HookPassive,
    inst,
    create,
    nextDeps,
  );
}

function commitHookEffectListUnmount(flags, fiber) {
  forEachEffect(fiber, (effect) => {
    if ((effect.tag & flags) === flags) {
      const destroy = effect.inst.destroy;
      if (destroy !== undefined) {
        effect.inst.destroy = undefined;
        destroy(); // 이전 렌더의 클로저가 담긴 클린업 함수
      }
    }
  });
}

function commitHookEffectListMount(flags, fiber) {
  forEachEffect(fiber, (effect) => {
    if ((effect.tag & flags) === flags) {
      effect.inst.destroy = effect.create(); // 반환값(클린업)을 inst에 보관
    }
  });
}

// 전부 클린업한 뒤 전부 실행
function flushPassiveEffects(fiber) {
  commitHookEffectListUnmount(HookPassive | HookHasEffect, fiber);
  commitHookEffectListMount(HookPassive | HookHasEffect, fiber);
}

function performWork(fiber) {
  renderWithHooks(fiber); // 렌더 단계 (이펙트는 기록만 함)
  // useEffect는 화면에 그린 뒤 비동기로 실행된다. 실제 React는 Scheduler의 scheduleCallback을 쓴다.
  setTimeout(() => flushPassiveEffects(fiber));
}
```

> - 생략한 부분: useLayoutEffect(커밋 중 동기 실행), StrictMode에서 이펙트를 두 번 실행하는 동작, 언마운트될 때 실행되는 클린업, lane과 Scheduler 우선순위는 넣지 않았습니다.
> - 주의할 점: 실제 React는 fiber 단위가 아니라 트리 전체를 돌면서 모든 컴포넌트의 클린업을 먼저 끝낸 뒤 모든 컴포넌트의 이펙트를 실행합니다. 위 구현은 컴포넌트 하나만 다룹니다.

- 의존성 배열의 이전 값과 현재 값의 얕은 비교는 Object.is를 기반으로 하는 얕은 비교를 수행합니다.
- 그리고 클린업 함수가 이전 값을 출력하는 이유 또한 클로저 입니다.
  - 이전 렌더에서 만들어진 함수를 그대로 보관하기 때문입니다.

#### useEffect를 사용할 때 주의할 점

- useEffect는 리액트 코드를 작성할 때 가장 많이 사용하는 훅이면서 가장 주의해야 할 훅이기도 합니다.

##### 의존성 경고를 무시하는 주석은 최대한 자제하기

##### useEffect의 첫 번째 인수에 함수명을 붙이기

##### 거대한 useEffect 금지

##### 불필요한 외부 함수 만들기 금지

### 3.1.3 useMemo

- 첫 번째 인수로는 어떠한 값을 반환하는 생성 함수를, 두 번째 인수로는 해당 함수가 의존하는 값의 배열을 전달합니다.
- useMemo는 렌더링 발생 시 의존성 배열의 값이 변경되지 않았으면 함수를 재실행하지 않고 이전에 기억해 둔 값을 반환하고, 의존성 배열의 값이 변경되었다면 첫 번째 인수의 함수를 실행한 후에 그 값을 반환하고 그 값을 다시 기억해 둡니다.
- 이러한 메모이제이션은 단순히 값 뿐만 아니라 컴포넌트도 가능합니다

### 3.1.4 useCallback

- useMemo가 값을 기억했다면, useCallback은 인수로 넘겨받은 콜백 자체를 기억합니다.
- 쉽게 말해 useCallback은 특정 함수를 새로 만들지 않고 다시 재사용한다는 의미 입니다.
- 그리고 useMemo와 useCallback의 유일한 차이는 메모이제이션을 하는 대상이 변수냐 함수냐일 뿐 입니다.

### 3.1.5 useRef

- useRef는 반환값인 객체 내부에 있는 current로 값에 접근 또는 변경할 수 있습니다.
- useRef는 그 값이 변하더라도 렌더링을 발생시키지 않습니다.
- useRef는 컴포넌트가 렌더링 될 때만 생성되며, 컴포넌트 인스턴스가 여러 개라도 각각 별개의 값을 바라봅니다.
- useRef의 가장 일반적인 사용 예시는 바로 DOM에 접근하고 싶을 때일 것 입니다.

### useContext

#### context란?

- 리액트 앱은 기본적으로 부모 컴포넌트와 자식 컴포넌트로 이루어진 트리 구조를 갖고있기 때문에 부모가 가지고 있는 데이터를 자식에도 사용하고 싶다면 props로 데이터를 넘겨주는 것이 일반적 입니다.
- 그러나 전달해야 하는 데이터가 있는 컴포넌트와 전달 받아야 하는 컴포넌트의 거리가 멀어질수록 코드는 복잡해집니다.
  - props drilling 발생
- 이러한 prop 내려주기를 극복하기 위해 등장한 개념이 바로 Context 입니다.

#### 실제 업무 적용 예시

- 커스텀 훅과의 결합
- 소규모 합성 컴포넌트에 사용
  - 대표적으로 아코디언 컴포넌트
  - file drop zone
  - input field
    등등

### 3.1.7 useReducer

- useReducer는 useState의 심화 버전으로 볼 수 있습니다.
- useState와 비슷한 형태를 띄지만 조금 더 복잡한 상태값을 미리 정의해놓은 시나리오에 따라 관리할 수 있습니다.
- useReducer를 사용하는것은 언뜻 보면 복잡해 보일 수 있지만 useReducer의 목적은 간단합니다.
  - 복잡한 형태의 state를 사전에 정의된 dispatcher로만 수정할 수 있게 만들어 줌으로써 state 값에 대한 접근은 컴포넌트에서만 가능하게 하고, 이를 업데이트 하는 방법에 대한 상세 정의는 컴포넌트 밖에다 둔 다음, state의 업데이트를 미리 정의해 둔 dispatcher로만 제한하는 것 입니다.
  - state 값을 변경하는 시나리오를 제한적으로 두고 이에 대한 변경을 빠르게 확인할 수 있게끔 하는 것이 useReducer의 목적입니다.

### 3.1.8 useImperativeHandle

- React 19부터 함수 컴포넌트가 ref를 일반 prop으로 받을 수 있게 되었기 때문에, useImperativeHandle을 쓸 때 forwardRef로 감쌀 필요가 없어졌습니다.

```tsx
// React 18 이하 (책의 방식)
const Input = forwardRef((props, ref) => {
  useImperativeHandle(ref, () => ({ alert: () => alert(props.value) }), [
    props.value,
  ]);
  return <input {...props} />;
});

// React 19
function Input({ ref, ...props }) {
  useImperativeHandle(ref, () => ({ alert: () => alert(props.value) }), [
    props.value,
  ]);
  return <input {...props} />;
}
```

#### useImperativeHandle 이란?

- useImperativeHandle은 부모에게서 넘겨받은 ref를 원하는대로 수정할 수 있는 훅 입니다.

### 3.1.9 useLayoutEffect

- 공식 문서에 따르면 useLayoutEffect를 다음과 같이 정의하고 있습니다.
  > 이 함수의 시그니처는 useEffect와 동일하나, 모든 DOM의 변경 후에 동기적으로 발생한다.
- 여기에서 useLayoutEffect를 이해하기 위한 중요한 사실은 "모든 DOM의 변경 후에 useLayoutEffect의 콜백 함수 실행이 동기적으로 발생"한다는 점 입니다.
  - 여기에서 이야기하는 DOM 변경이란 렌더링이지, 브라우저에 실제로 해당 변경사항이 반영되는 시점을 의미하는 것은 아닙니다.
  - 즉, 실행 순서는 다음과 같습니다.
    1. 리액트가 DOM을 업데이트
    2. useLayoutEffect 실행
    3. 브라우저에 변경 사항을 반영
    4. useEffect를 실행
- useLayoutEffect는 useEffect보다 먼저 실행됩니다.
  - 이는 useLayoutEffect가 브라우저에 변경 사항이 반영되기 전에 실행되기 때문입니다.
  - 그리고 동기적으로 발생한다는 것은 리액트는 useLayoutEffect의 실행이 종료될 때까지 기다린 다음 화면을 그린다는 것을 의미합니다.
- useLayoutEffect 특성상 DOM은 계산되었지만 이것이 화면에 반영되기 이전에 하고 싶은 작업이 있을 때와 같이 반드시 필요할 때만 사용하는 것이 좋습니다.
  - 화면에 반영되기 전에 하고싶은 작업에 useLayoutEffect를 사용한다면 useEffect보다 더 자연스러운 UX를 제공할 수 있습니다.
