
    # Hands-Free Coding

    링크:
    https://www.joshwcomeau.com/blog/hands-free-coding/

    ## AI 요약

    ## 개요

소프트웨어 개발자인 저자는 양팔에 **주관증후군(Cubital Tunnel Syndrome)**이 발생하여 마우스나 키보드를 사용할 수 없게 되었습니다. 다양한 치료 시도가 실패한 후, 마이크와 **시선 추적기(Eye-tracker)**를 활용하여 팔을 전혀 쓰지 않고도 생산성을 유지할 수 있는 작업 환경을 구축했습니다.

---

## 주요 작업 환경 및 도구

### 1. Talon Voice를 이용한 코딩
코딩은 일반적인 받아쓰기 소프트웨어만으로는 다루기 어려운 복잡한 구문과 기호를 포함합니다. 이를 해결하기 위해 개발자 전용 도구인 **Talon Voice**를 사용합니다.

* **알파벳 및 단축키:** 소리 내기 쉬운 단발음 매핑(예: 'drum'을 말하면 문자 'd' 입력)을 사용하며, 접두사 'ship'을 붙여 대문자로 전환할 수 있습니다.
* **서식 지정자(Formatters):** 프로그래밍에서 쓰이는 변수 네이밍 컨벤션을 음성으로 제어합니다.
  ```text
  camel hello world  ->  helloWorld
  snake hello world  ->  hello_world
  ```
* **커스텀 명령어:** 반복 작업을 줄이기 위해 Python 함수나 YAML 유사 구문을 활용해 자신만의 명령어를 생성할 수 있습니다.
  ```python
  @ctx.capture(rule='styled <user.html_elements> <user.text>')
  def create_styled_component(m):
      component_name = actions.user.formatted_text(m.text, 'PUBLIC_CAMEL_CASE')
      return f'const {component_name} = styled.{m.html_elements}``'
  ```

### 2. 시선 추적기를 통한 마우스 대체
마우스 대체를 위해 적외선 센서가 달린 **tobii 5** 시선 추적기를 사용합니다. 
* 시선을 원하는 곳에 두고 입으로 **‘팝핑’ 소리**를 내어 화면을 확대하고 정밀하게 클릭합니다.
* 더블 클릭, 우클릭, 드래그 앤 드롭 등도 음성 및 시선 조합으로 수행할 수 있습니다.

---

## 경험을 통한 깨달음

* **생산성과 도전:** 현재 평소 속도의 약 50% 수준으로 작업하고 있으며, 가장 큰 난관은 하루 종일 말을 하면서 오는 **목소리 피로(voice strain)**입니다. 하지만 손 없이도 일할 수 있다는 사실 자체가 큰 위안이 되었습니다.
* **웹 접근성(Accessibility)의 중요성:** 이번 부상을 통해 대체 입력 수단이 필요한 사람들에게 **웹 접근성**이 얼마나 필수적인 인프라인지 절실히 깨달았으며, 개발자로서 이를 항상 고려해야 함을 강조합니다.
* **현재에 집중하기:** 인생의 한계와 소중함을 깨닫고, 오랫동안 꿈꿔왔던 교육 관련 프로젝트(CSS 대화형 코스 개발)를 시작하기 위해 회사를 퇴사하고 새로운 도전에 나섰습니다.
    