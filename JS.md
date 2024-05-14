# 형변환
## 암시적 형변환
### 문자열 + 다른타입
문자열 + 다른타입을 하면 문자열이 우선시되어 문자열로 형변환된다.  
ex)  
- 1 + "2" --> "12"
- "1" + true --> "1ture"
- null + "str" --> "nullstr"
- undefined + "str" --> "undefinedstr"

### 더하기가 아닌 연산
더하기 연산자가 아닐 경우에는 숫자가 우선시된다.  
ex)  
- 1 - "2" --> -1
- "2" * "3" --> 6

## 명시적 형변환
### Boolean
```js
Boolean(0) // false가 된다
Boolean("false") // 문자열은 빈문자열이 아니면 True
Boolean({}) // 객체는 비어있어도 True
```

### 문자열
```js
String(123) // "123"이 된다
```

### 숫자
```js
Number("123") // 123이 된다
```

# ES6 문법
## 구조분해할당
```js
let [value1, value2] = [1, 'new']
```
value1에는 1이, value2에는 'new'가 할당된다.


```js
let arr = [1, 2, 3]
let [a,b,c,d] = arr 
```

d는 undefined가 된다.

```js
let arr = [1, 2, 3]
let [a,b,c,d=4] = arr 
```

위와 같이 하면 d는 초기값으로 4가 들어간다. 만약 arr에 요소가 4개라면 d에는 arr의 3번째 요소가 할당된다.

객체도 구조분해할당이 가능하다
```js
let user = {
    name:"hahaha",
    age:30
}

let {name, age} = user // 반드시 객체의 key값을 변수명으로 넣어줘야한다.
```
name과 age라는 변수에 user객체의 name,age key의 값이 할당된다. name은 string, age는 number데이터형이다.
새로운 이름으로 할당하고자하면 아래와 같이 진행한다.

```js
let { name: newname, age:newage } = user
```

객체도 없는 속성을 할당하면 undefined가 할당된다.
```js
let { name, age, birthday } = user // birthday는  user에 없는 속성으로 undefined
```

default값을 설정할 수도 있다. 속성이 존재하면 user 객체의 속성값을 할당되고 없으면(undefined) default값이 할당된다.
```js
let { name, age, birthday="today" } = user 
```

## 단축 속성명
key와 value에 오는 변수명이 동일하면 생략이 가능하다.
```js
const name="hahah"
const age = "30"

const obj = {name, age} // obj에 name을 키로 name이라는 변수의 값을 값으로..... 가진 객체를 할당함.

## 전개구문 spread operator
```js
let arr = [1,2,3]
console.log(...arr) // 1 2 3 출력
```
구조를 변경하고 싶을때 사용한다. 예를들어 위에 arr에서 4를 추가하고 싶을때 push등을 사용해도 되지만 아래와 같이 가능하다
```js
let newArr = [...arr, 4]
```

## 템플릿 리터럴
파이썬 f나 format같은 느낌
```js
console.log(`hello world ${name}`)
```
멀티라인을 지원한다.
```js
console.log(`
    Hello
        My name is JS!!!

        Nice to meet you!!!
`);


# 일급객체로서의 함수
일급객체란 다른 객체들에 일반적으로 적용 가능한 연산을 모두 지원하는 객체를 가리킨다. 함수가 일급 객체로 취급되기 떄문에 함수를 매우 유연하게 사용 가능하다.
1. 변수에 함수를 할당할 수 있다.(함수가 마치 값으로 취급된다. 
2. 함수를 인자로 다른 함수에 전달할 수가 있다.
    a. 콜백 함수 : 매개변수로써 쓰이는 함수
    b. 고차 함수 : 함수를 인자로 받거나 return하는 함수


3. 함수를 반환할 수 있다.
