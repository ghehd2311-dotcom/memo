
    # Amazon EKS로 GPU 없이 Physical AI 영상 큐레이션하기

    링크:
    https://aws.amazon.com/ko/blogs/tech/physical-ai-video-curation-on-amazon-eks-without-gpus/

    ## AI 요약

    ## # Amazon EKS와 Amazon Bedrock으로 GPU 없이 Physical AI 영상 큐레이션하기

**Physical AI**(자율주행, 로보틱스 등) 모델 학습을 위해서는 수집한 대량의 영상 데이터에서 필요한 장면을 고르는 **데이터 큐레이션(Data Curation)** 작업이 필수적입니다. 본 요약은 NVIDIA의 **Cosmos Curator**를 GPU 인스턴스 없이 **Amazon EKS**의 CPU 노드와 **Amazon Bedrock**을 활용해 실행하는 아키텍처와 구축 방법을 다룹니다.

---

## ## 1. 핵심 아키텍처 및 역할 분리

Cosmos Curator의 기본 파이프라인은 GPU를 전제로 하지만, 학습에 GPU를 우선 할당해야 하는 제약을 극복하기 위해 CPU와 관리형 서비스를 분리하여 구성합니다.

* **분할·필터링·임베딩**: **Amazon EKS**의 CPU 노드에서 처리합니다.
* **캡션 생성**: **Amazon Bedrock**(Claude Opus 5.5)에 위임하여 처리합니다.
* **Caption Proxy**: Curator가 보내는 OpenAI 형식의 캡션 요청을 **Amazon Bedrock** 호출로 변환하는 프포시 역할을 수행합니다.
* **인프라 자동화**: **AWS CDK**와 셸 스크립트를 통해 빈 리전에서도 단일 명령(`scripts/e2e.sh`)으로 전체 파이프라인을 배포 및 검증할 수 있습니다.

---

## ## 2. 주요 구성 요소 및 CPU 패치 내용

GPU 장치가 없는 환경에서 코드가 정상 동작하도록 업스트림 코드의 세 곳을 빌드 시점에 패치(`docker/patch_cpu.py`)합니다.

* **TransNetV2 (장면 분할)**: `.cuda()` 및 `device="cuda"` 호출부를 사용 가능한 장치로 변경합니다.
* **Cosmos-Embed1 (임베딩)**: `.to("cuda")` 호출부를 CPU로 변경하며, CPU의 **Intel AMX** 지원 여부에 따라 `bf16` 또는 `fp32` 데이터 타입을 동적으로 선택합니다.
* **리소스 할당 조정**: 임베딩 worker당 CPU 요청량을 늘려(`EMBED_CPUS_PER_WORKER=4`) 메모리 초과로 인한 OOM(Out of Memory)과 worker 강제 종료를 방지합니다.

```python
# 예시: CPU 패치 적용 및 환경 변수 설정
docker/patch_cpu.py
# Ray worker 경로 설정 예시
export PATH=$PATH:/opt/cosmos-curator/.pixi/envs/dev/bin
```

---

## ## 3. 배포 옵션 및 노드 구성

비용과 안정성에 따라 세 가지 배포 옵션을 제공하며, 16 vCPU 노드 4대 기반으로 구성됩니다.

* **옵션 A (온디맨드 4대)**: 중단되면 안 되는 중요 작업에 적합합니다.
* **옵션 B (Spot 3대 + 온디맨드 1대)**: 운영 환경 추천 구성으로, 비용과 안정성의 균형을 맞추며 **Ray head**를 온디맨드 노드에 배치합니다.
* **옵션 C (Spot 4대)**: 개발 및 테스트 환경용으로 비용을 최우선으로 고려합니다.

---

## ## 4. 단계별 구현 및 파이프라인 실행

전체 파이프라인은 다음과 같은 순서로 자동화되어 실행됩니다.

1. **사전 준비**: AWS CLI, CDK, Docker 등 필수 도구 설치 및 EC2 vCPU / Bedrock 할당량 확인
2. **인프라 배포**: `deploy_new_region.sh`를 통해 VPC, S3, ECR, EKS, **OpenSearch Serverless** 컬렉션 생성
3. **이미지 빌드 및 푸시**: CPU 패치가 적용된 Curator 및 Proxy 이미지를 ECR에 푸시
4. **모델 가중치 미러링**: `bootstrap/seed_models.sh`를 통해 모델 버전을 고정하고 S3에 저장
5. **Curator 배포**: Helm 차트 및 설정(`setup_curator_pod.sh`) 배포
6. **파이프라인 실행 및 검색**: `k8s/run_split.sh`로 Ray job을 제출하고 **OpenSearch Serverless**를 통해 텍스트 및 벡터(kNN) 검색 검증

```bash
# 전체 파이프라인 엔드투엔드 실행 예시
scripts/e2e.sh
```

---

## ## 5. 운영 시 주요 고려 사항 및 비용 최적화

* **비용 관리**: 캡션 생성(`--captioning-algorithm openai`) 시 **Amazon Bedrock** 호출 횟수와 토큰 사용량에 따라 비용이 크게 발생하므로, 대규모 데이터 처리 시 임베딩만 우선 생성하거나 윈도우 사이즈를 조정하는 전략이 필요합니다.
* **Spot 노드 회수 대응**: Spot 노드에서 Ray head가 운영될 경우 노드 회수로 인한 작업 중단을 방지하기 위해 온디맨드 노드 분리(옵션 B) 또는 자동 재시도 로직을 활용해야 합니다.
* **리소스 정리**: 실습 및 테스트 완료 후 아래 명령어로 모든 리소스를 안전하게 삭제합니다.

```bash
scripts/teardown.sh <region>
```
    