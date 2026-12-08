# 01회차. 리액트를 위한 자바스크립트

## 1.1 자바스크립트의 동등 비교

리액트는 렌더할 때마다 **"이전 값과 지금 값이 같은가?"** 를 묻는다.  
의존성 배열, `React.memo`, `useState`가 모두 이 질문으로 다시 실행할지 정한다. 
그래서 자바스크립트가 무엇을 "같다"고 보는지부터 알아야 한다.  

### 데이터 타입

- **원시 타입**(7개): `undefined`, `null`, `boolean`, `number`, `string`, `symbol`, `bigint`
- **객체 타입**: 나머지 전부. 배열과 함수도 객체다.
- `typeof null`은 `'object'`다. 초기 구현의 버그가 호환성 때문에 그대로 남았다.
- falsy 값은 `false`, `0`, `-0`, `0n`, `NaN`, `''`, `null`, `undefined`뿐이다. 빈 배열과 빈 객체는 truthy다.

### 값으로 저장하느냐, 참조로 저장하느냐

```js
let a = 'hi';
let b = a;   // 값이 복사된다
b = 'bye';
a;           // 'hi'

const x = { n: 1 };
const y = x; // 참조(주소)가 복사된다
y.n = 2;
x.n;         // 2

const same = { n: 1 } === { n: 1 }; // false: 내용이 같아도 서로 다른 객체
```

원시 타입은 **값**으로, 객체는 **참조**로 비교한다.

### `==`, `===`, `Object.is`

- `==`는 타입이 다르면 변환한 뒤 비교한다(`'1' == 1`은 `true`). `===`는 변환하지 않는다.
- `Object.is`는 `===`와 거의 같고, 두 군데만 다르다.

```js
NaN === NaN;         // false
Object.is(NaN, NaN); // true
+0 === -0;           // true
Object.is(+0, -0);   // false
```

- 셋 다 객체는 참조로 비교한다. `Object.is`도 객체 안을 들여다보지 않는다.

### 리액트의 비교: `Object.is` + 얕은 비교

리액트는 값마다 `Object.is`로 비교하고, 객체는 **한 단계만** 열어 본다. 이것이 얕은 비교(`shallowEqual`)다.

```js
// react/packages/shared/shallowEqual.js 요약
function shallowEqual(a, b) {
  if (Object.is(a, b)) return true; // 참조가 같으면 끝
  if (typeof a !== 'object' || a === null || typeof b !== 'object' || b === null) return false;

  const keysA = Object.keys(a);
  if (keysA.length !== Object.keys(b).length) return false;

  // 한 단계 아래 값만 Object.is로 비교한다
  return keysA.every((key) => Object.hasOwn(b, key) && Object.is(a[key], b[key]));
}

shallowEqual({ a: 1 }, { a: 1 });               // true
shallowEqual({ a: { b: 1 } }, { a: { b: 1 } }); // false: 두 단계부터는 참조만 본다
```

| 어디서 | 무엇을 비교하나 |
| --- | --- |
| 의존성 배열(`useEffect`, `useMemo`, `useCallback`) | 배열의 각 칸을 `Object.is`로 |
| `React.memo`, `PureComponent` | props의 각 키를 `Object.is`로(`shallowEqual`) |
| `useState`의 setter | 이전 값과 새 값을 `Object.is`로. 같으면 리렌더를 건너뛴다 |

### 함정: 렌더 중에 만든 객체

```jsx
const Counter = memo(({ counter }) => <h1>{counter}</h1>);
const DeeperCounter = memo(({ counter }) => <h1>{counter.counter}</h1>);

function App() {
  const [, setTick] = useState(0);
  return (
    <>
      {/* 리렌더되지 않는다 */}
      <Counter counter={100} />
      {/* 매번 리렌더된다 */}
      <DeeperCounter counter={{ counter: 100 }} />
      <button onClick={() => setTick((t) => t + 1)}>+</button>
    </>
  );
}
```

- `memo`는 넘긴 객체가 아니라 **props 객체 전체**를 비교한다. 두 번째 컴포넌트의 props는 `{ counter: { counter: 100 } }`이다.
- 얕은 비교는 `props.counter`까지만 본다. 이 값은 렌더마다 새로 만든 객체라 참조가 달라서 "바뀌었다"고 판단한다. `props.counter.counter`는 열어 보지 않는다.
- 의존성 배열도 똑같다.

```jsx
const options = { roomId };
useEffect(() => connect(options), [options]);   // 렌더마다 새 객체 → 매번 다시 연결
useEffect(() => connect({ roomId }), [roomId]); // 원시값에 의존하면 해결
```

내용과 참조가 어긋나면 두 방향으로 틀린다.

- **내용은 같은데 참조가 다르다**(위 예제): 불필요하게 다시 실행된다. 성능만 손해다.
- **내용은 바뀌었는데 참조가 같다**(객체를 직접 수정): 다시 실행되지 않는다. 화면이 틀리므로 더 위험하다. 상태를 불변으로 업데이트해야 하는 이유다.

### 왜 깊은 비교를 하지 않을까

- 큰 객체를 끝까지 비교하면 렌더보다 비쌀 수 있다. 특히 `memo`가 이득을 보는 "같을 때"가 깊은 비교로는 가장 비싸다. 끝까지 다 봐야 하기 때문이다.
- 함수나 순환 참조처럼 내용으로 비교할 수 없는 값이 있다.
- 불변성을 지키면 "참조가 같다 = 내용이 같다"가 성립해서 얕은 비교로 충분하다.

그래서 해결책은 비교를 깊게 하는 것이 아니라 **참조를 안정시키는 것**이다.   
원시값으로 넘기거나, 상수는 컴포넌트 밖으로 빼거나, `useMemo`·`useCallback`으로 고정한다.   
React Compiler를 쓰면 이 고정을 자동으로 해 준다.

---

## 1.2 함수

### 리액트 컴포넌트도 함수다

함수는 입력(인자)을 받아 출력(반환값)을 내는 코드 묶음이다. 리액트의 함수 컴포넌트도 이 형태를 그대로 따른다.

```jsx
function add(a, b) {
  return a + b;
}

function Greeting(props) {
  return <h1>안녕, {props.name}</h1>;
}
```

일반 함수와 다른 점은 **인자를 넘기는 방식**이다.

- 일반 함수는 인자를 순서대로 넘긴다: `add(1, 2)`
- 컴포넌트는 JSX로 props를 하나씩 넘기거나, 전개 연산자로 한꺼번에 넘긴다.

```jsx
const user = { name: '리액트', age: 13 };

<Greeting name="리액트" age={13} /> // 하나씩
<Greeting {...user} />              // 전개 연산자로 한꺼번에
```

### 함수를 정의하는 4가지 방법

```js
// 1. 함수 선언문
function add(a, b) {
  return a + b;
}

// 2. 함수 표현식: 함수를 변수에 담는다
const add = function (a, b) {
  return a + b;
};

// 3. Function 생성자: 코드를 문자열로 넘긴다
const add = new Function('a', 'b', 'return a + b');

// 4. 화살표 함수
const add = (a, b) => a + b;
```

- **함수 선언문**: 가장 기본 형태다. 선언보다 앞에서 호출해도 동작한다(호이스팅).
- **함수 표현식**: 변수에 담기 때문에 그 변수를 선언한 뒤에만 호출할 수 있다.
- **Function 생성자**: 문자열을 코드로 실행해서 `eval`처럼 위험하고 디버깅도 어렵다. 실무에서는 쓰지 않는다.
- **화살표 함수**: 가장 짧다. 자기만의 `this`가 없어서 바깥의 `this`를 그대로 쓰고, `arguments`가 없으며, `new`로 호출할 수 없다. 리액트에서는 이벤트 핸들러나 콜백에 많이 쓴다.

### 함수를 만들 때 주의할 점

**부수 효과를 최대한 억제한다**

부수 효과는 함수가 바깥 상태를 바꾸는 일이다. 전역 변수 수정, API 호출, DOM 조작 등이 해당한다.

```js
let total = 0;
function addToTotal(n) { total += n; return total; } // 바깥 상태를 바꿔서 호출할 때마다 결과가 다르다
function sum(a, b) { return a + b; }                 // 같은 입력이면 항상 같은 결과(순수 함수)
```

- 순수 함수일수록 예측하고 테스트하기 쉽다.
- 리액트 컴포넌트도 렌더 중에는 순수해야 한다. 부수 효과는 `useEffect`나 이벤트 핸들러로 분리한다.

**가능한 한 작게 만든다**

- 한 함수는 한 가지 일만 하게 한다. 길어지면 쪼갠다. 컴포넌트도 마찬가지다.

**누구나 이해할 수 있는 이름을 붙인다**

- 이름만 보고 무슨 일을 하는지 알 수 있어야 한다. `calc()`보다 `calculateTotalPrice()`가 낫다.
- 익명 함수보다 이름 있는 함수가 디버깅할 때 스택에서 찾기 쉽다: `useEffect(function syncTitle() { ... })`

---

## 1.3 클래스

클래스는 **같은 모양의 객체를 찍어 내는 틀**이다. `new`로 호출하면 인스턴스(객체)가 만들어진다.

```js
class Car {}
const myCar = new Car(); // Car의 인스턴스
```

### constructor

인스턴스를 만들 때 한 번 실행되는 특별한 메서드다. 초기값을 넣는 데 쓴다. 클래스에 하나만 둘 수 있고, 생략하면 빈 constructor가 자동으로 들어간다.

```js
class Car {
  constructor(name) {
    this.name = name;
  }
}

new Car('붕붕').name; // '붕붕'
```

### 프로퍼티

인스턴스가 갖는 값이다. constructor 안에서 `this`에 붙이거나, 클래스 본문에 바로 선언한다(클래스 필드). 이름 앞에 `#`을 붙이면 클래스 밖에서 접근할 수 없는 private 필드가 된다.

```js
class Car {
  speed = 0;   // 클래스 필드
  #fuel = 100; // private 필드: 밖에서 car.#fuel로 접근하면 문법 에러

  constructor(name) {
    this.name = name; // constructor에서 붙이는 프로퍼티
  }
}
```

### getter와 setter

값을 읽고 쓰는 것처럼 보이지만 실제로는 함수가 실행된다. `get`은 값을 꺼낼 때, `set`은 값을 넣을 때 실행된다.

```js
class Car {
  #fuel = 100;

  get fuel() {
    return `${this.#fuel}%`;
  }

  set fuel(value) {
    if (value < 0) throw new Error('연료는 0보다 작을 수 없다');
    this.#fuel = value;
  }
}

const car = new Car();
car.fuel;      // '100%': 괄호 없이 읽는다
car.fuel = 50; // setter가 실행된다
```

### 메서드

클래스 안에 정의한 함수다. 인스턴스에서 호출하고, `this`로 그 인스턴스에 접근한다.

```js
class Car {
  constructor(name) {
    this.name = name;
  }

  honk() {
    return `${this.name}: 빵빵`;
  }
}

new Car('붕붕').honk(); // '붕붕: 빵빵'
```

### 정적 메서드와 static

`static`을 붙이면 인스턴스가 아니라 **클래스 자체**에 붙는다. 인스턴스를 만들지 않고 `클래스.이름`으로 쓴다. 그래서 정적 메서드 안의 `this`는 인스턴스가 아니라 클래스를 가리킨다.

```js
class Car {
  static count = 0; // 정적 프로퍼티

  constructor() {
    Car.count++;
  }

  static hello() {  // 정적 메서드
    return '안녕하세요';
  }
}

const myCar = new Car();
Car.count;   // 1
Car.hello(); // '안녕하세요'
myCar.hello(); // TypeError: 인스턴스에는 없다
```

### 상속

`extends`로 다른 클래스를 물려받는다. 부모의 프로퍼티와 메서드를 그대로 쓰고, 필요한 것만 추가하거나 덮어쓴다.

```js
class Car {
  constructor(name) {
    this.name = name;
  }

  honk() {
    return `${this.name}: 빵빵`;
  }
}

class Truck extends Car {
  constructor(name, load) {
    super(name); // 부모 constructor 호출
    this.load = load;
  }

  honk() {
    return `${super.honk()} (짐 ${this.load}톤)`; // 부모 메서드를 덮어쓰면서 재사용
  }
}

new Truck('트럭', 5).honk(); // '트럭: 빵빵 (짐 5톤)'
```

- `super(...)`는 부모 constructor를 호출한다. 자식 constructor에서는 `this`를 쓰기 전에 반드시 먼저 불러야 한다.
- `super.메서드()`는 부모의 메서드를 호출한다.

---

## 1.4 클로저

클로저 개념 자체는 『자바스크립트 딥다이브』에서 다뤘으니, 여기서는 **리액트에서 클로저가 어떻게 드러나는지**에 집중한다.

### 먼저 용어 세 개

| 용어 | 누가 갖고 있나 | 언제 정해지나 | 무엇인가 |
| --- | --- | --- | --- |
| 환경 레코드(Environment Record) | 실행 컨텍스트가 가리킨다 | 함수를 호출할 때 새로 생긴다 | 그 호출의 변수가 담기는 보관함 |
| `[[OuterEnv]]` | 환경 레코드 | 환경 레코드가 생길 때 | 바깥 환경 레코드를 가리키는 링크. 변수를 찾을 때 따라가는 길(스코프 체인) |
| `[[Environment]]` | 함수 객체 | 함수가 만들어질 때 | 함수가 만들어진 곳의 환경 레코드를 적어 둔 메모 |

둘 다 환경 레코드를 가리키지만, `[[OuterEnv]]`는 환경 레코드에 달려 있고 `[[Environment]]`는 함수에 달려 있다. 둘은 이렇게 이어진다.

```
함수를 만들 때:  함수.[[Environment]]     = 지금의 환경 레코드
함수를 부를 때:  새 환경 레코드.[[OuterEnv]] = 함수.[[Environment]]
```

실행 컨텍스트는 함수가 끝나면 콜 스택에서 빠진다. 그래도 어떤 함수의 `[[Environment]]`가 그 환경 레코드를 가리키고 있으면 환경 레코드는 메모리에 남는다. 이것이 클로저의 실체다.

### 렌더링마다 새 클로저가 생긴다

```jsx
function Counter() {
  const [count, setCount] = useState(0);
  const handleClick = () => {
    setTimeout(() => console.log(count), 3000);
  };
  return <button onClick={handleClick}>{count}</button>;
}
```

1. 리액트가 `Counter()`를 호출한다. 이번 렌더링 전용 환경 레코드가 생기고 `count`, `setCount`, `handleClick`이 담긴다.
2. `handleClick`이 만들어지면서 `[[Environment]]`에 이번 렌더링의 환경 레코드가 적힌다.
3. `Counter()`가 끝나도 `handleClick`이 버튼의 props로 살아 있어서 환경 레코드도 남는다.
4. 다음 렌더링에서 `Counter()`가 **다시 호출**된다. 새 환경 레코드(`count = 1`)와 새 `handleClick`이 생긴다.

```
[모듈 환경 레코드]  Counter, useState ...
     ↑ [[OuterEnv]]                       ↑ [[OuterEnv]]
[렌더링 #1 환경 레코드]                   [렌더링 #2 환경 레코드]
 count = 0                                count = 1
 handleClick#1 ─[[Environment]]→ #1       handleClick#2 ─[[Environment]]→ #2
   └ setTimeout 콜백: 3초 뒤에도 #1을 본다 → 0 출력
```

- 렌더링은 곧 컴포넌트 함수 호출이고, 호출마다 환경 레코드가 새로 생긴다. 그 안에서 만든 이벤트 핸들러와 effect는 **각자 자기 렌더링의 값**을 붙잡는다. 그래서 렌더링 하나하나가 그 시점의 스냅샷처럼 동작한다.
- 한 핸들러에서 `setCount(count + 1)`을 세 번 불러도 1만 오른다. 세 번 모두 같은 환경 레코드의 `count`를 읽기 때문이다.

### state는 어디에 남아 있나

환경 레코드는 호출마다 새로 생기니 state를 거기에 둘 수 없다. 리액트는 **스코프 체인 바깥**, 컴포넌트마다 있는 파이버 객체에 훅을 호출 순서대로 저장한다.

```
Fiber(Counter).memoizedState → Hook { memoizedState: 1, queue } → 다음 Hook → ...
```

- `useState`는 지금 렌더링 중인 파이버에서 순서대로 값을 꺼내 이번 환경 레코드의 `count`에 넣어 준다.
- setter는 `dispatchSetState.bind(null, fiber, queue)`로 만든 함수다. 환경 레코드를 붙잡는 클로저가 아니라 `bind`로 갱신할 위치를 묶어 둔 함수다. 렌더링이 바뀌어도 같은 함수가 돌아오기 때문에 의존성 배열에 넣지 않아도 된다.
- 책은 클로저로 `useState`를 흉내 내며 설명한다. "클로저 원리로 이해할 수 있지만, 실제 구현은 파이버와 `bind`"라고 보면 정확하다.
- 훅이 호출 순서대로 저장되기 때문에 조건문 안에서 훅을 호출하면 안 된다. 순서가 바뀌면 다른 훅의 값을 읽는다. (3장에서 자세히)

### 오래된 클로저(stale closure)

```jsx
function Timer() {
  const [count, setCount] = useState(0);

  useEffect(() => {
    const id = setInterval(() => {
      setCount(count + 1); // 영원히 0 + 1 → 1에서 멈춘다
    }, 1000);
    return () => clearInterval(id);
  }, []);

  return <p>{count}</p>;
}
```

- 의존성 배열이 `[]`라 effect는 렌더링 #1에서 만든 함수만 실행된다.
- interval 콜백의 `[[Environment]]`는 effect의 환경 레코드를, 그 `[[OuterEnv]]`는 렌더링 #1의 환경 레코드를 가리킨다. 그래서 `count`를 찾으면 항상 0이 나온다.

| 해결 방법 | 원리 |
| --- | --- |
| 의존성 배열 채우기 `[count]` | 값이 바뀔 때마다 effect를 새 렌더링의 클로저로 바꾼다. 대신 interval도 매번 다시 만든다 |
| 함수형 업데이트 `setCount((c) => c + 1)` | 값을 환경 레코드에서 읽지 않고, 리액트가 파이버의 최신 값을 넣어 준다. 이 예제의 정답이다 |
| `useRef` | ref 객체는 파이버에 있어서 렌더링마다 같은 객체다. 어느 클로저든 같은 객체의 `.current`를 읽으니 항상 최신 값이다(1.1의 참조) |
| `useEffectEvent`(React 19.2) | effect를 다시 실행하지 않으면서 최신 props와 state를 읽는 함수를 만든다 |

```jsx
const onVisit = useEffectEvent((url) => {
  logVisit(url, cartCount); // cartCount는 항상 최신 값
});

useEffect(() => {
  onVisit(url);
}, [url]); // url이 바뀔 때만 실행되고, cartCount가 바뀌어도 다시 실행되지 않는다
```

### 의존성 배열은 클로저를 언제 새로 만들지 정하는 장치다

- `useEffect`, `useMemo`, `useCallback`은 렌더링 중에 만든 함수(클로저)를 캐시한다. 의존성 배열은 "이 값이 바뀌면 새 렌더링의 환경 레코드를 붙잡은 새 함수로 바꿔라"라는 신호다.
- 그래서 ESLint의 `react-hooks/exhaustive-deps` 규칙은 사실상 오래된 클로저 검사기다. 의존성을 빠뜨리면 옛 환경 레코드의 값을 계속 읽는다.
- 비교는 1.1에서 본 대로 각 칸을 `Object.is`로 한다. 렌더링 중에 만든 객체를 넣으면 매번 새 클로저로 바뀌고, 객체 안을 직접 수정하면 클로저가 바뀌지 않는다.
