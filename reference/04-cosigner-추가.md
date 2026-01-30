# 워크스페이스에 새 Co-Signer 추가

> 출처: https://developers.fireblocks.com/reference/install-api-cosigner-add-new-cosigner-p2

## 개요

새 Co-signer를 워크스페이스에 연결하려면 API 사용자와 페어링해야 합니다. 이 프로세스는 관리자 수준의 콘솔 접근 권한과 워크스페이스 구성 작업에 대한 소유자 승인이 필요합니다.

## 사전 요구사항

Fireblocks Console에서 다음 항목을 준비합니다:

| 항목 | 설명 |
|------|------|
| **API 사용자의 페어링 토큰** | Co-signer 연결에 사용 |
| **설치 스크립트 다운로드 링크** | Co-signer 유형에 맞는 스크립트 (Intel SGX, AWS Nitro, 또는 Google Cloud Confidential Space) |

## Step 1: 새 API 사용자 추가

워크스페이스의 API 사용자는 먼저 Console에서 생성해야 합니다.

> ⚠️ **권한 요구사항**: 워크스페이스 **Owner**, **Admin**, **Non-Signing Admin**만 API 사용자를 생성할 수 있습니다.

### Console에서 API 사용자 생성

1. Fireblocks Console에서 **Developer center > API users**로 이동
2. **Add API user** 선택
3. **Add User** 다이얼로그에서 다음 필드를 입력:

| 필드 | 설명 |
|------|------|
| **Name** | API 사용자 이름 (최대 30자) |
| **Role** | API 사용자에게 할당할 역할 선택 |
| **CSR File** | 생성한 CSR 파일 첨부 |

### Co-Signer Setup 옵션 (Co-signer 페어링 시)

API 사용자를 Co-signer와 페어링하여 트랜잭션 자동 서명 및 워크스페이스 구성 요청 승인을 하려는 경우:

| 옵션 | 설명 |
|------|------|
| **Proprietary SGX machine** | 새 Co-signer 설치 또는 기존 Co-signer를 워크스페이스에 연결할 계획인 경우 선택. 다른 Co-signer 유형을 설치할 계획이더라도 이 옵션 선택 |
| **Fireblocks Communal Test Co-Signer** | Testnet 워크스페이스에서만 사용 가능. API 사용자를 Fireblocks Communal Test Co-signer에 자동 연결 |

**First user on this machine** (SGX Co-signer에만 적용):
- API 사용자를 사용하여 **새 SGX Co-signer를 설치**할 계획인 경우 이 체크박스 선택
- 그렇지 않으면 비워 둠

4. **Add User** 선택

> 이렇게 하면 워크스페이스 Owner 및 Admin Quorum에 API 사용자 추가 요청이 제출됩니다. 승인 후 온보딩 프로세스를 계속할 수 있습니다.

> ⚠️ **중요**: Co-signer는 워크스페이스 연결에 CSR 파일을 사용하지 않지만, API 사용자가 API 호출을 할 수 있으므로 반드시 제공해야 합니다.

### CSR 파일 생성 방법

> 출처: https://developers.fireblocks.com/docs/generate-a-csr-for-an-api-user

CSR(Certificate Signing Request)은 공개 키와 식별 정보가 포함된 파일입니다. Fireblocks는 이를 사용하여 API 호출을 검증하고 인증하기 위한 API 사용자의 공개 키를 생성합니다.

**사전 요구사항:**
- OpenSSL 또는 유사 도구가 설치된 머신
- 개인 키를 저장할 안전한 위치

**1. 개인 키 및 CSR 생성**

```bash
openssl req -new -newkey rsa:4096 -nodes -keyout kb_api_private.key -out kb_api_user.csr
```

생성되는 파일:
| 파일 | 설명 |
|------|------|
| **api_private.key** | 개인 키 파일 |
| **api_user.csr** | CSR 파일 |

> 🚨 **보안 경고**: `api_private.key` 파일을 절대 업로드하거나 공유하지 마세요. KMS(Key Management System), HSM 또는 암호화된 파일 스토리지를 사용하여 안전하게 저장하세요.

**2. CSR 세부 정보 입력**

프롬프트가 표시되면 다음 정보를 입력합니다:

| 필드 | 설명 | 예시 |
|------|------|------|
| **Common Name (CN)** | 이름 또는 API 사용자 이름 | John_the_API_Guy |
| **Organization (O)** | 조직 이름 | My Company |
| **Organizational Unit (OU)** | 부서 (선택사항) | API Team |
| **Country (C)** | 2자리 국가 코드 | KR |
| **State (ST)** | 시/도 | Seoul |
| **Locality (L)** | 도시 | Gangnam |

**3. CSR 파일 업로드**

Fireblocks Console에서 API 사용자 생성 시 CSR File 필드에 `api_user.csr` 파일을 업로드합니다.

> ⚠️ **경고**: 개인 키를 업로드하지 마세요! `api_private.key` 파일은 나중에 API 요청 서명에 사용하므로 안전하게 보관하세요.

## Step 2: 워크스페이스에 새 Co-signer 추가

Fireblocks Co-signer API 또는 Developer Center의 Co-signers 탭을 사용합니다:

1. **"Add co-signer"** 클릭
2. Co-signer 이름 입력
3. **"Install a new co-signer on the local machine"** 선택
4. 사용 가능한 API 사용자 선택 (페어링되지 않은 사용자만 표시)
5. **"Add"** 클릭

> 설치가 완료되고 워크스페이스 연결이 설정될 때까지 Co-signer는 **오프라인** 상태로 표시됩니다.

## Step 3: 페어링 토큰 및 설치 링크 복사

Co-signer 항목에서 **"Pair API user"**를 클릭합니다:

| 항목 | 유효 기간 |
|------|----------|
| **페어링 토큰** | 1시간 (mainnet 기준) |
| **설치 스크립트 다운로드 링크** | 7일 |

> 설치 스크립트 다운로드 링크 검색에 대한 지원이 필요한 경우 Fireblocks Support에 문의하세요.

## 관련 문서

- [API Co-Signer 관리](./01-cosigner-api-management.md)
- [API 사용자 추가 가이드](./02-adding-api-users.md)
- [Co-Signer 설치 흐름](./03-cosigner-installation-flow.md)
