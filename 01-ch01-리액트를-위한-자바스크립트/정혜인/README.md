- [1.1 자바스크립트의 동등 비교](#11-자바스크립트의-동등-비교)
- [1.2 함수](#12-함수)
- [1.3 클래스](#13-클래스)
- [1.4 클로저](#14-클로저)
- [1.5 이벤트 루프와 비동기 통신의 이해](#15-이벤트-루프와-비동기-통신의-이해)
- [1.6 리액트에서 자주 사용하는 자바스크립트 문법](#16-리액트에서-자주-사용하는-자바스크립트-문법)
- [1.7 선택이 아닌 필수, 타입스크립트](#17-선택이-아닌-필수-타입스크립트)
- [🎤 발표 · 공유 준비](#-발표--공유-준비)

> 🧭 **1장 뼈대**: 리액트의 동작을 설명하는 자바스크립트 개념을 절마다 하나씩 짚는 장
>
> - p.59 정리: **클래스형 컴포넌트에 대한 이해는 클래스, 프로토타입, this에 달려 있고, 함수형 컴포넌트에 대한 이해는 클로저에 달려 있음**
> - 정리 기준: 이 JS 개념이 리액트의 어떤 동작을 설명하나
> - `[책 밖]` = 책에 없는 내용(리액트 소스, 공식 문서 등)을 덧붙인 것
> - 발표 · 퀴즈 · 정정은 맨 아래 🎤 발표 · 공유 준비에 모음

<br />

# 1.1 자바스크립트의 동등 비교

- p.20\~34
- 리액트의 렌더링 판단(props 비교, 의존성 배열, memo)은 모두 자바스크립트의 동등 비교를 바탕으로 함
- 그래서 원시 타입과 객체 타입이 값을 어떻게 저장하고 비교하는지부터 알아야 함

<br />

## 📚 자바스크립트의 데이터 타입

- `원시 타입`: undefined, null, boolean, number, string, symbol, bigint 7가지 → 객체가 아닌 모든 타입이며 메서드를 갖지 않음
- `객체 타입`: 원시 타입을 제외한 전부(배열, 함수, 정규식, 클래스 등) → 참조를 전달하기 때문에 참조 타입이라고도 부름
- **헷갈림주의)** `typeof null === 'object'` → 초창기 JS가 값을 표현하던 방식 때문에 생긴 버그인데, 고치면 기존 코드가 깨져서 그대로 남음 (p.22)

<br />

## 📚 값을 저장하는 방식의 차이

- 원시 타입은 불변 값으로 저장되고, 변수에 할당하면 값 자체가 복사됨 → 비교할 때 **값**을 비교
- 객체는 변경 가능한 형태로 저장되고, 복사할 때 참조를 전달함 → 비교할 때 **참조**를 비교

```javascript
const hello = { greet: 'hello, world' }
const hi = { greet: 'hello, world' }

hello === hi              // false
hello.greet === hi.greet  // true
```

### 🤔 객체는 다른데 greet은 왜 같다는 걸까?

- `hello`와 `hi`는 객체 리터럴을 두 번 평가해서 만든 **서로 다른 객체 두 개**임 → 객체끼리의 `===`는 같은 객체(같은 참조)인지를 봄 → false
- `hello.greet`와 `hi.greet`는 둘 다 문자열 `'hello, world'`, 즉 **원시값**임 → 원시값끼리의 `===`는 값이 같은지를 봄 → true
- 같은 `===`라도 피연산자가 객체냐 원시값이냐에 따라 비교 기준이 달라지는 것
- 비유: 같은 문장이 적힌 편지가 든 봉투 두 개 → 봉투(객체)는 서로 다른 봉투, 안의 문장(원시값)은 같은 문장

```javascript
const a = { greet: () => 'hi' }
const b = { greet: () => 'hi' }
a.greet === b.greet   // false ← 안쪽 값도 함수(객체)면 다시 참조 비교
```

⇒ 이 예제가 아래 shallowEqual로 이어짐: 바깥 참조가 달라도 한 겹 열어서 안쪽 값을 비교하면 hello와 hi는 같다고 판단함

- cf) JS DD 11장 원시값과 객체의 비교

<br />

## 📚 Object.is

- `==`는 타입이 다르면 강제 형변환 후 비교, `===`는 타입까지 비교, `Object.is`는 `===`가 놓치는 두 경우를 바로잡음 (ES6)

```javascript
-0 === +0           // true
Object.is(-0, +0)   // false

NaN === NaN           // false
Object.is(NaN, NaN)   // true
```

- 객체 비교는 `Object.is`도 참조 비교라서 `===`와 차이가 없음

<br />

## 📚 리액트에서의 동등 비교

- 리액트는 `objectIs`(`Object.is` 폴리필)와 이를 이용한 `shallowEqual`로 의존성 배열, props 등을 비교함 (p.30\~33)
- **shallowEqual은 객체의 1 depth까지만 비교함**: 참조가 같으면 true → 키 개수가 다르면 false → 각 키의 값을 objectIs로 비교

```javascript
function shallowEqual(objA, objB) {
  if (Object.is(objA, objB)) return true
  if (typeof objA !== 'object' || objA === null || typeof objB !== 'object' || objB === null) return false

  const keysA = Object.keys(objA)
  const keysB = Object.keys(objB)
  if (keysA.length !== keysB.length) return false

  for (const key of keysA) {
    if (!Object.prototype.hasOwnProperty.call(objB, key) || !Object.is(objA[key], objB[key])) return false
  }
  return true
}

shallowEqual({ a: 1 }, { a: 1 })                 // true  ← 1 depth는 값 비교
shallowEqual({ a: { b: 1 } }, { a: { b: 1 } })   // false ← 2 depth부터는 다시 참조 비교
```

- 왜 1 depth까지만? → props는 객체라서 렌더마다 새로 만들어짐 → 참조만 비교하면 항상 다름 → 한 겹 열어서 비교함. 끝까지 재귀로 비교하면 객체가 얼마나 깊을지 몰라 성능에 악영향 (p.33)
- cf) `React.memo`: `counter={100}`은 memo가 렌더링을 막지만, `counter={{ counter: 100 }}`처럼 객체를 넘기면 매번 새 객체라 memo가 무력화됨 (p.32\~33)
- `[책 밖]` `objB.hasOwnProperty(key)`가 아니라 `Object.prototype.hasOwnProperty.call`로 부르는 이유 → `Object.create(null)`로 만든 객체는 프로토타입 체인에 이 메서드가 없고, 같은 이름의 own 프로퍼티로 가려질 수도 있어서. 지금은 `Object.hasOwn`(ES2022)으로 씀 (JS DD 19장)

> 💡 **1.1 정리**
>
> - 리액트의 비교 = `Object.is` + 1 depth shallowEqual
> - 함수, 객체, 배열을 props나 의존성 배열에 넘기면 렌더마다 새 참조가 됨 → useMemo, useCallback이 필요한 이유

<br />

# 1.2 함수

- p.35\~47
- 리액트 컴포넌트도 함수임: props라는 단일 객체를 받아 JSX를 반환하는 함수
- 함수를 정의하는 방식마다 호이스팅과 this가 달라서 리액트 코드에 그대로 영향을 줌

<br />

## 📚 함수를 정의하는 4가지 방법

| 방식 | 예 | 특징 |
| --- | --- | --- |
| 함수 선언문 | `function add(a, b) {}` | 문(statement). 함수 호이스팅 → 선언 전에 호출 가능 |
| 함수 표현식 | `const sum = function (a, b) {}` | 함수는 일급 객체라 변수에 할당 가능. 변수 호이스팅만 일어남 → var면 undefined |
| Function 생성자 | `new Function('a', 'b', 'return a + b')` | 매개변수와 몸통을 문자열로 작성, 클로저도 생성되지 않음 → 쓰지 않음 |
| 화살표 함수 | `const add = (a, b) => a + b` | constructor 없음, arguments 없음, this가 선언 위치의 상위 스코프로 정해짐 |

- 선언문 vs 표현식의 가장 큰 차이 = `호이스팅`
- 어디서든 자유롭게 호출하고 싶으면 선언문, 선언한 뒤에만 쓰도록 흐름을 강제하고 싶으면 표현식 (p.38\~39)

<br />

## 📚 화살표 함수와 this

- 화살표 함수와 일반 함수의 가장 큰 차이 = **this 바인딩** (p.40\~42)
  - 일반 함수의 this: **호출하는 방식**에 따라 런타임에 정해짐
  - 화살표 함수의 this: 자기 this가 없어서 **선언된 위치의 상위 스코프** this를 그대로 씀

```javascript
class Counter extends React.Component {
  state = { count: 0 }

  normalUp() {
    console.log(this) // undefined → this.setState에서 TypeError
  }

  arrowUp = () => {
    console.log(this) // Counter 인스턴스
    this.setState((prev) => ({ count: prev.count + 1 }))
  }

  render() {
    return (
      <>
        <button onClick={this.normalUp}>일반 함수</button>
        <button onClick={this.arrowUp}>화살표 함수</button>
      </>
    )
  }
}
```

- 왜 undefined? → `onClick={this.normalUp}`은 메서드만 떼어서 넘김 → 리액트가 나중에 그냥 호출함(일반 호출) → 클래스 본문은 자동 strict mode → this는 undefined
- 화살표 함수는 클래스 필드로 선언될 때 상위 스코프인 인스턴스를 this로 고정함 → 바벨로 바꾸면 `_this = this`를 잡아 두는 클로저 형태가 됨 (코드 1.6)
- **헷갈림주의)** 본문(p.40)은 일반 함수의 this를 "전역 객체"라고 하는데 코드 주석은 undefined → 클래스 본문은 strict mode라 undefined가 맞음
- `[책 밖]` 일반 메서드는 `prototype`에 하나만 있고 모든 인스턴스가 공유함 / 화살표 클래스 필드는 **인스턴스마다** 새 함수가 생김 → this 고정 vs 메모리 트레이드오프 (생성자의 `this.fn = this.fn.bind(this)`도 인스턴스마다 생김)
- cf) JS DD 20장 strict mode, 22장 this

<br />

## 📚 다양한 함수 살펴보기

- `즉시 실행 함수(IIFE)`: 정의하자마자 한 번 실행되고 다시 호출할 수 없음 → 글로벌 스코프를 오염시키지 않는 독립 스코프, "다시 안 쓰는 함수"라는 신호라 리팩터링에도 도움
- `고차 함수`: 함수를 인수로 받거나 함수를 반환하는 함수 (map 등)
  - 컴포넌트를 받아 새 컴포넌트를 반환하면 `고차 컴포넌트(HOC)` → 1.3 "왜 함수형으로 넘어왔나 ①"과 연결

<br />

## 📚 함수를 만들 때 주의해야 할 사항

- **부수 효과를 최대한 억제하라**
  - 부수 효과: 함수 내부의 작동이 함수 밖에 영향을 주는 것 / 부수 효과가 없는 함수 = `순수 함수` (같은 입력 → 항상 같은 출력)
  - 웹 앱에서 부수 효과는 피할 수 없음 → 없애는 게 아니라 최소화하고 예측 가능하게 → 리액트에서는 useEffect로 모으고, 그마저도 줄이는 방향
- 가능한 한 함수를 작게 만들어라: ESLint `max-lines-per-function`
- 누구나 이해할 수 있는 이름을 붙여라: 빌드 시 Terser가 이름을 줄이므로 한글 이름도 가능, `useEffect(function apiRequest() {...}, [])`처럼 훅 콜백에 이름 붙이기

> 💡 **1.2 정리**
>
> - 리액트 컴포넌트는 함수 → 순수하게(부수 효과 최소화) 만드는 게 기본
> - 클래스형 컴포넌트의 이벤트 핸들러에 화살표 함수를 쓰는 이유 = this 바인딩

<br />

# 1.3 클래스

- p.47\~59
- 16.8 이전 리액트는 클래스형 컴포넌트로 상태를 다뤘음 → 오래된 코드를 읽고 리팩터링하려면 클래스를 알아야 함
- 책 p.47: **클래스를 이해하면 왜 리액트가 함수형으로 패러다임을 바꿨는지 알 수 있고, 클래스의 원리를 이해하면 자연스럽게 프로토타입도 알게 됨** → 이 문단의 답이 아래 "📚 리액트는 왜 클래스에서 함수형으로 넘어왔나"

<br />

## 📚 클래스란 무엇인가?

- 특정한 형태의 객체를 반복적으로 만들기 위한 템플릿 / ES6 이전에는 생성자 함수로 같은 일을 했음
- `constructor`: 객체를 생성할 때 쓰는 특수 메서드, 하나만 존재, 생략 가능
- `프로퍼티`: 인스턴스를 생성할 때 내부에 정의하는 속성값. `#`을 붙이면 private
- `getter / setter`: 값을 가져오거나(get) 설정할(set) 때 쓰는 접근자
- `인스턴스 메서드`: 클래스 안에 선언한 메서드 → 실제로는 **prototype에 선언**되므로 `프로토타입 메서드`라고도 부름
- `정적 메서드`: 인스턴스가 아니라 클래스 이름으로 호출
- `상속`: `extends`로 기존 클래스를 상속받아 확장 → `class App extends React.Component`

<br />

## 📚 인스턴스 메서드와 프로토타입 체이닝

```javascript
class Car {
  constructor(name) { this.name = name }
  hello() { console.log(`안녕하세요, ${this.name}입니다.`) }
}

const myCar = new Car('자동차')
myCar.hello()                                  // 안녕하세요, 자동차입니다.
Object.getPrototypeOf(myCar) === Car.prototype // true
Object.hasOwn(myCar, 'hello')                  // false ← myCar 자신에게는 없음
```

- `myCar`에는 hello가 없는데도 호출됨 → `Car.prototype`에서 찾아서 실행 = **`프로토타입 체이닝`**
- `__proto__`는 원래 표준 의도가 아니라 호환성 때문에 남은 기능 → `Object.getPrototypeOf`를 씀 (p.51)

### 🤔 프로토타입 체이닝은 어떻게 동작하나?

```javascript
const arr = [1, 2, 3]
arr.map((x) => x * 2)                          // arr에는 map이 없음
Object.hasOwn(arr, 'map')                      // false
Object.getPrototypeOf(arr) === Array.prototype // true
Object.hasOwn(Array.prototype, 'map')          // true
```

```txt
arr ──▶ Array.prototype ──▶ Object.prototype ──▶ null
(0, 1, 2, length)  (map, filter, ...)  (hasOwnProperty, toString, ...)
```

- 찾는 순서: ① 객체 자신 → ② `[[Prototype]]`이 가리키는 객체 → ③ 반복 → `null`에 닿으면 undefined
- `arr.map`: arr에 없음 → Array.prototype에서 발견 / `arr.hasOwnProperty`: Array.prototype에도 없음 → Object.prototype에서 발견
- **핵심 1. 메서드는 위에서 찾아도 this는 호출한 객체임** → map은 Array.prototype에 있지만 this는 arr → 메서드 하나를 모든 배열이 공유하면서 각자의 데이터를 다룸 (프로토타입과 this가 맞물리는 지점)
- **핵심 2. 읽기는 체인을 타지만 쓰기는 안 탐** → `a.honk = ...`는 프로토타입을 바꾸지 않고 a에 같은 이름의 프로퍼티를 새로 만들어 가림 = `프로퍼티 섀도잉`

```javascript
class Car { honk() { return 'beep' } }
const a = new Car(), b = new Car()
a.honk = () => 'HONK'
a.honk()  // 'HONK' ← a의 own 프로퍼티가 가림
b.honk()  // 'beep' ← Car.prototype은 그대로
```

- `[책 밖]` 엔진은 매번 체인을 훑지 않도록 hidden class와 인라인 캐시로 최적화함
- cf) JS DD 19장 프로토타입 체인, 프로퍼티 섀도잉

<br />

## 📚 정적 메서드

- 인스턴스가 아닌 **클래스 이름으로** 호출하는 메서드 → `myCar.hello()`는 TypeError, `Car.hello()`는 동작 (p.52\~53)
- 책 설명: 정적 메서드 내부의 this는 인스턴스가 아니라 클래스 자신을 가리키므로 `static getDerivedStateFromProps(props, state)`에서는 `this.state`에 접근할 수 없음
- 인스턴스 없이 어디서든 부를 수 있어서 전역 유틸 함수로 많이 씀

#### `getDerivedStateFromProps`에선 `this.state`를 못 쓴다

```javascript
class Counter {
  count = 0;

  increase() {                 // 인스턴스 메서드
    this.count++;              // this = 인스턴스
  }

  static whoAmI() {            // 정적 메서드
    return this;               // this = Counter 클래스
  }

  static readCount() {
    return this.count;         // Counter "클래스"에서 count를 찾음
  }
}

const c = new Counter();
c.increase();                  // this = c → c.count가 1이 됨

Counter.whoAmI() === Counter;  // true
Counter.readCount();           // undefined ← count는 인스턴스에 있지 클래스엔 없음
```

- 정적 메서드의 `this`는 인스턴스가 아니라 클래스를 가리켜서, 인스턴스의 데이터(this.state, this.props)에 접근할 수 없다

  ```txt
  [Counter]  ←── static whoAmI, readCount가 여기 붙음
      │ prototype
      ▼
  [Counter.prototype]  ←── increase가 여기
      ▲
      │ [[Prototype]]
    [c]  ←── count: 1 (인스턴스 데이터)
  ```

  - 정적 메서드는 맨 위 클래스 박스에 있고, 인스턴스 데이터는 맨 아래 `c`에 있음. 서로 닿는 경로가 없어서 정적 메서드에서 인스턴스 값을 못 읽는 것
  - 정적 메서드는 인스턴스의 프로토타입 체인에 없어서 인스턴스로 접근할 수 없다고 했던 것의 반대 방향과 같음

```javascript
class EmailInput extends React.Component {
  state = {
    email: this.props.defaultEmail,
    prevUserId: this.props.userId,
  };

  static getDerivedStateFromProps(props, state) {
    // this.state ❌ — this가 EmailInput "클래스"라서 인스턴스의 state가 안 보임
    // 그래서 React가 props와 state를 인자로 넘겨줌 ✅

    if (props.userId !== state.prevUserId) {
      // 다른 사용자로 바뀌면 입력값을 초기화
      return { email: props.defaultEmail, prevUserId: props.userId };
    }
    return null;   // 바꿀 게 없으면 null
  }

  render() {
    return <input value={this.state.email} />;   // 일반 메서드라 this.state 가능
  }
}
```

- **`this`로 못 꺼내니까, React가 `props`와 `state`를 인자로 직접 넣어주고**, 메서드는 "바꿀 state"를 **반환**하는 방식

> ⚠️ 정정: `Counter.whoAmI()`처럼 클래스 이름으로 부르면 this는 클래스가 맞다. 하지만 리액트는 gDSFP를 `ctor.getDerivedStateFromProps`로 떼어내 `getDerivedStateFromProps(nextProps, prevState)`로 그냥 호출하므로 this는 undefined다. 결론(this.state 못 씀)은 같고, 이유가 "호출 방식"이다. 자세한 건 바로 아래 🔍 참고

### 🔍 getDerivedStateFromProps 더 파보기

#### ① this는 실제로 undefined

- 리액트는 메서드를 꺼내서 그냥 호출함 → 떼어낸 함수를 일반 호출 + 클래스 본문은 strict mode → this는 undefined
- "this.state를 못 쓴다"는 결론은 같지만, 이유는 **어디에 정의됐나가 아니라 어떻게 호출됐나**임 (JS DD 22장: this는 호출 방식으로 정해짐)

```javascript
// react-reconciler/src/ReactFiberClassComponent.js
const getDerivedStateFromProps = ctor.getDerivedStateFromProps;
let partialState = getDerivedStateFromProps(nextProps, prevState);
```

#### ② 왜 static으로 만들었나

- 2장(p.155): render() 직전, **모든 렌더링마다** 호출됨. 반환한 객체는 state에 합쳐지고, null이면 아무 일도 없음
- 렌더 단계에서 도는 함수라 순수해야 함 → StrictMode에서는 리액트가 부수 효과를 잡으려고 일부러 한 번 더 호출함 `[책 밖, 소스 주석 "Invoke the function an extra time to help detect side-effects"]`
- static으로 만들어 인스턴스(this)에 손대지 못하게 막은 설계로 읽힘 → **"렌더는 순수해야 한다"는 원칙을 문법으로 강제한 사례**
- 역사: 16.3에서 `componentWillReceiveProps`를 대체함. cWRP는 인스턴스 메서드라 this.setState나 API 요청 같은 부수 효과를 넣기 쉬웠고, 중단 · 재시작될 수 있는 비동기 렌더링과 맞지 않았음

#### ③ 함수형에서는?

- 참고: 2018 리액트 공식 블로그 "You Probably Don't Need Derived State", react.dev "You Might Not Need an Effect"

1. **key로 리셋**: `<EmailInput key={userId} defaultEmail={defaultEmail} />` → userId가 바뀌면 새로 마운트되어 state가 초기화됨 (가장 먼저 고려)
2. **렌더 중에 이전 값과 비교해서 setState**: gDSFP의 직접 대응
3. **계산할 수 있는 값은 state로 두지 않음**: 렌더 중에 계산, 비싸면 useMemo

```javascript
function EmailInput({ userId, defaultEmail }) {
  const [email, setEmail] = useState(defaultEmail)
  const [prevUserId, setPrevUserId] = useState(userId)
  if (userId !== prevUserId) {   // 렌더 중 비교 = gDSFP 역할
    setPrevUserId(userId)
    setEmail(defaultEmail)
  }
  return <input value={email} onChange={(e) => setEmail(e.target.value)} />
}
```

- 안티패턴: `useEffect(() => setEmail(defaultEmail), [userId])` → 옛 값으로 한 번 그린 뒤 다시 그림(렌더 2번 + 깜빡임)
- 블로그가 꼽은 대표 버그
  - props를 무조건 state로 복사 → 부모가 리렌더될 때마다 사용자가 입력한 값이 덮어써짐
  - props 값이 바뀔 때만 state를 리셋 → 두 계정의 이메일이 같으면 계정을 바꿔도 리셋이 안 됨 → 그래서 위 메모처럼 비교 기준을 **userId**로 두거나 key를 씀

#### 어디까지, 왜 알아야 하나

| 우선순위 | 내용 | 왜 |
| --- | --- | --- |
| ✅ 꼭 | static이라 this로 인스턴스에 못 닿음 → 리액트가 props, state를 인자로 주고 반환값을 state에 합침 | 1장이 이 예시를 든 이유. static, 프로토타입 체인, this 호출 방식(JS DD 19 · 22 · 25장)을 한 번에 복습 |
| ✅ 꼭 | 파생 상태 다루는 법: key 리셋, 렌더 중 계산, props를 state로 복사하지 않기 | 함수형에서도 그대로 나오는 실무 버그. useEffect로 props를 state에 맞추는 코드는 지금도 흔함 |
| 🔶 알면 좋음 | 렌더 단계 함수라 순수해야 함, StrictMode 이중 호출, cWRP를 대체한 이유 | 2장 생명주기, 10장 동시성 렌더링으로 이어짐 |
| ⏭️ 넘어가도 됨 | 리액트 내부 구현 세부, gDSFP로 새 코드 작성 | react.dev가 클래스형을 Legacy API로 분류. 새 코드는 함수형 |

- 면접 질문 예: "props를 state로 복사하면 뭐가 문제인가요?", "getDerivedStateFromProps는 왜 static인가요?", "props가 바뀔 때 state를 리셋하려면?"
- `[책 오기]` 2장 p.155 예제는 매개변수 이름이 `nextProps`, `prevState`인데 본문에서 `props`, `state`를 씀 → 그대로는 동작하지 않음 (검수 리포트에 없음)

<br />

## 📚 상속

- `extends`로 기존 클래스를 상속받아 기능을 확장 → 리액트 클래스형 컴포넌트가 `React.Component`, `React.PureComponent`를 상속하는 것과 같음 (p.53\~54)
- `[책 밖]` `React.Component`는 리액트 소스(ReactBaseClasses.js)에서 class가 아니라 **생성자 함수 + prototype**으로 작성돼 있음

```javascript
function Component(props, context, updater) {
  this.props = props;
  this.context = context;
  this.refs = emptyObject;
  this.updater = updater || ReactNoopUpdateQueue;
}
Component.prototype.isReactComponent = {};
Component.prototype.setState = function (partialState, callback) {
  this.updater.enqueueSetState(this, partialState, callback, 'setState');
};
```

- `setState`는 내 클래스가 아니라 `React.Component.prototype`에 있음 → 상속 = 이 메서드를 프로토타입 체인으로 찾게 만드는 장치
- 리액트는 `prototype.isReactComponent`가 있으면 new로 호출(클래스형), 없으면 그냥 함수로 호출(함수형)함 (ReactFiber.js의 `shouldConstruct`)

<br />

## 📚 클래스와 함수의 관계

- 클래스를 바벨로 ES5로 바꾸면 프로토타입 기반 생성자 함수가 됨 → **클래스는 프로토타입을 활용한 동작을 문법으로 감싼 것** (p.55\~58, 코드 1.9)

### 🤔 클래스는 프로토타입을 어떻게 활용하나?

| class 문법 | 실제로 하는 일 |
| --- | --- |
| `constructor(name) { this.name = name }` | `function Car(name) { this.name = name }` 생성자 함수 |
| `honk() {}` | `Car.prototype.honk = function () {}` 인스턴스가 공유 |
| `static hello() {}` | `Car.hello = function () {}` 함수 객체 자체의 프로퍼티 |
| `get age()` / `set age()` | `Object.defineProperty(Car.prototype, 'age', ...)` |
| `class Truck extends Car` | `Truck.prototype`의 `[[Prototype]]`을 `Car.prototype`에 연결(메서드 상속) + `Truck`의 `[[Prototype]]`을 `Car`에 연결(static 상속) |

```txt
Car ──prototype──▶ Car.prototype (honk)
 ▲                       ▲
 │ [[Prototype]]         │ [[Prototype]]
Truck ──prototype──▶ Truck.prototype (load)
                         ▲
                         │ [[Prototype]]
                       truck (name)
```

- `truck.honk()`: truck → Truck.prototype(없음) → Car.prototype(발견). this는 truck
- 리액트에 대입: `class Counter extends React.Component`면 Counter.prototype → React.Component.prototype(setState, forceUpdate)로 이어짐

### ⚖️ 클래스는 문법적 설탕인가?

- 책(p.58): 클래스는 프로토타입을 활용하는 문법적 설탕
- JS DD 25장: 단순한 설탕이 아니라 "새로운 객체 생성 메커니즘"
- 책 코드 1.9의 바벨 결과물이 오히려 JS DD 쪽 근거: `_classCallCheck`(new 없이 호출하면 TypeError), `enumerable: false`(메서드가 for...in에 안 나옴), 클래스 본문은 자동 strict mode

⇒ 동작 원리는 프로토타입 그대로이고, 실수 방지 장치가 더해진 것

- cf) JS DD 25장 클래스

### ⚠️ 책 오기: getter/setter 위치

- 코드 1.9 아래 "보기 쉽게 변경한" 코드는 `Object.defineProperty(Car, 'age', ...)`로 생성자 함수 자체에 붙임 → static 접근자가 됨
- 원래 클래스의 `get age` / `set age`는 인스턴스용 → `Car.prototype`에 붙여야 맞음. 같은 쪽의 바벨 결과물도 프로토타입 쪽(protoProps)에 넣음
- 검수 리포트에 없는 내용 → 스터디 공유 거리

<br />

## 📚 리액트는 왜 클래스에서 함수형으로 넘어왔나

- 출처: 리액트 공식 문서 Introducing Hooks > Motivation(2018) / 책 2.3.1 클래스형 컴포넌트의 한계(p.161\~166, 책은 "추측해보자면"이라고 씀)
- **헷갈림주의)** 리액트 팀이 든 이유는 3가지이고, 그중 this를 직접 말하는 건 ③의 일부뿐임. "this에서 클로저로"는 p.59의 정리(무엇을 이해해야 하나)이고, 클로저는 훅이 동작하는 **수단**이지 넘어온 **이유**는 아님

### ① 컴포넌트 간에 상태 로직을 재사용하기 어렵다

- 리액트에는 컴포넌트에 재사용 가능한 동작(스토어 연결, 구독 등)을 붙이는 방법이 없었음
- 클래스에서 상태는 인스턴스(`this.state`)에, 그 상태를 다루는 로직은 생명주기 메서드에 묶여 있음 → "상태 + 로직"만 함수처럼 떼어낼 단위가 없음
- 그래서 컴포넌트를 하나 더 만들어 감싸는 방식(HOC, render props)을 씀 → 쓰려면 컴포넌트 구조를 바꿔야 함 → DevTools에 provider, consumer, HOC, render props가 겹겹이 쌓인 **래퍼 지옥(wrapper hell)**
- `[책 밖]` HOC를 여러 개 겹치면 같은 이름의 props가 충돌하고, 어떤 props가 어느 HOC에서 왔는지 추적하기 어려움

```javascript
// 클래스: HOC로 감싸서 재사용
function withWindowWidth(Component) {
  return class extends React.Component {
    state = { width: window.innerWidth }
    onResize = () => this.setState({ width: window.innerWidth })
    componentDidMount() { window.addEventListener('resize', this.onResize) }
    componentWillUnmount() { window.removeEventListener('resize', this.onResize) }
    render() { return <Component {...this.props} width={this.state.width} /> }
  }
}
export default withWindowWidth(withUser(withTheme(Profile))) // 감쌀수록 래퍼가 쌓임

// 훅: 그냥 함수 호출로 재사용
function useWindowWidth() {
  const [width, setWidth] = useState(window.innerWidth)
  useEffect(() => {
    const onResize = () => setWidth(window.innerWidth)
    window.addEventListener('resize', onResize)
    return () => window.removeEventListener('resize', onResize)
  }, [])
  return width
}

function Profile() {
  const width = useWindowWidth() // 컴포넌트 계층은 그대로
}
```

⇒ 커스텀 훅은 그냥 함수라서 **컴포넌트 계층을 바꾸지 않고** 상태 로직을 재사용하고 따로 테스트할 수 있음

- 책 대응: "애플리케이션 내부 로직의 재사용이 어렵다"(p.162) / 1.2 고차 함수 → HOC

### ② 복잡한 컴포넌트는 이해하기 어려워진다

- 하나의 생명주기 메서드에 **서로 관련 없는 로직**이 섞임 (componentDidMount에 데이터 요청 + 이벤트 리스너 등록)
- 반대로 **하나의 관심사**는 여러 메서드로 쪼개짐 (구독은 componentDidMount, 해제는 componentWillUnmount, 변경 대응은 componentDidUpdate)
- **함께 바뀌는 코드는 흩어지고, 관련 없는 코드는 한 메서드에 모임** → 버그와 불일치가 생기기 쉬움
- 상태 로직이 여기저기 퍼져 있어서 작은 컴포넌트로 쪼개기도, 테스트하기도 어려움 → 외부 상태 관리 라이브러리에 기대게 되는 이유 중 하나

```javascript
class ChatRoom extends React.Component {
  componentDidMount() {
    subscribe(this.props.roomId)        // 관심사 A: 구독
    document.title = this.props.roomId  // 관심사 B: 제목
  }
  componentDidUpdate(prevProps) {
    if (prevProps.roomId !== this.props.roomId) { // 빼먹기 쉬움 → 예전 방을 계속 구독
      unsubscribe(prevProps.roomId)
      subscribe(this.props.roomId)
    }
    document.title = this.props.roomId  // B가 또 등장
  }
  componentWillUnmount() {
    unsubscribe(this.props.roomId)      // A의 나머지 절반
  }
}

function ChatRoom({ roomId }) {
  useEffect(() => {                     // 관심사 A를 한곳에
    subscribe(roomId)
    return () => unsubscribe(roomId)
  }, [roomId])

  useEffect(() => {                     // 관심사 B를 한곳에
    document.title = roomId
  }, [roomId])
}
```

⇒ 훅은 생명주기가 아니라 **관련 있는 것끼리(구독, 데이터 요청)** 나눔

- 책 대응: "데이터의 흐름을 추적하기 어렵다", "기능이 많아질수록 컴포넌트의 크기가 커진다"(p.161\~162)

### ③ 클래스는 사람과 기계 모두를 헷갈리게 한다

- **사람**
  - JS의 this는 다른 언어와 다르게 호출 방식으로 정해짐 → 이벤트 핸들러를 bind 하거나 화살표 함수로 써야 함 (1.2 화살표 함수와 this)
  - props, state, 단방향 데이터 흐름은 이해해도 클래스에서 막히는 경우가 많음
  - 함수형과 클래스형 중 언제 뭘 쓸지를 두고 숙련자끼리도 의견이 갈림
- **기계(도구)**
  - 미니파이: 클래스 메서드는 `prototype` 객체의 **프로퍼티**임 → 밖에서 `instance.handleChange`처럼 이름으로 접근할 수 있으니 이름을 줄이거나 안 쓰는 메서드를 지울 수 없음 (책 p.163\~164 빌드 결과: 이름이 그대로고, 안 쓰는 handleChange도 번들에 남음) ↔ 함수형 컴포넌트 안의 함수는 **지역 변수**라 이름을 줄이고, 안 쓰면 지울 수 있음 `[이유 설명은 책 밖]`
  - 핫 리로딩: 클래스형은 state가 인스턴스에 있음 → render를 고치면 반영할 방법이 인스턴스를 새로 만드는 것뿐 → state가 초기값으로 돌아감 ↔ 함수형은 state를 함수가 아니라 클로저에 저장해 두므로 함수가 다시 실행돼도 유지됨 (p.165\~166) `[책 밖: 실제 저장 위치는 파이버의 훅 리스트]`
  - 컴파일러 최적화: 리액트 팀이 Prepack으로 컴포넌트 폴딩(미리 계산해서 펼치기)을 실험했는데, 클래스 패턴이 최적화를 느린 경로로 떨어뜨렸음 `[책 밖]`
- 책 대응: "클래스는 함수에 비해 상대적으로 어렵다", "코드 크기를 최적화하기 어렵다", "핫 리로딩을 하는 데 상대적으로 불리하다"(p.162\~166)

### ➕ 덧붙임: this.props는 가변이다

- 공식 3가지에는 없고, Dan Abramov "How Are Function Components Different from Classes?"(2019)에서 나온 이유
- 클래스형은 인스턴스 하나에 리액트가 this.props를 최신 값으로 갈아 끼움 → 비동기 콜백이 의도와 다른 값을 읽음 → 1.4 ProfilePage 예제

### 📊 매핑 정리

| 리액트 팀의 이유 | 책 2.3.1 (p.161\~166) | 1장 연결 |
| --- | --- | --- |
| ① 상태 로직 재사용이 어렵다 | 애플리케이션 내부 로직의 재사용이 어렵다 | 1.2 고차 함수 → HOC |
| ② 관련 로직이 생명주기에 흩어진다 | 데이터 흐름 추적이 어렵다, 컴포넌트가 커진다 | 1.3 생명주기 = 프로토타입 메서드 |
| ③ 사람이 헷갈린다 | 클래스는 함수에 비해 어렵다 | 1.2 화살표 함수와 this |
| ③ 기계가 헷갈린다 | 코드 크기 최적화가 어렵다, 핫 리로딩이 불리하다 | 1.3 메서드 = prototype의 프로퍼티, 1.4 클로저 |

### 🤔 그래서 리액트에서 클래스형과 함수형은 어떻게 다르게 돌아가나?

```javascript
// 클래스형 (리액트 내부를 단순화)
const instance = new Counter(props) // prototype.isReactComponent가 있으면 new로 호출
instance.render()                   // Counter.prototype에서 찾음
instance.setState(...)              // React.Component.prototype까지 올라가서 찾음
instance.componentDidMount()        // Counter.prototype에서 찾음

// 함수형
const element = Counter(props)      // 그냥 호출. new도, 인스턴스도, this도 없음
```

- 클래스형: 인스턴스 하나가 화면에 있는 동안 계속 살아 있고, 리액트가 this.props, this.state를 새 값으로 갈아 끼움
- 함수형: 렌더마다 함수를 새로 호출함 → state는 리액트(파이버의 훅 리스트)가 들고 있고, 컴포넌트는 클로저로 그 렌더의 값을 봄

> 💡 **1.3 정리 (p.59)**
>
> - 클래스를 알면 클래스형 컴포넌트의 생명주기 구현, React.Component를 상속하는 이유, 화살표 함수 메서드와 일반 메서드의 차이를 이해할 수 있음
> - 클래스형 = 클래스 · 프로토타입 · this / 함수형 = 클로저

<br />

# 1.4 클로저

- p.59\~69
- 함수형 컴포넌트의 구조와 작동 방식, 훅의 원리, 의존성 배열을 이해하려면 클로저를 알아야 함

<br />

## 📚 클로저의 정의

- MDN: **클로저는 함수와 함수가 선언된 어휘적 환경(Lexical Scope)의 조합**
- 어휘적 환경 = 변수가 코드 내부에서 **어디서 선언됐는지** → 호출한 곳이 아니라 선언한 곳이 상위 스코프를 정함
- cf) JS DD 24장 렉시컬 스코프, `[[Environment]]`

<br />

## 📚 변수의 유효 범위, 스코프

- `전역 스코프`: 어디서든 접근 가능. 브라우저는 window, Node.js는 global에 바인딩됨
- `함수 스코프`: JS는 기본적으로 함수 레벨 스코프 → var는 `{}` 블록이 아니라 함수 단위로 유효 범위가 정해짐
- 스코프가 중첩되면 가장 가까운 스코프에서부터 변수를 찾음

<br />

## 📚 클로저의 활용

- 전역 변수로 둔 상태는 누구나 바꿀 수 있음 → 클로저로 감싸면 노출한 함수로만 상태를 바꾸게 할 수 있음 (정보 은닉)

```javascript
function Counter() {
  let counter = 0
  return {
    increase() { return ++counter },
    decrease() { return --counter },
    counter() { return counter },
  }
}

const c = Counter()
c.increase() // 1 ← counter 변수에는 밖에서 직접 접근할 수 없음
```

- 리액트에서의 클로저(p.65): `useState` 호출이 끝났는데도 `setState`가 최신 state를 알고 있음 → useState 내부에서 클로저가 state를 붙잡고 있어서 가능

### 🤔 함수형 = 클로저, 클래스형 = this — 예시로

```javascript
class ProfilePage extends React.Component {
  showMessage = () => alert('Followed ' + this.props.user)
  handleClick = () => setTimeout(this.showMessage, 3000)
  render() { return <button onClick={this.handleClick}>Follow</button> }
}

function ProfilePage({ user }) {
  const showMessage = () => alert('Followed ' + user)
  const handleClick = () => setTimeout(showMessage, 3000)
  return <button onClick={handleClick}>Follow</button>
}
```

- 시나리오: user가 'Dan'일 때 Follow 클릭 → 3초 안에 user를 'Sophie'로 바꿈
- 클래스형: "Followed Sophie" ❌ → this는 인스턴스 하나이고 리액트가 `this.props`를 최신으로 갈아 끼움 → 3초 뒤 **읽는 시점**의 값을 읽음
- 함수형: "Followed Dan" ✅ → 클릭한 렌더의 user를 클로저가 붙잡고 있음 → 렌더마다 새 함수, 새 스코프
- 대신 함수형의 대가는 `stale closure`

```javascript
function Timer() {
  const [count, setCount] = useState(0)
  useEffect(() => {
    const id = setInterval(() => setCount(count + 1), 1000) // count는 계속 0
    return () => clearInterval(id)
  }, [])
}
// 해결: setCount((c) => c + 1) ← 함수형 업데이트로 count 의존 자체를 없앰
```

|  | 클래스형 | 함수형 |
| --- | --- | --- |
| state가 사는 곳 | 인스턴스(`this.state`) | 파이버의 훅 리스트 |
| 값에 접근하는 방법 | this를 통해 읽는 시점의 값 | 클로저로 그 렌더의 값 |
| 비동기 콜백에서 | 최신 값 (의도와 다를 수 있음) | 그 렌더의 값 (낡을 수 있음) |
| 대표 버그 | this 바인딩 소실 | stale closure |

- 출처 `[책 밖]`: Dan Abramov, "How Are Function Components Different from Classes?"
- cf) 3장 useState · useEffect

<br />

## 📚 주의할 점

```javascript
for (var i = 0; i < 5; i++) {
  setTimeout(function () { console.log(i) }, i * 1000)
}
// 의도: 0, 1, 2, 3, 4 / 실제: 5만 다섯 번
```

- 이유: var는 함수 레벨 스코프라 i가 하나뿐 → 콜백 5개가 같은 i를 봄 → 콜백이 실행될 때는 이미 반복이 끝나 5
- 해결 1: `let` → 블록 레벨 스코프라 반복마다 새 i가 생김
- 해결 2: 즉시 실행 함수에 i를 인수로 넘겨 반복마다 새 스코프(클로저)를 만듦

### 🤔 클로저를 적절한 스코프에 가두지 않으면 성능에 악영향?

- "클로저의 비용"은 두 가지를 구분해야 함
  - (a) **메모리**: 클로저가 살아 있는 동안 캡처한 스코프가 GC되지 않음 ← 책이 말하는 것
  - (b) **참조 동일성**: 렌더마다 새 함수가 생겨 memo · 의존성 배열이 깨짐 ← 1.1, JS DD 2회차 토글 ①
- 책 예제(코드 1.10 · 1.11, p.67\~69): 일반 함수 버전은 클릭할 때 천만 길이 배열을 만들고 끝나면 버림. 클로저 버전은 `heavyJobWithClosure()`를 호출한 순간 배열을 만들고, 리스너가 innerFunc를 붙잡는 동안 계속 메모리에 둠
- 클릭마다 다시 만들지 않으니 빠르지만 메모리를 상주시킴 = 사실상 캐시

⇒ "적절한 스코프에 가둔다" = **필요한 것만, 필요한 기간만 붙잡는다**

### 🛠️ 실무에서 실수하기 쉬운 5가지

1. **useEffect 클린업 누락**: 핸들러가 컴포넌트 스코프(props, state, 큰 데이터)를 붙잡고, 언마운트 뒤에도 실행됨

   ```javascript
   useEffect(() => {
     const onResize = () => setWidth(window.innerWidth)
     window.addEventListener('resize', onResize)
     return () => window.removeEventListener('resize', onResize) // 같은 참조여야 제거됨
   }, [])
   ```

2. **같은 스코프의 큰 데이터가 함께 붙잡힘** `[책 밖, V8 동작]`: V8은 한 스코프에서 클로저들이 캡처하는 변수를 컨텍스트 객체 하나에 모음 → 큰 데이터를 안 쓰는 핸들러도, 같은 스코프에서 그 데이터를 쓰는 다른 클로저가 있으면 데이터를 같이 붙잡음

   ```javascript
   function setupTable(rows) {                    // rows: 10만 건
     const count = rows.length
     const debugDump = () => console.log(rows)    // rows 캡처 (한 번도 안 불려도)
     window.addEventListener('scroll', () => console.log(count)) // rows는 안 쓰지만 같이 유지됨
   }
   // 해결: 큰 데이터를 쓰는 로직을 별도 함수로 분리하고, 오래 사는 핸들러의 스코프에는 필요한 값만 남김
   ```

3. **컴포넌트 안에서 debounce · throttle 생성**: 렌더마다 새 debounce 인스턴스가 생겨 디바운스가 동작하지 않고, 남은 타이머들이 옛 렌더의 클로저를 붙잡음

   ```javascript
   // ❌ 렌더마다 새로 만들어짐
   const search = debounce((v) => fetchResult(v), 300)

   // ✅ 한 번만 만들고 언마운트 시 정리
   const search = useMemo(() => debounce((v) => fetchResult(v), 300), [])
   useEffect(() => () => search.cancel(), [search])
   ```

4. **모듈 스코프 캐시에 계속 쌓기**: 컴포넌트 밖 `const cache = new Map()`에 콜백 · DOM · 큰 응답을 넣으면 앱이 끝날 때까지 GC되지 않음 (전역 var가 GC되지 않는 것과 같은 원리) → 상한(LRU)을 두거나, 키가 객체면 WeakMap, 서버 데이터는 React Query의 gcTime 같은 장치에 맡김
5. **언마운트 뒤 도착하는 비동기 응답**: fetch 콜백이 setState와 컴포넌트 스코프를 응답이 올 때까지 붙잡고, 경쟁 상태도 생김 → 클린업에서 AbortController로 취소 (3장)

- 확인 방법: 의심 동작 전후 힙 스냅샷 비교, Detached 노드, 유지된 크기 (7장)

> 💡 **1.4 정리**
>
> - 클로저 = 함수 + 선언된 위치의 스코프 → 함수형 컴포넌트와 훅은 이걸로 렌더마다 값을 붙잡음
> - 클로저는 공짜가 아님 → 필요한 것만, 필요한 기간만 붙잡도록 스코프를 좁혀야 함

<br />

# 1.5 이벤트 루프와 비동기 통신의 이해

- p.70\~79
- 리액트도 16부터 비동기로 작동하는 렌더링이 생김 → 싱글 스레드인 JS가 비동기를 어떻게 처리하는지 알아야 함

<br />

## 📚 싱글 스레드 자바스크립트

- `프로세스`: 프로그램을 구동해 OS로부터 자원을 할당받은 작업 단위 / `스레드`: 프로세스 안에서 실행되는 더 작은 단위, 같은 프로세스의 스레드끼리 자원을 공유
- JS 코드는 하나의 스레드에서 순차적으로 실행됨 → 하나의 작업이 끝나기 전엔 다음 작업이 실행되지 않음 = **`Run-to-completion`**
- 장점: 동시성을 고민할 필요가 없음 / 단점: 오래 걸리는 작업이 있으면 화면이 멈춘 것처럼 보임
- `[책 밖 · CS]` 책의 "C는 실행 중인 스레드를 시스템이 임의로 멈추고 다른 스레드를 먼저 실행할 수 있다" = `선점형 스케줄링`. JS의 Run-to-completion은 선점이 없음 → 그래서 리액트 18 동시성 렌더링은 렌더 작업을 잘게 쪼개 **스스로 양보(yield)** 하는 방식을 씀 (10장)
- 파볼 질문: 브라우저는 멀티 프로세스인데 JS는 왜 싱글 스레드인가? Web Worker는 무엇을 포기하고 병렬성을 얻나? (DOM 접근 불가, 메모리 공유 대신 메시지 전달)

<br />

## 📚 이벤트 루프

- 이벤트 루프는 ECMAScript 표준이 아님 → 런타임(브라우저, Node.js)이 제공하는 장치 (책은 V8 기준)
- `호출 스택`: 실행할 코드나 함수를 순서대로 쌓는 스택
- `이벤트 루프`: 호출 스택이 비었는지 확인하고, 비었으면 태스크 큐에서 실행할 태스크를 꺼내 넣는 일을 반복
- `태스크 큐`: 실행할 태스크(비동기 콜백, 이벤트 핸들러)의 집합. 이름과 달리 자료구조 큐가 아니라 set → 실행 가능한 가장 오래된 태스크를 골라야 해서
- 타이머 대기, 네트워크 요청 같은 비동기 작업 자체는 메인 스레드가 아니라 브라우저/Node.js가 따로 처리함 → 끝나면 콜백만 태스크 큐로 들어옴
- 그래서 `setTimeout(fn, 0)`은 "0초 뒤"가 아니라 "호출 스택이 빈 뒤"에 실행됨

<br />

## 📚 태스크 큐와 마이크로 태스크 큐

| 큐 | 대표 작업 |
| --- | --- |
| 태스크 큐 | setTimeout, setInterval, setImmediate |
| 마이크로 태스크 큐 | Promise, queueMicrotask, MutationObserver, process.nextTick |

- **마이크로 태스크 큐가 우선권을 가짐** → 마이크로 태스크 큐가 빌 때까지 태스크 큐 실행이 미뤄짐
- 렌더링은 마이크로 태스크 큐를 비운 뒤, 다음 태스크 전에 일어남 → 동기 코드 → 마이크로 태스크 → 렌더링 → 태스크
- 코드 1.12 결과: 동기 코드와 마이크로 태스크는 다 끝날 때까지 화면이 안 바뀌고, setTimeout은 숫자가 순차적으로 렌더링됨 → **동기 코드뿐 아니라 마이크로 태스크도 렌더링을 막을 수 있음**
- requestAnimationFrame 예제: a, c, d, b → 렌더링(rAF)은 마이크로 태스크와 태스크 사이
- **헷갈림주의)** `[책 밖]`
  - 렌더링 기회는 매 루프마다 오는 게 아니라 브라우저가 화면 주사율에 맞춰 정함(60Hz면 약 16ms마다). 정확한 순서는 "태스크 하나 → 마이크로 태스크 큐 전부 → (렌더링할 때가 됐으면) 렌더링"
  - 그래서 rAF와 setTimeout(0)의 순서는 다음 프레임이 언제 오느냐에 따라 달라질 수 있음 → 직접 돌려보면 b가 d보다 먼저 나오기도 함
  - process.nextTick, setImmediate는 Node.js 전용

```javascript
console.log(1)
setTimeout(() => console.log(2))
Promise.resolve().then(() => console.log(3))
queueMicrotask(() => console.log(4))
console.log(5)
// 1 → 5 → 3 → 4 → 2
```

- 동기(1, 5) → 마이크로 태스크는 등록 순서대로(3, 4) → 태스크(2)

> 💡 **1.5 정리**
>
> - JS 실행은 싱글 스레드지만 태스크 큐, 마이크로 태스크 큐, 이벤트 루프, 브라우저/Node.js API가 함께 비동기를 처리함
> - 무거운 동기 작업이나 마이크로 태스크는 렌더링을 막음 → 리액트 동시성 렌더링이 작업을 쪼개는 이유

<br />

# 1.6 리액트에서 자주 사용하는 자바스크립트 문법

- p.80\~98
- 리액트 코드는 구조 분해 할당, 전개 구문 같은 최신 문법을 많이 씀 → 바벨이 ES5로 트랜스파일한 결과를 보면 각 문법의 비용을 알 수 있음

<br />

## 📚 구조 분해 할당

- `배열 구조 분해`: `const [state, setState] = useState()` → `,`의 위치로 값이 정해짐
  - useState가 배열을 반환하는 이유(책의 추측): 배열 구조 분해는 이름을 자유롭게 정할 수 있고, 객체 구조 분해는 이름을 바꾸기 번거로움
  - 기본값은 **undefined일 때만** 쓰임 → null이면 기본값이 안 쓰임
  - `...rest`로 나머지를 배열로 받음
- `객체 구조 분해`: 키 이름으로 꺼냄 → props를 꺼낼 때 가장 많이 씀. 새 이름(`{ a: first }`), 기본값, 계산된 속성 이름(`{ [key]: a }`), `...rest`
- 바벨: 객체 구조 분해(특히 rest)는 `_objectWithoutProperties` 같은 헬퍼가 붙어 번들이 커짐 → ES5를 지원해야 한다면 꼭 필요한지 따져볼 것

<br />

## 📚 전개 구문

- 배열: `[...arr1, ...arr2]` → push, concat 없이 합성하고 새 배열로 복사
- 객체: `{ ...obj1, ...obj2 }` → **순서가 중요함**, 뒤에 오는 값이 앞의 값을 덮어씀
- 바벨: 객체 전개 구문도 헬퍼가 붙어 트랜스파일 결과가 큼
- `[책 밖]` 전개 구문은 **얕은 복사**이고 **own enumerable 프로퍼티만** 복사함 → 클래스 인스턴스를 spread하면 프로토타입 메서드가 사라짐 (1.3 프로토타입 체인). JSON 직렬화, 서버 → 클라이언트 props(11장)도 같은 이유로 메서드가 빠짐

```javascript
class User { constructor(n) { this.name = n } greet() { return `hi ${this.name}` } }
const copy = { ...new User('kim') }
copy.name   // 'kim'
copy.greet  // undefined ← greet은 User.prototype에 있었음
```

<br />

## 📚 객체 초기자

- 키와 값의 변수 이름이 같으면 `{ a, b }`로 축약 → 바벨 결과도 `{ a: a, b: b }`로 단순 변환, 비용 없음

<br />

## 📚 Array 프로토타입의 메서드: map, filter, reduce, forEach

- `map`: 같은 길이의 새 배열 → 배열로 리액트 요소를 만들 때
- `filter`: 콜백이 truthy를 반환한 원소만 모은 새 배열
- `reduce`: 초깃값부터 누적해 하나의 값으로. filter + map을 한 번에 할 수도 있지만 가독성은 filter + map이 나음
- `forEach`: 반환값 없음(undefined), 에러를 던지지 않는 이상 **중간에 멈출 수 없음** → 콜백 안의 return은 그 콜백만 끝냄
- cf) 이름 그대로 전부 `Array.prototype`에 있음 → `arr.map`은 1.3 프로토타입 체이닝의 실제 예

<br />

## 📚 삼항 조건 연산자

- `조건 ? 참 : 거짓` → JSX 조건부 렌더링에 가장 많이 씀
- 중첩하면 읽기 어려움 → 중첩은 피함
- 즉시 실행 함수로 if문을 JSX 안에 쓸 수도 있지만 가독성이 떨어져 잘 안 씀
- `[책 밖]` `{count && <List />}`에서 count가 0이면 0이 그대로 렌더링됨 → `count > 0 &&`나 삼항으로

> 💡 **1.6 정리**
>
> - 최신 문법은 바벨이 트랜스파일함 → 타깃 환경(ES5 지원 여부)에 따라 번들 비용이 달라짐
> - 전개 구문은 얕은 복사라 불변성 업데이트에 쓰되, 중첩 객체는 안쪽까지 새로 만들어야 함

<br />

# 1.7 선택이 아닌 필수, 타입스크립트

- p.98\~116

<br />

## 📚 타입스크립트란?

- "TypeScript is JavaScript with syntax for types." → 런타임이 아니라 **빌드(트랜스파일) 타임**에 타입을 체크함
- JS의 슈퍼셋일 뿐 → JS에서 불가능한 일은 TS에서도 불가능
- 예전에는 Flow도 쓰였지만 지금은 TS가 사실상 표준. JS로만 작성된 라이브러리는 DefinitelyTyped(`@types/...`)로 타입을 제공받음

<br />

## 📚 리액트 코드를 효과적으로 작성하기 위한 활용법

- **any 대신 unknown**: unknown은 모든 값을 받을 수 있지만(top type) 바로 쓸 수 없음 → 타입 가드로 좁혀야 씀
  - `never`(bottom type): 어떤 값도 들어올 수 없는 타입. `string & number`처럼 교집합이 없으면 never → props를 받지 않는 클래스형 컴포넌트를 `Record<string, never>`로 표현
- `타입 가드`: `instanceof`(어떤 클래스의 인스턴스인지 → 프로토타입 체인으로 판단), `typeof`, `in`(특정 키가 있는지)
- `제네릭`: 여러 타입에 대응하면서 타입 정보를 유지함 → `useState<string>()`처럼 기본값 없이 쓸 때 타입을 명시
- `인덱스 시그니처`: `[key: string]: number`, `Record<Key, Value>`

### 🤔 Object.keys는 왜 string[]을 반환하나?

- JS 객체는 열려 있고, TS는 값의 형태로 타입을 판단함 = `구조적 타이핑`(덕 타이핑) → 타입에 선언된 키보다 더 많은 키를 가진 객체도 그 타입에 들어갈 수 있음 → 키를 `(keyof T)[]`로 확정할 수 없음
- 해결: `as`로 단언, `keysOf` 같은 함수 만들기, 가져온 키를 단언
- cf) 구조적 타이핑 때문에 모양이 같으면 이름이 다른 타입도 구분하지 못함 → JS DD 2회차에서 본 Branded Types가 이걸 우회하는 기법

<br />

## 📚 타입스크립트 전환 가이드

- `tsconfig.json` 먼저 작성 (outDir, allowJs, target, include)
- JSDoc + `// @ts-check`로 JS 파일 그대로 점진적으로 체크
- 타입이 없는 라이브러리는 `@types/...` 설치
- 파일 단위로 조금씩: 상수나 유틸처럼 의존성이 없는 파일부터, 타입은 가능한 한 좁게

> 💡 **1.7 정리**
>
> - 타입스크립트는 런타임을 바꾸지 않음 → JS 동작 원리를 아는 게 먼저
> - any 대신 unknown + 타입 가드, Object.keys 같은 문제는 구조적 타이핑에서 옴

---

# 🎤 발표 · 공유 준비

<details>
<summary><b>🥇 메인 발표 추천: "리액트는 왜 클래스에서 함수로 갔나 — this와 클로저로 읽기"</b></summary>

- 왜 이 주제: 1.2(this) · 1.3(클래스 · 프로토타입) · 1.4(클로저)를 한 이야기로 꿰고, 2장 2.3.1 클래스형 컴포넌트의 한계까지 미리 연결함
- 15분 구성
  1. (3분) 같은 카운터를 클래스형 / 함수형으로 나란히: `this.state` vs `useState`
  2. (3분) 클래스형이 돌아가는 방식: 리액트가 new로 인스턴스 생성 → 프로토타입 체인에서 render, setState를 찾음. 리액트 소스 한 장(`function Component` + `Component.prototype.setState`, `shouldConstruct`)
  3. (4분) 리액트 팀의 이유 3가지: ①은 withWindowWidth vs useWindowWidth, ②는 ChatRoom 코드, ③은 책 p.163\~164 빌드 결과
  4. (3분) 라이브 데모: ProfilePage setTimeout 예제. 결과를 청중에게 먼저 예측받기
  5. (2분) 함수형의 대가 stale closure + 정리 표 + 질문
- 주의: "this가 싫어서 넘어왔다"로 줄이지 않기. this는 이유 ③의 일부이고, 클로저는 이유가 아니라 수단
- 준비물: CodeSandbox 같은 곳에 클래스형 / 함수형 두 버전 띄워두기

</details>

<details>
<summary><b>🗺️ 1장 읽는 법 & 시간 배분</b></summary>

- 100쪽 중 절반 넘게 JS DD에서 이미 한 내용 → 절마다 "이 JS 개념이 리액트의 어떤 동작을 설명하나" 하나만 묻고 정리

| 절 | 쪽 | 무게 | 정리할 리액트 연결 |
| --- | --- | --- | --- |
| 1.1 동등 비교 | p.20\~34 | ⭐⭐⭐ | `Object.is` + 1 depth shallowEqual → memo, 의존성 배열 |
| 1.2 함수 | p.35\~47 | ⭐ | 화살표 함수의 this, 부수 효과 억제 → 순수한 컴포넌트 |
| 1.3 클래스 | p.47\~59 | ⭐⭐ | 생명주기 = 프로토타입 메서드, extends React.Component, 함수형으로 넘어온 이유 |
| 1.4 클로저 | p.59\~69 | ⭐⭐⭐ | useState가 클로저인 이유, 클로저의 메모리 비용 |
| 1.5 이벤트 루프 | p.70\~79 | ⭐⭐⭐ | 동기 → 마이크로 태스크 → 렌더링 → 태스크 |
| 1.6 자주 쓰는 문법 | p.80\~98 | ⭐ | 바벨 변환 비용, spread는 얕은 복사 |
| 1.7 타입스크립트 | p.98\~116 | ⭐⭐ | unknown, 타입 가드, 구조적 타이핑 |

</details>

<details>
<summary><b>🔗 JS DD ↔ React DD 연결 지도</b></summary>

| 책 위치 | 연결 내용 | JS DD |
| --- | --- | --- |
| 1.2 화살표 함수 (p.40\~42) | 메서드를 떼어 넘기면 this를 잃음, 클래스 본문은 strict mode | 20, 22, 26장 |
| 1.3 인스턴스 메서드 (p.50\~51) | 메서드는 prototype에, 프로토타입 체이닝, 섀도잉 | 19장 |
| 1.3 정적 메서드 (p.52\~53) | gDSFP에서 this.state를 못 쓰는 이유 = 호출 방식 | 19, 22, 25장 |
| 1.3 상속 (p.53\~54) | React.Component = 생성자 함수 + prototype | 17, 19장 |
| 1.3.2 (p.55\~58) | 클래스는 문법적 설탕인가 | 25장 |
| 1.4 클로저 (p.59\~69) | 렉시컬 스코프, 정보 은닉, useState | 23, 24장 |
| 1.1.4 shallowEqual (p.30) | `hasOwnProperty.call`을 쓰는 이유 | 19장 |
| 1.6.2 전개 구문 (p.88\~) | 인스턴스를 spread하면 메서드가 사라짐 | 19, 35장 |

</details>

<details>
<summary><b>🧪 함정 코드 퀴즈</b></summary>

```javascript
// 1. 객체 vs 원시값 (1.1)
const hello = { greet: 'hello, world' }
const hi = { greet: 'hello, world' }
hello === hi              // ?
hello.greet === hi.greet  // ?

// 2. 떼어낸 메서드의 this (1.3)
class A { static who() { return this } }
A.who() === A   // ?
const who = A.who
who()           // ?

// 3. spread와 프로토타입 (1.6)
class User { constructor(n) { this.name = n } greet() { return `hi ${this.name}` } }
const copy = { ...new User('kim') }
copy.greet      // ?

// 4. 섀도잉 (1.3)
class Car { honk() { return 'beep' } }
const a = new Car(), b = new Car()
a.honk = () => 'HONK'
b.honk()        // ?

// 5. 출력 순서 (1.5)
console.log(1)
setTimeout(() => console.log(2))
Promise.resolve().then(() => console.log(3))
queueMicrotask(() => console.log(4))
console.log(5)
```

- 정답: ① false / true ② true / undefined ③ undefined ④ 'beep' ⑤ 1 → 5 → 3 → 4 → 2
- 정답보다 "왜"를 말하게 하는 게 포인트

</details>

<details>
<summary><b>🧩 토론 거리</b></summary>

- 클래스는 문법적 설탕인가? (책 p.58 vs JS DD 25장, 근거는 코드 1.9)
- 이벤트 핸들러는 prototype 메서드 + bind vs 화살표 클래스 필드? (인스턴스마다 함수 생성 vs this 고정)
- 리액트가 클래스에서 넘어온 이유가 this 문제뿐인가? (공식 3가지 + 책 2.3.1의 6가지)
- 함수형의 stale closure와 클래스형의 가변 this.props, 어느 쪽 버그가 더 찾기 어려운가?

</details>

<details>
<summary><b>🛠️ 정정 · 실무 공유</b></summary>

- 책 오기
  - 1.3.2 "보기 쉽게 변경한" 코드의 getter/setter 위치: `Car`가 아니라 `Car.prototype`
  - 2장 p.155 gDSFP 예제: 매개변수는 nextProps, prevState인데 본문은 props, state
- 책 설명 보충
  - gDSFP의 this: 책은 "클래스 자신"이라고 하지만 리액트가 떼어내 호출하므로 실제로는 undefined
  - 일반 함수의 this: 본문(p.40)의 "전역 객체"보다 코드 주석의 undefined가 맞음 (strict mode)
  - 이벤트 루프의 렌더링 시점과 rAF 순서는 브라우저 프레임에 따라 달라질 수 있음
- 갱신: react.dev는 클래스형 `Component`를 Legacy API로 분류, `hasOwnProperty.call` 대신 `Object.hasOwn`
- 실무: 컴포넌트 안 debounce 생성, useEffect 클린업 누락 같은 클로저 메모리 사례 → 7장 힙 스냅샷으로 연결

</details>
