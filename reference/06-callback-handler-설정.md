# API Co-Signer Callback Handler 설정

> 출처:
> - https://developers.fireblocks.com/reference/api-cosigner-setup-callback-handler
> - https://developers.fireblocks.com/docs/create-api-co-signer-callback-handler
> - https://developers.fireblocks.com/docs/approve-transactions
> - https://developers.fireblocks.com/reference/cosigner-callbackhandler-secure-communication-authentication

## 개요

API Co-signer Callback Handler는 Co-signer로부터 서명 또는 승인 요청을 받는 **사용자 호스팅 웹 서버**입니다. 이 핸들러는 트랜잭션이 자동으로 서명되기 전에 처리할 수 있게 해주는 중요한 역할을 합니다.

### 주요 이점

| 이점 | 설명 |
|------|------|
| **향상된 제어** | 커스텀 비즈니스 규칙 통합 |
| **컴플라이언스 개선** | 트랜잭션 검증을 통한 규정 준수 |
| **보안 강화** | 추가 검증 계층 제공 |

> ⚠️ **참고**: Callback Handler가 설정되지 않으면, Co-signer는 API 사용자의 모든 요청을 **자동으로 승인**합니다.

## 핵심 개념

### 동작 방식

```
┌─────────────────┐     POST 요청      ┌──────────────────┐
│                 │ ─────────────────► │                  │
│   Co-signer     │                    │ Callback Handler │
│                 │ ◄───────────────── │  (사용자 호스팅)  │
└─────────────────┘   승인/거부 응답    └──────────────────┘
                     (30초 타임아웃)
```

- Callback Handler는 Co-signer로부터 **POST 요청**을 처리합니다
- **승인 또는 거부 응답**을 반환합니다
- **30초 이내**에 응답이 없으면 Fireblocks가 요청을 거부합니다

### 배포 요구사항

| 항목 | 요구사항 |
|------|---------|
| **서버** | HTTPS 서버 (클라우드 또는 온프레미스) |
| **분리** | 보안을 위해 Co-signer 인스턴스와 **별도로 유지** |
| **네트워크** | 외부 위치로의 열린 연결 제한 권장 |

## 보안 통신 인증 옵션

> 출처: https://developers.fireblocks.com/reference/cosigner-callbackhandler-secure-communication-authentication

Fireblocks API Co-signer는 Callback Handler 서버와의 통신을 인증하기 위한 **5가지 접근 방식**을 제공합니다. 각 방식은 요청 페이로드 구조와 인증 메커니즘을 결정합니다.

### 옵션 1: 공개 키 인증 (Public Key Authentication)

Co-signer와 Callback Handler가 각각의 개인 키로 서명된 **JWT 인코딩 메시지**를 교환합니다.

**키 생성:**

```bash
openssl genrsa -out callback_private.pem 2048
openssl rsa -in callback_private.pem -outform PEM -pubout -out callback_public.pem
```

| 항목 | 설명 |
|------|------|
| **키 요구사항** | RSA 2048 bit 키만 지원 |
| **서버 요구사항** | 신뢰할 수 있는 CA 서명 인증서가 있는 HTTPS 서버 |
| **엔드포인트 패턴** | `/v2/tx_sign_request` 또는 `/v2/config_change_sign_request` |

**워크플로우:**
1. Co-signer가 개인 키로 요청 서명
2. Callback Handler가 Co-signer에서 직접 공개 키 검색
3. Callback Handler가 개인 키로 서명한 JWT로 응답
4. Co-signer가 Callback Handler의 공개 키로 응답 검증

### 옵션 2: 자체 서명 인증서 (인증서 피닝)

자체 서명 또는 CA 서명 인증서를 사용한 **인증서 피닝** 기반 전송 계층 보안입니다.

| 항목 | 설명 |
|------|------|
| **인증서** | 자체 서명 또는 CA 서명 인증서 |
| **서버 요구사항** | HTTPS 서버 구현 |
| **엔드포인트 패턴** | `/tx_sign_request` 또는 `/config_change_sign_request` (`/v2` 접두사 없음) |
| **메시지 형식** | JSON 형식 (JWT 인코딩 아님) |

**인증 방식:** SSL/TLS 핸드셰이크 중 TLS 인증서 검증

### 옵션 3: Root-CA 인증서 기반 통신

> ⚠️ **버전 요구사항**: Co-signer 버전 **2025.12.11 이상** 필요

Root-CA 인증서가 TLS 핸드셰이크 중 Callback Handler 서버 자격 증명을 검증합니다.

| 항목 | 설명 |
|------|------|
| **인증서** | Root-CA로 서명된 인증서 |
| **설정** | 설치 중 Co-signer에 Root-CA 인증서 제공 |
| **엔드포인트 패턴** | `/tx_sign_request` 또는 `/config_change_sign_request` (`/v2` 접두사 없음) |
| **메시지 형식** | JSON 형식 |

**인증 방식:** Root-CA 인증서 체인을 사용한 TLS 수준 검증

### 옵션 4: 하이브리드 - 공개 키 + 인증서 피닝

> ⚠️ **버전 요구사항**: Co-signer 버전 **2025.12.11 이상**, **SGX Co-signer에서만 지원**

JWT 메시지 수준 보안(옵션 1)과 인증서 피닝(옵션 2) 전송 보안을 결합합니다.

**이중 보안 계층:**
1. TLS 핸드셰이크: 피닝된 인증서로 서버 인증
2. JWT 서명: 개별 메시지 인증

**구성 단계:**
1. 자체 서명 또는 CA 서명 인증서 생성
2. Callback Handler용 RSA 2048 bit 개인-공개 키 쌍 생성
3. 설치 중 Co-signer에 인증서 제공
4. JWT 검증을 위해 Co-signer에 공개 키 제공

| 항목 | 설명 |
|------|------|
| **엔드포인트 패턴** | `/v2/tx_sign_request` 또는 `/v2/config_change_sign_request` |

### 옵션 5: 하이브리드 - 공개 키 + Root-CA 인증서

> ⚠️ **버전 요구사항**: Co-signer 버전 **2025.12.11 이상**, **SGX Co-signer에서만 지원**

JWT 메시지 수준 보안(옵션 1)과 Root-CA 인증서 검증(옵션 3)을 결합합니다.

**이중 보안 계층:**
1. TLS 핸드셰이크: Root-CA 검증으로 서버 인증
2. JWT 서명: 개별 메시지 인증

**구성 단계:**
1. Root-CA로 서명된 인증서 생성
2. Co-signer에 Root-CA 인증서 제공
3. Callback Handler용 RSA 2048 bit 개인-공개 키 쌍 생성
4. JWT 검증을 위해 Co-signer에 공개 키 제공

| 항목 | 설명 |
|------|------|
| **엔드포인트 패턴** | `/v2/tx_sign_request` 또는 `/v2/config_change_sign_request` |

> 💡 **참고**: Callback Handler URL을 Co-signer에 추가할 때 **기본 URL + 사용자 정의 상대 경로**만 전달합니다. `/v2/tx_sign_request` 또는 `/v2/config_change_sign_request` 상대 경로는 Co-signer의 각 요청 시 **자동으로 추가**됩니다.

### 인증 옵션 비교

| 옵션 | JWT 서명 | 인증서 유형 | 엔드포인트 접두사 | 최소 버전 |
|:----:|:--------:|------------|:-----------------:|----------|
| 1 | ✅ | 신뢰할 수 있는 CA | `/v2` | 현재 |
| 2 | ❌ | 자체 서명/CA | 없음 | 현재 |
| 3 | ❌ | Root-CA | 없음 | 2025.12.11+ |
| 4 | ✅ | 자체 서명/CA | `/v2` | 2025.12.11+ (SGX) |
| 5 | ✅ | Root-CA | `/v2` | 2025.12.11+ (SGX) |

## 트랜잭션 승인

### 요청 엔드포인트

Callback Handler는 `/v2/tx_sign_request` 엔드포인트로 POST 요청을 받습니다.

### 요청 파라미터

| 필드 | 설명 |
|------|------|
| **txId** | Fireblocks 내부 트랜잭션 식별자 |
| **operation** | 트랜잭션 유형 |
| **sourceType/sourceId** | 자금 출처 |
| **destType/destId** | 목적지 정보 |
| **asset** | Fireblocks 자산 식별자 |
| **amountStr** | 전송 금액 (문자열) |
| **requestedAmountStr** | 수수료 차감 전 요청 금액 |
| **fee** | 예상 트랜잭션 비용 (서명 요청만) |
| **destinations** | TransactionRequestCallbackDestination 객체 배열 |
| **players** | Co-signer 목록 (Device ID) |
| **requestId** | 응답 연관을 위한 고유 식별자 |
| **signerId** | 트랜잭션 서명자 |
| **rawTx** | 실제 블록체인 트랜잭션 배열 (선택적 기능) |
| **note** | 선택적 트랜잭션 설명 |
| **externalTxId** | 중복 제출 방지를 위한 권장 고유 식별자 |

### Operation 유형

| Operation | 설명 |
|-----------|------|
| `TRANSFER` | 일반 전송 |
| `MINT` | 토큰 발행 |
| `BURN` | 토큰 소각 |
| `CONTRACT_CALL` | 스마트 컨트랙트 호출 |
| `TYPED_MESSAGE` | 타입 메시지 |
| `RAW` | Raw 서명 |
| `ENABLE_ASSET` | 자산 활성화 |
| `STAKE` | 스테이킹 |
| `UNSTAKE` | 언스테이킹 |
| `WITHDRAW` | 출금 |

### Destination 객체 필드

| 필드 | 설명 |
|------|------|
| **amountNativeStr** | 전송 금액 (문자열 형식) |
| **amountUSD** | USD 환산 값 |
| **dstAddressType** | `WHITELISTED` 또는 `ONE_TIME` |
| **dstType** | `VAULT`, `EXCHANGE_ACCOUNT`, `FIAT_ACCOUNT`, `UNMANAGED` |
| **displayDstAddress** | 수신자 주소 |
| **dstSubType** | 특정 거래소 또는 지갑 제공자 |

### 서명 요청 구분

서명 요청에만 포함되는 파라미터:
- **fee** 필드
- destinations 내 **displayDstAddress**

### 추가 파라미터 (Operation별)

| 필드 | 용도 |
|------|------|
| **inputsSelection** | UTXO 블록체인의 다중 입력 구성 |
| **rawMessageData** | RAW 서명 작업용 |
| **contractCallData** | CONTRACT_CALL 작업의 스마트 컨트랙트 ABI 페이로드 |

## 응답 요구사항

### CallbackResponse 객체

Callback Handler는 30초 타임아웃 내에 **CallbackResponse 객체**를 반환해야 합니다.

```
┌─────────────────────────────────────────────────────────────┐
│                    응답 흐름                                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  요청 수신 → 비즈니스 로직 처리 → CallbackResponse 반환      │
│                                                             │
│  ⏱️ 30초 이내 응답 필수                                      │
│                                                             │
│  응답 없음 → Fireblocks가 요청 거부                          │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

## 설정 프로세스

Callback Handler 설정은 Co-signer와 페어링된 API 사용자 설정 시 구성됩니다.

1. API 사용자 생성 또는 수정
2. Callback Handler URL 설정
3. 인증 방식 선택 (공개 키 또는 인증서 기반)
4. 필요한 키/인증서 교환

## 관련 문서

- [API Co-Signer 관리](./01-cosigner-api-management.md)
- [API 사용자 추가 가이드](./02-adding-api-users.md)
- [워크스페이스에 새 Co-Signer 추가](./04-add-new-cosigner.md)
- [Callback Handler 가이드 (상위)](../04-cosigner-callback-handler.md)
