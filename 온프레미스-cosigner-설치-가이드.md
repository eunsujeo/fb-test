# Fireblocks Co-Signer 온프레미스 설치 종합 가이드

> 이 문서는 온프레미스 환경에서 Fireblocks SGX Co-signer를 설치하고 운영하기 위한 종합 가이드입니다.

---

## 목차

1. [개요](#개요)
2. [아키텍처 이해](#아키텍처-이해)
3. [사전 요구사항](#사전-요구사항)
4. [설치 프로세스](#설치-프로세스)
5. [설치 후 확인](#설치-후-확인)
6. [Callback Handler(RCS-API) 설정](#callback-handlerrcs-api-설정)
7. [운영 및 유지보수](#운영-및-유지보수)
8. [문제 해결](#문제-해결)
9. [FAQ](#faq)

---

## 개요

### Co-signer란?

Fireblocks Co-signer는 MPC(Multi-Party Computation) 기반 트랜잭션 서명 자동화를 위한 핵심 컴포넌트입니다. API 사용자와 페어링되어 트랜잭션 자동 서명 및 워크스페이스 구성 변경 승인을 수행합니다.

### 배포 옵션

| 배포 옵션 | 보안 기술 | 환경 |
|----------|----------|------|
| **On-Prem SGX** | Intel SGX | 온프레미스 베어메탈 |
| **Azure SGX** | Intel SGX | Azure 클라우드 |
| **AWS Nitro** | AWS Nitro Enclaves | AWS EC2 |
| **GCP Confidential Space** | AMD SEV | Google Cloud |
| **IBM Cloud SGX** | Intel SGX | IBM Cloud |
| **Alibaba Cloud SGX** | Intel SGX | Alibaba Cloud |

> 📌 **이 문서는 On-Prem SGX 옵션에 대한 설치 가이드입니다.**

---

## 아키텍처 이해

### 설치 구성요소 (4단계 아키텍처)

```
┌───────────────────────────────────────────────────────────────┐
│                     설치 구성요소 체인                             │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  ┌─────────────┐    ┌─────────────┐    ┌─────────────┐        │
│  │ 설치 스크립트 │ →  │ Docker 이미지│ →    │ 로딩 실행파일  │        │
│  │  (cosigner) │    │             │    │             │        │
│  └─────────────┘    └─────────────┘    └─────────────┘        │
│                                               │               │
│                                               ▼               │
│                                      ┌─────────────┐          │
│                                      │ SGX Enclave │          │
│                                      │ (핵심 로직)   │          │
│                                      └─────────────┘          │
└───────────────────────────────────────────────────────────────┘
```

| 구성요소 | 설명 |
|---------|------|
| **설치 스크립트** | Docker 레지스트리 통합을 통한 Co-signer 관리용 CLI |
| **Docker 이미지** | `registry.gitlab.com/customer-cosigner/v2/cosigner:2026.01.29` |
| **로딩 실행파일** | Enclave를 다운로드하고 검증하는 슬림 바이너리 |
| **SGX Enclave** | 핵심 로직을 포함하는 암호화 및 서명된 컴포넌트 |

### 데이터베이스 암호화 체계

```
┌───────────────────────────────────────────────────────────┐
│  1. 키 검색 (Key Retrieval)                                 │
│     └─ Fireblocks SaaS의 Intel-SGX Remote Attestation      │
│        서버에 연결하여 암호화 키(FBKS-DB-Key) 검색               │
├───────────────────────────────────────────────────────────┤
│  2. 하드웨어 바인딩 (Hardware Binding)                        │
│     └─ 호스트 머신의 SGX 하드웨어 키를 사용하여                    │
│        데이터베이스 키 암호화                                   │
├───────────────────────────────────────────────────────────┤
│  3. 영구 저장 (Persistent Storage)                          │
│     └─ 암호화된 데이터베이스와 키를 로컬에 저장                     │
├───────────────────────────────────────────────────────────┤
│  4. 증명 요구사항 (Attestation Requirement)                  │
│     └─ Fireblocks Remote Attestation 서버에 대해             │
│        증명되지 않으면 Co-signer 작동 불가                      │
└───────────────────────────────────────────────────────────┘
```

---

## 사전 요구사항

### 1. 하드웨어 사양

| 항목 | 요구사항 | 비고 |
|------|---------|------|
| **CPU** | Intel SGX_LC (Launch Control) 지원 필수 | SGX 2.0 이상 |
| **SGX 디바이스** | `/dev/sgx_enclave`, `/dev/sgx_provision` | 필수 |
| **코어** | 4개 이상 | 권장: 8개 이상 |
| **RAM** | 16GB 이상 | 권장: 32GB 이상 |
| **SGX EPC 메모리** | 2GB 이상 | 권장: 4GB 이상 |

### 2. 운영체제

| 항목 | 요구사항 |
|------|---------|
| **OS** | Ubuntu 20.04 Server |
| **권한** | root |

### 3. 필수 패키지

```bash
# 설치 전 필요한 패키지
build-essential
dkms
curl
jq
python3
uuid-runtime
docker-ce
docker-ce-cli
containerd.io
```

> `setup` 명령어 실행 시 Docker, Intel SGX 드라이버 등 필수 패키지가 자동 설치됩니다.

### 4. BIOS 설정

| 설정 | 상태 | 비고 |
|------|:----:|------|
| Intel SGX | ✅ Enable | 필수 |
| DCAP (FLC) | ✅ Enable | 필수 |
| Hyper Threading | ❌ Disable | 보안상 비활성화 권장 |
| Intel SpeedStep | ❌ Disable | 성능 일관성 |
| Onboard VGA | ❌ Disable | 리소스 최적화 |

### 5. SGX 활성화 확인

```bash
# SGX 상태 확인
cpuid -1 | grep -i sgx

# 예상 출력:
#   SGX: Software Guard Extensions supported = true
#   SGX_LC: SGX launch configuration supported = true

# SGX 디바이스 확인
ls -la /dev/sgx*
# /dev/sgx_enclave
# /dev/sgx_provision
```

### 6. 네트워크 요구사항

#### Outbound 방화벽 허용 목록

| 도메인 | 포트 | 프로토콜 | 용도 | 필수 여부 |
|--------|:----:|----------|------|:---------:|
| `registry.gitlab.com` | 443 | HTTPS | Docker 이미지 다운로드 | **필수** |
| `mobile-api.fireblocks.io` | 443 | HTTPS | Fireblocks API 통신 | **필수** |
| `download.01.org` | 443 | HTTPS | Intel SGX 드라이버 다운로드 | 설치 시 |
| `download.docker.com` | 443 | HTTPS | Docker CE 설치 | 설치 시 |
| `github.com` | 443 | HTTPS | Docker Compose 다운로드 | 설치 시 |
| `bootstrap.pypa.io` | 443 | HTTPS | Python pip 설치 | 설치 시 |

**Fireblocks 도메인:** `mobile-api.fireblocks.io`

#### Inbound 요구사항

| 대상 | 요구사항 |
|------|---------|
| **Co-signer 서버** | 별도 Inbound 포트 오픈 **불필요** |

### 7. 스토리지 요구사항

#### 데이터 디렉토리 구조

| 경로 | 용도 | 소유권 |
|------|------|--------|
| `/databases/cosigner/db` | 데이터베이스 | 2000:2000 |
| `/databases/cosigner/config` | 설정 파일 | 2000:2000 |
| `/databases/cosigner/log` | 애플리케이션 로그 | 2000:2000 |
| `/databases/cosigner/backup` | 백업 | 2000:2000 |
| `/databases/cosigner/enclave` | SGX 엔클레이브 데이터 | 2000:2000 |

#### 권장 디스크 용량

| 용도 | 최소 용량 |
|------|----------|
| `/databases/cosigner/` | 10GB 이상 |
| Docker 이미지 저장 공간 | 5GB 이상 |

---

## 설치 프로세스

### 스크립트 설치 흐름 개요

```
┌───────────────────────────────────────────────────────────────┐
│                    설치 10단계 프로세스                            │
├───────────────────────────────────────────────────────────────┤
│                                                               │
│  1. 시스템 패키지 설치                                             │
│     └─ build-essential, dkms, curl, jq, python3, uuid-runtime │
│                                                               │
│  2. SGX 드라이버 설치                                            │
│     └─ download.01.org에서 다운로드                              │
│     └─ /dev/sgx_enclave, /dev/sgx_provision 생성 확인           │
│                                                               │
│  3. Docker CE 설치                                             │
│     └─ download.docker.com에서 설치                             │
│                                                               │
│  4. Docker Compose 설치                                        │
│     └─ github.com에서 바이너리 다운로드                            │
│                                                               │
│  5. GitLab Registry 로그인                                      │
│     └─ registry.gitlab.com 인증                                │
│                                                               │
│  6. 설정 파일 생성                                               │
│     └─ docker-compose.yml                                     │
│     └─ /etc/docker/daemon.json                                │
│                                                               │
│  7. 데이터 디렉토리 생성                                           │
│     └─ /databases/cosigner/{db,config,log,backup,enclave}     │
│     └─ 소유권 2000:2000 설정                                     │
│                                                               │
│  8. 사용자 등록                                                  │
│     └─ Fireblocks 콘솔에서 페어링 토큰 발급 필요                     │
│     └─ 콜백(RCS-API) URL 및 인증 방식 설정 (선택)                   │
│                                                               │
│  9. 초기화 컨테이너 실행                                           │
│     └─ config.json 기반 초기 설정                                │
│                                                               │
│  10. 서비스 시작                                                 │
│      └─ ./cosigner-v2026.01.29 start                          │
│                                                               │
└───────────────────────────────────────────────────────────────┘
```

---

### Co-signer 설치 실행

#### 1. 스크립트 다운로드 `인프라팀`

```bash
# Fireblocks Console에서 복사한 URL 사용 (JV 담당자로부터 URL 수령)
curl -o cosigner-v2026.01.29 "YOUR_INSTALLATION_SCRIPT_URL"
```

#### 2. 실행 권한 부여 `인프라팀`

```bash
chmod +x cosigner-v2026.01.29
```

#### 3. 설치 실행 `인프라팀`

```bash
./cosigner-v2026.01.29 setup
```

프롬프트가 표시되면:

| 항목 | 제공처 |
|------|--------|
| **페어링 토큰** | JV 담당자 (Fireblocks Console에서 발급) |
| **Callback Handler URL** | RCS-API |
| **인증 방식** | **5** (공개 키 + Root-CA) 선택 |

#### 4. MPC 키 공유 승인 `JV 담당자`

1. Fireblocks 워크스페이스 **Owner 또는 Admin**이 Fireblocks 모바일 앱 실행
2. MPC 키 공유 승인 요청 확인
3. 승인 완료

> 📌 인프라팀은 설치 완료 후 JV 담당자에게 승인 요청을 알려야 합니다.

#### 5. WebSocket 설정 (선택) `인프라팀`

통신 프로토콜을 설정합니다. `/opt/fireblocks/env.txt` 파일 수정:

| 설정 | 설명 |
|------|------|
| `WEBSOCKET=1` | WebSocket 사용 (기본값) |
| `WEBSOCKET=0` | HTTPS Long Polling 사용 |

변경 후 서비스 재시작:

```bash
./cosigner-v2026.01.29 restart
```

---

### 프록시 설정 (선택)

프록시 환경에서 설치 시 `.proxy` 파일을 생성합니다:

```bash
# .proxy 파일 생성
echo "http://proxy.example.com:8080" > .proxy
```

환경 변수 `HTTPS_PROXY`로 컨테이너에 자동 전달됩니다.

---

## 설치 후 확인

### Console에서 상태 확인

> 📌 Console 상태 확인은 JV 담당자가 수행합니다.

```
┌───────────────────────────────────────────────────────────┐
│  Fireblocks Console > Developer Center > Co-signers       │
│                                                           │
│  ┌─────────────────────────────────────────────────────┐  │
│  │ Co-signer Name          Status          API User    │  │
│  │ ─────────────────────────────────────────────────── │  │
│  │ My-SGX-Cosigner         🟢 Online       api_user_1  │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
```

### CLI에서 상태 확인 `인프라팀`

```bash
# 버전 확인
./cosigner-v2026.01.29 version

# 로그 확인
./cosigner-v2026.01.29 logs

# 페어링된 API 사용자 목록
./cosigner-v2026.01.29 list-users
```

### 생성되는 주요 파일

| 파일 | 용도 | 보관 |
|------|------|------|
| `fb-recovery-pub.pem` | 복구용 RSA 2048 공개키 | **백업 필수** |
| `config.json` | 페어링/콜백(RCS-API) 설정 | **백업 필수** |

---

## Callback Handler(RCS-API) 설정

### 개요

Callback Handler는 Co-signer로부터 서명/승인 요청을 받는 **사용자 호스팅 웹 서버**입니다.

```
┌───────────────┐      POST 요청        ┌──────────────────┐
│               │ ───────────────────► │                  │
│   Co-signer   │                      │ Callback Handler │
│               │ ◄─────────────────── │  (사용자 호스팅)    │
└───────────────┘    승인/거부 응답       └──────────────────┘
                    (30초 타임아웃)
```

> ⚠️ **참고**: Callback Handler가 설정되지 않으면, Co-signer는 모든 요청을 **자동으로 승인**합니다.

### Callback(RCS-API) 서버 요구사항

- HTTPS (443) 필수
- 유효한 SSL 인증서

### 인증 방식: 옵션 5 (공개 키 + Root-CA)

> 📌 **본 프로젝트는 옵션 5 (공개 키 + Root-CA)를 사용합니다.**

| 항목 | 내용 |
|------|------|
| **인증 방식** | 공개 키 + Root-CA (하이브리드) |
| **JWT 서명** | ✅ 사용 |
| **엔드포인트** | `/v2/...` |
| **최소 버전** | Co-signer 2025.12.11+ (SGX) |

TLS 레벨(Root-CA)과 메시지 레벨(JWT) 이중 보안을 제공합니다.

#### 1. Root-CA 및 서버 인증서 생성 `RCS-API`

```bash
# 1. Root CA 개인 키 생성
openssl genrsa -out rootCA.key 4096

# 2. Root CA 인증서 생성 (10년 유효)
openssl req -x509 -new -nodes -key rootCA.key -sha256 -days 3650 \
  -out rootCA.crt \
  -subj "/C=KR/ST=Seoul/L=Gangnam/O=MyCompany/CN=MyRootCA"

# 3. Callback Handler 서버용 개인 키 생성
openssl genrsa -out callback_server.key 2048

# 4. CSR 생성
openssl req -new -key callback_server.key \
  -out callback_server.csr \
  -subj "/C=KR/ST=Seoul/L=Gangnam/O=MyCompany/CN=callback.mycompany.com"

# 5. Root CA로 서명하여 인증서 발급
openssl x509 -req -in callback_server.csr \
  -CA rootCA.crt -CAkey rootCA.key -CAcreateserial \
  -out callback_server.crt -days 365 -sha256
```

**생성 파일:**

| 파일 | 용도 | 위치 |
|------|------|------|
| `rootCA.crt` | Root CA 인증서 | Co-signer에 제공 |
| `rootCA.key` | Root CA 개인 키 | 🔒 안전하게 보관 |
| `callback_server.crt` | 서버 인증서 | Callback Handler 서버 |
| `callback_server.key` | 서버 개인 키 | Callback Handler 서버 |

#### 2. JWT용 RSA 키 쌍 생성 `RCS-API`

```bash
# Callback Handler용 RSA 2048 bit 키 쌍
openssl genrsa -out callback_private.pem 2048
openssl rsa -in callback_private.pem -outform PEM -pubout -out callback_public.pem
```

#### 3. Co-signer에 등록 `인프라팀` + `RCS-API` + `JV 담당자`

```bash
./cosigner-v2026.01.29 add-user
```

**제공해야 할 정보:**

| 항목 | 제공처 |
|------|--------|
| 페어링 토큰 | JV 담당자 (Fireblocks Console에서 발급) |
| Callback Handler URL | RCS-API 서버 주소 (예: `https://rcs-api.mycompany.com`) |
| 인증 방식 | 5 (공개 키 + Root-CA) 선택 |
| Root-CA 인증서 (`rootCA.crt`) | 위 1단계에서 생성 |
| Callback Handler 공개 키 (`callback_public.pem`) | 위 2단계에서 생성 |

#### 4. 검증 흐름

```mermaid
sequenceDiagram
    autonumber
    participant FB as Fireblocks
    participant CS as Co-signer
    participant CH as Callback Handler (RCS-API)

    CS->>FB: Polling 또는 WebSocket 연결
    FB-->>CS: 트랜잭션 서명 요청 전달

    Note over CS, CH: Layer 1 - TLS (Root-CA 인증서 검증)
    CS->>CH: TLS 핸드셰이크 시작
    CH-->>CS: 서버 인증서 전송 (callback_server.crt)
    Note left of CS: Root-CA로 인증서 체인 검증

    Note over CS, CH: Layer 2 - JWT (공개 키 서명 검증)
    CS->>CH: JWT 요청 전송 (Co-signer 개인키로 서명)
    Note right of CH: Co-signer 공개키로 JWT 검증
    CH-->>CS: JWT 응답 전송 (Callback 개인키로 서명)
    Note left of CS: Callback 공개키로 JWT 검증

    CS->>FB: 서명 결과 반환
```

**이중 보안:**

| Layer | 보안 방식 | 역할 |
|-------|----------|------|
| **Layer 1** | TLS (Root-CA 인증서 검증) | 통신 채널 암호화 및 서버 인증 |
| **Layer 2** | JWT (공개 키 서명 검증) | 메시지 무결성 및 발신자 인증 |

---

### Callback(RCS-API) Handler URL 업데이트

이미 설정된 URL만 변경할 때:

```bash
./cosigner-v2026.01.29 callback-update [API_USER_ID]
```

> **제한**: CLI로는 URL만 변경 가능합니다. **보안 자격 증명(인증서/키)** 변경 시 API 사용자를 **페어링 해제 후 재페어링**해야 합니다.

---

### 요청/응답 파라미터

#### 요청 파라미터 (주요)

| 필드 | 설명 |
|------|------|
| `txId` | Fireblocks 트랜잭션 ID |
| `operation` | 트랜잭션 유형 (TRANSFER, CONTRACT_CALL 등) |
| `sourceType` / `sourceId` | 자금 출처 |
| `destType` / `destId` | 목적지 정보 |
| `asset` | 자산 식별자 |
| `amountStr` | 전송 금액 |
| `requestId` | 응답 연관용 고유 식별자 |

#### 응답 형식

```json
{
  "action": "APPROVE",
  "requestId": "요청에서 받은 requestId"
}
```

> ⏱️ **30초 이내** 응답 필수. 응답 없으면 Fireblocks가 자동 거부.

---

## 운영 및 유지보수

### 운영 명령어

| 명령어 | 동작 |
|--------|------|
| `./cosigner-v2026.01.29 setup` | 최초 설치 |
| `./cosigner-v2026.01.29 start` | 서비스 시작 |
| `./cosigner-v2026.01.29 stop` | 서비스 중지 |
| `./cosigner-v2026.01.29 restart` | 서비스 재시작 |
| `./cosigner-v2026.01.29 version` | 버전 확인 |
| `./cosigner-v2026.01.29 logs` | 로그 추출 |
| `./cosigner-v2026.01.29 list-users` | 등록된 사용자 목록 |
| `./cosigner-v2026.01.29 add-user` | 새 API 사용자 추가 |
| `./cosigner-v2026.01.29 print-public-key` | 공개 키 출력 |
| `./cosigner-v2026.01.29 callback-update [ID]` | 콜백(RCS-API) URL 업데이트 |

### Docker 설정 (참고)

> `setup` 명령어 실행 시 자동 설정됩니다.

- Docker CE, Docker Compose 자동 설치
- `/etc/docker/daemon.json` 자동 생성 (로그 롤링: 500MB x 6개)
- SGX 디바이스 마운트: `/dev/sgx_enclave`, `/dev/sgx_provision`
- 컨테이너 내부 사용자: `fb_service` (UID 2000, GID 2000)

### 백업 필수 항목

| 파일/디렉토리 | 용도 |
|--------------|------|
| `fb-recovery-pub.pem` | 복구용 RSA 2048 공개키 |
| `config.json` | 페어링/콜백(RCS-API) 설정 |
| `/databases/cosigner/db` | 암호화된 데이터베이스 |
| `/databases/cosigner/config` | 설정 파일 |

---

## 문제 해결

### 일반적인 문제

| 증상 | 원인 | 해결 방법 |
|------|------|----------|
| 설치 실패 | SGX 비활성화 | BIOS에서 SGX 활성화 확인 |
| 연결 실패 | 네트워크 차단 | 방화벽/프록시 설정 확인 |
| 증명 실패 | DCAP 미설정 | BIOS에서 DCAP/FLC 활성화 |
| 토큰 만료 | 1시간 초과 | Console에서 새 토큰 발급 |
| SGX 디바이스 없음 | 드라이버 미설치 | SGX 드라이버 재설치 |

### 디스크 공간 부족 (IO Exception Status Code 28)

```bash
# 디스크 사용량 확인
df -h

# Docker 정리
docker system prune
```

### 컨테이너 강제 종료

```bash
# Co-signer 및 Docker 컨테이너 중지
./cosigner-v2026.01.29 stop && docker kill $(docker ps -q)
```

### 네트워크 진단

```bash
# Fireblocks 도메인 연결 확인
curl -v https://mobile-api.fireblocks.io

# GitLab Registry 연결 확인
curl -v https://registry.gitlab.com

# DNS 확인
nslookup mobile-api.fireblocks.io
```

### SGX 디바이스 확인

```bash
# SGX 디바이스 존재 확인
ls -la /dev/sgx*

# SGX 상태 확인
cpuid -1 | grep -i sgx
```

---

## 관련 문서

| 문서 | 설명 |
|------|------|
| [01-아키텍처-개요.md](./reference/01-아키텍처-개요.md) | Co-signer 아키텍처 개요 |
| [02-intel-sgx-아키텍처.md](./reference/02-intel-sgx-아키텍처.md) | Intel SGX 상세 |
| [03-고가용성-구성.md](./reference/03-고가용성-구성.md) | 고가용성(HA) 구성 가이드 |
| [04-cosigner-추가.md](./reference/04-cosigner-추가.md) | Co-signer 추가 상세 |
| [05-온프레미스-설치-원본.md](./reference/05-온프레미스-설치-원본.md) | 온프레미스 설치 원본 |
| [06-callback-handler-설정.md](./reference/06-callback-handler-설정.md) | Callback Handler 설정 |
| [07-유지보수-가이드.md](./reference/07-유지보수-가이드.md) | 유지보수 가이드 |
| [08-문제-해결.md](./reference/08-문제-해결.md) | 문제 해결 가이드 |

---

## 참고 자료

- [Fireblocks 공식 문서](https://developers.fireblocks.com/reference/install-api-cosigner-onprem)
- [Callback Handler 인증 방식](https://developers.fireblocks.com/reference/cosigner-callbackhandler-secure-communication-authentication)
- [Intel SGX 개발자 가이드](https://www.intel.com/content/www/us/en/developer/tools/software-guard-extensions/overview.html)
