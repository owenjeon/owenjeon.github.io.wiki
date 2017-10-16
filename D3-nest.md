### d3 nest

nest는 데이터를 차트에 활용하기위해 `grouping`하는 함수다. 사용법은 `d3.nest()`라고 입력하면 된다. 

nest를 통해서 어떻게 데이터를가공할지는, method chaining으로 메소드들을 이어 작성한다. 또한 선언적으로 어떻게 가공할지를 먼저 선언한 후, 마지막에 데이터를 연결함으로써 데이터 가공을 완성하게 된다. 

예제 소를 보면...

```javascript
const data = [2,4,6,8,10,8,8,6];
d3.nest()
  .key(d => d) //chaining
  .entries(data); //선언적
//[{key: "2", values: [2]}, {key:"4", values:[4]}, {key:"6", values:[6,6]}]
```
위 예제 소스에서 `key`, `entries` 메소드가 사용되었다. 각각에 대해서 살펴보자.

#### key 
`key`는 주어진 데이터를 어떻게 그룹핑할지를 결정하는 메소드이다. 주어진 배열 데이터를 순회하면서, `key`에 인자로 넘기는 함수의 리턴하는 값을 기준으로 같은요소끼리 그룹핑하게 된다. 그리고 리턴하는 값은 최종 가공된 데이터의 key프로퍼티의 값이 된다.

#### entries
`entries`는 인자로 가공할 데이터를 받는다. 선언형으로 데이터를 받기 때문에 `entries`메소드를 실행하기 전에는 이전에 선언한 메소드들이 실행되지 않는다.

`nest`의 다른 메소드들을 보면서 좀더 깊이 있게 들어가보자. 
```javascript
const data = [
  {name: 'owen', gender: 'male', age: 36},
  {name: 'bbo', gender: 'female', age: 34},
  {name: 'woo', gender: 'male', age: 20},
  {name: 'sung', gender: 'female', age: 22}
];

d3.nest()
  .key(d => Math.floor(d.gender/10))
  .sortKey(d3.ascending)
  .entries(data);

d3.next()
  .key(d => d.gender)
  .key(d => d.age)
  .rollup(v => v.age)
  .entries(data);
```