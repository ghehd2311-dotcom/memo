
    # Delightful React File/Directory Structure

    링크:
    https://www.joshwcomeau.com/react/file-structure/

    ## AI 요약

    ## React 프로젝트 파일 및 디렉토리 구조화 전략 요약

이 글은 **React** 애플리케이션에서 파일과 디렉토리를 구조화하는 실용적이고 검증된 방식을 소개합니다. 저자가 수년간의 경험을 통해 정립한 핵심 원칙과 구조는 다음과 같습니다.

### 1. 주요 최적화 우선순위 (Priorities)
- **간편한 임포트**: 컴포넌트나 유틸리티를 불러올 때 경로를 단순하게 유지합니다.
- **IDE 깔끔함 유지**: 수많은 `index` 파일로 인해 편집기 탭이 복잡해지는 것을 방지합니다.
- **기능(Feature)보다는 역할(Function)별 조직화**: 기능별 분류 대신 `components`, `hooks`, `helpers` 등 역할에 따라 디렉토리를 나눕니다.

---

### 2. 디렉토리 구조 구현 방식 (Implementation)

복잡한 컴포넌트(예: `FileViewer`)는 관련 하위 파일들을 하나의 폴더 안에 응집시켜 관리합니다.

```text
src/
└── components/
    └── FileViewer/
        ├── Directory.tsx
        ├── File.tsx
        ├── FileContent.tsx
        ├── FileViewer.helpers.ts
        ├── FileViewer.types.ts
        ├── FileViewer.tsx
        ├── index.ts
        └── Sidebar.tsx
```

#### **배럴 파일(Barrel File) 활용**
각 컴포넌트 폴더 내부에 위치한 **`index.ts`** 파일은 리다이렉트 역할을 수행합니다.
```typescript
export * from './FileViewer';
export { default } from './FileViewer';
```
이를 통해 긴 경로 대신 아래와 같이 깔끔한 임포트가 가능합니다.
```typescript
import FileViewer from '../FileViewer';
```

---

### 3. 기타 핵심 디렉토리 및 개념

- **`src/hooks/`**: 여러 컴포넌트에서 공통으로 재사용되는 범용 **커스텀 훅**을 모아둡니다.
- **`src/helpers/`**: 특정 프로젝트나 도메인에 종속된 **헬퍼 함수**를 관리합니다 (예: 블로그 카테고리 정렬).
- **`src/utils.ts`**: 프로젝트 전반에서 쓰이는 순수하고 추상적인 **유틸리티 함수**를 모아두며, 새로운 프로젝트마다 복사해서 재사용합니다.
  ```typescript
  export function sampleOne<T>(arr: readonly T[]): T {
    return arr[Math.floor(Math.random() * arr.length)];
  }
  ```
- **`src/constants.ts`**: 스타일 관련 값(색상, 폰트 크기 등)이나 앱 전역 상수 데이터를 저장합니다.

---

### 4. 트레이드오프 (Trade-offs)

#### **① 배럴 파일의 성능 영향**
- 번들러가 추가 작업을 해야 한다는 이론적 단점이 있으나, 실제 애플리케이션 규모(전체 모듈의 1% 미만)에서는 성능 저하 거의 없음.

#### **② 보일러플레이트 코드 증가**
- 컴포넌트 생성 시 디렉토리, `.tsx`, `index.ts`를 일일이 만드는 번거로움이 있음.
- 저자는 이를 해결하기 위해 터미널 명령어(예: `nc Widget`)로 자동 생성해 주는 **`new-component`** NPM 패키지를 활용함.

#### **③ 기능(Feature)별 구조와의 비교**
- 기능별 구조는 시간이 지날수록 경계가 모호해지고 유지보수가 어려워지는 반면, **함수(Function)별 구조**는 IDE의 파일 검색 기능(`VS Code` 등)과 결합할 때 규모가 커져도 직관적이고 관리가 용이함.

---

### 5. 번들 별칭 (Bundle Aliases)
Webpack 등의 번들러에서 제공하는 **앨리어스(Aliases)** 기능을 활용해 상대 경로(`../../`)를 절대 경로(`@/`)로 변환합니다.
```typescript
// 변경 전
import { sortCategories } from '../../helpers/category.helpers';

// 변경 후 (@/helpers 앨리어스 적용)
import { sortCategories } from '@/helpers/category.helpers';
```
이를 통해 파일을 이동하더라도 **임포트 경로를 수정할 필요가 없어집니다.**
    