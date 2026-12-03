
    # Copy To Clipboard In JavaScript and React

    링크:
    https://codefrontend.com/copy-to-clipboard-in-js/

    ## AI 요약

    ## 자바스크립트와 React를 활용한 클립보드 복사 기능 구현 요약

이 문서는 **JavaScript**와 **React** 환경에서 **Clipboard API**를 사용하여 텍스트를 클립보드에 복사하는 방법을 설명합니다.

---

### 1. 자바스크립트 Clipboard API 개요

현대 브라우저에서 텍스트를 클립보드에 복사하려면 **`Clipboard API`**를 사용하는 것이 가장 간단하고 표준적인 방법입니다.

* **`navigator.clipboard.writeText()`** 함수를 사용하여 텍스트를 복사할 수 있으며, 이 함수는 **Promise**를 반환합니다.
  * **Resolved (성공)**: 텍스트가 성공적으로 복사됨
  * **Rejected (실패)**: 사용자가 `"clipboard-write"` 권한을 허용하지 않은 경우

```javascript
navigator.clipboard.writeText("복사할 텍스트")
  .then(() => {
    console.log("성공적으로 복사되었습니다.");
  })
  .catch((err) => {
    console.error("복사 실패:", err);
  });
```

---

### 2. React에서 Custom Hook으로 구현하기

React에서는 위 자바스크립트 코드를 활용해 **커스텀 훅(Custom Hook)**인 **`useCopyToClipboard`**를 만들어 사용하면 매우 유용합니다.

* 이 훅은 복사 함수와 복사 결과를 담은 상태(`copyResult`)를 반환합니다.
  * `null`: 최근에 복사된 적 없음
  * `"success"`: 복사 성공
  * `"error"`: 복사 실패 (에러 메시지 포함)

사용자 인터페이스(UI)에서 복사 성공 여부에 대한 피드백이 내장되어 있지 않기 때문에, `copyResult` 값을 확인하여 직접 피드백을 제공하는 것이 좋습니다.

---

### 3. React 클립보드 복사 버튼 컴포넌트

`text` 프로퍼티(prop)를 받아 클립보드 복사를 수행하고, UI에 피드백 메시지를 보여주는 **`CopyToClipboard`** 버튼 컴포넌트를 생성할 수 있습니다.

* 알림 메시지 표출을 위해 **`react-hot-toast`** 라이브러리(또는 브라우저 기본 `alert` 함수)를 활용할 수 있습니다.
* `react-hot-toast`를 사용할 경우 화면에 **`Toaster`** 컴포넌트를 함께 추가해야 합니다.

```jsx
import toast, { Toaster } from 'react-hot-toast';

function CopyButton({ text }) {
  const handleCopy = async () => {
    try {
      await navigator.clipboard.writeText(text);
      toast.success('클립보드에 복사되었습니다!');
    } catch (error) {
      toast.error('복사에 실패했습니다.');
    }
  };

  return (
    <>
      <button onClick={handleCopy}>텍스트 복사</button>
      <Toaster />
    </>
  );
}
```

---

### 4. 결론

* **모던 브라우저**: **`Clipboard API`**(`navigator.clipboard.writeText`)를 사용하는 것이 가장 간단하고 지원율이 좋습니다.
* **구형 브라우저 지원**: 구형 브라우저까지 지원해야 하는 경우, `navigator.clipboard` 객체가 없을 때 `execCommand`로 폴백(fallback)을 제공하는 **`copy-to-clipboard` npm 패키지**를 사용할 수 있습니다.
    