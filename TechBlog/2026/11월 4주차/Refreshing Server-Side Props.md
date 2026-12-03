
    # Refreshing Server-Side Props

    링크:
    https://www.joshwcomeau.com/nextjs/refreshing-server-side-props/

    ## AI 요약

    # Next.js에서 `getServerSideProps` 데이터 새로고침(Refetch)하기

Next.js 애플리케이션에서 서버 사이드 렌더링(SSR)을 사용할 때, 데이터가 변경된 후 전체 페이지를 새로고침(Hard Refresh)하지 않고 **데이터를 다시 불러오는 방법**에 대한 요약입니다.

## 1. 문제 상황
- 관리자 페이지 등에서 `getServerSideProps`를 통해 데이터베이스 데이터를 초기 렌더링 시 주입받습니다.
- 사용자의 이름을 수정하거나 구매 정보를 업데이트해도, 페이지가 이미 렌더링된 후의 **props는 불변(immutable)**이기 때문에 화면에 즉시 반영되지 않습니다.
- Next.js에는 기본적으로 `refetchProps` 같은 메서드가 제공되지 않습니다.

## 2. 해결 방법 (`router.replace` 활용)
Next.js의 클라이언트 측 내비게이션 동작을 활용하여 현재 경로로 클라이언트 측 리다이렉트를 발생시키면 데이터를 JSON 형태로 다시 불러올 수 있습니다.

```javascript
import { useRouter } from 'next/router';

function SomePage(props) {
  const router = useRouter();

  // 데이터를 새로고침하는 함수
  const refreshData = () => {
    router.replace(router.asPath);
  }
}

export async function getServerSideProps(context) {
  // 데이터베이스 로직
}
```

- **`router.asPath`**: 현재 경로를 나타내며, 동일한 경로로 클라이언트 측 전환을 유발해 데이터를 다시 가져옵니다.
- **`router.replace`**: 히스토리 스택에 새 항목을 추가하지 않아 브라우저의 '뒤로 가기' 버튼이 의도대로 동작합니다.

## 3. 로딩 상태(Loading State) 추가하기
네트워크 지연이 발생할 때 사용자에게 피드백을 주기 위해 **로딩 상태**를 추가할 수 있습니다.

```javascript
function SomePage({ theData }) {
  const [isRefreshing, setIsRefreshing] = React.useState(false);
  const router = useRouter();

  const refreshData = () => {
    router.replace(router.asPath);
    setIsRefreshing(true);
  };

  React.useEffect(() => {
    setIsRefreshing(false);
  }, [theData]);
}
```
- 요청 시 `isRefreshing`을 `true`로 설정하고, 새로운 데이터(`theData`)가 전달되어 컴포넌트가 리렌더링될 때 `useEffect`를 통해 `false`로 변경합니다.

## 4. 데이터 변환 및 낙관적 업데이트 (Mutating Data)
서버 확인 전에 UI를 먼저 업데이트하거나 데이터를 변환하고 싶다면, props를 **React State**로 옮겨 담아 관리할 수 있습니다.

```javascript
function SomePage({ initialData }) {
  const [theData, setTheData] = React.useState(initialData);
  
  // setTheData를 사용하여 언제든 데이터 변환 가능
}
```
- 단일 진입점(Single Source of Truth)이 유지되는 한 안티패턴이 아니며, props 이름에 `initial`(예: `initialUsers`)을 붙여 초기값임을 명시하는 것이 좋습니다.

## 5. 대안 (Alternatives)
- **SWR 라이브러리 활용**: 복잡한 데이터 페칭/뮤테이션 요구사항이 있거나 별도의 API 라우트가 있는 경우 SWR을 사용하는 것이 적합할 수 있습니다.
- 하지만 단순한 새로고침 목적에는 라우터 기반의 트릭(`router.replace`)이 과도한 엔지니어링을 피할 수 있는 가볍고 훌륭한 해결책입니다.
    