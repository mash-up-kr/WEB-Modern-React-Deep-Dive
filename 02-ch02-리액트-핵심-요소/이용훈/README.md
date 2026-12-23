# 02회차. 리액트 핵심 요소 깊게 살펴보기

> 《모던 리액트 Deep Dive》 2장 정리. 코드는 교재 예제에서 설명에 필요한 부분을 골라 타입, import, 마크업 등을 일부 생략했다.

---

## 2.1 JSX란?

JSX는 XML과 비슷한 구조를 자바스크립트 안에 작성할 수 있게 해 주는 문법 확장이다. ECMAScript 표준에 포함되지 않아 JSX를 그대로 실행하면 `<`에서 구문 오류가 난다. 바벨 같은 도구가 이를 자바스크립트로 변환한다.

### 2.1.1 JSX의 정의

| 구성 요소 | 역할 | 예시 |
| --- | --- | --- |
| JSXElement | 태그로 표현하는 기본 단위 | `<A></A>`, `<A />`, `<>...</>` |
| JSXElementName | 요소의 이름 | `A`, `A:B`, `A.B` |
| JSXAttributes | 요소에 전달하는 속성 | `required`, `required={false}`, `{...props}` |
| JSXChildren | 여는 태그와 닫는 태그 사이의 내용 | 텍스트, 다른 요소, `{표현식}` |

- 여는 태그와 닫는 태그의 이름은 같아야 한다. 자식이 없다면 `<A />`처럼 스스로 닫을 수 있다.
- JSX 문법은 네임스페이스 이름(`A:B`)도 허용한다. 실제 지원 여부는 변환 도구와 라이브러리에 따라 다르다.
- JSX 문자열 안의 역슬래시는 일반 자바스크립트 문자열에서처럼 이스케이프 문자로 처리되지 않는다.

### 2.1.2 JSX 예제

```jsx
// 코드 2.2 중 일부
const ComponentA = <A>안녕하세요.</A>;
const ComponentB = <A />;
const ComponentC = <A {...{ required: true }} />;
const ComponentD = <A required />;
const ComponentE = <A required={false} />;
```

리액트에서 C와 D는 모두 A에 `required={true}`를 전달한다. E는 명시적으로 `false`를 전달한다.

### 2.1.3 JSX는 어떻게 자바스크립트에서 변환될까?

```jsx
// 코드 2.3~2.5에서 같은 요소의 변환 결과 비교
const ComponentA = <A required={true}>Hello World</A>;

// 기존 런타임
React.createElement(A, { required: true }, 'Hello World');

// 자동 런타임 (react/jsx-runtime에서 가져온 함수)
_jsx(A, { required: true, children: 'Hello World' });
```

기존 방식은 자식을 세 번째 인수로 전달하고 자동 런타임은 props의 `children`에 담는다. `<div>`는 문자열 `'div'`로, `<A>`는 변수 `A`로 변환된다.

**태그 이름만 달라진다면?**

```jsx
function TextOrHeading({ isHeading, children }) {
  return createElement(
    isHeading ? 'h1' : 'span',
    { className: 'text' },
    children,
  );
}
```

두 태그에 같은 className과 children을 반복해서 작성하던 코드를 첫 번째 인수만 바꾸는 형태로 줄였다.

### 2.1.4 정리

JSX 자체는 특정 라이브러리에 종속되지 않는다. 리액트에서 JSX가 어떤 호출로 바뀌는지 알면 태그, 속성, 자식 중 어디에 조건을 적용할지 판단하기 쉽다.

---

## 2.2 가상 DOM과 리액트 파이버

### 2.2.1 DOM과 브라우저 렌더링 과정

DOM은 문서의 구조와 내용을 트리로 표현하고 자바스크립트에서 접근할 수 있게 하는 인터페이스다.

1. 브라우저가 HTML을 파싱해 DOM을 만들고 CSS를 파싱해 CSSOM을 만든다.
2. 두 정보를 바탕으로 화면에 표시할 요소와 스타일을 결정해 렌더 트리를 구성한다.
3. **레이아웃** 단계에서 각 요소의 위치와 크기를 계산한다.
4. **페인팅** 단계에서 색상, 글자 등 실제 화면에 보일 내용을 그린다.

### 2.2.2 가상 DOM의 탄생 배경

글자색만 바뀌면 대개 다시 칠하면 된다. 요소의 크기가 바뀌면 주변 요소의 위치까지 다시 계산할 수 있다. 한 화면에서 많은 요소가 바뀌는 SPA에서는 이런 변경을 직접 추적하기 어렵다.

리액트는 메모리에 UI 구조를 표현해 두고 이전 결과와 새 결과를 비교한다. 이 과정에도 비용이 든다. 가상 DOM의 장점은 개발자가 DOM 변경 순서를 일일이 관리하지 않아도 된다는 점이다.

### 2.2.3 가상 DOM을 위한 아키텍처, 리액트 파이버

**재조정(reconciliation)** 은 이전 트리와 새 트리를 비교해 유지하거나 변경할 부분을 결정하는 과정이다. **파이버(Fiber)** 는 이 작업에 필요한 정보와 진행 상태를 담는 자바스크립트 객체다.

재귀 호출로 큰 트리를 한 번에 처리하면 호출 스택이 비워질 때까지 다른 작업이 밀린다. 리액트는 작업을 파이버 단위로 나누고 진행 상태를 저장한다. 동시 렌더링에서는 작업을 잠시 멈추거나 우선순위가 높은 작업을 먼저 처리하고, 필요하면 진행 중인 결과를 버릴 수도 있다.

| 파이버 속성 | 담고 있는 정보 |
| --- | --- |
| `tag`, `type`, `key` | 작업의 종류, 요소 타입, 형제 사이에서의 식별자 |
| `stateNode` | 해당 DOM 노드나 클래스 인스턴스 등 |
| `child`, `sibling`, `return` | 첫 자식, 다음 형제, 부모 |
| `pendingProps`, `memoizedProps` | 새로 처리할 props와 이전 작업에서 사용한 props |
| `updateQueue`, `memoizedState` | 업데이트 관련 정보와 상태 정보. 함수형 컴포넌트에서는 훅 목록이 연결된다. |
| `alternate` | 반대편 트리에서 자신과 대응하는 파이버 |

**자식이 여러 개인데 왜 child는 하나일까?**

```text
ul
 └─ child → li(하나) ─ sibling → li(둘) ─ sibling → li(셋)
```

ul은 첫 번째 li를 가리키고 나머지는 형제끼리 연결된다. 각 li의 `return`은 모두 ul을 가리킨다.

**파이버 트리와 더블 버퍼링**

- `current`는 현재 화면에 반영된 트리다.
- `workInProgress`는 다음 화면을 준비하는 트리다. 기존 파이버와 대응하는 작업용 파이버는 `alternate`로 연결된다.
- 작업을 마치고 커밋하면 준비한 트리가 새로운 current가 된다. 두 트리의 역할을 번갈아 바꾸며 재사용한다.

**파이버의 작업 순서** (그림 2.4)

```text
A1
├─ B1
├─ B2
│  └─ C1
│     ├─ D1
│     └─ D2
└─ B3
```

1. `beginWork`로 A1에서 B1까지 내려간다. B1에서 더 내려갈 곳이 없으면 `completeWork`로 마무리한다.
2. 형제 B2로 이동해 C1 → D1 순으로 내려간다. D1을 완료한 뒤 형제 D2를 처리한다.
3. D2에 다음 형제가 없으므로 C1 → B2 순으로 올라가며 완료한다.
4. B2의 형제 B3를 처리한 뒤 A1을 완료한다.

### 2.2.4 파이버와 가상 DOM

가상 DOM은 메모리에서 다루는 UI의 표현이고 파이버는 그 UI를 갱신하기 위한 작업 정보를 관리한다. 다음 화면을 계산하는 도중에 작업을 멈춰도 사용자는 현재 커밋된 화면을 계속 본다.

### 2.2.5 정리

파이버가 작업을 작은 단위로 나누기 때문에 리액트는 렌더 중에 다른 작업에 기회를 줄 수 있다. 준비한 변경 사항을 실제 DOM에 적용하는 커밋은 동기적으로 진행한다.

---

## 2.3 클래스형 컴포넌트와 함수형 컴포넌트

함수형 컴포넌트는 리액트 0.14부터 존재했다. 초기에는 주로 props를 받아 화면을 그리는 용도로 사용했고, 16.8에서 훅이 도입되면서 함수에서도 상태와 부수 효과를 다룰 수 있게 됐다.

### 2.3.1 클래스형 컴포넌트

**SampleComponent** — 버튼을 누를 때마다 count를 올리고 10이 되면 버튼을 비활성화한다.

```jsx
class SampleComponent extends React.Component {
  constructor(props) {
    super(props);
    this.state = { count: 0, isLimited: false };
  }

  handleClick = () => {
    const newValue = this.state.count + 1;
    this.setState({ count: newValue, isLimited: newValue >= 10 });
  };

  render() {
    const { required, text } = this.props;
    const { count, isLimited } = this.state;
    return (
      <>
        <div>{required ? '필수' : '필수 아님'}</div>
        <div>문자: {text}</div>
        <div>count: {count}</div>
        <button onClick={this.handleClick} disabled={isLimited}>증가</button>
      </>
    );
  }
}
```

- `props`는 부모가 전달한 값이고 `state`는 인스턴스가 관리하는 값이다. `setState`에 객체를 전달하면 기존 상태에 얕게 병합한다.
- 일반 메서드를 콜백으로 넘기면 호출 방식에 따라 `this`를 잃을 수 있다. 생성자에서 `bind(this)`를 사용하거나 위처럼 화살표 함수를 클래스 필드에 선언한다.

#### 생명주기 메서드

| 시점 | 메서드 | 역할 |
| --- | --- | --- |
| 마운트·업데이트 | `static getDerivedStateFromProps` | 렌더 전에 props와 state를 받아 상태 변경 객체 또는 null 반환 |
| 업데이트 | `shouldComponentUpdate` | 다음 props와 state를 바탕으로 렌더를 진행할지 판단 |
| 마운트·업데이트 | `render` | 화면에 표시할 결과를 순수하게 계산 |
| 마운트 직후 | `componentDidMount` | 이벤트 등록, 데이터 요청 등 |
| DOM 변경 직전 | `getSnapshotBeforeUpdate` | 변경 전 DOM에서 필요한 정보를 읽어 반환 |
| 업데이트 직후 | `componentDidUpdate` | 이전 props, state와 스냅샷을 받아 후속 작업 수행 |
| 언마운트 직전 | `componentWillUnmount` | 등록한 이벤트나 구독 해제 |

**목록에 항목을 추가할 때 스크롤 위치를 어떻게 유지할까?**

DOM이 바뀌기 직전에 `scrollHeight - scrollTop`을 저장한다. 이 값이 `componentDidUpdate`의 세 번째 인수로 전달된다. 새 높이에서 저장한 값을 빼서 `scrollTop`에 넣으면 위쪽에 항목이 추가돼도 보던 위치가 유지된다.

**Component와 PureComponent**

`Component`는 기본적으로 업데이트 시 렌더를 진행한다. `PureComponent`는 이전과 다음 props, state를 각각 얕게 비교한다. 중첩 객체를 직접 수정하고 같은 참조를 넘기면 변경을 놓칠 수 있다.

**에러 경계(ErrorBoundary)**

- `static getDerivedStateFromError(error)`는 하위 트리에서 렌더링 오류가 발생했을 때 대체 UI를 보여주기 위한 상태를 반환한다.
- `componentDidCatch(error, info)`는 오류와 `info.componentStack`을 받아 로그를 남기는 등 부수 효과를 처리한다.
- 두 메서드를 분리하면 오류 화면을 결정하는 계산과 오류를 외부에 기록하는 작업을 구별할 수 있다.

#### 클래스형 컴포넌트의 한계

하나의 기능이 마운트, 업데이트, 언마운트 메서드에 흩어지면 데이터 흐름을 따라가기 어렵다. 공통 로직을 재사용하려고 고차 컴포넌트를 겹치면 구조도 복잡해진다. 책에서는 클래스의 문법과 빌드 결과 크기, 핫 리로딩 시 상태 유지 문제도 짚는다.

### 2.3.2 함수형 컴포넌트

```jsx
// 코드 2.14에서 위와 같은 SampleComponent의 상태 관리 부분
function SampleComponent({ required, text }) {
  const [count, setCount] = useState(0);
  const [isLimited, setIsLimited] = useState(false);

  function handleClick() {
    const newValue = count + 1;
    setCount(newValue);
    setIsLimited(newValue >= 10);
  }

  return (
    <>
      <div>{required ? '필수' : '필수 아님'}</div>
      <div>문자: {text}</div>
      <div>count: {count}</div>
      <button onClick={handleClick} disabled={isLimited}>증가</button>
    </>
  );
}
```

props를 함수 인수로 받고 각 상태를 훅으로 관리한다. 클래스의 `render`가 하던 일을 함수 본문에서 수행한다.

### 2.3.3 함수형 컴포넌트 vs. 클래스형 컴포넌트

`useEffect`로 마운트·업데이트 시 실행할 작업과 정리 작업을 표현할 수 있다. 다만 Effect는 의존성이 바뀔 때 이전 작업을 정리하고 다시 실행할 수 있어 클래스의 생명주기 메서드와 일대일로 대응하지 않는다.

**Follow 버튼을 클릭한 뒤 3초 안에 user가 바뀌면?**

```jsx
function FunctionalComponent(props) {
  const showMessage = () => alert('Hello ' + props.user);
  const handleClick = () => setTimeout(showMessage, 3000);
  return <button onClick={handleClick}>Follow</button>;
}

class ClassComponent extends React.Component {
  showMessage = () => alert('Hello ' + this.props.user);
  handleClick = () => setTimeout(this.showMessage, 3000);

  render() {
    return <button onClick={this.handleClick}>Follow</button>;
  }
}
```

| 구분 | 알림에 나오는 user | 이유 |
| --- | --- | --- |
| 함수형 | 클릭했을 때의 user | 콜백이 해당 렌더의 props를 클로저로 기억한다. |
| 클래스형 | 알림이 뜰 때의 user | 같은 인스턴스에서 타이머 실행 시점의 this.props를 읽는다. |

클래스에서도 클릭 시점에 `const { user } = this.props`로 꺼낸 뒤 타이머 콜백에서 그 변수를 사용하면 클릭 당시의 값을 유지할 수 있다.

### 2.3.4 정리

1장의 클로저가 실제로 드러나는 예제다. 비동기 콜백이 어떤 값을 읽을지 궁금하면 콜백이 만들어진 시점과 객체의 속성을 읽는 시점을 나눠서 보면 된다.

---

## 2.4 렌더링은 어떻게 일어나는가?

### 2.4.1 리액트의 렌더링이란?

리액트는 컴포넌트의 props와 state를 바탕으로 어떤 UI를 보여줄지 계산한다. 브라우저는 그 결과가 반영된 DOM과 스타일을 바탕으로 화면을 그린다.

### 2.4.2 리액트의 렌더링이 일어나는 이유

최초 렌더링은 앱이 처음 화면을 구성할 때 일어난다. 이후에는 다음과 같은 계기로 업데이트가 발생한다.

- 클래스형 컴포넌트에서 `setState` 또는 `forceUpdate`를 호출한다.
- 함수형 컴포넌트에서 `useState`의 setter 또는 `useReducer`의 dispatch를 호출한다. 다음 상태가 이전과 같으면 렌더를 건너뛸 수 있다.
- 부모가 다시 렌더링되면서 자식도 기본적으로 다시 호출된다. 이때 새 props가 전달될 수 있다.
- 같은 위치에서 key가 바뀌면 기존 컴포넌트를 제거하고 새로 마운트한다.

**memo로 감싼 Child의 key가 바뀌면?**

```jsx
const Child = memo(() => <li>hello</li>);

function List({ arr }) {
  const [state, setState] = useState(0);
  return (
    <>
      <button onClick={() => setState(prev => prev + 1)}>{state}+</button>
      <ul>{arr.map(() => <Child />)}</ul>
    </>
  );
}
```

교재처럼 key를 생략하면 경고가 뜬다. 목록의 순서와 길이가 그대로라면 리액트는 위치를 기준으로 이전 Child와 연결할 수 있다. 이때 props도 그대로라서 `memo`가 자식 렌더를 생략할 수 있다.

반대로 `<Child key={Math.random()} />`처럼 매번 다른 key를 주면 기존 Child와 연결되지 않는다. 새로 마운트하므로 이전 결과를 재사용할 수 없다.

**일반 변수를 변경하면?**

```jsx
let index = 0;

function App() {
  return (
    <>
      <button onClick={() => { index += 1; }}>+</button>
      {index}
    </>
  );
}
```

클릭하면 변수 값은 증가한다. 다만 그 대입만으로는 리액트에 업데이트가 요청되지 않으므로 화면에는 계속 0이 보인다.

### 2.4.3 리액트의 렌더링 프로세스

1. 리액트가 루트부터 업데이트가 필요한 컴포넌트를 찾는다.
2. 클래스형은 `render()`를, 함수형은 컴포넌트 함수를 호출한다.
3. 반환된 엘리먼트의 타입, key, props 등을 이전 트리와 대조해 변경 사항을 수집한다.

```jsx
// 엘리먼트에서 type과 props만 표시
<TestComponent a={35} b="yceffort">안녕하세요</TestComponent>;

// 위 JSX로 만든 엘리먼트의 주요 정보
({
  type: TestComponent,
  props: { a: 35, b: 'yceffort', children: '안녕하세요' },
});
```

### 2.4.4 렌더와 커밋

| 단계 | 하는 일 | 특징 |
| --- | --- | --- |
| 렌더 | 컴포넌트를 호출하고 다음 UI와 변경 사항을 계산 | 동시 렌더링에서는 중단하거나 다시 시작할 수 있어 순수해야 한다. |
| 커밋 | 계산한 변경 사항을 DOM에 반영하고 ref 등을 갱신 | DOM 변경은 동기적으로 처리한다. |

컴포넌트를 다시 호출해도 이전과 같은 결과가 나오면 해당 DOM을 수정할 필요가 없다.

### 2.4.5 일반적인 렌더링 시나리오 살펴보기

```jsx
function A() {
  return <div><h1>Hello React!</h1><B /></div>;
}

function B() {
  const [counter, setCounter] = useState(0);
  return (
    <>
      <label><C number={counter} /></label>
      <button onClick={() => setCounter(prev => prev + 1)}>+</button>
    </>
  );
}

function C({ number }) {
  return <div>{number}<D /></div>;
}

function D() {
  return <>리액트 재밌다!</>;
}
```

**B의 버튼을 누르면 어디까지 다시 호출될까?**

| 컴포넌트 | 호출 여부 | 이유 |
| --- | --- | --- |
| A | X | B의 상태 변경만으로 부모 A를 다시 호출할 필요는 없다. |
| B | O | 자신의 counter가 바뀌었다. |
| C | O | 부모 B가 다시 렌더링되고 number도 바뀌었다. |
| D | O | 부모 C가 다시 렌더링됐다. D가 반환하는 문구는 그대로다. |

D의 문구는 다시 계산해도 같으므로 실제 DOM에서는 숫자만 바뀐다. D를 아래처럼 바꾸면 전달받는 props가 그대로여서 D의 호출까지 생략할 수 있다.

```jsx
const D = memo(() => <>리액트 재밌다!</>);
```

### 2.4.6 정리

B의 상태 변경은 B, C, D의 렌더로 이어졌지만 DOM에서 바뀐 곳은 C가 표시하는 숫자 하나다. 렌더링을 분석할 때는 업데이트가 시작된 곳, 호출된 컴포넌트, 실제 DOM이 바뀐 곳을 각각 확인한다.

---

## 2.5 컴포넌트와 함수의 무거운 연산을 기억해 두는 메모이제이션

`memo`는 컴포넌트의 렌더 결과를, `useMemo`는 계산 결과를, `useCallback`은 함수 참조를 재사용할 수 있게 한다. 책에서는 메모이제이션을 어느 범위까지 적용할지 두 관점에서 살펴본다.

### 2.5.1 주장 1: 섣부른 최적화는 독이다. 꼭 필요한 곳에만 메모이제이션을 추가하자

- 이전 결과를 보관하고 매번 props나 의존성을 비교하는 데도 비용이 든다.
- 매번 props가 달라진다면 비교를 마치고도 다시 렌더링해야 한다.
- 원래 연산이 저렴하면 절약하는 비용보다 비교 비용이 클 수 있다. 성능을 측정해서 효과가 있는 곳부터 적용하자는 입장이다.

### 2.5.2 주장 2: 렌더링 과정의 비용은 비싸다. 모조리 메모이제이션해 버리자

- 렌더링이 잦고 하위 트리가 크면 props를 얕게 비교하는 비용보다 컴포넌트를 다시 호출하고 결과를 대조하는 비용이 더 클 수 있다.
- 매번 최적화 대상을 찾는 데도 시간이 든다. 특히 반환값의 참조가 달라지면 그 값을 사용하는 쪽에서 추가 작업이 발생할 수 있다.

**useMath(10)의 계산 결과가 같은데 왜 로그가 계속 찍힐까?**

```jsx
function useMath(number) {
  const [double, setDouble] = useState(0);
  const [triple, setTriple] = useState(0);

  useEffect(() => {
    setDouble(number * 2);
    setTriple(number * 3);
  }, [number]);

  return { double, triple };
}

function App() {
  const [counter, setCounter] = useState(0);
  const value = useMath(10);

  useEffect(() => {
    console.log(value.double, value.triple);
  }, [value]);

  return (
    <>
      <h1>{counter}</h1>
      <button onClick={() => setCounter(prev => prev + 1)}>+</button>
    </>
  );
}
```

1. 초기 효과로 double과 triple이 각각 20, 30이 된 뒤 버튼을 누르면 counter가 바뀌어 App이 다시 호출된다.
2. `useMath(10)`의 인수는 그대로라서 훅 내부의 계산 효과는 다시 실행되지 않는다.
3. 하지만 `return { double, triple }`은 호출할 때마다 새 객체를 만든다. 1장에서 본 `Object.is`로 비교하면 이전 value와 다른 참조다.
4. 따라서 `[value]`를 의존성으로 둔 App의 효과가 다시 실행돼 같은 숫자가 출력된다.

교재에서는 useMath의 마지막 줄을 다음과 같이 바꾼다.

```jsx
return useMemo(() => ({ double, triple }), [double, triple]);
```

두 값이 같으면 이전 객체를 재사용할 수 있다. counter만 바뀌었을 때 App은 여전히 렌더링되지만 value에 의존하는 효과의 불필요한 재실행을 줄인다.

### 2.5.3 결론 및 정리

책은 개발자의 상황에 따라 적용 범위를 다르게 제안한다.

- **학습할 시간이 충분할 때**는 먼저 렌더링이 발생하는 이유를 추적하고, 메모이제이션 전후의 성능을 측정해 이점이 있는 곳에 적용한다.
- **현업에서 일일이 검증할 시간이 부족할 때**는 비용이 의심되는 컴포넌트나 다른 컴포넌트에 props로 전달하는 함수·객체부터 적극적으로 적용하는 방법을 권한다.

앞의 D 예제에서는 컴포넌트 호출을 줄였고, useMath 예제에서는 반환 객체의 참조를 유지해 효과의 재실행을 줄였다. 두 경우에 각각 어떤 작업을 아끼는지 구분하면 메모이제이션의 효과를 설명하기 쉽다.
