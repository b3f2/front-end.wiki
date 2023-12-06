
## Vite 살펴보기

### Vite 프로젝트 생성하기

Vite는 차세대 <mark style="background: #FFB8EBA6;">프론트엔드 개발 도구</mark>이다.
기존에 사용되던 webpack이나 rollup등의 빌드 도구는 자바스크립트 언어로 만들어졌지만
Vite가 내부적으로 사용하는 ESBuild는 Go라는 네이티브 언어로 만들어져서 빌드속도가 매우 빠르다.

기존 webpack과 같은 모듈 번들러를 이용할 땐, 모듈 번들링을 끝낸 후 개발 서버를 구동하기 때문에 시간이 오래걸린다.
Vite는 Native ESM이라는 브라우저의 자체적인 모듈 기능을 사용하여 해결한다.

Vite를 사용하여 리액트 프로젝트를 생성하는 방법은 다음과 같다.

```node
//ES6를 사용하는 프로젝트
npm init vite [프로젝트 명] -- --template react
yarn create vite [project name] -- --template react

//typescript를 사용하는 프로젝트
npm init vite [project_name] -- --template react-ts
yarn create vite [project_name] -- --template react-ts
```

생성된 프로젝트의 디렉터리 구조는 다음과 같다.
- src: 자바스크립트나 타입스크립트 코드를 작성하는 디렉토리이다. 진입 파일은 `main.tsx` 또는 `main.jsx`이다.
- public: 정적 파일과 리소스를 이곳에 작성한다. 이 디렉터리는 자동으로 만들어지지 않으므로 직접 생성해야 한다.
- dist: 빌드 후 생성된 산출물이 저장되는 디렉토리 이다.

개발 서버 구동 및 빌드 명령어
- `npm run build` - 빌드 명령어
- `npm run dev`  - 개발 서버 시작 명령어
- `npm run preview` - 미리보기 명령어

vite프로젝트의 설정은 `vite.config.js`파일을 수정하면 된다. 

Vite 개발 서버가 실행된 상태에서 코드를 수정하면 웹 브라우저는 변경된 모듈을 개발 서버로부터 다운로드 하여 화면을 즉시 갱신한다. 이 기능은 HMR (Hot Module Replacement)라고 한다.

### Vite프로젝트에서 절대경로 설정하기

typescript와 es6에서 설정하는게 살짝 다르다.
사이드프로젝트 진행 시 타입스크립트를 사용안하고 es6를 사용한다.

ES6에서는 `vite.config.js`파일에서 다음과 같이 경로를 설정해준다.
```js
import { defineConfig } from 'vite'
import react from '@vitejs/plugin-react'

// https://vitejs.dev/config/
export default defineConfig({
	plugins: [react()],
	resolve: {
		alias: {
			'@': '/src'
		}
	}
})
```

Typescript를 사용하는 경우에는 두 파일을 설정해야한다.
`tsconfig.json`에 아래 옵션을 추가한다.
```js
{
	"compilerOptions": {
		"baseUrl": ".",
		"paths": { "@/*": ["./src/*"]}
	}
}
```

이후 `npm install path`를 사용하여 `path`패키지를 설치한다. 
`vite.config.ts`파일에 다음 부분을 추가한다.

```js
import path from 'path';

export default defineConfig({
	plugins: [react()],
	resolve: {
		alias: [{ find: "@", replacement: path.resolve("src") }],
	},
})
```

위 설정들을 마쳤다면 앞으로 상대경로 대신 절대경로를 사용할 수 있다.
```js
import App from './App';

//위 import문을 아래와 같이 사용 가능
//@은 src 디렉토리를 의미한다.
import App from '@/App';
```

## Vite로 React 애플리케이션 작성하기

VSCode를 실행 후 새로운 디렉토리를 하나 생성한다.
```node.js
npm init vite helloapp -- --template react
cd helloapp
npm install
```

Vite는 의존 패키지를 자동으로 다운로드 해주진 않는다. 해서 `npm install`로 직접 다운로드 해야한다.

`App.jsx`에 있는 내용을 모두 지우고 `rafce`라고 입력해보자. 우리가 설치했던 확장 프로그램을 사용하여 코드 조각을 바로 작성할 수 있다. react arrow function component export의 줄임말이다.

`main.jsx`를 살펴보면, 우리가 수정한 `App.jsx`파일을 import하고 있음을 확인할 수 있다.
또한 임포트한 App컴포넌트를 렌더 하고 있음을 알 수 있다. `createRoot`메서드로 렌더링할 대상 루트 요소를 지정하여 객체를 생성하고, App.jsx를 렌더링 한다.

렌더(Render)란? 컴포넌트를 이용해 웹 브라우저로 보여줄 HTML요소를 만들어 내는 것을 말한다.
생성된 HTML요소는 6행의 내용처럼 id가 root인 요소 내부에 렌더링 된다. 해당 요소는 `index.html`에 있다.

리액트에서 동적인 값을 표현할 땐, JSX를 사용한다. 자세한 작성법은 추후에 다룬다. 동적인 변수나 수식을 `{}`에 집어넣고 사용한다.

```js
import React from 'react'
const App = () => {
	let msg = 'I dont know who I am...';
	return (
		<div>
			<h2>Hello World! I am Mike. Though, {msg}</h2>
		</div>
	)
}

export default App
```

<mark style="background: #FFB8EBA6;">이때 JSX에서 사용하는 `{}`를 보간법(interpolation)이라고 한다.</mark> 보간법은 리턴값을 가지는 표현식이라면 무엇이든 배치할 수 있다. 즉 어떤 함수나 메서드가 있으면 이 함수의 리턴값도 이용할 수 있다.

## CSS 스타일 적용 방법

main.jsx 파일의 코드를 보면 `import './index.css'`와 같이 CSS파일을 임포트 하고 있음을 알 수 있다.
보통 CSS파일은 `<link />`태그를 이용하여 HTML문서에 적용한다. 
그러나 리액트에서는 마치 소스코드를 임포트 하듯이 사용할 수 있다. 이렇게 임포트된 CSS파일은 빌드 시스템이 알아서 하나 혹은 여러개의 CSS파일로 묶어서 번들링 한 후에 `<link />`태그를 사용하여 렌더링된 HTML파일에 적용시킨다.

직접 작성한 CSS파일 뿐만 아니라, 다른 UI프레임워크에서 사용하는 CSS도 적용할 수 있다. 해당 실습에선 부트스트랩을 사용한다.

```js
npm install bootstrap
```

## JSX 이해하기

JSX는 마치 HTML처럼 보이지만 사실은 자바스크립트의 확장 문법이다. 즉 다시말해 JSX는 자바스크립트로 변환되어 실행된다는 의미이다.

JSX를 사용하지 않는다면 `React.createElement()`메서드를 사용하여 직접 렌더링 해야 한다.
JSX의 사용이 필수는 아니지만, UI를 표현하는데 더 적합하기 때문에 비개발자와 협업도 쉽다.
또한 자바스크립트 코드이기 때문에 자바스크립트 언어라는 의미가 변형되지 않으면서도 애플리케이션 화면의 구조를 시각화 하여 표현할 수 있다.

다음은 JSX를 작성할 때 주의해야 할 몇 가지이다.

### 1. 요소의 Attribute는 카멜 표기법을 준수해야 한다.
JSX는 결국 자바스크립트 언어이기 때문에 대소문자를 구분한다. CSS-style과 같이 케밥 표기법을 사용하지 않는다.

일반적으로 html파일에서 사용하는 `onclick`과 같은 이벤트도 리액트의 JSX에서는 `onClick`과 같이 카멜표기법을 사용한다.

- 파스칼 표기법: 첫글자를 대문자로 연결되는 문자의 첫부분을 모두 대문자로 한다. 주로 Java같은 곳에서 클래스 이름을 정의할 때 사용한다.
- 카멜 표기법: 첫글자를 소문자로, 나머지 연결되는 문자들의 첫부분을 모두 대문자로 한다. 변수나 상수 등의 이름을 지을 때 사용한다.
- 케밥 표기법: 모두 소문자로 작성하며 하이픈으로 연결한다.
- 스네이크 표기법: 모두 소문자로 작성하며 언더스코어로 연결한다.

### 2. 속성명이 DOM API스펙에 기반을 둔다.

예시)
```js
//html에서 CSS 클래스 지정
<div id="a" class="test"></div>

//Javascript에서 클래스 이름 지정
document.getElementById("a").className = "test";

//JSX에서 정적 CSS클래스 지정
<div className="test"></div>

//JSX에서 동적 CSS클래스 지정
let clsName = "test";
<div className={clsName}></div>
```

JSX도 결국 자바스크립트인것을 잊지말자. 

### 3. 보간법을 사용할 땐 표현식을 사용한다.
보간법 안에는 메서드의 리턴값, 변수값, 속성 등의 표현식을 사용한다.
단순한 statement를 작성할 순 없다.

보간법은 무엇인가 데이터를 UI에 렌더링하려는 것이 목적이다. 반드시 값(리턴값)이 있어야 한다.
예를 들어 if 문은 리턴값이 없으므로 사용할 수 없다. 대신 삼항연산자는 리턴값이 있으므로 사용할 수 있다.

for문도 리턴값이 없으므로 괄호안에 사용할 수 없다. 배열 데이터를 이용하여 반복적으로 element를 렌더링 하려면 배열 객체의 map()과 같은 메서드를 사용해야 한다.

### 4. 보간된 HTML 문자열은 인코딩 된다.
괄호 안에 배치한 표현식의 값이 문자열인 경우, 모두 HTML인코딩 된다.
예를 들어 `let msg = "<i>Test ABC</i>";`라는 변수가 있고 이 변수를 보간한다면, `<i>`태그는 &lt;&gt;와 같이 HTML인코딩이 된다.

이는 XSS공격에 대비하기 위함이다.

마크업 형태의 값을 보간하려 한다면 두가지 방법이 있다.
1. dangerouslySetInnerHTML 특성을 사용한다.
2. HTML문자열 대신 JSX를 사용한다. JSX는 XSS에 안전하다.

```html
<span dangerouslySetInnerHTML={{ __html: msg}} />
```

```js
//let msg = "<i>Test</i>";
let msg = (<i> Test </i>);
```

### 5. JSX는 단일 루트 요소만 렌더링 할 수 있다.

JSX는 다음과 같이 루트 요소가 여러 개면 에러를 발생시킨다.
```
return (
	<div>Hello</div>
	<div>World</div>
);
```

예전엔 의도적으로 `<div></div>`요소를 최상위 루트 요소로 추가하기도 했지만, 이제는 `<></>`와 같이 시작 태그와 마감 태그에 태그명이 없는 형식으로 JSX를 작성하면 된다.
```
return (
	<>
		<div>Hello</div>
		<div>World</div>
	</>
);
```

## 속성

컴포넌트가 자체적으로 데이터를 가질 수도 있지만 속성(props)를 사용하면 상위 컴포넌트에서 데이터(상태)를 전달받도록 작성할 수 있다. 데이터는 부모에서 자식으로만 전달할 수 있다.

자식 컴포넌트에서는 부모로부터 받은 데이터를 직접 변경할 수 없다.
객체를 속성으로 전달하는 경우, 객체의 참조(메모리 주소)를 이용하여 변경할 수 있지만 변경하지 않는 것이 바람직하다.

여러 자식 컴포넌트에서 부모로부터 같은 상태를 전달받는 상황에서 데이터가 변경된다면 어디에서 어떻게 변경되었는지 추적하기가 힘들기 때문이다.

리액트는 데이터(상태)가 바뀌면 UI가 갱신되도록 설계되어 있다. <mark style="background: #FFB8EBA6;">디버깅을 할 때 중점적으로 살펴봐야할 것은 바로 데이터가 어떻게 변경되느냐 이다.</mark> 엑셀에서 셀값이 바뀌어 차트가 바뀌면 차트가 아니라 바뀐 셀을 검토하는 것과 같은 맥락이다.

### 속성 정의

자식 컴포넌트에서 속성을 정의하려면 함수 컴포넌트에 인자로 `props`를 선언하고 사용해야한다.
타입스크립트를 사용한다면 type 또는 interface를 이용해 속성의 타입을 먼저 정의한다.

부모 컴포넌트에서 자식으로 속성을 전달할 때는 보간법을 활용한다.

자식 컴포넌트 예시)
```js
const CountryList = (props) => {

  let countries = props.countries.map((item, index) => {
    return (
      <li key={item.no}
          className={item.visited ? "list-group-item active" : "list-group-item"}>
          {item.country}
      </li>
    );
  });
  
  return (
    <ul className='list-group'>{countries}</ul>
  )
}
```

부모 컴포넌트 예시)
```js
  let list = [
    {no: 1, country: "Egypt", visited: true},
    {no: 2, country: "China", visited: false},
    {no: 3, country: "Korea", visited: true},
    {no: 4, country: "Japan", visited: false},
    {no: 5, country: "United States", visited: false}
  ];

<CountryList countries={list} />
```

자식 컴포넌트의 3행을 보자. 속성으로 전달받은 값을 사용하는 방법이다.

### 컴포넌트 세분화
일반적으로 배열 데이터를 반복적으로 렌더링 할 땐, 하나의 컴포넌트에서 전체의 렌더링을 하는 것 보단 자식 컴포넌트를 추가로 작성하여 배열의 아이템 하나하나를 렌더링하도록 세분화 하는것이 좋다.

컴포넌트를 세분화 하면..
- 컴포넌트의 기능이 단순해지기 때문에 에러가 발생할 가능성이 줄고 디버깅이 쉬워진다.
- 컴포넌트의 재사용성이 높아진다.
- 렌더링 성능을 최적화하기가 더 용이하다. 리액트는 컴포넌트 단위로 렌더링할지 여부를 결정하는데 컴포넌트를 세분화하면 렌더링 단위를 더 정교하게 지정할 수 있다.

> [!note]
> 리액트에서 렌더링(rendering)이란?
> 리액트에서 렌더링이란 화면에 무언갈 보여주기 위해서 리액트 컴포넌트가 HTML요소를 그려내는 작업.
> 브라우저 DOM에 직접 렌더링 하면 많은 리소스가 필요해서 리액트는 브라우저 DOM에 직접하지 않고 가상 DOM에 렌더링한다. 그 다음 이전 렌더링 결과와 현재 렌더링 결과를 비교해서 차이나는 부분만 실제 브라우저 DOM에 업데이트 한다.


## 상태 (State)

상태는 컴포넌트가 보유하고 관리하는 데이터이다. 상태의 변경은 상태를 보유한 컴포넌트에서만 수행한다.
특히, 상태를 속성으로 자식 컴포넌트에 전달하는 경우 자식에서 그 속성을 변경해선 안된다.

컴포넌트는 상태의 유무로 분류하면
- 상태 컴포넌트 (stateful component)
- 무상태 컴포넌트 (stateless component)
로 나뉜다.

무상태 컴포넌트는 자신의 상태가 없어 부모로부터 데이터를 전달받아야만 하는 컴포넌트다. 따라서 재사용성은 상태 컴포넌트보다 뛰어나다.

일반적으로는 <mark style="background: #FFB8EBA6;">화면 단위로 부모 컴포넌트에 상태를 집중시키고 속성을 통해 상태를 전달하도록 한다.</mark>

모든 컴포넌트에 상태를 정의할 순 있다. 그러나 권장되지 않는다. 상태는 리액트 애플리케이션에서 추적이 필요한 중요한 데이터이다. 모든 컴포넌트가 상태를 가지면 상태 변경 추적이 어렵다.

### 상태의 초기화
리액트 함수 컴포넌트에서 상태는 `useState()`라는 리액트 훅을 이용하여 초기화 한다.

초깃값을 부여하고자 할때 `useState()`의 인자로 초깃값을 전달한다. 이 메서드의 리턴값은 배열 형태인데
첫번째 항목은 읽기 전용의 `getter`속성이며, 두번째 항목은 쓰기 전용의 `setter`속성이다.
세터 함수는 상태를 설정하기 위해 사용되며 상태의 변경은 반드시 세터함수를 통해서 이루어져야한다.

리턴값에서 두 개의 값을 한번에 받아낼때는 구조 분해 할당을 자주 사용한다.
```js
const [getter, setter] = useState(defaultValue);
```

```js
  const [list, setList] = useState([
    {no: 1, country: "North Korea", visited: true},
    {no: 2, country: "China", visited: false},
    {no: 3, country: "Korea", visited: true},
    {no: 4, country: "Japan", visited: false},
    {no: 5, country: "United States", visited: false}
  ]);
```

getter, setter는 딱 그 이름이 정해진 건 아니고, 그 용도로 사용된다는 걸 나타낸다. 이름은 알아서 잘 지어주면 된다.

