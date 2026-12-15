# 모던 리액트 Deep Dive 01장 — 리액트를 이해하기 위한 자바스크립트

## 1. 동등 비교 — React는 무엇이 달라졌다고 판단할까? (1.1)

### 1.1 원시값과 객체의 정체성

원시값은 불변이며, 객체·배열·함수는 각각의 객체 정체성(identity)을 가진다. 객체를 변수에 대입할 때 객체 자체를 복제하지 않고 동일 객체를 가리키는 값이 복사된다. 이를 단순히 “원시값은 스택, 객체는 힙”이라는 구현 세부 사항으로 암기할 필요는 없다.

```js
const a = { count: 1 };
const b = a;
const c = { count: 1 };

console.log(a === b); // true
console.log(a === c); // false
b.count = 2;
console.log(a.count); // 2
```

`==`는 형 변환을 동반할 수 있으므로 일반적으로 `===`를 사용한다. React의 여러 비교 지점에서는 `Object.is`가 사용된다.

| 비교 | `===` | `Object.is` |
| --- | --- | --- |
| NaN, NaN | false | true |
| 0, -0 | true | false |
| 서로 다른 빈 객체 | false | false |
| 동일한 객체 | true | true |

### 1.2 React와의 연결

| React API | 비교 대상과 의미 |
| --- | --- |
| `useState` | 이전 상태와 다음 상태가 `Object.is`로 같으면 업데이트에 따른 렌더링을 생략할 수 있다. |
| `useEffect` | 의존성 배열의 각 항목을 이전 항목과 `Object.is`로 비교한다. |
| `useMemo`, `useCallback` | 의존성 항목이 같은 동안 캐시된 값/함수를 재사용할 수 있다. |
| `memo` | 기본적으로 이전·다음 props의 각 값을 `Object.is`로 비교한다. |

주의: 일반 자식 컴포넌트가 항상 props의 얕은 비교로 렌더링 여부를 결정하는 것은 아니다. 부모의 렌더링, 자신의 상태, context 변화도 고려해야 한다. React의 재조정 전체가 `Object.is` 한 가지로 이뤄지는 것도 아니다.

```jsx
const [user, setUser] = useState({ name: 'Kim' });

function changeName() {
  user.name = 'Lee';
  setUser(user); // 같은 객체: 이 업데이트만으로 화면 변경을 기대할 수 없다.
}

function changeNameCorrectly() {
  setUser(prev => ({ ...prev, name: 'Lee' }));
}
```

얕은 비교는 중첩 객체의 속성을 재귀적으로 비교하지 않는다. 예를 들어 다음 두 객체는 최상위 속성인 `options`가 각각 다른 객체이므로 얕은 비교에서도 다르다.

```js
const prev = { options: { page: 1 } };
const next = { options: { page: 1 } };
Object.is(prev.options, next.options); // false
```

**실무 질문:** 객체나 함수를 매번 생성하는 컴포넌트에서 `memo`가 기대대로 동작하지 않는 이유는? → 내용이 같아도 새 객체/함수의 정체성은 다르다. 단, 모든 값을 무조건 메모이제이션하지 말고 실제 병목과 필요한 정체성 안정성을 기준으로 판단한다.

---

## 2. 함수 — 선언 방식보다 중요한 것은 순수성과 정체성 (1.2~1.3)

함수는 변수에 담거나 인자로 전달하고 반환할 수 있는 값이다. 함수 선언문과 표현식의 호이스팅 차이, 화살표 함수의 렉시컬 `this` 정도를 기억하되 이번에는 React에 직접 연결되는 두 가지에 집중한다.

### 2.1 함수는 객체다

```js
const a = () => 1;
const b = () => 1;
console.log(a === b); // false
```

함수 컴포넌트가 다시 호출되면 내부에서 새로 정의하는 함수의 정체성도 달라진다. 이것이 곧바로 성능 문제를 뜻하지는 않는다. 다만 memo된 자식에 콜백을 넘기거나 Effect의 의존성으로 사용할 때 차이가 드러날 수 있다.

### 2.2 렌더링은 순수해야 한다

```jsx
let visits = 0;
function Profile() {
  visits += 1; // 렌더 단계에서 외부 상태 변경: 잘못된 설계
  return <p>{visits}</p>;
}
```

동일한 props/state/context에 대해 동일한 렌더 결과를 얻을 수 있어야 한다. 렌더링이 재시도되거나 중단될 수 있기 때문에 서버 요청·외부 데이터 변경 등을 렌더 본문에 무조건 실행하면 안 된다. 사용자 동작에 대한 부수 효과는 이벤트 핸들러에, 외부 시스템 동기화가 필요하면 Effect에 둔다. 해당 렌더에서 새로 만든 지역 배열을 수정하는 것까지 금지하는 것은 아니다.

클래스(1.3)는 `constructor`, 인스턴스 메서드, `this`, `extends`/`super`, 프로토타입 기반이라는 사실 정도만 알고 넘어가도 된다. 클래스형 컴포넌트나 Error Boundary를 다룰 때 다시 공부한다.

---

## 3. 클로저 — 왜 최신 state가 아닌 이전 값이 출력될까? (1.4)

### 3.1 정의보다 중요한 동작 방식

클로저는 함수와 그 함수가 선언될 때 접근할 수 있었던 렉시컬 환경의 결합이다. 함수가 반환된 이후에도 해당 환경의 바인딩을 참조할 수 있다. 클로저가 값을 무조건 복사해서 저장한다는 뜻은 아니다.

```js
function createCounter() {
  let count = 0;
  return () => ++count;
}
const a = createCounter();
const b = createCounter();
console.log(a(), a(), b()); // 1, 2, 1
```

두 호출이 서로 다른 렉시컬 환경을 만들기 때문에 독립적인 카운터가 된다.

### 3.2 React의 렌더 스냅샷

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  function handleClick() {
    setCount(count + 1);
    console.log(count);
    setTimeout(() => console.log(count), 1000);
  }
  return <button onClick={handleClick}>{count}</button>;
}
```

처음 클릭 시 즉시 0, 1초 뒤에도 0이 출력된다. 이후 화면은 1로 갱신될 수 있지만, 이전 렌더에서 생성한 콜백은 해당 렌더의 `count` 바인딩을 참조한다.

```text
Render 1: count = 0 ── handleClick ── timer callback → 0
                    │ setCount(1)
                    ▼
Render 2: count = 1 ── 새 handleClick
```

`setCount`가 현재 함수의 지역 변수를 수정하는 API가 아니기 때문이다. 새로운 렌더가 새 바인딩을 얻는다.

### 3.3 Stale closure와 해결책

```jsx
// 최초 렌더의 count가 0이라면, 계속 1을 요청하게 된다.
useEffect(() => {
  const id = setInterval(() => setCount(count + 1), 1000);
  return () => clearInterval(id);
}, []); // count를 사용하면서 의존성에서 누락
```

```jsx
// 이전 상태를 기준으로 증가하는 동작이라면 updater를 사용한다.
useEffect(() => {
  const id = setInterval(() => setCount(prev => prev + 1), 1000);
  return () => clearInterval(id);
}, []);
```

다른 값의 변화에 맞춰 외부 시스템을 다시 동기화해야 한다면 그 값을 올바르게 의존성에 포함한다. 이벤트 시점에 최신 값을 읽는 요구는 별도로 구분한다. ref나 Effect Event를 무조건 의존성 회피 수단으로 사용하지 않는다.

**실무 질문:** `setCount(count + 1)`을 같은 클릭 핸들러에서 3번 실행하면? → 같은 스냅샷을 읽어 보통 +1. `setCount(c => c + 1)`을 3번 실행하면 업데이트 큐를 순서대로 처리해 +3.

---

## 4. 이벤트 루프 — 비동기 코드는 언제 실행될까? (1.5)

브라우저의 메인 JS 실행 흐름은 한 번에 하나의 호출 흐름을 처리한다. 네트워크, 타이머 등의 작업은 브라우저 환경이 관리할 수 있으며, 그 결과에 따른 JS 콜백은 실행 가능한 시점에 처리된다. Web Worker는 별도의 실행 환경을 사용한다.

### 4.1 최소한의 실행 모델

```text
현재 task의 JS 실행 (call stack)
          ↓ 스택이 비고 실행 환경으로 제어가 돌아옴
microtask checkpoint (큐가 빌 때까지 처리)
          ↓
브라우저가 필요에 따라 렌더링/페인팅
          ↓
다음 task 선택 및 실행
```

- Task: 타이머 콜백, 사용자 이벤트 등. 브라우저에는 여러 task source/queue가 있을 수 있다.
- Microtask: Promise 반응 콜백(`then` 등), `queueMicrotask`, `await` 이후의 실행 재개 등.
- 렌더링 기회는 매번 반드시 발생하지 않는다. `setTimeout(fn, 0)`은 즉시 실행을 보장하지 않는다.

### 4.2 출력 순서 맞히기

```js
console.log('A');
setTimeout(() => console.log('B'), 0);
Promise.resolve().then(() => console.log('C'));
queueMicrotask(() => console.log('D'));
console.log('E');
// A → E → C → D → B
```

```js
async function run() {
  console.log(1);
  await Promise.resolve();
  console.log(2);
}
run();
console.log(3);
// 1 → 3 → 2
```

Promise의 executor는 동기적으로 실행되고, 등록된 반응 콜백은 비동기적으로 실행된다. `async` 키워드를 붙인다고 함수 본문 전체가 비동기로 넘어가는 것은 아니다.

### 4.3 React와의 연결

- 긴 동기 작업이 메인 스레드를 점유하면 입력 이벤트와 화면 갱신이 지연될 수 있다. `Promise.then`으로 옮겨도 CPU 연산이 별도 스레드로 이동하는 것은 아니다.
- React의 업데이트 큐와 batching은 React의 동작 모델이다. 브라우저의 microtask queue와 동일시하면 안 된다.
- `useEffect`는 외부 시스템 동기화를 위한 기능이며 커밋 이후 실행된다. 항상 페인팅 이후라고 단정하거나 microtask/task로 고정해서 설명하면 부정확하다.

---

## 5. 타입스크립트 — 타입은 런타임 데이터의 보증이 아니다 (1.7)

`as` 또는 non-null assertion(`!`)은 런타임 검증이 아니다. 외부 API, 브라우저 저장소 등 신뢰할 수 없는 경계에서 들어오는 데이터는 실제 형태를 확인해야 한다.

```ts
type Item = { name: string };
const raw = localStorage.getItem('items');
const items = JSON.parse(raw ?? '[]') as Item[];
// 저장된 값이 "null"이면 items는 런타임에서 null이다.
items.map(item => item.name);
```

런타임 검증과 타입 좁히기를 결합한 예제 (브라우저 환경에서 사용하는 함수):

```ts
type Item = { name: string };

function isItem(value: unknown): value is Item {
  return typeof value === 'object'
    && value !== null
    && 'name' in value
    && typeof value.name === 'string';
}

function readItems(): Item[] {
  try {
    const raw = localStorage.getItem('items');
    const data: unknown = JSON.parse(raw ?? '[]');
    return Array.isArray(data) && data.every(isItem) ? data : [];
  } catch {
    return [];
  }
}
```

이 예제는 저장된 값이 없거나 잘못된 경우 빈 배열로 복구하는 정책을 택했다. 실제 서비스에서는 데이터 손실을 감추지 않도록 오류 보고나 마이그레이션을 고려한다. SSR에서는 브라우저 저장소 접근 시점도 따로 설계해야 한다. 복잡한 스키마라면 Zod 등 런타임 검증 도구도 선택지다.

타입스크립트에서 이번에 기억할 것: `strictNullChecks`, `unknown`과 타입 좁히기, 선택적 프로퍼티(`name?: string`)와 nullable(`name: string | null`)의 차이. 제네릭·유틸리티 타입의 상세 사용법은 별도 학습으로 넘긴다.
