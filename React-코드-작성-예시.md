## React 코드 작성 가이드

1. `src`폴더에 내가 작업하고자 하는 모듈을 위한 새 폴더를 생성한다. 아래 사진처럼 내가 login 모듈을 작업한다면, `login`이라는 새 폴더를 `src`폴더 내부에 생성해준다.
![image](https://github.com/b3f2/front-end/assets/62236034/901bbf05-cbbc-4a8c-a11b-11928141efa0)

2. 새로 생성한 폴더에 `.jsx` 파일을 생성한다. 스타일 지정을 해야한다면 `.css`파일도 생성해준다. 
아래 사진 참조. 
jsx파일과 css파일은 되도록 폴더 이름과 동일하게 작성.
css든 jsx든 파일이름에서 첫글자는 무조건 대문자로 작성.
![image](https://github.com/b3f2/front-end/assets/62236034/dd200260-85f5-4ff1-8a05-e6af08b0a5f5)


3. `.jsx`파일에 다음 코드를 붙여넣는다. 함수 컴포넌트의 기본적인 형태이다.
```js
import React from 'react'
import './Login.css' //css 파일 이름 작성하세요.

//변수명은 현재 파일이름과 동일하게 작성하세요.
const Login = () => {
  return (
    <div>
        this is a login page
    </div>
  )
}

export default Login
```
주의할 점은, return문에 HTML과 비슷한 뭔갈 작성하는데, 이는 정확히 말하면 HTML이 아니라 JSX라는 자바스크립트 확장 문법이다.

4. 'App.jsx'를 수정한다. 아래 코드 참고
```js
import { useState } from 'react'
import reactLogo from './assets/react.svg'
import viteLogo from '/vite.svg'
import './App.css'

import Login from '@/login/Login.jsx' //여기에다가 만든 jsx파일을 임포트한다. 형식은 '@/폴더이름/파일이름.확장자'이다.

function App() {
  const [count, setCount] = useState(0)

  return (
    <>
      <Login />
    </>
  )
}

export default App
```

5. VScode의 터미널에서 `npm run dev` 명령어 실행. 이후 터미널창에 나오는 주소로 브라우저에서 접속해보기
![image](https://github.com/b3f2/front-end/assets/62236034/0b414c85-727e-4c43-94ff-68d4b537076b)

