# 02회차. 리액트 핵심 요소

## 2.1 JSX란?

### JSX는 리액트의 전유물이 아니다

JSX가 페이스북에서 소개한 새로운 구문인 것은 맞다.  
하지만 JSX는 XML과 유사한 내장형 구문이며, 리액트에 종속적이지 않은 독자적인 문법으로 보는 것이 옳다.

> This specification does not attempt to comply with any XML or HTML specification. JSX is designed as an ECMAScript feature and the similarity to XML is only for familiarity.
>
> XML과 닮은 건 익숙하게 보이려는 것뿐이고, JSX는 XML이나 HTML 스펙을 따르지 않는 ECMAScript 확장 문법이다.  
> — [JSX 스펙](https://github.com/facebook/jsx) Rationale

### JSX를 이루는 4가지 구성 요소

JSX는 기본적으로 아래 4가지 구성 요소로 이루어져 있다.

- `JSXElement`
- `JSXAttributes`
- `JSXChildren`
- `JSXString`

### JSX는 함수 호출을 짧게 쓰는 문법이다

JSX는 함수 호출의 syntax sugar일 뿐이다. 트랜스파일러가 JSX를 함수 호출로 바꾼다.  
`<type 속성>자식</type>`이 `createElement(type, props, ...children)`로 바뀐다는 대응 규칙 하나만 알면 나머지는 따라온다.

```jsx
// 작성한 코드
<button type="submit">저장</button>

// classic runtime
React.createElement('button', { type: 'submit' }, '저장');

```

### 결과는 DOM이 아니라 객체다

`createElement`와 `jsx()`는 DOM을 만들지 않는다. 화면에 무엇을 그릴지 적어 둔 평범한 객체(React element)를 돌려줄 뿐이다.

```js
// <button type="submit">저장</button>의 결과 (요약)
{
  $$typeof: Symbol.for('react.transitional.element'),
  type: 'button',
  key: null,
  props: { type: 'submit', children: '저장' },
}
```

- children도 따로 두지 않고 `props.children`에 담는다.
- 이 객체를 보고 실제 DOM을 만들고 고치는 일은 나중에 react-dom이 따로 한다.

### type이 문자열인지 아닌지로 갈린다

```jsx
<div />  // _jsx('div', {})  → 문자열
<App />  // _jsx(App, {})    → App 컴포넌트 참조
<app />  // _jsx('app', {})  → 문자열. App 컴포넌트가 아니다
```

- `<div>`는 `'div'`(문자열)로 바뀐다. 문자열 type은 DOM 태그다.
- `<App>`은 `App`이라는 값 참조로 바뀐다. type에는 함수나 클래스가 들어가고, `memo`·`lazy`로 감싼 컴포넌트는 객체(`{ $$typeof, type, ... }`)가 들어간다.
- 트랜스파일러는 태그 이름이 소문자로 시작하면 문자열로 바꾼다. 그래서 컴포넌트 이름은 대문자로 시작해야 한다. 소문자로 쓰면 컴포넌트가 아니라 문자열 태그가 된다.

> Babel은 태그 이름이 `/^[a-z]/`에 맞으면(소문자 ASCII로 시작하면) 문자열 태그로 본다.  
> — Babel `packages/babel-types/src/validators/react/isCompatTag.ts`

### createElement를 직접 쓰는 게 더 효율적일까

책에는 JSX가 결국 `createElement` 호출로 바뀐다는 점을 활용하면 중복 코드를 줄일 수 있다는 예제가 나온다.  
props와 children은 같고 type만 다를 때, JSX 전체를 삼항 연산자로 두 번 쓰지 않고 type 자리만 바꾸는 방식이다.

```jsx
// 책의 예: type 자리만 조건으로 바꾼다
function TextOrHeading({ isHeading, children }) {
  return createElement(isHeading ? 'h1' : 'span', { className: 'text' }, children);
}

// JSX로도 같은 일을 할 수 있다. type을 대문자 변수에 담으면 된다.
function TextOrHeading({ isHeading, children }) {
  const Tag = isHeading ? 'h1' : 'span';
  return <Tag className="text">{children}</Tag>;
}
```

`<Tag>`는 대문자로 시작하므로 문자열 `'Tag'`가 아니라 변수 `Tag`의 값(`'h1'` 또는 `'span'`)이 type으로 들어간다.  
즉 여기서 말하는 효율은 중복을 줄이는 편의이고, 그마저 JSX로도 된다. 성능 면에서 `createElement`가 더 효율적인 경우는 없다. 편한 경우만 몇 가지 있다.

#### 성능은 오히려 JSX 쪽이 가볍다

automatic runtime의 `jsx()`는 `key`를 따로 빼거나 children을 `props`에 합치는 일을 빌드 때 미리 해 둔다. `createElement`를 직접 부르면 그 일을 실행할 때 다시 한다.

- `createElement`: 실행할 때 `config`를 돌며 `key`를 뺀 나머지를 새 `props` 객체에 복사하고, 넘어온 인자들로 children 배열을 만든다.
- `jsx()`: 그 일이 빌드 때 끝나 있어서, `key`를 spread로 넘기지 않았다면 받은 객체를 복사하지 않고 그대로 `props`로 쓴다.

React 공식 문서도 `createElement`를 Legacy API로 분류하고, 보통은 JSX를 쓰라고 안내한다.

> `createElement` lets you create a React element. Typically, you'll use JSX instead.  
> — [React 공식 문서, Legacy React APIs](https://react.dev/reference/react/legacy)

#### 편한 경우

1. **빌드 단계가 없을 때**: HTML에 `<script>`만 넣어 쓰는 환경처럼 트랜스파일러가 없으면 JSX를 쓸 수 없다. 이때는 `createElement`를 직접 부른다.
2. **데이터로 화면을 그릴 때**: CMS나 JSON 설정에서 `{ type: 'Button', props: {...} }` 같은 데이터를 받아 렌더링할 때는 함수로 바로 부르는 쪽이 자연스럽다.

```js
const components = { Button, Card };

// node = { type: 'Button', props: { label: '저장' } }
createElement(components[node.type], node.props);
```

데이터의 `'Button'`을 그대로 type에 넣으면 컴포넌트가 아니라 문자열 태그가 된다. 그래서 문자열 이름을 실제 컴포넌트로 바꿔 주는 표(`components`)가 필요하다.

## 2.2 가상 DOM과 리액트 파이버

### 가상 DOM이란

가상 DOM은 **화면을 실제 DOM 대신 JS 객체로 표현해, 이전 것과 비교해서 바뀐 부분만 실제 DOM에 반영하는 기법**이다.

리액트에서 이 JS 객체는 두 가지다.

- **React element**: 컴포넌트가 return한 JSX가 바뀐 객체다. 상태가 바뀌어 컴포넌트를 다시 실행할 때마다 새로 만들어지는 **새 화면**이다.
- **current fiber**: 리액트는 화면의 각 부분(컴포넌트, DOM 요소)마다 fiber라는 장부 객체를 하나씩 둔다. 그중 지금 화면에 반영되어 있는 쪽이 current fiber, 즉 **이전 화면**이다.

리액트는 이전 element를 따로 남겨 두지 않는다. 그래서 이전 화면은 current fiber가 맡는다.  
새 것(React element)과 이전 것(current fiber)을 비교하는 일을 재조정(reconciliation)이라고 한다.

### 가상 DOM은 왜 생겼나

**처음 웹은 단순했다.**  
서버가 HTML을 통째로 만들어 보내고, 뭔가 바뀌면 새로고침해서 서버가 또 통째로 만들었다. 개발자는 "이 데이터면 이런 화면"만 생각하면 됐다. 대신 클릭할 때마다 페이지가 깜빡이고 느렸다.

**그래서 명령형으로 필요한 부분만 고치기 시작했다.**  
새로고침 없이 필요한 부분만 바꾸고 싶어졌고, jQuery 같은 도구로 JS가 DOM을 직접 고치기 시작했다. "좋아요를 누르면 버튼 글자를 바꾸고, 색을 바꾸고, 숫자를 하나 올려라"처럼 바꾸는 순서를 사람이 하나하나 적는 방식, 이게 명령형이다. 어디가 바뀌는지 사람이 이미 알고 있으니 화면 전체를 다시 그릴 필요가 없었고, 빨랐다.

**문제는 화면이 커지면서 생겼다.**  
같은 숫자를 세 군데에서 보여 주고 그 숫자를 바꾸는 버튼이 다섯 개라면, 다섯 핸들러가 모두 세 군데를 빠짐없이 고쳐야 한다. 하나라도 빠뜨리면 화면과 데이터가 서로 다른 말을 하고, 어디서 틀렸는지 찾기도 어렵다. 코드가 늘수록 동작을 예측할 수 없게 됐다.

**리액트는 처음 웹의 단순함으로 돌아가자고 생각했다.**  
"상태가 바뀌면 새로고침하듯 화면을 다시 계산하자." 개발자는 "이 상태일 때 화면은 이런 모습"이라고만 적고(선언형), 어떻게 바꿀지는 신경 쓰지 않는다. 같은 상태면 늘 같은 화면이 나오니까 어긋날 틈이 없다.

**하지만 이 생각을 실제 DOM에 그대로 적용하면 처음 웹의 문제가 돌아온다.**  
매번 DOM을 부수고 새로 만들면 느리고, 입력하던 글자와 포커스도 날아간다. 명령형에서는 사람이 바뀔 곳을 계산해 줬는데, 이제 그 일을 해 줄 사람이 없어진 것이다.

**그 빈자리를 채운 게 가상 DOM이다.**  
사람이 하던 "바뀐 곳 계산"을 이제 리액트가 대신한다. 그래서 개발자는 처음 웹처럼 단순하게 생각하고, 브라우저는 jQuery 때처럼 필요한 곳만 고친다.

> 가상 DOM이 DOM을 직접 다루는 것보다 빠른 건 아니다. 리액트 개발자인 댄 아브라모프도 "가상 DOM이 더 빠르다"는 말을 부정했다. 무조건 빠른 게 아니라, 대부분의 상황에서 웬만한 애플리케이션을 만들 수 있을 만큼 충분히 빠른 것이다.  
> — 『모던 리액트 Deep Dive』

### 재귀 비교의 한계와 Fiber 엔진

**화면이 아주 커지자 이 비교 작업도 문제가 됐다.**  
React 15까지의 리액트(stack reconciler)는 비교를 재귀 함수로 했는데, 재귀는 한 번 시작하면 콜 스택이 다 빌 때까지 멈출 수 없다. 비교가 한 프레임(60fps 기준 약 16ms)을 넘기면 그동안 사용자가 키보드를 눌러도 반응이 없고 애니메이션이 끊겼다.

**그래서 React 16에서 비교하는 엔진을 다시 만들었고, 그게 Fiber 엔진(Fiber reconciler)이다.**  
Fiber 엔진은 비교 작업을 fiber 한 장 단위로 잘게 나눠서 한다. 한 장을 끝낼 때마다 멈출지 물을 수 있으니, 급한 일이 생기면 멈추고 그 일을 먼저 처리한 뒤 다시 이어서 할 수 있다.

> Fiber is the new reconciliation engine in React 16. Its main goal is to enable incremental rendering of the virtual DOM.  
> — [React 공식 문서(구), What is "React Fiber"?](https://legacy.reactjs.org/docs/faq-internals.html#what-is-react-fiber)

> React 16에서 멈출 수 있는 구조가 생겼지만, 실제로 렌더링을 멈췄다 이어 가는 건 React 18의 concurrent 기능(`startTransition`, `useDeferredValue` 등)을 쓸 때부터다. 클릭처럼 급한 업데이트는 지금도 한 번에 처리한다.  
> — [React v18.0 블로그](https://react.dev/blog/2022/03/29/react-v18)

### fiber 객체

Fiber 엔진과 fiber 객체는 다르다. Fiber 엔진이 일하는 방식이라면, fiber 객체(`FiberNode`)는 그 엔진이 쓰는 장부 한 장이다.

**서로 연결되어 있어서 반복문으로 일할 수 있다.**  
fiber는 부모·자식·형제를 `return`, `child`, `sibling`으로 가리킨다. 그래서 Fiber 엔진은 재귀 대신 이 연결을 따라 fiber를 한 장씩 넘기는 반복문으로 일한다.

<details>
<summary>작업 루프 코드 보기</summary>

```js
// packages/react-reconciler/src/ReactFiberWorkLoop.js 요약
function workLoopSync() {
  while (workInProgress !== null) {
    performUnitOfWork(workInProgress); // fiber 한 장 처리
  }
}

function workLoopConcurrentByScheduler() {
  while (workInProgress !== null && !shouldYield()) { // 양보할 때가 되면 멈춘다
    performUnitOfWork(workInProgress);
  }
}
```

</details>

**장부에는 그 부분의 정보가 적혀 있다.**  
state와 hooks는 `memoizedState`에, 실제 DOM에 반영할 일 표시는 `flags`에, 우선순위는 `lanes`에 적힌다.

**fiber 트리는 두 벌이다.**  
fiber 노드들이 `return`, `child`, `sibling`으로 이어진 전체를 fiber 트리라고 한다. 이 트리가 두 벌 있다. 지금 화면을 적은 current 트리와, 다음 화면을 준비하며 새로 쓰는 workInProgress 트리다. 두 트리에서 같은 자리에 있는 노드끼리는 `alternate`로 짝을 이룬다. 트리를 매번 새로 만들지 않고 두 벌을 번갈아 쓰는 것이다(더블 버퍼링).

### 역할 분담

화면을 바꾸는 일은 세 패키지가 나눠 맡는다.

- **`react-reconciler`(Fiber 엔진)**: 무엇을 바꿀지 정한다.
- **렌더러(`react-dom`, `react-native`)**: 정해진 변경을 실제 화면(DOM, 네이티브 뷰)에 반영한다. 두 렌더러가 같은 `react-reconciler`를 쓰기 때문에 웹과 앱을 같은 방식(컴포넌트, state, hooks)으로 만들 수 있다.
- **`scheduler`**: 그 일을 언제 할지 정한다. 급한 일부터 실행하고, 약 5ms마다 브라우저에 차례를 넘겨 사용자 입력과 화면 그리기가 밀리지 않게 한다.

<details>
<summary>공사 현장에 빗대어 보기</summary>

- **건축주 = 개발자**: "이 상태일 때 화면은 이런 모습"이라고 요구 사항만 적는다. 어디를 어떻게 고칠지는 말하지 않는다.
- **새 설계도 = React element**: 변경 요청이 들어올 때마다 새로 그린다.
- **현장 감독 = `react-reconciler`**: 어디를 새로 짓고 고치고 철거할지 정한다. 직접 벽을 허물지는 않고 계획서에 표시만 한다.
- **공사 장부 = fiber 트리**: 장부 한 장이 fiber 노드 하나다. 장부는 지금 건물의 기록(current 트리)과 이번 공사 계획서(workInProgress 트리), 두 권이다.
- **시공팀 = 렌더러**: 감독이 표시한 대로 실제로 짓는다. 웹 시공팀은 `react-dom`, 앱 시공팀은 `react-native`다. 감독은 같고 시공팀만 바꿔 끼운다.
- **일정 관리자 = `scheduler`**: 급한 공사부터 순서를 세우고, 중간중간 브라우저에 차례를 넘긴다.
- **마감 = 브라우저**: 시공이 끝나면 브라우저가 바뀐 DOM으로 화면을 칠한다(paint).

</details>

### 트리거 → 렌더 → 커밋

화면이 바뀌는 과정은 세 단계로 나뉜다.

#### 1. 트리거

**렌더를 요청만 해 두는 단계다.** 바로 실행하지 않는다.

- 시작: `root.render()`로 처음 그리거나, `setState`로 상태를 바꿀 때
- 끝: 렌더 작업이 예약됐을 때

1. 업데이트를 current fiber 트리의 해당 fiber에 적어 둔다.
2. 렌더 작업을 예약한다. 아직 어떤 컴포넌트도 실행하지 않는다.

바로 실행하지 않고 요청을 모아 두기 때문에, 한 이벤트 안에서 `setState`를 여러 번 불러도 렌더는 한 번에 몰아서 한다(batching).

#### 2. 렌더

**무엇을 바꿀지 계산하는 단계다.** 실제 DOM은 건드리지 않는다.

- 시작: 예약된 렌더 작업이 실행될 때
- 끝: workInProgress 트리가 완성됐을 때

1. 상태가 바뀐 컴포넌트 함수를 다시 실행한다.
2. 함수가 return한 JSX가 React element로 나온다.
3. 새 element와 current fiber를 비교해서 workInProgress fiber를 만들고, 바꿀 곳에 표시(`flags`)한다.
4. return한 element 안에 자식 컴포넌트가 있으면 그 자식도 다시 실행해서 1~3을 반복한다. 이렇게 fiber를 한 장씩 넘기며 아래로 내려간다. 멈출 수 있는 건 이 단계뿐이다.

첫 렌더(`root.render()`)에는 비교할 current fiber가 없으므로, 루트부터 모든 컴포넌트를 실행해 fiber를 새로 만든다.

**매번 전부 다시 렌더링하는 게 아니다.**  
다시 실행되는 건 상태가 바뀐 컴포넌트와 그 아래 자식들뿐이다. 그 위의 부모나 옆의 형제는 다시 실행하지 않고, current fiber를 그대로 가져다 쓴다.

```text
App            다시 실행 안 함
├─ Header      다시 실행 안 함
└─ Counter     setState 호출 → 다시 실행
   └─ Display  Counter의 자식이라 다시 실행
```

자식은 props가 그대로여도 기본적으로 다시 실행된다. 이를 막으려면 `React.memo`로 감싼다.

#### 3. 커밋

**렌더 단계에서 계산한 변경을 실제 DOM에 반영하는 단계다.** 반쯤 고친 화면을 보여 주면 안 되므로 중간에 멈추지 않는다.

- 시작: 렌더 단계가 끝났을 때
- 끝: 실제 DOM이 바뀌고, workInProgress 트리가 새 current가 됐을 때

1. 렌더러(`react-dom`)가 `flags` 표시대로 실제 DOM을 고친다.
2. workInProgress 트리를 새 current로 바꿔 단다(`root.current = finishedWork`).

커밋이 끝나면 브라우저가 바뀐 DOM으로 화면을 칠한다(paint). 이건 리액트가 아니라 브라우저의 일이다.

### 정리

가상 DOM은 기법(생각)이고, Fiber 엔진은 리액트가 그 기법을 실제로 해내는 방식이며, fiber는 그 과정을 적어 두는 장부다. 셋은 따로 노는 개념이 아니라 같은 이야기를 서로 다른 높이에서 본 것이다.
