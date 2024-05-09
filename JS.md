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