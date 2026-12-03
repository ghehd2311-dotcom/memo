
    # Clever Code Considered Harmful

    링크:
    https://www.joshwcomeau.com/career/clever-code-considered-harmful/

    ## AI 요약

    ## 프로덕션 코드에서 **가독성**과 **단순함**의 중요성

제공된 데이터는 프로그래밍에서 **재미를 위한 코드(Recreational code)**와 **실제 프로덕션 코드(Production code)**의 차이점을 다루며, 실무 코드에서는 지나치게 복잡한 기교보다 **가독성**과 **단순함**이 왜 중요한지 설명합니다.

---

### 1. 취미용 코드 vs 프로덕션 코드
* **프로젝트 오일러(Project Euler)** 같은 수학적 도전 과제에서는 짧고 기괴할 정도로 영리한 코드를 작성하는 희열이 있습니다.
* 하지만 이러한 코드는 일회성 **재미를 위한 코드(disposable recreational code)**일 뿐이며, 여럿이 함께 유지보수해야 하는 **실무 환경과는 전혀 다릅니다.**

### 2. 인턴 테스트와 가독성의 가치
실무에서 좋은 코드는 **주니어 개발자도 쉽게 이해할 수 있는 단순한 코드**입니다. 지나치게 추상화되거나 함수형 기법이 들어간 코드는 작성자에게는 멋져 보일지 몰라도, 팀원들에게는 높은 **가독성 비용**을 치르게 합니다.

**[예시: 복잡한 함수 vs 단순한 함수]**
```javascript
// 지나치게 복잡한 함수형 방식 (가독성이 낮음)
const extractDataFromResponse = (response) => {
  const [Component, props] = response;
  const resultsEntries = Object.entries({ Component, props });
  const assignIfValueTruthy = (o, [k, v]) => (v ? { ...o, [k]: v } : o);
  return resultsEntries.reduce(assignIfValueTruthy, {});
}

// 단순하고 명확한 방식 (가독성이 높음)
const extractDataFromResponse = (response) => {
  const [Component, props] = response;
  const output = {};
  if (Component) { output.Component = Component; }
  if (props) { output.props = props; }
  return output;
}
```

### 3. 버그와 코드 길이의 진실
* 흔히 "코드가 짧을수록 버그가 숨을 곳이 없다"고 말하지만, 실제 치명적인 버그는 글자 수 때문이 아니라 **지나친 복잡성과 추상화** 때문에 발생합니다.
* 코드를 이해하기 위한 멘탈 모델이 복잡해질수록 디버깅은 훨씬 어려워집니다.

### 4. 추상화의 비용과 불가피한 복잡성
* 모든 추상화를 없앨 수는 없지만, 추상화를 도입할 때는 **주니어 팀원들에게 얼마나 복잡성을 더하는지** 그 비용과 이익을 저울질해야 합니다.
* 현실 세계의 복잡성 때문에 코드가 불가피하게 복잡해진다면, 복잡한 로직을 특정 코어에 **격리(Sequester)**시키고 대다수의 애플리케이션 영역은 단순하게 유지해야 합니다. 
* 인기 있는 오픈소스 라이브러리인 **lodash** 역시 핵심 저자들은 기교 부리기보다 기본적이고 단순한 구조를 유지하여 누구나 기여할 수 있도록 설계되었습니다.

### 5. 결론: 진짜 실력은 단순함에 있다
개발자들은 흔히 **임포스터 신드롬(가면 증후군)** 때문에 자신이 똑똑하다는 것을 증명하려 복잡하고 해독하기 어려운 코드를 짜기 쉽습니다. 
하지만 진정한 고내는 복잡한 문제를 **가장 단순한 코드**로 해결하는 사람입니다.
    