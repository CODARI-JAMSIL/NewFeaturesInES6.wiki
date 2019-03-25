ES6로 넘어오면서 기존 ES5까지 사용하던 변수 선언 키워드인 var에다 const와 let이라는 키워드가 추가되었습니다.  
이 세가지 키워드에는 몇가지 차이점이 존재합니다.  

## (1) 변수와 상수  
### var   
변수를 선언하는 keyword입니다.   
**매우 유연하게 다시 선언하고 값을 재할당** 할수 있습니다.  
var a = 1; 로 선언한 뒤, 2를 재할당하고, 다시 var a = 3;으로 다시 선언해도 문제가 되지 않습니다. (let_const_var_Ex01)  
~~~javascrip
var a = 1;
a = 2;
console.log(a); // 2
var a = 3;
console.log(a); // 3
~~~

### let 
ES6에 새로 추가된 변수를 선언하는 keyword입니다.   
var와 비슷하지만 차이가 있습니다.   
let keyword를 사용 할 경우, 이미 **선언된 변수를 다시 선언하면 오류**를 발생시킵니다.   
~~~javascript
let a = 1;
a = 2;
console.log(a); // 2
let a = 3;      // SyntaxError: Identifier 'a' has already been declared
~~~

### const
ES6에 새로 추가된 상수를 선언하는 keyword입니다.   
상수로 **선언된 값은 변경될 수 없습니다. **  
~~~javascript
const a = 1;
a = 2;          // TypeError: Assignment to constant variable.
~~~

**될 수 있으면 변수보다 상수를 써야 합니다.**   
데이터의 값이 아무 때나 막 바뀌는 것보다는, 고정된 값이 이해하기 쉽습니다.   
상수를 사용하면 값을 바꾸지 말아야 할 데이터에서 실수로 값을 바꾸는 일이 줄어듭니다.   
   
   
## (2) Scope
### var
~~~javascript
console.log(x); // undefined
var x = 3;
console.log(x); // 3
~~~   
~~~javascript
console.log(x);   // ReferenceError: x is not defined
let x = 3;
~~~
var로 선언한 변수는 끌어올린다는 뜻의 **호이스팅(Hoisting)**이라는 매커니즘을 따릅니다.   
자바스크립트는 **함수나 전역 스코프 전체를 살펴보고 var로 선언한 변수를 맨 위로 끌어올립니다.**   
여기서 중요한 것은 선언만 끌어올려진다는 것이며, 할당은 끌어올려지지 않는다는 것입니다.   
자바스크립트는 앞의 예제를 다음과 같이 해석합니다.   
~~~javascript
var x;
console.log(x);
x = 3;
console.log(x);
~~~
좀 더 복잡한 코드를 살펴보겠습니다.   
~~~javascript
// 원래코드
if(x !== 3) {
  console.log(y);
  var y = 5;
  if(y === 5) {
    var x = 3;
  }
  console.log(y);
}
 
if(x === 3) {
  console.log(y);
}
~~~
~~~javascript
// 자바스크립트가 해석한 코드
var x;
var y;
if( x !== 3)  {
  console.log(y);
  y = 5;
  if(y === 5) {
    x = 3;
  }
  console.log(y);
}
if(x === 3) {
  console.log(y);
}
~~~
위 예제처럼 변수를 선언하기도 전에 사용하면 불필요하게 **혼란스럽고, 에러에도 취약합니다.**    
반드시 이렇게 해야 할 이유가 있는 것도 아닙니다.   


var를 이용해 변수를 선언하면 자바스크립트는 같은 **변수를 여러 번 정의하더라도 무시합니다.**   
~~~javascript
// 원래코드
var x = 3;
if( x === 3 )  {
  var x = 2;
  console.log(x);
}
console.log(x);
~~~
~~~javascript
// 자바스크립트가 해석한 코드
var x;
x = 3;
if( x === 3)  {
  x = 2;
  console.log(x);
}
console.log(x);
~~~
**이 예제를 보면 같은 함수나 전역 스코프 안에서는 var로 새 변수를 만들 수 없습니다.**
블록 안에서 두번째 var 문을 썼지만 실제 변수는 최초 선언한 x 하나뿐입니다.

위의 예제들을 보면서 , var를 쓰면 혼란스러운 코드가 만들어 질수 있는데 왜 이런 키워드를 만들었는지 의문이 든다면 let 키워드가 만들어진 이유를 이해한 겁니다.
물론, var를 써도 명확하고 이해하기 쉬운 코드를 작성할 수 있지만, 혼란스럽고 불명확한 코드를 작성할 위험은 여전합니다.
var를 뜯어고치면 기존 코드가 모두 망가지므로 대신 ES6에서 let을 새로 만든 것입니다.

### let, const
ES6의 **let과 const는 블록스코프**를 가집니다. '블록'은 자바스크립트에서 중괄호({})로 묶은 것입니다.   
블록 스코프는 그 블록의 스코프에서만 보이는 식별자를 의미합니다.
~~~javascript
{
  const x = 3;
  console.log(x);   //  3
}
console.log(x);     // ReferenceError: x is not defined
~~~
~~~javascript
const x = 1;
{
  const x = 3;
  console.log(x);   //  3
}
console.log(x);     //  1
~~~
~~~javascript
// 외부 블록
let x = { color : "blue"};
let y = x;
let z = 3;
{
  // 내부 블록
  let x = 5;
  console.log(x);       // 5
  console.log(y.color); // blue
  y.color = "red";
  console.log(z);       // 3
}
console.log(x.color);   // red
console.log(y.color);   // red
~~~