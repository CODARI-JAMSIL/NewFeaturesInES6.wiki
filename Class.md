## (1) 클래스와 인스턴스 생성
ES6 이전에 자바스크립트에서 클래스를 만드는 건 직관적이지도 않고 무척 번거로운 일이었습니다.   
ES6에서는 클래스를 만드는 간편한 새 문법을 도입했습니다.   
~~~javascript
class Car {
  constructor() {
  }
}
 
const car = new Car();
 
car instanceof Car;     // true
car instanceof Array;   // false
~~~

## (2) 클래스는 함수다
ES6에서 class 키워드를 도입하기 전까지, 클래스를 만든다는 것은 곧 클래스 생성자로 사용 할 함수를 만든다는 의미였습니다.   
class 문법이 훨씬 더 직관적이고 단순하긴 하지만, 사실 class는 단축 문법일 뿐이며 자바스크립트의 클래스 자체가 바뀐 것은 아닙니다.   
~~~javascript
class Es6Car{};
function Ex5car() {};
 
typeof Es6Car;  // function
typeof Es5Car;  // function
~~~

## (3) static 메서드 / instant 메서드
~~~javascript
class Car {
  constructor(make, model) {
    this.make = make;
    this.model = model;
  }
 
  static isSame(car1, car2) {
    return car1.make==car2.make && car1.model==car2.model;
  }
 
  getMake() {
    return this.make;
  }
}
 
const car1 = new Car("Tesla", "S");
const car2 = new Car("BMW", "5");
 
Car.isSame(car1, car2);
car1.getMake();
car2.getMake();
~~~
## (4) 상속
~~~javascript
class Vehicle {
  constructor() {
    this.passengers = [];
    console.log("Vehicle created");
  }
 
  addPassenger(p) {
    this.passengers.push(p);
  }
}
 
class Car extends Vehicle {
  constructor(){
    super();
    console.log("Car created");
  }
 
  deployAirbags() {
    console.log("BWOOSH!")
  }
}
 
 
const v = new Vehicle();  // Vehicle created
v.addPassenger("Frank");
v.addPassenger("Judy");
v.passengers;             // ["Frank", "Judy"]
 
const c = new Car();  // Vehicle created // Car created
c.addPassenger("Alice");
c.addPassenger("James");
c.passengers;     // ["Alice", "James"]
 
v.deployAirbags();  // v.deployAirbags is not a function
c.deployAirbags();  // BWOOSH!
~~~