
    # 개발 대가의 원칙을 설계와 코드 리뷰에 적용한 AI 스킬: Software Council로 설계 결정을 구현과 검증으로 연결한 과정

    링크:
    https://techblog.samsung.com/blog/article/113

    ## AI 요약

    ## Software Council을 활용한 테스트 재실행 및 예외 처리 설계 요약

이 글은 **Software Council**이라는 AI 스킬을 활용하여 실패한 테스트의 재실행 기준을 정하고, 이를 구현과 회귀 테스트에 적용하는 과정을 다룹니다. **마틴 파울러**, **마이클 페더스**, **레슬리 램포트** 등 개발 대가들의 원칙을 설계에 녹여내고, AI 리뷰를 통해 발견된 예외 처리 문제를 해결하는 사례를 보여줍니다.

---

## 1. Software Council 스킬과 개발 원칙의 적용

**Software Council**은 설계(design), 구현·검증(develop), 리뷰(review) 모드로 동작하며, 개발 대가들의 철학을 현재 요구사항에 대입하여 최적의 선택 근거를 제시합니다.

- **주요 7가지 관점**: **단순성**, **정확성**, **테스트 용이성**, **운영 신뢰성**, **보안**, **성능**, **API 유지보수**
- **적용 원칙**: 
  - **작은 변경**(마틴 파울러): 첫 구현 범위를 재시도 대상 선별로 축소
  - **상태와 순서**(레슬리 램포트): 완료 상태 및 최신 실행 결과 기반의 재시도 조건 정립

---

## 2. 설계 기준의 구현과 테스트

외부 데이터베이스나 실행기 없이 목록만으로 결과를 확인할 수 있도록 **테스트 가능한 경계**와 의존성 분리를 적용했습니다.

```python
def select_retry_targets(results):
    latest_completed = {}
    for result in results:
        if result.state != "completed":
            continue
        key = (result.plan_id, result.case_set_id)
        previous = latest_completed.get(key)
        if previous is None or result.attempt > previous.attempt:
            latest_completed[key] = result
    targets = [result for result in latest_completed.values()
               if result.outcome in {"fail", "error"}]
    return sorted(targets, key=lambda r: (r.plan_id, r.case_set_id))
```

- **핵심 선별 기준**: 완료 상태의 결과만 사용하며, 가장 최근 실행이 실패(`fail`) 또는 오류(`error`)인 경우에만 재시도 대상으로 선정합니다.

---

## 3. AI 리뷰 지적 사항 및 예외 처리 개선

개발 단계의 테스트 7개를 통과한 후 진행된 **AI 리뷰**에서 실행기 예외 발생 시 호출자에게 완료 상태를 통지하지 못하는 누락 문제가 발견되었습니다.

- **문제점**: 오류 발생 시 마지막 완료 통지 단계를 건너뜀
- **해결 방안**: 예외 발생 시 실패 상태를 통지하고 예외를 전달하도록 수정

```python
for completed_count, target in enumerate(targets):
    try:
        execute(target)
    except Exception:
        publish_completion({"status": "failed",
                            "retried": completed_count})
        raise
    publish_completion({"status": "completed",
                        "retried": len(targets)})
```

- **검증 결과**: 재현 테스트를 추가하여 수정 전 2개 실패하던 테스트를 포함해 총 10개의 **회귀 테스트**를 모두 통과시켰습니다.

---

## 4. 결론

**Software Council**을 활용한 개발 과정의 핵심은 **설계 단계의 판단 기준을 이후 구현과 테스트, 리뷰 단계까지 명확히 공유**하는 것입니다. 원칙과 구현의 연결고리를 명확히 하면 개발자가 코드 개선 및 예외 처리를 검증할 수 있는 강력한 근거를 확보할 수 있습니다.
    