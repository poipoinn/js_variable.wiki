Welcome to the js_variable wiki!

# 변수variable 
값을 저장하거나 유지함 syntax -> const/ let 이용

-console.log()  형태 
-괄호안의 것 print 
-() 안에 string/number 넣을 수 있음

## 1.const(constant)  이용
->variable 만들것 선언

상수. 값이 바뀌지 않음
const a = 5 ; 설정하고
a값이 바뀔 때 const a 의 값만 바꿔주면 됨

`const a = 5`

`console.log(a + 2); `

`console.log(a * 2); `

`console.log(a / 2); `



**자바스크립트 변수 작성법:**
camel case 

ex) myName veryLongVariableName

cf) 파이썬은 snake case 
ex) my_name very_long_variable_name

(python)my_name = "soyoung"

(javascript)const myName = "soyoung";    (syntax 앞에 추가)



## 2.let 이용
새로운 것을 생성할 때 사용 변수의 값 업데이트 할 필요있을 때!
변수 값을 업데이트할 때  const/ let 라는 syntax 넣지 않고 변경가능



`const a = 5;`

`const b = 2; `

`let myName = "soyoung";`


`console.log(a+b) ; `

`console.log; `

`console.log(a/b) ; `

`console.log("hello " + myName); `


`myName = "soyounglee"; `


`console. log("your name is " + myName); `




**-const / let 으로 코드의 의도를 알 수 있다!**
const는 값이 절대 바뀌지 않고
let은 값이 바뀔 수도 있는 것 알려줌




## 3.var 이용
원래 let const 새로 패치되기 전에 있었음
단점: 규칙이 없어서 언어 보호 못함, 코드가 업데이트 될 건지 모름
실수로 a 업데이트해도 보호못함

결론)

기본으로 
항상 const 
필요할 때 variable
사용 안함 var