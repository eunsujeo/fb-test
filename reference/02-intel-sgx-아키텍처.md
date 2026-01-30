# Fireblocks Intel SGX Co-Signer 아키텍처

> 출처: https://developers.fireblocks.com/docs/intel-sgx-api-co-signer

## 개요

Fireblocks SGX Co-signer는 Intel의 SGX Enclave와 증명(Attestation) 메커니즘을 활용하여 안전한 트랜잭션 서명 및 승인 자동화를 제공합니다. SGX 호환 서버를 지원하는 클라우드 제공업체 또는 온프레미스 베어메탈 환경에 배포할 수 있습니다.

## 배포 요구사항

| 항목 | 요구사항 |
|------|---------|
| **하드웨어** | SGX 드라이버가 로드된 Intel SGX 호환 프로세서 |
| **스토리지** | 호스트 머신 디스크에 저장되는 암호화된 데이터베이스 |
| **격리** | 충돌 방지를 위해 각 Co-signer마다 별도 머신 할당 필요 |

## 보안 아키텍처

### 데이터베이스 암호화 체계

Co-signer는 다중 계층 암호화 프로세스를 구현합니다:

```
┌─────────────────────────────────────────────────────────────┐
│  1. 키 검색 (Key Retrieval)                                  │
│     └─ Fireblocks SaaS의 Intel-SGX Remote Attestation       │
│        서버에 연결하여 암호화 키(FBKS-DB-Key) 검색            │
├─────────────────────────────────────────────────────────────┤
│  2. 하드웨어 바인딩 (Hardware Binding)                        │
│     └─ 호스트 머신의 SGX 하드웨어 키를 사용하여               │
│        데이터베이스 키 암호화                                 │
├─────────────────────────────────────────────────────────────┤
│  3. 영구 저장 (Persistent Storage)                           │
│     └─ 암호화된 데이터베이스와 키를 로컬에 저장               │
├─────────────────────────────────────────────────────────────┤
│  4. 증명 요구사항 (Attestation Requirement)                   │
│     └─ Fireblocks Remote Attestation 서버에 대해             │
│        증명되지 않으면 Co-signer 작동 불가                    │
└─────────────────────────────────────────────────────────────┘
```

### 핵심 보안 원칙

- Co-signer는 **Fireblocks Remote Attestation 서버에 대해 증명**되어야만 작동 가능
- 데이터베이스 키는 **특정 CPU의 하드웨어 키로만** 복호화 가능
- 모든 민감한 데이터는 Enclave 내부에서만 처리

## 설치 구성요소

### 4단계 아키텍처

| 구성요소 | 설명 |
|---------|------|
| **설치 스크립트** | Docker 레지스트리 통합을 통한 Co-signer 관리용 CLI 인터페이스 |
| **Docker 이미지** | 플랫폼 간 일관된 버전 설치 제공 |
| **로딩 실행파일** | Enclave를 다운로드하고 검증하는 슬림 바이너리 |
| **SGX Enclave** | 핵심 로직을 포함하는 암호화 및 서명된 컴포넌트 |

### 신뢰 체인 (Chain of Trust)

```
설치 스크립트 → Docker 이미지 → 로딩 실행파일 → SGX Enclave
```

Fireblocks는 설정 및 업그레이드 전반에 걸쳐 구성요소 간 호환성을 보장합니다.

## Enclave 보안 상세

### SGX 보호 메커니즘

SGX는 다음과 같은 보호 기능을 제공합니다:

- **디스크 암호화**: Enclave가 실행될 특정 CPU에서만 사용 가능한 하드웨어 키로 Enclave를 암호화하여 디스크에 저장
- **변조 방지**: Enclave 코드 및 데이터의 무결성 보장
- **역공학 방지**: Enclave 내부 로직 및 비밀 보호

### Enclave 파일 관리

- Enclave 파일(`enclave.signed.so`)은 **설정 또는 업그레이드 프로세스 중에만** 다운로드
- Docker 이미지 자체에는 Enclave 파일이 포함되지 않음
- 이를 통해 최신 보안 패치가 적용된 Enclave를 항상 사용

## 지원 플랫폼

- **Azure**: SGX 지원 VM
- **IBM Cloud**: SGX 지원 베어메탈 서버
- **Alibaba Cloud**: SGX 지원 인스턴스
- **온프레미스**: SGX 지원 베어메탈 서버

## 관련 문서

- [API Co-Signer 아키텍처 개요](./01-cosigner-architecture-overview.md)
- [Co-Signer를 활용한 서명 자동화](./02-cosigner-signing-automation.md)
