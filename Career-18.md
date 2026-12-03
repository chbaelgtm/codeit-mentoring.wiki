### JavaScript의 단점에 대해서 설명해주세요.

JavaScript의 단점으로는 싱글 스레드와 동적 타입으로 인한 런타임 오류입니다. 자바스크립트는 싱글 스레드 기반 언어이기 때문에 하나의 작업만 수행이 가능합니다. 그래서 비용이 많이 드는 작업을 수행하면 자바스크립트 애플리케이션이 작업 만큼 블록킹 될 수 있습니다. 그리고 동적 타입은 자바스크립트를 굉장히 유연하고 자유로운 언어라는 특징을 주지만 이러한 특징 때문에 타입으로 인한 런타임 오류가 발견될 수 있다는 단점이 있습니다. 최근에는 이러한 단점을 보완하기 위해 타입 스크립트를 사용하고 권장되는 것으로 알고 있습니다.  

- keywords: Dynamic Typing, Weak Typing, Type Coercion, Runtime Error, Single Thread, CPU-bound, TypeScript
- 꼬리: 

1. TypeScript를 사용하면 JavaScript의 단점을 모두 해결할 수 있나요?
2. JavaScript에서 CPU 집약적인 작업을 처리할 때 어떤 문제가 발생할 수 있나요? 이를 어떻게 해결할 수 있을까요?
3. JavaScript의 암묵적 타입 변환으로 어떤 문제가 발생할 수 있나요?

---

### JavaScript의 일급 객체(First-class object)에 대해서 설명해주세요.

JavaScript의 일급 객체란 다른 데이터(숫자, 문자열 등)와 마찬가지로 제한 없이 자유롭게 다룰 수 있는 대상을 의미하며 자바스크립트에서는 함수가 일급 객체로 취급이 됩니다. 일급 객체는 변수에 할당이 가능해야하며, 인자로 전달이 가능하고, 반환값으로 사용이 가능합니다. 이러한 매커니즘 때문에 자바스크립트에서 함수를 변수에 할당한 형태인 함수 표현식 및 콜백 함수, 클로저에서 흔히 사용이 됩니다. 그리고 함수를 강조할 때는 일급 함수(First-class function)라고 표현하기도 합니다. 

- keywords: First-class Function, Higher-order Function, Callback, Closure, Function Composition
- 꼬리: 

1. React에서는 함수가 일급 객체라는 특성을 어떻게 활용하고 있나요?

---

### JavaScript 프로토 타입이란 무엇인가요?

JavaScript는 Prototype 기반 언어라고 불리며, 여기서 말하는 프로토 타입은 크게 프로토 타입 객체(prototype object)와 프로토 타입 링크(prototype link)를 의미합니다. 프로토 타입 객체는 부모 객체를 나타냅니다. 모든 객체는 자신의 부모 역할을 하는 프로토 타입 객체와 연결되어 있으며 이를 통해 프로토 타입 객체에 정의된 속성을 사용할 수 있습니다.   
객체 리터럴을 통해 생성한 객체는 프로토 타입 객체로 Object.prototype과 연결이 되어 있습니다. 정확히는 Object() 생성자 함수의 prototype 속성을 가리키게 됩니다. 그리고 이를 탐색 가능하게 해주는게 프로토 타입 링크입니다. 숨겨진 속성으로 `[[Prototype]]`을 지니고 있고 이를 통해 연결된 프로토 타입 객체를 탐색합니다. 이를 프로토 타입 체이닝이라고 부릅니다. 그리고 프로토 타입 객체도 객체이므로 동적으로 변경이 가능하며 이를 통해 기능을 확장할 수도 있습니다. 

(모든 프로토 타입 체이닝의 종착점은 Object.prototype -> null)

- keywords: Prototype-based Inheritance, Prototype Chain, `[[Prototype]]`, prototype, Property Lookup, Class
- 꼬리: 

1. 객체에 존재하지 않는 프로퍼티에 접근하면 JavaScript는 어떻게 탐색하나요?
2. 생성자 함수의 prototype 프로퍼티와 객체의 `[[Prototype]]`은 어떤 차이가 있나요?
3. 모든 객체는 반드시 Object.prototype을 상속받나요?
4. 객체 자신과 프로토타입 객체에 동일한 이름의 프로퍼티가 존재하면 어떻게 되나요?

---

### TypeScript any 와 unknown의 차이는 무엇인가요?

타입 스크립트에서 any 와 unknown은 타입 종류이며 타입 어노테이션(Type Annotation)을 통해 명시가 가능합니다. 이 둘에 차이는 any 라고 명시하면 타입스크립트 컴파일러가  타입 추론을 하지않고 컴파일 단계에서 어떤 값을 할당하더라도 에러를 발생시키지 않습니다. unknown은 타입 추론이 어려운 경우 사용할 수 있는 타입이며 이후 해당 값을 사용할 때는 강제적으로 반드시 타입을 명시해야합니다. 보통 이러한 과정을 타입 좁히기(Type Narrowing) 패턴이라고 합니다.   
any 는 되도록이면 사용을 지양해야 하지만 점진적으로 마이그레이션 및 타입 스크립트를 지원하지 않는 서드파티 라이브러리에서 사용하는 편이 좋으며, unknown은 어떤 타입에 데이터가 들어오는지 모르는 경우에 사용 합니다.

- keywords: Type Safety, Type Checking, Type Narrowing, Type Guard, Runtime Validation
- 꼬리: 

1. 타입 단언(Type Assertion)과 타입 좁히기(Type Narrowing)의 차이는 무엇인가요?
2. 외부 API의 응답 데이터에 any와 unknown 중 어떤 타입을 사용하시겠습니까?
3. TypeScript에서 타입을 정의하면 런타임에서도 해당 타입이 보장되나요?

---

### 프레임워크란 무엇이고, 프레임워크 선택이 애플리케이션 개발or설계에 미치는 영향에 대해서 설명해주세요.

- keywords: 
- 꼬리: 
