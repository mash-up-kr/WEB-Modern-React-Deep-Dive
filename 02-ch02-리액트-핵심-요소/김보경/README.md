# 02장. 리액트 핵심 요소 깊게 살펴보기

## 2.1 JSX란?

- JSX는 XML과 유사한 내장형 구문이며, 리액트에 종속적이지 않은 독자적인 문법중 하나입니다.
  - 그리고 JSX는 ECMAScript 으로 표현되는 자바스크립트 표준의 일부는 아닙니다.
  - 즉, V8이나 Deno와 같은 자바스크립트 엔진이나 크롬, 웨일, 파이어폭스 같은 브라우저에 의해서 실행되거나 표현되도록 만들어진 구문이 아닙니다.
  - 따라서 JSX가 포함된 코드를 아무런 처리 없이 그대로 실행하면 에러가 발생합니다.
  - 자바스크립트 표준 코드가 아닌 문법이기 때문에 JSX는 반드시 트랜스파일러를 거쳐야 비로소 자바스크립트 런타임이 이해할 수 있는 의미 있는 자바스크립트 코드로 변환됩니다.
- JSX는 HTML이나 XML을 자바스크립트 내부에 표현하는 것이 유일한 목적은 아닙니다.
- **JSX의 설계 목적은 다양한 트랜스파일러에서 다양한 속성을 가진 트리 구조를 토큰화 하여 ECMAScript로 변환하는데 초점을 두고 있습니다**
  - 조금 더 쉽게 이야기해보면 JSX 내부에 트리 구조로 표현하고 싶은 다양한 것들을 작성해두고, 이 JSX를 트랜스파일링 하여 자바스크립트(ECMAScript)가 이해할 수 있는 코드로 변경하는 것이 목표라고 볼 수 있습니다.
  - 즉, JSX는 HTML, XML 외에도 다른 구문으로 확장될 수 있게끔 고려되어 있으며 최대한 구문을 간결하고 친숙하게 작성할 수 있도록 설계되어 있습니다.
- 요약하자면 JSX는 자바스크립트 내부에서 표현하기 까다로웠던 XML 스타일의 트리 구문을 작성하는 데 많은 도움을 주는 새로운 문법이라고 볼 수 있습니다.

### 2.1.1 JSX 정의

- JSX는 기본적으로 JSXElement, JSXAttribute, JSXChildren, JSXString 이라는 4가지 컴포넌트를 기반으로 구성되어 있습니다.

#### JSXElement

- HTML의 요소(element)와 비슷한 역할을 합니다.
  - JSXOpeningElement
  - JSXClosingElement
  - JSXSelfClosingElement
  - JSXFragment

#### JSXAttribute

- JSXElement에 부여할 수 있는 속성을 의미합니다.

#### JSXChildren

- JSXElement의 자식 값을 나타냅니다.
- JSX는 앞서 언급했듯 속성을 가진 트리 구조를 표현하기 위해 만들어졌기 때문에 JSX로 부모와 자식 관계를 나타낼 수 있으며, 그 자식을 JSXChildren 이라고 합니다

#### JSXString

### 2.1.3 JSX는 어떻게 자바스크립트에서 변환될까?

- JSX구문은 리액트에서 JSX를 변환하는 `@babel/plugin-tranform-react.jsx` 플러그인을 통해 컴파일됩니다.
  - JSX구문은 해당 플러그인을 통해 자바스크립트가 이해할 수 있는 형태로 변환됩니다.

  ```tsx
  const ComponentA = <A required={true}>Hello World</A>;

  const ComponentB = <>Hello World</>;

  const ComponentC = (
    <div>
      <span>hello world</span>
    </div>
  );
  ```

  - 플러그인을 통해 변환한 결과는 아래와 같습니다.
    ```ts
    var ComponentA = React.createElement(
      A,
      {
        required: true,
      },
      "Hello World",
    );
    var ComponentB = React.createElement(React.Fragment, null, "Hello World");
    var ComponentC = React.createElement(
      "div",
      null,
      React.createElement("span", null, "hello world"),
    );
    ```
  - 그리고 리액트 17, 바벨 7.9.0 이후 버전에서 추가된 자동 런타임으로 트랜스파일한 결과는 다음과 같습니다.

    ```ts
    "use strict";

    var _jsxRuntime = require("custom-jsx-library/jsx-runtime");

    var ComponentA = (0, _jsxRuntime.jsx)(A, {
      required: true,
      children: "Hello World",
    });
    var ComponentB = (0, _jsxRuntime.jsx)(_jsxRuntime.Fragment, {
      children: "Hello World",
    });
    var ComponentC = (0, _jsxRuntime.jsx)("div", {
      children: (0, _jsxRuntime.jsx)("span", {
        children: "hello world",
      }),
    });
    ```

  - 두 결과물에는 약간의 차이가 있지만 다음과 같은 공통점이 존재합니다
    - JSXElement를 첫 번째 인수로 선언해 요소를 정의합니다.
    - 옵셔널인 JSXChildren, JSXAttributes, JSXStrings는 이후 인수로 넘겨주어 처리합니다.
  - 이 두 공통점을 활용한다면 경우에 따라 다른 JSXElement를 렌더링해야 할 때 굳이 요소 전체를 감싸지 않더라도 처리할 수 있습니다.

    ```tsx
    import { createElement, PropsWithChildren } from "react";

    // ❌ props 여부에 따라 children 요소만 달라지는 경우
    // 굳이 번거롭게 전체 내용을 삼항 연산자로 처리할 필요가 없다.
    // 이 경우 불필요한 코드 중복이 일어난다.
    function TextOrHeading({
      isHeading,
      children,
    }: PropsWithChildren<{ isHeading: boolean }>) {
      return isHeading ? (
        <h1 className="text">{children}</h1>
      ) : (
        <span className="text">{children}</span>
      );
    }

    // ⭕ JSX가 변환되는 특성을 활용하면 다음과 같이 간결하게 처리할 수 있다.
    function TextOrHeading({
      isHeading,
      children,
    }: PropsWithChildren<{ isHeading: boolean }>) {
      return createElement(
        isHeading ? "h1" : "span",
        { className: "text" },
        children,
      );
    }
    ```

    > - isHeading 값에 따라 태그가 동적으로 렌더링되는데 폴리몰픽 컴포넌트가 생각나는군요

    > #### 폴리몰픽 컴포넌트란?
    >
    > 일반적으로 말하는 폴리몰픽 컴포넌트와는 차이가 있습니다. 이 예시는 태그 이름 두 가지 중에서 고르는 수준이고, 사용하는 쪽이 임의의 태그나 속성을 넘길 수는 없습니다. 보통 폴리몰픽 컴포넌트는 as prop으로 어떤 요소든 받을 수 있게 하고, 타입스크립트로 그 요소에 맞는 props까지 추론되도록 설계합니다.

    > 관련 레퍼런스
    >
    > - [Mantine UI의 폴리몰픽 가이드](https://mantine.dev/guides/polymorphic/)
    > - [button, react-router Link, anchor를 하나의 Button으로 처리](https://dev.to/frehner/polymorphic-button-component-in-typescript-c28)
    > - [type safe 폴리몰픽 컴포넌트 가이드](https://www.freecodecamp.org/news/build-strongly-typed-polymorphic-components-with-react-and-typescript/)

    > 간단히 설명하자면 as props에 따라 허용되는 props를 사용하시는 방법들이 적절한 사례일 것입니다.

- JSX 반환값이 결국 React.createElement 로 귀결과는다는 사실을 파악한다면 이런 방식으로 쉽게 리펙터링 할 수 있습니다.

## 2.2 가상 DOM과 리액트 파이버

- 리액트의 특징으로 가장 많이 언급되는 것 중 하나는 바로 실제 DOM이 아닌 가상 DOM을 운영한다는 것입니다.

### 2.2.1 DOM과 브라우저 렌더링

- 가상 DOM에 대해 다루기에 앞서 DOM이란 무엇인지부터 살펴보아야 합니다.
- DOM은 웹페이지에 대한 인터페이스로 브라우저가 웹페이지의 콘텐츠와 구조를 어떻게 보여줄지에 대한 정보를 담고 있습니다.
- 웹사이트 접근 요청을 받고 화면을 그리는 과정에서 정확히 어떠한 일이 일어나는지를 살펴보겠습니다.
  1. 브라우저가 사용자가 요청한 주소를 방문하여 HTML 파일을 다운로드 합니다.
  2. 브라우저의 렌더링 엔진은 HTML을 파싱하여 DOM 노드로 구성된 트리 자료구조를 생성합니다.
  3. 2번 과정에서 CSS 파일을 만나면 해당 CSS 파일도 다운로드 합니다.
  4. 브라우저의 렌더링 엔진은 CSS 파일도 파싱하여 CSSOM 트리 자료구조를 생성합니다.
  5. 브라우저는 2번에서 만든 DOM 노드를 순회하는데, 여기서 모든 노드를 방문하는 것이 아니고 사용자에게 보여지는 노드만 방문합니다.
  6. 5번에서 제외된 눈에 보이는 노드를 대상으로 해당 노드에 대한 CSSOM 정보를 찾고 여기서 발견한 CSS 스타일 정보를 이 노드에 적용합니다.
     - DOM 노드에 CSS를 적용하는 과정은 크게 두가지로 나눌 수 있습니다.
     - 레이아웃: 각 노드가 브라우저 화면의 어느 좌표에 정확히 나타나야 하는지 계산하는 과정. 이 레이아웃 과정을 거치면 반드시 페인팅 과정도 거치게 됩니다.
     - 페인팅: 레이아웃 단계를 거친 노드에 색과 같은 실제 유효한 모습을 그리는 과정.

#### JS DeepDive 복습

- DOM Document Object Model은 HTML 문서를 파싱한 결과물인 노드들의 트리 자료구조 입니다.
- 브라우저의 렌더링 엔진은 HTML을 바이트 -> 문자 -> 토큰 -> 노드 -> 트리 순서로 처리하여 DOM을 생성합니다. 그리고 자바스크립트는 DOM API로 이 트리를 읽고 변경할 수 있습니다.

### 2.2.2 가상 DOM의 탄생 배경

- DOM의 모든 변경사항을 추적하고 관리하는 과정은 리소스도 크며 개발자에게 매우 부담입니다.
- 이러한 문제를 해결하기 위해 탄생한 것이 가상 DOM 입니다.
- 가상 DOM은 웹페이지가 표시해야 할 DOM을 메모리에 저장한 후 리액트가 실제 변경에 대한 준비가 완료되었을 때 실제 브라우저의 DOM에 반영합니다.
- 이렇게 DOM 계산을 브라우저가 아닌 메모리에서 계산하는 과정을 한 번 거치면서 실제로 여러번 발생했을 렌더링 과정을 최소화 하고 브라우저와 개발자의 부담을 덜어줄 수 있습니다.

### 2.2.3 가상 DOM을 위한 아키텍처, 리액트 파이버

#### 리액트 파이버란?

- 리액트 파이버는 리액트에서 관리하는 평범한 자바스크립트 객체 입니다.
  - 파이버는 파이버 재조정자가 관리하는데, 이는 앞서 이야기한 가상 DOM과 실제 DOM을 비교하여 변경 사항을 수집하며, 만약 이 둘 사이에 차이가 있으면 변경에 관련된 정보를 가지고 있는 파이버를 기준으로 화면에 렌더링을 요청하는 역할을 합니다.
  - 재조정 이라는 용어가 낮설겠지만 리액트에서 어떤 부분을 새롭게 렌더링해야 하는지 가상 DOM과 실제 DOM을 비교하는 작업(알고리즘)이라고 이해하면 됩니다.
- 리액트 파이버의 목표는 리액트 웹 애플리케이션에서 발생하는 애니메이션, 레이아웃, 그리고 사용자 인터렉션에 올바른 결과물을 만드는 반응성 문제를 해결하는 것 입니다.
  - 이를 위해 파이버는 다음과 같은 일을 할 수 있습니다.
    - 작업을 작은 단위로 분할하고 쪼갠 다음, 우선순위를 매긴다.
    - 이러한 작업을 일시 중지하고 나중에 다시 시작할 수 있다.
    - 이전에 했던 작업을 다시 재사용하거나 필요하지 않은 경우에는 폐기할 수 있다.
- 그리고 한 가지 중요한 것은 이러한 모든 과정이 비동기로 일어난다는 것 입니다.
  - 과거 리액트의 조정 알고리즘은 스택 알고리즘으로 이루어져 있었습니다.
  - 스택이라는 이름에서 유츄할 수 있듯이 과거에는 이 하나의 스택에 렌더링에 필요한 작업들이 쌓이면 이 스택이 비어질 때까지 동기적으로 작업이 이루어졌습니다.
  - 자바스크립트의 싱글 스레드 환경에서 이 동기 작업은 중단될 수 없고, 다른 작업이 수행되고 싶어도 중단할 수 없었으며, 결국 이는 리액트의 비효율성으로 이어졌습니다.
  - 그리고 이러한 기존 스택 렌더링의 비효율성을 타파하기 위해 스택 조정자 대신 파이버라는 개념이 탄생합니다.

#### 그렇다면 파이버는 어떻게 구현되어 있을까?

- 파이버는 하나의 작업 단위로 구성되어 있습니다.
- 리액트는 이러한 작업 단위를 하나씩 처리하고 `finishedWork()`라는 작업으로 마무리 합니다.
- 그리고 이 작업을 커밋하여 실제 브라우저 DOM에 가시적인 변경 사항을 만들어냅니다.
- 그리고 이러한 과정을 두 단계로 나누어 설명 할 수 있습니다.
  1. 렌더 단계에서 리액트는 사용자에게 노출되지 않는 모든 비동기 작업을 수행합니다. 그리고 이 단계에서 앞서 언급한 파이버의 작업, 우선순위를 지정하거나 중지시키거나 버리는 등의 작업이 일어납니다.
  2. 커밋 단계에서는 앞서 언급한 것처럼 DOM에 실제 변경 사항을 반영하기 위한 작업, `commitWork()`가 실행되는데, 이 과정은 앞서와 다르게 동기식으로 일어나고 중단될 수도 없습니다.
- 파이버가 실제 리액트 코드에서 어떻게 구현되어 있는지를 살펴보겠습니다.
  - 현 시점 릴리스는 v19.3.1의 FiberNode 생성자를 가져와 봤습니다.

  ```js
  function FiberNode(tag, pendingProps, key, mode) {
    // Instance
    this.tag = tag;
    this.key = key;
    this.elementType = null;
    this.type = null;
    this.stateNode = null;

    // Fiber
    this.return = null;
    this.child = null;
    this.sibling = null;
    this.index = 0;

    this.ref = null;
    this.refCleanup = null; // React 19에서 추가

    this.pendingProps = pendingProps;
    this.memoizedProps = null;
    this.updateQueue = null;
    this.memoizedState = null;
    this.dependencies = null;

    this.mode = mode;

    // Effects
    this.flags = NoFlags;
    this.subtreeFlags = NoFlags;
    this.deletions = null;

    this.lanes = NoLanes;
    this.childLanes = NoLanes;

    this.alternate = null;

    if (enableProfilerTimer) {
      // V8 성능 문제를 피하려고 smi가 아닌 더블 값으로 초기화
      this.actualDuration = -0;
      this.actualStartTime = -1.1;
      this.selfBaseDuration = -0;
      this.treeBaseDuration = -0;
    }

    if (__DEV__) {
      // 직접 쓰이지는 않지만 내부 디버깅에 유용한 필드
      this._debugInfo = null; // 추가
      this._debugOwner = null;
      this._debugStack = null; // 추가
      this._debugTask = null; // 추가
      this._debugNeedsRemount = false;
      this._debugHookTypes = null;
      // _debugSource는 삭제됨
      if (
        !hasBadMapPolyfill &&
        typeof Object.preventExtensions === "function"
      ) {
        Object.preventExtensions(this);
      }
    }
  }
  ```

  - 변경점
    - 새로 추가된 필드

      ```js
      this.ref = null;
      this.refCleanup = null; // 추가 (ref 콜백이 반환하는 정리 함수를 보관)
      ```

      - 이 필드는 React 19에서 도입된 "ref 콜백의 정리 함수 반환" 기능을 위한 것입니다.

    - 프로파일러·`__DEV__` 영역

  - 코드를 확인해보면 아시겠지만 파이버는 아주 단순한 자바스크립트 객체로 구성되어 있습니다.

- 파이버는 리액트 요소와 유사하다고 느낄 수 있지만 한 가지 중요한 차이점은 리액트 요소는 렌더링이 발생할 때마다 새롭게 생성되지만 파이버는 가급적이면 재사용된다는 사실입니다.
  - 파이버는 컴포넌트가 최초로 마운트되는 시점에 생성되어 이후에는 가급적이면 재사용됩니다.

#### 파이버에 선언된 주요 속성을 살펴보겠습니다.

##### tag

- 파이버를 만드는 함수 이름인 createFiverFromElement를 보면 유추할 수 있겠지만 파이버는 하나의 element에 1:1 관계를 가지고 있습니다.
- 그리고 1:1로 매칭된 정보를 가지고 있는 것이 바로 tag 입니다.
- 1:1로 연결되는 것은 리액트 컴포넌트일 수도, HTML의 DOM 노드일 수도, 혹은 다른 어떤 것일 수도 있습니다.
  - 리액트에 작성되어 있는 파이버의 태그가 가질 수 있는 값들 v19.3.1
    ```js
    var FunctionComponent = 0;
    var ClassComponent = 1;
    // 2번(IndeterminateComponent)은 삭제됨
    var HostRoot = 3;
    var HostPortal = 4;
    var HostComponent = 5;
    var HostText = 6;
    var Fragment = 7;
    var Mode = 8;
    var ContextConsumer = 9;
    var ContextProvider = 10;
    var ForwardRef = 11;
    var Profiler = 12;
    var SuspenseComponent = 13;
    var MemoComponent = 14;
    var SimpleMemoComponent = 15;
    var LazyComponent = 16;
    var IncompleteClassComponent = 17;
    var DehydratedFragment = 18;
    var SuspenseListComponent = 19;
    // 20번은 비어 있음
    var ScopeComponent = 21;
    var OffscreenComponent = 22;
    var LegacyHiddenComponent = 23;
    var CacheComponent = 24;
    var TracingMarkerComponent = 25;
    var HostHoistable = 26; // 추가
    var HostSingleton = 27; // 추가
    var IncompleteFunctionComponent = 28; // 추가
    var Throw = 29; // 추가
    var ViewTransitionComponent = 30; // 추가
    var ActivityComponent = 31; // 추가
    ```
  - 여기서 HostComponent가 바로 웹의 div와 같은 요소를 의미합니다.
- 이렇게 생성된 파이버는 state가 변경되거나 생명주기 메서드가 실행되거나 DOM의 변경이 필요한 시점 등에 실행됩니다.
  - **그리고 중요한 것은 리액트가 파이버를 처리할 때마다 이러한 작업을 직접 바로 처리하기도 하고 스케줄링 하기도 한다는 것입니다**
  - 즉, 이러한 작업들은 작은 단위로 나눠서 처리할 수도, 애니메이션과 같이 우선순위가 높은 작업은 가능한 한 빠르게 처리하거나, 낮은 작업을 연기시크는 등 유연하게 처리됩니다.
- 리액트 파이버의 가상 DOM이 생각보다 단순한 자바스크립트 객체로 관리되고 있다는 사실에 놀랄 수도 있습니다.
- **파이버의 객체 값에서도 알 수 있듯이 리액트의 핵심 원칙은 UI를 문자열, 숫자, 배열과 같은 값으로 관리한다는 것입니다**
- 변수에 이러한 UI 관련 값을 보관하고, 리액트의 자바스크립트 코드 흐름에 따라 이를 관리하고 표현하는 것이 바로 리액트 입니다.

##### 정리할 점

- 리렌더링이 일어나면 무조건적으로 새 element가 생성된다.
- 그리고 element와 리액트 파이버는 1:1로 존재한다.
- 리렌더링 과정에서 실제로 변경된 부분만 DOM에 반영된다.
- 리렌더링이 곧 DOM 변경이 아니다. 변경사항이 없다면 DOM 조작은 일어나지 않는다.
  - 렌더링과 DOM 업데이트에 대한 개념을 구분해서 이해해야 한다.
- **상태나 props가 바뀌면 컴포넌트가 다시 실행되어 새 엘리먼트 트리가 만들어지고, 리액트가 이를 이전 파이버와 비교해 달라진 부분만 DOM에 반영한다**

#### 리액트 파이버 트리

- 파이버 트리는 리액트 내부에서 두 개가 존재합니다.
  - 하나는 현재 모습을 담은 파이버 트리이고, 다른 하나는 작업 중인 상태를 나타내는 `workInProgress` 트리 입니다.
  - 리액트 파이버의 작업이 끝나면 리액트는 단순히 포인터만 변경하여 `workInProgress`
  - 이러한 기술을 더블 버퍼링이라고 합니다.
    - 보이지 않는 곳에서 그 다음으로 그려야 할 그림을 미리 그린 다음 완성되면 현재 상태를 새로운 그림으로 변경하는 기법입니다.
  - 리액트에서도 미처 다 그리지 못한 모습을 노출시키지 않기 위해(불완전한 트리를 보여주지 않기 위해) 더블 버퍼링 기술을 사용하는데, 이러한 더블 버퍼링을 위해 트리가 두 개 존재하며, 이 더블 버퍼링은 커밋 단계에서 수행됩니다.
- 즉, 먼저 현재 UI 렌더링을 위해 존재하는 트리인 current를 기준으로 모든 작업이 시작됩니다.
  - 여기에서 만약 업데이트가 발생하면 파이버는 리액트에서 새로 받은 데이터로 새로운 workInProgress 트리를 빌드하기 시작합니다.
  - 이 workInProgress 트리를 빌드하는 작업이 완료되면 그 다음 렌더링에 이 트리를 사용합니다.
  - 그리고 이 workInProgress 트리가 UI에 최종적으로 렌더링되어 반영이 완료되면 current가 이 workInProgress로 변경됩니다.

#### 파이버의 작업 순서

- 일반적인 파이버 노드의 생성 흐름은 다음과 같습니다.
  1. 리액트는 beginWork() 함수를 실행하여 파이버 작업을 수행하는데, 더 이상 자식이 없는 파이버를 만날 때까지 트리 형식으로 시작됩니다.
  2. 1번에서 작업이 완료되면 그 다음 completeWork() 함수를 실행하여 파이버 작업을 완료합니다.
  3. 형제가 있다면 형제로 넘어갑니다.
  4. 2, 3번이 모두 종료되면 return으로 돌아가 자신의 작업이 완료되었음을 알립니다.

#### 파이버와 가상 DOM

- 컴포넌트에 대한 정보를 1:1로 가지고 있는 것이 파이버이며, 이 파이버는 리액트 아키텍처 내부에서 비동기로 이루어집니다.
- 이러한 비동기 작업과 달리, 실제 브라우저 구조인 DOM에 반영하는 것은 동기적으로 일어나야 하고, 또 처리하는 작업이 많아 화면에 불완전하게 표시될 수 있는 가능성이 높으므로 이러한 작업을 메모리상에서 먼저 수행하여 최종적인 결과물만 실제 브라우저 DOM에 적용하는 것입니다.

### 2.2.5 정리

- **가상 DOM과 리액트의 핵심은 브라우저의 DOM을 더욱 빠르게 그리고 반영하는 것이 아니라 바로 값으로 UI를 표현하는 것입니다.**
- **화면에 표시되는 UI를 자바스크립트의 문자열, 배열 등과 마찬가지로 값으로 관리하고 이러한 흐름을 효율적으로 관리하기 위한 메커니즘이 바로 리액트의 핵심입니다.**

## 2.3 클래스형 컴포넌트와 함수형 컴포넌트

### 2.3.1 클래스형 컴포넌트

#### 클래스형 컴포넌트의 생명주기 메서드

##### render()

##### componentDidMount()

- 컴포넌트가 마운트 되고 즉시 실행됩니다.

##### componentDidUpdate()

##### componentWillUnmount()

- 컴포넌트가 언마운트되거나 더 이상 사용되지 않기 직전에 호출됩니다.
- 클린업 함수를 호출하기 위한 최적의 위치입니다..

##### shouldComponentUpdate()

- 리렌더링이랑 관계없는 컴포넌트에 영향을 받지 않는 변화에 대해 정의할 수 있습니다.
  - like useRef()

##### getDerivedStateFromError()

- componentDidCatch 메서드와 함께 에러 상황에서 실행되는 메서드 입니다.
- getDerivedStateFromError(), componentDidCatch 메서드와 함께 위에서 언급한 getSnapshotBeforeUpdate는 아직 리액트 훅으로 구현되어 있지 않기 때문에 이 세가지 메서드가 필요한 경우가 있다면 반드시 클래스형 컴포넌트를 사용해야 합니다.
- getDerivedStateFromError는 자식 컴포넌트에서 에러가 발생했을때 호출되는 에러 메서드 입니다.

### 2.3.2 함수형 컴포넌트

- 리액트 16.8에서 훅이 등장하면서 전세 역전~

### 2.3.3 함수형 컴포넌트 vs 클래스형 컴포넌트

#### 생명주기 메서드의 부재

- 함수형 컴포넌트는 useEffect 훅을 통해 생명주기 메서드를 비슷하게 구현할 수 있습니다.
- 여기에서 주목해야 할 사실은 비슷할 뿐이지 동일하다는 것이 아니라닌 점 입니다.
- 즉, useEffect는 생명주기를 위한 훅이 아닙니다.
- **useEffect 컴포넌트의 state를 활용하여 동기적으로 부수 효과를 만드는 메커니즘 입니다**

#### 함수형 컴포넌트와 렌더링된 값

- 함수형 컴포넌트는 렌더링된 값을 고정하고, 클래스형 컴포넌트는 그렇지 못하다는 사실입니다.
  - 클래스형 컴포넌트는 props의 값을 항상 this로부터 가져옵니다.
  - 클래스형 컴포넌트의 props는 외부에서 변경되지 않는 이상 불변 값이지만 this가 가리키는 객체, 즉 컴포넌트의 인스턴스의 멤버는 변경 가능한(mutable) 값입니다.
  - 따라서 render 메서드를 비롯한 리액트의 생명주기 메서드가 변경된 값을 읽을 수 있게 됩니다.
- this에 바인딩된 props를 사용하는 클래스형 컴포넌트와는 다르게, 함수형 컴포넌트는 props를 인수로 받습니다.
  - 그리고 this와 다르게 props는 인수로 받기 때문에 컴포넌트는 그 값을 변경할 수 없고, 해당 값을 그대로 사용하게 됩니다.
    - 그리고 이러한 특성은 state에도 적용됩니다.
- 함수형 컴포넌트는 렌더링이 일어날 때마다 그 순간의 값인 props와 state를 기준으로 렌더링 됩니다.
  - props와 state가 변경된다면, 다시 한 번 그 값을 기준으로 함수가 호출된다고 볼 수 있습니다.
- 반면 클래스형 컴포넌트는 시간의 흐름에 따라 변화하는 this를 기준으로 렌더링이 일어납니다.

## 2.4 렌더링은 어떻게 일어나는가?

- 리액트에는 리액트만의 렌더링 과정이 따로 존재합니다.
- 리액트의 렌더링이란 브라우저가 렌더링에 필요한 DOM 트리를 만드는 과정을 의미합니다.
- 브라우저와 마찬가지로 리액트 렌더링 작업을 위한 자체적인 렌더링 프로세스가 있습니다.
- **리액트 개발자라면 렌더링이 어떻게 왜 어떤 순서로 일어나는지를 알고 있어야 하며 이러한 렌더링 과정을 최소한으로 줄여야 합니다.**

### 2.4.1 리액트의 렌더링이란?

- **리액트의 렌더링이란 리액트 앱의 트리 안에 있는 모든 컴포넌트들이 현재 자신들이 가지고 있는 props와 state의 값을 기반으로 어떻게 UI를 구성하고 이를 바탕으로 어떤 DOM 결과를 브라우저에 제공할 것인지 계산하는 일련의 과정을 의미합니다.**

### 2.4.2 리액트의 렌더링이 일어나는 이유

### 2.4.3 리액트의 렌더링 프로세스

- 리액트 렌더링 프로세스가 시작되면 리액트는 컴포넌트의 루트에서부터 차근차근 아래쪽으로 내려가면서 업데이트가 필요하다고 지정되어 있는 모든 컴포넌트를 찾습니다.
  - 업데이트가 필요하다고 지정되어있는 컴포넌트를 발견하면 클래스 내부의 render 혹은 함수형 컴포넌트 자체를 호출한 뒤에 그 결과물을 저장하게 됩니다.
  - 렌더링 프로세스가 실행되면서 이런 과정을 거쳐 각 컴포넌트의 렌더링 결과물을 수집한 다음 리액트의 새로운 가상 DOM과 비교해 실제 DOM을 반영하기 위한 모든 변경사항을 차례차례 수집합니다.
    - **이런 계산 과정이 바로 가상 DOM과 리액트 파이버에서 다뤘던 리액트의 재조정 이라고 합니다**
  - 재조정 과정이 모두 끝나면 모든 변경 사항을 하나의 동기 시퀀스로 DOM에 적용하여 변경된 결과물이 보이게 됩니다.
- 그리고 리액트의 렌더링은 렌더 단계와 커밋 단계 총 두 단계로 분리되어 실행됩니다.

### 2.4.4 렌더와 커밋

- 렌더 단계는 컴포넌트를 렌더링하고 변경 사항을 계산하는 모든 작업을 뜻합니다.
  - 즉, 렌더링 프로세스에서 컴포넌트를 실행해 이 결과와 이전 가상 DOM을 비교하는 과정을 거쳐 변경이 필요한 컴포넌트를 체크하는 단계 입니다.
  - 여기서 비교하는 것은 크게 세가지로 type, props, key 입니다
  - 이 세가지 중 하나라도 변경된 것이 있으면 변경이 필요한 컴포넌트로 체크해 둡니다.
- 그 다음으로 커밋 단계는 렌더 단계의 변경 사항을 실제 DOM에 적용하여 사용자에게 보여주는 과정을 이야기합니다. 이 단계까지 마무리되어야 비로소 브라우저의 렌더링이 발생합니다.
- 리액트가 먼저 DOM을 커밋 단계에서 업데이트 한다면 이렇게 만들어진 모든 DOM 노드 및 인스턴스를 가리키도록 리액트 내부의 참조를 업데이트해야 합니다.
  - 그 다음, 생명주기 개념이 있는 클래스형 컴포넌트에서는 componentDidMount, componentDidUpdate 메서드를 호출하고, 함수형 컴포넌트에서는 useLayoutEffect 훅을 호출합니다.
- 여기에서 알 수 있는 중요한 사실은 **리액트의 렌더링이 일어난다고 해서 무조건 DOM 업데이트가 일어나는 것은 아니라는 것 입니다**
  - 렌더링을 수행했으나 커밋 단계까지 갈 필요가 없다면, 즉 변경 사항을 계산했는데 아무런 변경 사항이 감지되지 않는다면 이 커밋 단계는 생략될 수 있습니다.
  - 즉 리액트의 렌더링은 꼭 가시적인 변경이 일어나지 않아도 발생할 수 있습니다.
  - 렌더링 과정 중 첫 번째 단계인 렌더 단계에서 변경 사항을 감지할 수 없다면 커밋 단계가 생략되어 브라우저의 DOM 업데이트가 일어나지 않을 수 있습니다.
- 이러한 두 가지 과정으로 이루어진 리액트의 렌더링은 항상 동기식으로 작동했습니다.
  - 따라서 렌더링 과정이 길어질수록 애플리케이션의 성능 저하로 이어지고, 결과적으로 그 시간만큼 브라우저의 다른 작업을 지연시킬 가능성이 있습니다.
- 비동기 렌더링은 의도되지 않은 순서를 사용자에게 보여질 수 있는 부분에서 혼란을 일으킬 수 있는 방식입니다.
  - 하지만 의도된 순서대로 컴포넌트를 렌더링하여 최적화 할 수 있는 비동기 렌더링, 이른바 동시성 렌더링이 리액트 18에서 도입되었습니다.
- 동시성 렌더링은 렌더링 중 렌더 단계가 비동기로 작동하여 특정 렌더링의 우선순위를 낮추거나, 필요하다면 중단하거나 재시작하거나, 경우에 따라서는 포기할 수도 있습니다.
  - 이를 통해 브라우저의 동기 작업을 차단하지 않고 백그라운드에서 새로운 리액트 트리를 준비할 수도 있으므로 사용자는 더욱 매끄러운 경험을 선사받을 수 있습니다.

---

# 추가 정리

## 왜 리액트는 Fiber를 적용한걸까?

- 기존의 React는 재귀적으로 컴포넌트 트리를 순회하며 DOM을 한 번에 업데이트 해왔지만, 이는 커다란 UI 혹은 복잡한 상호작용이 있는 경우 프레임 드랍이나 브라우저 응답 저하를 유발함
  - 렌더링 작업이 동기적으로 중단 불가능함
  - 렌더링이 오래걸리면 브라우저가 사용자 입력을 받지 못함
  - 긴 작업이 끼어들 수 없기 때문에 FPS(초당 프레임)가 떨어짐

## Fiber를 통해 구현하고자 했던 목표

### 1. 타임 슬라이싱 (Time Slicing)

- 렌더링 작업을 조각내어 스케줄링 할 수 있음
- 우선순위가 높은 작업을 먼저 실행
- 유휴 시간에 나머지 작업을 실행하여 렌더링 중단 가능

### 2. 재시도 및 취소 기능

- 작업 중간에 중단하고, 더 중요한 작업을 먼저 처리 가능
  ex: 유저가 입력 도중에 다른 탭 클릭 -> 이전 작업을 취소하고 새로운 작업 수행

### 3. 동시성

- 비동기적으로 여러 작업을 동시에 준비하고 최종 커밋 시점에 선택적으로 DOM 반영.
  - 미래의 기능 Suspense, Concurrent Mode, RSC 들을 위한 기반 구조를 만듦

### 4. 더 유연한 업데이트 구조

- Error Boundary, Suspense, Lazy Loading 등 복잡한 로직에 적합한 구조를 제공.
- 수동적인 호출이 아닌 스케줄러 주도의 능동적 작업이 가능함

### 비교

- 기존 구조
  - 리스트 10,000개 렌더링 시 -> 전체 트리 한번에 처리 -> UI 멈춤
- Fiber 구조
  - 리스트 100개 단위로 쪼개서 처리 -> 중간에 입력이 들어오면 처리 -> 프레임 손실 방지
