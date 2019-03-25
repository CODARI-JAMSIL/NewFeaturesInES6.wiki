모듈이란 애플리케이션을 구성하는 개별적 요소로서 재사용 가능한 코드 조각을 말합니다.   
모듈은 **세부 사항을 캡슐화하고 공개가 필요한 API만 외부에 노출**합니다.   

ES6에서 모듈은 단 두개의 키워드 'export'와 'import'를 제공합니다.   

## (1) export
모듈은 독립적인 파일 스코프를 갖기 때문에 모듈 안에 선언한 모든 것들은 기본적으로 해당 모듈 내부에서만 참조할 수 있습니다.   
만약 **모듈 안에 선언한 항목을 외부에 공개하여 다른 모듈들이 사용할 수 있게 하고 싶다면 export**해야 합니다.   
선언된 변수, 함수, 클래스 모두 export할 수 있습니다.   

~~~javascript
// lib.js
// 변수의 공개
export const pi = Math.PI;
 
// 함수의 공개
export function square(x) {
  return x * x;
}
 
// 클래스의 공개
export class Person {
  constructor(name) {
    this.name = name;
  }
}
~~~
선언문 앞에 매번 export 키워드를 붙이는 것이 싫다면 export 대상을 모아 하나의 객체로 구성하여 한번에 export할 수도 있습니다.
~~~javascript
// lib.js
const pi = Math.PI;
 
function square(x) {
  return x * x;
}
 
class Person {
  constructor(name) {
    this.name = name;
  }
}
 
// 변수, 함수 클래스를 하나의 객체로 구성하여 공개
export { pi, square, Person };
~~~
모듈에서 하나만을 export할 때는 default 키워드를 사용할 수 있습니다. 다만, default를 사용하는 경우, var, let, const는 사용할 수 없습니다.
~~~javascript
function (x) {
  return x * x;
}
 
export default;
~~~
위 코드를 아래와 같이 축약 표현할 수 있습니다.
~~~javascript
// lib.js
export default function (x) {
  return x * x;
}
~~~

## (2) import
**export한 모듈을 로드하려면 export한 이름으로 import해야 합니다.**
~~~javascript
// main.js
// 같은 폴더 내의 lib.js 모듈을 로드. 확장자 js는 생략 가능.
import { pi, square, Person } from './lib';
 
console.log(pi);                // 3.141592653589793
console.log(square(10));        // 100
console.log(new Person('Lee')); // Person { name: 'Lee' }
~~~
각각의 이름을 지정하지 않고 하나의 이름으로 한꺼번에 import할 수도 있습니다. 이때 import되는 항목은 as 뒤에 지정한 이름의 변수에 할당됩니다.
~~~javascript
// main.js
// lib라는 이름으로 임포트
import * as lib from './lib';
 
console.log(lib.pi);                // 3.141592653589793
console.log(lib.square(10));        // 100
console.log(new lib.Person('Lee')); // Person { name: 'Lee' }
~~~
이름을 변경하여 import할 수도 있습니다.
~~~javascript
// main.js
import { pi as PI, square as sq, Person as P } from './lib';
 
console.log(PI);            // 3.141592653589793
console.log(sq(2));         // 4
console.log(new P('Kim'));  // Person { name: 'Kim' }
~~~
default 키워드와 함께 export한 모듈은 {} 없이 임의의 이름으로 import 합니다.
~~~javascript
// main.js
import square from './lib';
 
console.log(square(3)); // 9
~~~
