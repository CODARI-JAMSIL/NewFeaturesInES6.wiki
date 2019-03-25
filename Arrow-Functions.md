# Arrow Functions
Arrow Function은 간단히 말해 function이라는 단어와 중괄호 숫자를 줄이려고 고안된 단축 문법입니다.

## (1) 문법
Arrow Function에는 3가지 단축 문법이 있습니다.
* **function을 생략**해도 됩니다.
* 함수에 **매개변수가 단 하나뿐이라면 ()도 생략**할 수 있습니다.
* 함수 **바디가 표현식 하나라면 중괄호와 return 문도 생략**할 수 있습니다.

~~~javascript
// ES5
function add(first, second) {
  return first + second;
}
 
const add = function(first, second) {
  return first + second;
}
 
// ES6_01
// function을 생략해도 됩니다.
const add = (first, second) => {
  return first + second;
}
 
// ES6_02
// function을 생략해도 됩니다.
// 함수 바디가 표현식 하나라면 중괄호와 return 문도 생략할 수 있습니다.
const add = (first, second) => first + second;
  
// ES6_03
// function을 생략해도 됩니다.
// 함수에 매개변수가 단 하나뿐이라면 ()도 생략할 수 있습니다.
// 함수 바디가 표현식 하나라면 중괄호와 return 문도 생략할 수 있습니다.
const hello = name => `hello, ${name}!!!`;
~~~


## (2) 활용
Arrow Function은 익명 함수를 만들어 다른 곳에 전달하려 할 때, 가장 유용합니다. 
~~~javascript
// ES5
pairs = evens.map(function (v) { return { even: v, odd: v + 1 }; });
  
// ES6
pairs = evens.map(v => ({ even: v, odd: v + 1 }))
~~~

## (3) lexical this
Arrow Function에는 일반적인 함수와 중요한 차이가 있습니다.
this가 다른 변수와 마찬가지로 정적으로(lexically) 묶인다는 것입니다.

일반 함수는 자신을 호출하는 객체를 가리키는 dynamic this가 사용되지만,
arrow function을 사용하면 코드의 상위 스코프(lexical scope)를 가리키는 lexical this가 사용됩니다.

### dynamic this
일반적으로 this는 객체의 프로퍼티인 함수에서 의미가 있습니다. **함수를 호출하면 this는 호출한 함수를 소유하는 객체**가 됩니다.
~~~javascript
const o = {
  name : 'Julie',
  printName : function() {
    console.log(this.name);         // Julie
    function printName2()  {
      console.log(this.name);       // undefined
    }
    printName2();
  },
};
o.printName(); 
~~~
위의 예제에서 printName함수의 this는 의도한대로 동작하여 'Julie'라는 이름을 출력해줍니다.
하지만 printName2 함수는 의도한 대로 동작하지 않습니다.
o.printName를 호출하는 시점에서 자바스크립트는 this를 의도한대로 o에 연결하지만,
printName안에서 printName2를 호출하면 this는 o에 묶이지 않습니다.
(strict 모드인지 아닌지에 따라 this는 undefined가 되기도 하고 전역 객체에 묶이기도 합니다)

### lexical this
**arrow function에서는 다른 변수와 마찬가지로 this가 정적으로(lexically) 묶입니다.**
~~~javascript
const o = {
  name : 'Julie',
  printName : function() {
    console.log(this.name);         // Julie
    const printName2 = () =>  {
      console.log(this.name);       // Julie
    }
    printName2();
  },
};
o.printName();  
~~~