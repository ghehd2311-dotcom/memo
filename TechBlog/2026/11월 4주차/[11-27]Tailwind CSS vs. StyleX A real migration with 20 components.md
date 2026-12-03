
    # Tailwind CSS vs. StyleX: A real migration with 20 components

    링크:
    https://blog.logrocket.com/tailwind-css-vs-stylex-a-real-migration-with-20-components/

    ## AI 요약

    ## Tailwind CSS에서 **StyleX**로의 마이그레이션 분석 요약

이 문서는 실제 20개의 **Tailwind CSS** 컴포넌트를 **StyleX**(최신 `sx={}` prop 구문 활용)로 마이그레이션하면서 겪은 경험과 성능, 코드 양, 빌드 시간 등을 비교한 실증적 분석을 다룹니다.

---

## 1. 마이그레이션 주요 결과 비교

두 프레임워크를 실제 컴포넌트에 적용한 결과는 다음과 같습니다.

* **코드 양(LOC)**: **Tailwind**는 1,568줄이었으나, **StyleX**는 3,143줄로 **약 100.5% 증가**했습니다. 명시적인 스타일 객체와 반응형 스타일 작성으로 인해 코드가 늘어났습니다.
* **CSS 번들 크기**: Tailwind(20,379 bytes)와 StyleX(20,561 bytes)가 **거의 동일**했습니다.
* **빌드 시간**: 콜드 빌드 기준 Tailwind(8.0초)와 StyleX(7.4초)로 **의미 있는 차이가 없었습니다**.
* **타입 안전성**: **StyleX**가 압승을 거두었습니다. 컴파일 타임에 타입이 지정된 토큰과 스타일 객체를 통해 잘못된 속성이나 변형(variant) 키를 사전에 잡아냈습니다.

---

## 2. StyleX의 핵심 장점과 특징

* **엄격한 타입 안전성**: `stylex.defineVars()`를 통해 타입이 지정된 디자인 토큰을 제공하여 오타나 잘못된 값을 IDE 및 TypeScript 단계에서 차단합니다.
* **죽은 스타일(Dead Style) 제거**: 컴파일 타임에 사용되지 않는 스타일을 자동으로 제거하여 불필요한 코드를 없앱니다.
* **`sx={}` Prop 지원**: 기존의 번거로운 `stylex.props()` 전개 연산자 대신, 직관적인 `sx={[styles.base, ...}` 구문을 사용하여 React API와 자연스럽게 어우러집니다.

---

## 3. 마이그레이션 중 마주한 주요 기술적 이슈

실제 전환 과정에서 다음과 같은 문제점들과 해결 방법이 있었습니다.

* **토큰 배럴(Barrel) export 불가**: `index.ts`를 통한 일괄 내보내기는 Babel 플러그인의 정적 분석을 방해하므로, 아래와 같이 직접 가져와야 합니다.
  ```typescript
  // 빌드 실패
  import { colors, spacing } from '@/tokens';

  // 정상 작동
  import { colors } from '@/tokens/colors.stylex';
  import { spacing } from '@/tokens/spacing.stylex';
  ```
* **`@keyframes` 처리**: `stylex.create()` 내부에서 원시 `@keyframes` 블록을 직접 사용할 수 없으며, `stylex.keyframes()` API를 별도로 사용해야 합니다.
* **조건부 스타일 배열**: 불리언 값을 직접 배열에 넣으면 타입 에러가 발생하므로 조건부로 배열을 구성해야 합니다.
  ```typescript
  // 올바른 조건부 스타일 배열 처리 예시
  const trStyles = [styles.tr];
  if (isStriped) {
    trStyles.push(styles.trStriped);
  }
  <tr sx={trStyles} />;
  ```

---

## 4. 최종 결론: 어떤 것을 선택해야 할까?

* **Tailwind CSS 추천**: 빠른 프로토타이핑, 마케팅 페이지, 콘텐츠 중심 사이트, 그리고 거대한 퍼블릭 에코시스템(shadcn/ui 등)의 혜택을 누리며 빠르게 개발하고 싶을 때 적합합니다.
* **StyleX 추천**: 대규모 디자인 시스템을 유지보수하며, 타입 안전성, 토큰 일관성, 예측 가능한 스타일 조합이 런타임 속도나 보일러플레이트 코드 감소보다 훨씬 중요할 때 적합합니다.
    