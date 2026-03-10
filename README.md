# Istio Service Mesh 기반 마이크로서비스 트래픽 관리 및 성능 분석

> 졸업논문 (단독 연구) — GKE Autopilot 환경에서 Istio Service Mesh의 성능 오버헤드와 확장성 임계점을 실험적으로 분석

## 논문 개요

| 항목 | 내용 |
|------|------|
| **저자** | 김경민 (20201573) |
| **소속** | 숭실대학교 전자정보공학부 IT융합 전공 |
| **지도교수** | 김영한 교수 |
| **기간** | 2025.09 - 2025.12 |
| **키워드** | Istio, Service Mesh, GKE Autopilot, Kubernetes, 성능 분석 |

## 연구 배경

기존 47편의 문헌 분석 결과, 관리형 Kubernetes(GKE Autopilot) 환경에서의 Istio 성능 연구는 사실상 부재함을 확인. 본 연구는 Google Online Boutique(11개 마이크로서비스, 5개 언어)를 활용하여 실제 프로덕션에 가까운 조건에서 Istio의 트래픽 관리, 보안(mTLS), 관찰 가능성을 구현하고 성능을 정량적으로 분석.

## 주요 연구 결과

### 핵심 발견

| 지표 | 결과 |
|------|------|
| **동시 사용자 임계점** | 80명 (성능 급격 저하 시작) |
| **Istio 오버헤드** | 15ms (15.8% 증가) — 프로덕션 허용 범위 |
| **오버헤드 구성** | Envoy 6ms(40%) + mTLS 5ms(33%) + Policy 4ms(27%) |
| **실험 데이터** | 3,656건 실측 요청 데이터 |
| **무중단 배포** | Canary 배포 100% 성공률 |

### 부하 테스트 결과 (Locust)

| 동시 사용자 | 평균 응답 | 처리량 | 성공률 |
|:-----------:|:---------:|:------:|:------:|
| 10명 | 110ms | 2.18 req/s | 100% |
| 50명 | 132ms | 11.31 req/s | 100% |
| 100명 | 4,833ms | — | 88.8% |
| 150명 | 8,967ms | — | 64.2% |

### 고급 기능 검증

- **Canary 배포**: 90:10 트래픽 분할, 0% 오류율
- **Fault Injection**: 50% 지연 주입(2s) + 10% 503 abort
- **Circuit Breaker**: 자동 장애 복구, 30초 내 정상화

## 기술 스택

- **Infrastructure**: GKE Autopilot (asia-northeast3, K8s 1.28.3)
- **Service Mesh**: Istio 1.21.0 + Envoy Proxy
- **Load Testing**: Locust (Python)
- **Monitoring**: Prometheus, Grafana, Kiali, Jaeger
- **Deployment**: Kustomize, Helm
- **Application**: Google Online Boutique (11 microservices)

## 프로젝트 구조

```
├── istio-manifests/                    # Istio 설정 파일
│   ├── frontend-gateway.yaml           # Istio Gateway + VirtualService
│   ├── frontend.yaml                   # Frontend 라우팅 규칙
│   └── allow-egress-googleapis.yaml    # 외부 API ServiceEntry
├── kustomize/
│   └── components/service-mesh-istio/  # Kustomize 기반 배포 설정
├── load-testing/
│   └── locustfile.py                   # Locust 부하 테스트 시나리오
├── thesis/
│   ├── 1장_서론.md
│   ├── 2장_관련연구.md
│   ├── 3장_시스템설계.md
│   ├── 4장_실험결과.md
│   ├── 5장_분석토론.md
│   └── 6장_결론.md
└── README.md
```

## 실험 환경

```yaml
GKE Autopilot:
  region: asia-northeast3 (Seoul)
  kubernetes: 1.28.3-gke.1286000
  auto-scaling: 0-100 nodes
  HPA: CPU 70% / Memory 80%

Istio:
  version: 1.21.0
  installation: helm
  features: [mTLS, VirtualService, Gateway, DestinationRule]

Resources per service:
  CPU: 100m - 2000m
  Memory: 128Mi - 4Gi
```

## 운영 가이드라인 (연구 결과 기반)

| 단계 | 조건 | 권장 |
|------|------|------|
| 일반 운영 | ≤50 사용자 | 안정적 성능 보장 |
| 피크 대응 | ≤80 사용자 | 모니터링 강화 필요 |
| 오토스케일링 | 70 사용자 시점 | HPA 트리거 설정 권장 |
| 서킷 브레이커 | 80 사용자 기준 | 자동 차단 임계값 설정 |

## 참고

- 본 레포지토리는 [Google Online Boutique](https://github.com/GoogleCloudPlatform/microservices-demo)를 기반으로 Istio 성능 연구를 위해 확장한 것입니다.
- 논문 전문은 `thesis/` 디렉토리에서 확인할 수 있습니다.
