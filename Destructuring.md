destructuring은 객체나 배열을 **변수로 '해체**'하는 기능입니다.   
destructuring는 배열과 객체에 패턴 매칭을 통한 **데이터 바인딩**을 제공합니다.   
destructuring는 할당 실패에 유연하며, 실패 시 undefined 값이 자동할당 됩니다.   

## (1) 객체 destructuring
~~~javascript
const obj = {
  b : 2,
  c : 3,
  d : 4,
}
 
// destructuring
const {a, b, c} = obj;
console.log(a);  // undefined
console.log(b);  // 2
console.log(c);  // 3
console.log(d);  // ReferenceError: d is not defined
~~~
객체를 해체할 때는 반드시 변수 이름과 객체의 프로퍼티 이름이 일치해야 합니다.   
프로퍼티 이름이 유효한 식별자인 프로퍼티만 해체 후 할당됩니다.   
이 예제에서는 obj에 a 프로퍼티가 없으므로 a는 undefined입니다.   
destructuring에 d라는 프로퍼티가 없으므로 d는 선언조차 되지 않았습니다.   

~~~javascript
const obj = {
  b : 2,
  c : 3,
  d : 4,
}
let a, b, c;
 
// destructuring
{a, b, c} = obj;    // error
 
({a, b, c} = obj);  // ok, desctructed
~~~
선언과 할당이 같은 문에서 실행되지 않을 때는, 반드시 괄호를 사용해야 합니다.   

## (2) 배열 destructuring
배열을 destructuring 할 때는 배열 요소에 대응할 변수 이름을 마음대로 쓸 수 있으며 이들은 배열 순서대로 대응합니다.  
~~~javascript
// 배열 선언
const arr = [1, 2, 3];
 
// destructuring
let [x, y] = arr;
console.log(x); // 1
console.log(y); // 2
~~~
이 예제에서는 x는 배열의 첫 번째 요소 값을, y는 두 번째 요소 값을 할당받습니다.   
그 뒤의 배열 요소는 모두 버려집니다.  
~~~javascript
// 배열 선언
const arr = [1, 2, 3, 4, 5];
 
// destructuring
let [x, y, ...rest] = arr;
console.log(x);     // 1
console.log(y);     // 2
console.log(rest);  // [3, 4, 5]
~~~
spread operator (...)을 사용하면 남은 요소를 새 배열에 할당 할 수 있습니다.   
~~~javascript
let a = 5, b = 10;
[a, b] = [b, a];
console.log(a); // 10
console.log(b); // 5
~~~
destructuring을 사용하면 변수의 값을 서로 바꿀 수 있습니다.   
destructuring을 사용하지 않으면 임시 변수가 반드시 필요한 일입니다.   

## (3) 매개변수 destructuring
[객체 destructuring]을 응용하면, 매개변수도 destructuring 할 수 있습니다.   
객체 desctructuring과 마찬가지로 프로퍼티 이름은 반드시 유효한 식별자여야 하고, 들어오는 객체에 해당 프로퍼티가 없는 변수는 undefined를 할당 받습니다.  
~~~javascript
function getSentence({subject, verb, object}) {
  return `${subject} ${verb} ${object}`;
}
 
const obj = {
  subject : "I",
  verb : "love",
  object : "JavaScript",
}
 
getSentence(obj); // I love JavaScript
~~~
배열도 역시 해체하여 매개변수로 전달 할 수 있습니다.   
~~~javascript
function getSentence([subject, verb, object]) {
  return `${subject} ${verb} ${object}`;
}
 
const arr = ["I", "love", "JavaScript"]
 
getSentence(arr);   // I love JavaScript
~~~
spread operator(...)를 써서 남는 매개변수를 이용할 수도 있습니다.   
~~~javascript
function addPrefix(prefix, ...words) {
  const prefixedWords = [];
  for(let i=0; i<words; i++)  {
    prefixedWords[i] = prefix + words[i];
  }
 
  return prefixedWords;
}
 
addPrefix("pre", "fix", "school");  // ["prefix", "preschool"]
~~~
함수를 선언할 때 spread operator는 반드시 마지막 매개변수여야 합니다.   
spread 변수 뒤에 다른 매개변수가 있으면 자바스크립트는 전달된 값 중 어디까지를 spread 변수에 할당해야 할지 알 수 없어서 에러를 일으킵니다.   

 