spread operator는 자바스크립트의 **iterable 객체를 개별값으로 나누어 주며, "..."으로 표기합니다.**   

## (1) Array Spreading
기존의 배열이 있고, 이 기존의 배열이 새로운 배열의 일부가 되는 배열을 만들고 싶은 경우,   
push, slice, concat등의 구문을 사용하는 대신 spread operator를 사용하면 코드가 훨씬 간결해 집니다.   
~~~javascript
// ES5
var params = [ "hello", true, 7 ];
var other = [ 1, 2 ].concat(params);                        // [ 1, 2, "hello", true, 7 ]
// or
var other = [ 1, 2, params[0], params[1], params[2]]
 
 
// ES6
var params = [ "hello", true, 7 ]
var other = [ 1, 2, ...params ]                             // [ 1, 2, "hello", true, 7 ]
~~~
params라는 array의 배열값들을 개별값으로 나누어 새로운 배열의 값으로 넣어줍니다.   

## (2) Object Spreading
~~~javascript
// ES5
const obj1 = {one : 1, two:2};
const obj2 = {three: 3, four:4};
 
const combined =  {
  one : obj1.one,
  two : obj1.two,
  three : obj2.three,
  four : obj2.four
}
 
 
// ES6
const combined = {
  ...obj1,
  ...obj2,
}
~~~
iterable 객체인 obj1과 obj2의 값들을 개별값으로 나누어 새로운 object의 값으로 넣어줍니다.   

## (3) String Spreading
~~~javascript
// ES5
var str = "foo";
var chars = str.split("");  // [ "f", "o", "o" ]
 
// ES6
var str = "foo"
var chars = [ ...str ];     // [ "f", "o", "o" ]
~~~

## (4) Function Spreading
~~~javascript
const value = [10,20,30];
function abc( a, b, c)  {
  console.log(a,b,c);
};
 
abc(...value);  // 10 20 30
~~~
함수 호출 시 배열을 매개변수에 나누에 할당해 줍니다.