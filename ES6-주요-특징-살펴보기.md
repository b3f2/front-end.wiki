
## ES6와 타입스크립트 개요
ECMAScript의 2015년도에 발표된 6번째 버전을 의미한다. 
ECMAScript는 ECMA-262에 정의된 표준화된 스크립트 프로그래밍 언어이다. 

> [!note]
> ECMAScript란 자바스크립트 같은 언어를 표준화하기 위해 만들어졌으며, 실제 구현체로는 액션스크립트, J스크립트, 자바스크립트 등등이 있다.

보통 자바스크립트를 ES5, ES6로 구분하는데 이는 그 둘 사이의 기간이 길고 기능이 대폭 추가되었기 때문이다.
2015년도 이후에 계속 업데이트된 버전들이 나왔지만 통칭 그것들을 모두 묶어 ES6라고 한다.

리액트를 개발하며 ES6를 사용하여 뭔갈 만들어낸다면, 이를 모든 브라우저에서 실행시킬 수 있도록 ES5로 변환해주는 **트랜스파일러 (transpiler)** 를 사용해야 한다.

ES6를 ES5로 변환시키기 위해선 바벨 (babel)이라는 트랜스파일러를 사용하고
타입스크립트를 사용한다면 tsc 라는 트랜스파일러를 사용한다.

타입스크립트는 기존의 동적 데이터 형식을 사용하는 자바스크립트와는 다르게, 엄격한 데이터 타입 사용을 하는 자바스크립트의 확장 버전이다.

정리하자면,
ES6 = ES5 + 추가 기능들
타입스크립트 = ES6 + 정적 데이터 형식

타입스크립트의 장점들을 살펴보면
- 정적 데이터 형식으로 런타임 에러 발생률을 낮출 수 있다.
- IDE와의 쉬운 연동
- Java와 같은 기존 언어들과 문법적으로 유사하다.
- 자바스크립트와 동일한 패키지 관리 환경을 사용한다.


## ES6 학습

### 바벨 트랜스파일러 사용하기

바벨 트랜스파일러는 `npm`으로 설치가 가능하며 다음 단계들을 따라 구성한다.

1. 프로젝트 폴더에서 `npm init` 실행하여 `package.json`파일 생성
2. `npm install --save-dev @babel/cli @babel/core @babel/preset-env` 실행.
3. 2번 실행 시, 디렉토리에 `node_module`폴더가 생성된 걸 확인할 수 있다. 여기에 npm으로 설치된 애들이 있다.
4. `package.json`에서 스크립트 옵션을 변경한다. `"test"` 부분을 지우고 `"build" : "babel src -d build"`로 변경한다.

> [!note]
> npm과 package.json 파일에 관하여....
> 
> npm install과 yarn add는 모두 Nodejs의 라이브러리를 설치하는 명령어이다.
> 설치모드가 네종류 있다. 
> 1. `npm install [package_name_1] [package_name_2]`
> 2. `npm install -g [package_name_1]`
> 3. `npm install --save [package_name_1]`
> 4. `npm install --save-dev [package_name_1]`
> 
> 1번은 로컬모드로써, 현 프로젝트에만 적용할 라이브러리를 설치한다. 현재 디렉터리의 `node_modules`에 저장된다.
> 2번은 전역설치로써, 현 컴퓨터 내 모든 프로젝트들에 적용된다.
> 3번은 로컬모드와 유사하지만 의존성을 추가한다는 의미로 현 프로젝트의 package.json에 의존성으로 기록한다. 다른 컴퓨터로 프로젝트를 이식할 때, `npm install` 명령어로 기록된 모든 의존성 패키지들을 설치할 수 있다.
> 4번도 로컬모드와 비슷하지만, 개발 의존성으로 기록한다. 개발 의존성 패키지들은 개발 시에만 사용이 되며 운영 버전으로 빌드될 때 사용되지 않는다. 개발 의존성으로 설치된 패키지들은 `npm install --production`으로 설치하면 설치되지 않는다.

package.json은 현재 작성하고 있는 애플리케이션 모듈의 의존성 관리를 위해 사용되는 파일이며, JSON형식이다.

npm에서 의존성이란, 현재 프로젝트가 돌아가기 위해 필요한 npm 패키지들을 의미한다.

바벨 트랜스파일러의 설정 파일은 다음 2가지가 있다.
1. `.barbelrc`확장자 파일
2. `babel.config.json`파일

2번 파일에다가 다음과 같이 속성을 추가한다.
```
{
	"presets" : [["@babel/env"]]
}
```

내가 작성한 코드를 babel 트랜스파일러를 이용해 build하려면 다음 명령어를 사용한다.
```
npx babel src -d build
```

매번 파일을 업데이트 하고 build하기 위해서 위 명령어는 솔직히 좀 귀찮다...
우리는 package.json에 이미 build 라는 스크립트를 정의해놓았다.

즉 우리는 이제 `npm run build` 를 통해 위 명령어를 대체할 수 있다.

> [!note]
> npx는 node package executor 라는, node 패키지를 실행하는 도구이다. 로컬에 설치된 패키지 중 실행가능한 것들은 모두 node_modules/.bin 디렉토리에 존재한다. 따라서 설치된 패키지를 실행하기 위해선 해당 경로를 명시하여 해야한다. 이런 불편한 점을 해결하기 위해 npx를 사용한다. 심지어 현재 프로젝트 디렉토리에 설치되지 않은 패키지도 일회성으로 실행할 수 있다.

## ES6 문법 공부하기

### let 과 const
ES5에서는 변수를 선언할 때 `var`이라는 키워드를 사용한다. 
`var`키워드를 이해하기 위해선 호이스팅이라는 개념을 알아야 한다.

호이스팅: 실행 컨텍스트가 만들어진 후 `var`키워드가 붙은 변수를 미리 생성하는 것

자바스크립트의 코드 실행은 다음 두 단계를 거친다.
1. 호이스팅 단계: JS를 파싱 (구문분석)하여 `var`키워드가 붙은 것들을 메모리에 미리 할당한다. 값은 할당하지 않는다.
2. 실행 단계: 호이스팅 후 실제 실행을 한다.

호이스팅 단계에서 생성된 변수들은 `undefined`값을 가진다.

호이스팅은 다음 특성들을 가진다.
1. 함수 단위로 호이스팅 된다. 
	1) 블록 수준의 유효범위를 제공하지 않는다.
	2) 함수 호출 시, 실행 컨텍스트 생성
	3) 함수 내부 `var`을 찾아서 변수를 미리 생성한다. (값은 할당하지 않는다.)
	4) `var`변수는 함수 단위의 scope를 가진다.
2. 호이스팅 단계에서 이미 변수가 생성되어 있다면, 변수를 생성하지 않고 건너 뛴다.

```js
var A1 = 100;
console.log(A1); //100
var A1 = "hello";
console.log(A1); //"hello"
```

위 예시에서 두번째 A1 변수는 이미 같은 이름의 변수가 선언되어 있으므로, 컴파일 시 에러가 나야하지만 호이스팅의 이러한 특성때문에 에러를 표출하지 않는다. 즉 변수를 따로 생성하려는 시도를 건너뛰며 그냥 값을 할당할 뿐이다.

ES6에서 사용하는 `let`키워드는 함수 단위가 아닌 블록 단위의 scope를 가지며 변수의 중복선언을 허용하지 않고 호이스팅을 사용하지 않는다.

`const`는 한번 할당 시 값 변경을 허용하지 않는 키워드 이다.
주의할 점은 const에 어떤 객체가 할당되었을 때 이다.
예를 들어 다음과 같은 실행문은 에러가 나지 않는다.
```js
const a = {name: "kang min sung", age: 31};
a.name = "kim dan bi"
```

변수 `a`에는 어떤 객체의 주소값이 들어있다. 이 주소값을 다른 주소값으로 변경하지 않는 이상 에러가 나지 않는다. 해당 객체의 속성값을 변경해도 `a`에 들어있는 주소값이 변경되는 것은 아니므로 에러가 나지 않는다.
자바스크립트에서 객체가 아닌 원시값들은 해당 값을 변수에 바로 저장하지만, 객체는 따로 메모리상에 객체를 생성하고 그 메모리 주소값을 변수에 저장하기 때문이다.
만약 `a`에 새로운 객체를 할당한다면 에러가 발생한다.

> [!note]
> Javascript 엔진의 메모리 구조는 두 가지로 구성되어 있다.
> 1. Memory Heap: 객체(참조 타입) 저장
> 2. Call Stack: 원시타입 저장, 변수 이름 저장, 스코프 체인, this 관리, 코드 실행 순서 관리
> 
> 흔히 자바스크립트가 싱글 스레드라고 불리는 이유는 call stack이 하나이기 때문이다.

### 기본 파라미터, 가변 파라미터

**기본 파라미터**: 함수에서 값이 전달 안되면 기본값으로 설정된 값을 사용할 수 있음
```js
let a = function(name, age, address = "없음") {
	//logic here
}

a("kms", 35, "양천구");
a("kms", 30);
```

위 예시에서 6번 라인을 보자. `address`에 대한 값을 전달하지 않았을 시, 함수에서 미리 정의한 기본값을 사용하도록 되어 있으므로 에러가 발생하지 않는다.

**가변 파라미터**: 함수 파라미터에서 여러개의 값을 배열로 받는다. 배열의 크기는 가변적으로 적용한다.
```js
let a = function(name, age, ...favoriteFoods) {
	//logic here
}

a("kms", 33, "짜장면", "짬뽕", "탕수육");
a("kms", 33, "초밥");
```

### 구조 분해할당
구조분해할당이란 <mark style="background: #FFB8EBA6;">배열이나 객체의 값들을 추출하여 한번에 여러 변수에 할당</mark>할 수 있는 기능이다.

```js
let arr = [10, 20, 30, 40, 50];
let [a1, a2, a3] = arr; // a1은 10, a2는 20, a3는 30이 각각 할당된다.

let obj = {name: "kms", age: 25, address: "양천구"};
let {name: n, age: a, address} = obj; //n은 "kms", a는 25, address는 "양천구"
```

5번라인에서 address는 따로 변수 이름을 안써주었는데 다음 ES6 특성에 의거한다.
- 할당하려는 변수와 객체 속성 이름이 동일하면 변수명 생략 가능하다.
- 즉 5번은 `address: address`와 동일하다.

이 구조분해할당은 함수 파라미터에서도 사용이 가능하다.

### 화살표 함수
Arrow function.

기존 함수 표현식에 비해 간편하다.
함수를 정의하는 영역의 `this`를 그대로 전달 받는다.

함수를 정의하는 방법들:
```js
function func(a, b) {
	return a+b;
};

const func1 = function(a, b) {
	return a+b;
};

const func2 = (a, b) => {
	return a+b;
};

const func3 = (a, b) => a+b;
```

화살표 함수와 전통방식의 함수는 서로 다른 `this`값을 바운딩할 수 있으므로 주의해야한다.
Javascript에서 `this`를 이해하기 위해서는, `this`에 언제 객체가 연결되는지를 알아야 한다.
기본적으로 함수나 메서드가 호출될 때 마다, 현재 호출중인 메서드를 보유한 객체가 `this`가 된다. 만약 현재 호출중인 메서드가 아무 객체에도 속해있지 않다면 전역 객체가 `this`가 된다. (브라우저에선 `window`객체)

예시 1)
```js
var obj = {result: 0};
var func = function(a, b) {
	this.result = a+b;
}

obj.add = func;
obj.add(3, 4); //add()안의 this는 이때 obj를 가리킨다.
console.log(obj); //result = 7
```

예시 2)
```js
var obj = {result: 0};
obj.add = function(a, b) {this.result = a + b};
var obj2 = obj.add; //obj.add()메서드의 메모리 주소값을 obj2에 복사

obj2(3, 4); //obj2는 객체가 아니고 또한 객체에 속해있지도 않다. 이때 this는 전역객체를 가리킴.

console.log(obj); //result = 0
console.log(result); //전역 객체의 변수 result가 추가되고 이 값이 7이 됨.
```

`this` 직접 연결법:
1. `bind()` 메서드 사용: 어떤 객체를 `this`로 바인딩 시켜놓은 새로운 함수 반환
2. `apply()`, `call()`: 지정한 객체를 `this`로 바인딩하고 바로 함수 호출

```js
var add = function(a, b) {this.result = a + b;};
var obj = {};

add = add.bind(obj); // obj를 this로 바인딩하여 새로운 함수를 메모리에 만들고 그 주소값 반환
add(3, 4); //이때 this는 obj를 가리킴

add.apply(obj, [3, 4]);
add.call(obj, 3, 4); //obj를 this로 강제 지정 후 add()함수 바로 호출
```

`this`의 중첩 이해하기:
```js
var obj = {result: 0};

obj.add = function(a, b) {
	function inner() {
		this.result = a + b;
	}

	inner();
}

obj.add(3, 4);
console.log(obj); // result = 0
console.log(result) //전역객체에 result 변수가 생성되고 이것의 값이 7
```

11번에서 add()메서드를 호출하면, 3번부터 9번까지 정의된 add()가 실행된다. 
호출되는 시점에서 this는 obj이다. 그런데 내부에서 또 함수가 정의되어 있고, 8번에서 그 함수가 호출될 때 inner()함수는 어떤 객체에 속한 함수가 아니다. 즉 4번부터 6번이 실행되면 this는 전역 객체가 된다.

화살표 함수는 <mark style="background: #FFB8EBA6;">함수가 정의된 유효 범위의 this를 자신의 유효범위의 this로 자동 연결한다.</mark>
`bind()`, `call()`, `apply()`같은 메서드들을 사용할 필요가 없다.

### 객체 리터럴
ES6에서는 객체 속성 표기법을 개선하였다.
또한 메서드 표현법을 추가하였다.

```js
var name = "kms";
var age = 25;
var email = "myemail@gmail.com";

var obj = {name, age, email};
```

위 예시처럼 만약 어떤 객체의 속성값과 그 속성값에 할당하려는 변수이름이 같은 경우, 이를 생략 가능하다.

```js
//ES5에서의 메서드 표현법
var obj = {
	add: function(a, b) {
		//logic here
	}
}

//ES6에서 추가된 메서드 표현법
var obj2 = {
	add(a, b) {
		//logic here
	}
}
```

### 템플릿 리터럴
역따옴표로 묶인, 문자열에서 템플릿 대입문을 통해 동적으로 문자열을 끼워넣을 수 있는 표현법이다.
수식구문, 변수, 함수호출 구문 등 여러가지를 사용할 수 있다.
개행문자를 포함하여 여러글로 작성가능하다.

```js
let myName = "Min Sung";

let string1 = `Hello, I am ${myName}`;
```

일반적인 홑따옴표가 아닌 역따옴표임을 주의하자.


### 모듈
독립성을 가진 재사용가능한 코드 블럭을 의미한다.
ES6에서  모듈은 <mark style="background: #FFB8EBA6;">JS로 이루어진 파일</mark> 이라고 봐도 무방하다.

모듈 내 모든 변수, 함수, 객체, 클래스는 local로 간주한다.
이를 외부에서 사용하기위해선 `export`키워드를 사용해야 한다.

moduleA.js
```js
export let a = 100;

export let b = (x, y) => x + y;

export function c() {
	console.log('hi');
};


// export 없이 일단 정의한 후
let d = "too many";
let e = function(z) {
	return z;
};

//한번에 내보내기가 가능하다. 이때 별칭을 정해줄 수 도 있다.
export {d, e as myFuction};
```


moduleB.js
```js
import {myFunction} ./modules/moduleA.js

myFunction(3);
```

확장자는 `js`파일이면 생략 가능하다.
상대경로를 사용한다. (설정으로 절대경로 사용하게 변경 가능)

export가 안된 요소들은 export된 요소들에서 사용중이더라도 직접 접근은 할 수 없다.

모듈 사용 시 항상 이용하는 메서드나 변수는 `export default`로 설정하여 사용한다. 이때 import하는 입장에서는 중괄호 없이 참조할 수 있다.

### 프로미스, Promise

콜백함수란? 어떤 함수의 파라미터로 던져지는 함수. 순차적인 실행을 보장하기 위해 사용된다.
비동기처리를 위해 콜백함수들을 사용하다보면, 자칫 코드가 매우 더러워진다...

ES6에서는 아예 비동기처리를 위한 객체를 내놓았다. `axios`라이브러리 등에서 사용하게 된다.

기본적인 사용법은 아래와 같다.
```js
//Promise 객체를 생성한다.
//이때 변수 p를 시작 함수라고 부른다. new Promise()로 객체 생성 시 전달되는 함수를 말한다.
const p = new Promise((resolve, reject) => {
	//비동기 작업 수행
	//resolve(result) 함수를 실행시키면, then에 등록된 내용이 실행된다.
	//reject(error)함수를 실행하면 catch에 등록한 내용이 실행된다.
});

p.then((result) => {
	//logic here
})
.catch((error) => {
	//logic here
});
```

Promise 체인은 여러개의 then()을 사용하여 이전의 `then()` 리턴값을 활용하는 방법이다.

### 전개 연산자
배열이나 객체를 `...`연산자와 함께 사용하면 분해된 값을 전달할 수 있다.

```js
let obj = {name: "kms", age: 20};
let obj2 = {...obj, address: "양천구", gender: "Male"}; //obj의 값을 복사하여 새로운 객체 생성. 메모리 상에 아예 다른 주소값을 가진다.

let obj3 = obj; //얕은 복사라고 부르며 단순히 메모리 주소값을 복사한다.
```

### Class

ES6에서는 class키워드를 통해서 자바나 C#같이 클래스를 작성할 수 있다.
```js
class Polygon {
	constructor(height, width) {
		this.height = height;
		this.width = width;
	}
}
```

자바스크립트에서 클래스 사용할 때? 객체들을 여러개 찍어내야하는데 그 객체들의 속성은 동일, 속성값들은 다르게 찍고싶을 때..?

`static` 멤버과 인스턴스 멤버를 모두 사용 가능하다.
또한 상속도 구현할 수 있다.

