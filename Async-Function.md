JavaScript는 비동기적으로 동작합니다.   
즉, 특정 코드의 연산이 끝날 때까지 코드의 실행을 멈추지 기다리는 것이 아니라, 다음 코드를 먼저 실행해 버립니다.   
이러한 비동기 처리는 그 결과가 언제 반환될지 알수 없기 때문에 동기식으로 처리하는 기법들이 사용되어야 합니다.   

다음과 같은 경우에 동기식으로 처리하는 기법들이 필요합니다.   

* ajax 호출을 비롯한 네트워크 요청   
* 파일을 읽고 쓰는 파일시스템 작업   
* 의도적으로 시간을 지연시키는 경우(알람 등)   
* 사용자 입력을 기다리는 경우   
 

이 예제에서는 A,B,C가 random 시간만큼의 간격을 두고 순차적으로 출력되기를 기대합니다.   
~~~javascript
function printString(string){
   setTimeout(
     () => {
       console.log(string)
     },
     Math.floor(Math.random() * 100) + 1
   )
 }
 
 function printAll(){
  printString("A")
  printString("B")
  printString("C")
}
printAll()
~~~
그러나, 결과는 그렇지 않습니다.   
A,B,C가 순서대로 출력될 때도 있고, 그렇지 않을 때도 있습니다.   
Javascript가 비동기적으로 동작하기 때문입니다.   

이렇게 비동기적으로 동작하는 Javascript를 동기적으로 동작하게 하는 방법 중 callback, promise, async/await를 사용합니다.   

## (1) callback (ES5)   
callback은 javascript에서 가장 오래된 비동기적 메커니즘입니다.   
callback은 함수의 파라미터로 함수를 전달하는 것입니다.   
위의 예제를 callback을 사용하여 동기적으로 동작하는 코드를 만들어 보면 아래와 같습니다.   
~~~javascript
function printString(string, callback){
  setTimeout(
    () => {
      console.log(string)
      callback()
    },
    Math.floor(Math.random() * 100) + 1
  )
}
 
function printAll(){
  printString("A", () => {    // "A", callback()함수 호출
    printString("B", () => {  // "B", callback()함수 호출
      printString("C", () => {})  // "C", callback()함수 호출
    })
  })
}
printAll(); // "A", "B", "C" 가 순차적으로 출력된다
~~~
예제를 살펴보면 printString 함수의 파라미터로 callback함수를 전달하고 있습니다.   
printAll() 함수에서는 먼저 printString("A", ()=>{...})를 호출합니다.   
그러면 printString(string, callback) 함수는 random 시간만큼 기다린 후 "A"를 콘솔에 출력하고, 입력받은 callback함수를 호출합니다.   
여기에서 입력받은 callback함수는 ()=>{printString("B", ()=>{...})} 이므로 다시 random시간만큼 기다린후 "B"를 콘솔에 출력하고, 입력받은 callback함수를 호출합니다.   
이 과정을 반복하면서 자연스럽게 동기적으로 움직이는 코드가 만들어지게 됩니다.   

callback을 이용하여 동기적으로 움직이는 코드를 만들수 있긴 하지만,   
한꺼번에 여러개의 callback을 사용하게 되면 굉장히 복잡한 코드가 만들어집니다.   
이런 복잡한 코드를 callback hell 이라고 합니다.   
그래서 ES6에서는 Promise를 사용하여 동기적으로 움직이는 코드를 만들 수 있습니다.   

## (2) Promise (ES6)
ES6에서는 Promise를 사용하여 좀 더 가독성있는 동기적으로 움직이는 코드를 만들 수 있습니다.   

### Promise 구문
~~~javascript
new Promise( /* executor */ function(resolve, reject) { ... } );
~~~
### executer   
resolve 및 reject 인수와 함께 전달되는 함수입니다.    
executor 함수는 Promise 구현에 의해 즉시 실행되고 resolve 및 reject 함수를 전달합니다    
(Executor는 Promise 생성자가 생성 된 객체를 반환하기 전에 호출됩니다).    
resolve 및 reject 기능은 호출 될 때 마다 promise를 해결(resolve)하거나 거부(reject)합니다.   
Executor는 보통 몇몇 비동기(asynchronous) 작업을 시작한 다음 이것이 완료되었을 때 resolve 함수를 호출하여 promise를 해결하거나 오류가 발생하면 거부(reject)합니다.  
executor 함수에서 오류가 발생하면 promise는 거부(rejected)됩니다.  
### Promise 3가지 state   
Promise는 new Promise()로 인스턴스가 생성되고 종료될때까지 3가지 상태를 가집니다.   
~~~
 Pending(대기) : 비동기 처리 로직이 아직 완료되지 않은 상태   

 Fulfilled(이행) : 비동기 처리가 완료되어 프로미스가 결과 값을 반환해준 상태    

 Rejected(실패) : 비동기 처리가 실패하거나 오류가 발생한 상태    
~~~
  * Pending
~~~javascript
new Promise(function (resolve, reject) {
     // ...
});
~~~
new Promise()로 인스턴스를 생성하면 Promise는 Pending(대기) 상태가 됩니다.   
new Promise()를 호출할 때 콜백함수의 인자로 resolve 함수와 reject 함수를 전달합니다.   
  * Fulfilled
~~~javascript
function getData() {
  return new Promise(function (resolve, reject) {
    var data = 100;
    resolve(data);
  });
}
 
// resolve()의 결과 값 data를 resolvedData로 받음
getData().then(function (resolvedData) {
  console.log(resolvedData); // 100
});
~~~
여기서 콜백 함수의 인자 resolve를 위와 같이 실행하면 Fulfilled(이행) 상태가 됩니다.   
그리고 이행 상태가 되면 then()을 이용하여 처리 결과 값을 받을 수 있습니다.   
  * Rejected
~~~javascript
function getData() {
  return new Promise(function (resolve, reject) {
    reject(new Error("Request is failed"));
  });
}
 
// reject()의 결과 값 Error를 err에 받음
getData().then().catch(function (err) {
  console.log(err); // Error: Request is failed
});
~~~
new Promise()로 프로미스 객체를 생성하면 콜백 함수 인자로 resolve와 reject를 사용할 수 있다고 했습니다.    
여기서 reject 인자로 reject() 메서드를 실행하면 Rejected(실패) 상태가 됩니다.   
그리고, 실패 상태가 되면 실패한 이유(실패 처리의 결과 값)를 catch()로 받을 수 있습니다.   

### callback 예제를 Promise로 변경하면 다음과 같습니다.
~~~javascript
function printString(string){
  return new Promise((resolve, reject) => {
    setTimeout(
      () => {
       console.log(string)
       resolve()
      },
     Math.floor(Math.random() * 100) + 1
    )
  })
}
 
//
function printAll(){
  printString("A")
  .then(() => {
    return printString("B")
  })
  .then(() => {
    return printString("C")
  })
}
printAll()
 
// or
function printAll(){
  printString("A")
  .then(() => printString("B"))
  .then(() => printString("C"))
}
printAll()
~~~
callback함수로 처리하던 구조에서 new Promise, resolve(), then()과 같이 Promise API를 사용하는 방식으로 바뀌었습니다.

## (3) async/await (ES8)
ES8에서는 async/await를 사용하여 훨씬 간결한 코드를 만들고, 가독성을 높였습니다.
~~~javascript
function printString(string){
  setTimeout(
    () => {
      console.log(string)
    },
    Math.floor(Math.random() * 100) + 1
  )
}
 
async function printAll(){
  await printString("A")
  await printString("B")
  await printString("C")
}
printAll()
~~~

## (4) 비동기 vs Callback vs Promise vs Async/await 코드 비교
* 비동기
~~~javascript
function printString(string){
   setTimeout(
     () => {
       console.log(string)
     },
     Math.floor(Math.random() * 100) + 1
   )
 }
 
 function printAll(){
  printString("A")
  printString("B")
  printString("C")
}
printAll()
~~~
* Callback
~~~javascript
function printString(string, callback){
  setTimeout(
    () => {
      console.log(string)
      callback()
    },
    Math.floor(Math.random() * 100) + 1
  )
}
 
function printAll(){
  printString("A", () => {
    printString("B", () => {
      printString("C", () => {})
    })
  })
}
printAll();
~~~
* Promise
~~~javascript
function printString(string){
  return new Promise((resolve, reject) => {
    setTimeout(
      () => {
       console.log(string)
       resolve()
      },
     Math.floor(Math.random() * 100) + 1
    )
  })
}
 
//
function printAll(){
  printString("A")
  .then(() => {
    return printString("B")
  })
  .then(() => {
    return printString("C")
  })
}
printAll()
 
// or
function printAll(){
  printString("A")
  .then(() => printString("B"))
  .then(() => printString("C"))
}
printAll()
~~~
* Async/await
~~~javascript

function printString(string){
  setTimeout(
    () => {
      console.log(string)
    },
    Math.floor(Math.random() * 100) + 1
  )
}
 
async function printAll(){
  await printString("A")
  await printString("B")
  await printString("C")
}
printAll()
~~~
