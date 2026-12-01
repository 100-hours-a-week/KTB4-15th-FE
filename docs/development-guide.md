# 프론트엔드 개발 가이드

[프로젝트 소개와 핵심 구현](../README.md) · [전체 문서 목록](./README.md)

로컬 실행, 환경 변수, 문제 해결, 검사와 배포 관련 안내를 모았습니다. 기능별 계약과 설계는 각 주제 문서를 기준으로 합니다.

## 로컬 실행

### 1. 런타임과 의존성

상위 작업 공간에서 시작한다면 `fe`로 이동합니다. 프론트엔드 저장소를 단독으로 열었다면 해당 루트에서 실행합니다.

```bash
cd fe
node -v # v24.21.0
pnpm -v # 10.12.1
pnpm install --frozen-lockfile
```

Node 버전은 `.nvmrc`와 Volta에 지정되어 있습니다. nvm 환경에서는 `nvm install`과 `nvm use`로 적용합니다. pnpm 스크립트는 `pnpm-workspace.yaml`의 `useNodeVersion` 설정을 사용하므로 최초 실행에 런타임 다운로드가 필요할 수 있습니다.

### 2. 환경 변수

`fe/.env.local`에 실행 대상에 맞는 API 주소를 설정합니다. 아래는 로컬 서비스 API가 8080에서 실행되는 경우의 예시입니다.

```dotenv
NEXT_PUBLIC_API_BASE_URL=http://localhost:8080/api/v1
API_BASE_URL=http://localhost:8080/api/v1
```

| 변수                             | 용도                             | 적용 시점               |
| -------------------------------- | -------------------------------- | ----------------------- |
| `NEXT_PUBLIC_API_BASE_URL`       | 브라우저가 접근할 API 기준 주소  | 개발 실행·프로덕션 빌드 |
| `API_BASE_URL`                   | Next 서버가 접근할 API 기준 주소 | 서버 실행               |
| `NEXT_PUBLIC_API_MOCKING`        | `enabled`일 때 개발용 MSW 활성화 | 개발 실행               |
| `NEXT_PUBLIC_CLARITY_PROJECT_ID` | 선택적 사용자 행동 분석          | 프로덕션 빌드           |
| `NEXT_PUBLIC_SENTRY_DSN`         | 선택적 오류 전송 대상            | 프로덕션 빌드           |
| `SENTRY_ORG`, `SENTRY_PROJECT`   | 소스맵 업로드 대상               | 빌드                    |
| `SENTRY_AUTH_TOKEN`              | 소스맵 업로드 비밀 토큰          | 빌드 secret             |

`NEXT_PUBLIC_*`는 브라우저에 공개되므로 비밀 키를 넣지 않습니다. 실제 API 연동에는 서비스 API 실행과 쿠키·CORS 설정이 필요합니다. 서버 주소와 브라우저 주소는 배포 네트워크에 따라 서로 다를 수 있습니다.

### 3. 개발 서버

```bash
pnpm dev
```

기본 주소는 [http://localhost:3000](http://localhost:3000)입니다.

백엔드 없이 화면을 확인하려면 위 API 기준 주소를 설정한 상태에서 개발용 모킹을 켭니다.

```bash
NEXT_PUBLIC_API_MOCKING=enabled pnpm dev
```

MSW는 브라우저와 Next 서버에서 공통 핸들러를 사용합니다. 핸들러가 없는 요청은 실제 API로 전달될 수 있으며, 모킹은 실제 로그인·AI 응답 생성·피팅 이미지 생성을 검증하는 환경이 아닙니다. 인메모리 데이터는 개발 서버 재시작 시 초기화됩니다.

추가 조회 실패 화면은 `/wishlists?mockPagination=fail`, `/fitting/wardrobe?itemType=TOP&mockPagination=fail`에서 확인할 수 있습니다. `fast`, `slow`, `fail`, `recover` 모드와 상세 예시는 [테스트 문서](./testing.md)를 참고합니다.

### 실행 문제 해결

| 증상                                                                            | 확인과 해결                                                                                                                                                                                                                                                   |
| ------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Node 버전 오류 또는 테스트 API의 `Cannot use import statement outside a module` | `node -v`와 `pnpm -v`를 확인합니다. nvm은 `nvm install`·`nvm use`, Volta는 터미널의 PATH가 Volta 실행 파일을 먼저 가리키는지 확인합니다. Node 24를 적용한 터미널에서 다시 실행합니다.                                                                         |
| `API_BASE_URL is not defined` 또는 서버 초기 조회 실패                          | 프론트엔드 루트의 `.env.local`에 서버용 `API_BASE_URL`을 설정하고 개발 서버를 재시작합니다. `NEXT_PUBLIC_API_BASE_URL`만 설정하면 서버 요청 주소는 채워지지 않습니다.                                                                                         |
| API 요청이 404 또는 연결 실패                                                   | Network 탭의 실제 요청 URL과 API 기준 경로(`/api/v1` 포함 여부)를 확인합니다. `API_BASE_URL`은 Next 서버에서, `NEXT_PUBLIC_API_BASE_URL`은 브라우저에서 접근할 수 있어야 합니다. Docker 내부의 `localhost`는 해당 컨테이너 자신을 가리킵니다.                 |
| 로그인 후에도 401 또는 CORS 오류                                                | API의 허용 Origin이 브라우저 주소와 일치하는지, credential 허용과 쿠키의 Domain·Path·SameSite·Secure 조건이 현재 HTTP/HTTPS 환경에 맞는지 확인합니다. `localhost`와 `127.0.0.1`을 섞지 말고 Network·Application 탭에서 쿠키 발급·전송·갱신 응답을 확인합니다. |
| 모킹을 켰는데 실제 API 오류가 발생                                              | `NEXT_PUBLIC_API_MOCKING=enabled pnpm dev`로 개발 서버를 실행했는지 확인합니다. MSW 경고에서 누락된 핸들러를 찾습니다. 정의되지 않은 요청은 실제 API로 전달될 수 있습니다.                                                                                    |
| Playwright가 서버를 시작하지 못함                                               | 3100·3101 포트를 사용하는 프로세스와 같은 체크아웃의 개발 서버를 종료합니다. 테스트는 기존 서버를 재사용하지 않습니다.                                                                                                                                        |
| Playwright 실행 파일·브라우저를 찾지 못함                                       | `pnpm exec playwright install chromium`으로 브라우저를 설치합니다. Linux CI에서 시스템 라이브러리가 부족하면 `pnpm exec playwright install --with-deps chromium`을 사용합니다.                                                                                |
| 배포 후 브라우저 API 주소가 이전 값으로 유지됨                                  | `NEXT_PUBLIC_*`는 빌드 결과에 포함됩니다. 실행 환경 변수만 바꾸지 말고 올바른 공개 설정으로 다시 빌드·배포합니다. 서버용 `API_BASE_URL`과 구분합니다.                                                                                                         |

인증·API 문제가 지속되면 [API와 인증](./api-and-auth.md), 테스트 환경 문제는 [테스트 문서](./testing.md)를 확인합니다. 오류를 공유할 때는 API 키와 인증 쿠키를 제거합니다.

## 테스트와 품질 검사

### 주요 명령어

| 명령어                              | 내용                              |
| ----------------------------------- | --------------------------------- |
| `pnpm dev`                          | 개발 서버                         |
| `pnpm build`                        | 프로덕션 빌드                     |
| `pnpm start`                        | 빌드된 Next 서버 실행             |
| `pnpm test`                         | Node.js 기반 단위 테스트          |
| `pnpm test:e2e`                     | Playwright 브라우저 테스트        |
| `pnpm test:css`                     | 빌드 CSS 경계 검증                |
| `pnpm lint` / `pnpm lint:fix`       | ESLint·Stylelint 검사 / 자동 수정 |
| `pnpm format` / `pnpm format:check` | Prettier 적용 / 검사              |
| `pnpm type-check`                   | Next 타입 생성과 TypeScript 검사  |
| `pnpm check`                        | 포맷·lint·타입 검사 일괄 실행     |

### 브라우저 검증

```bash
pnpm exec playwright install chromium
pnpm test
pnpm test:e2e
```

Playwright는 테스트용 Next 서버 3100과 로컬 API 서버 3101을 자동 실행합니다. 두 포트를 비우고 같은 체크아웃에서 실행 중인 개발 서버를 종료한 뒤 사용합니다.

주요 검증 범위는 채팅 전송·스트리밍·연결 복구, 입력 길이와 중복 제출, 과거 대화 조회, 찜·피팅 후보 연동, 구매 링크, 인증 갱신, 랭킹 SSR과 추가 표시, 옷장·찜 목록 스크롤과 오류 복구입니다. 고정 API 데이터로 정상·실패 시나리오를 재현하고 테스트별 상태를 초기화합니다.

실패 시 `test-results/`의 스크린샷과 Trace를 확인합니다. 실제 서버의 저장·인증, AI 품질과 이미지 생성, 실제 모바일 키보드·운영체제 IME, Firefox·WebKit은 별도 검증 범위입니다.

상세: [테스트 환경·시나리오·실행 방법](./testing.md)

## 빌드·배포·모니터링

### 배포 산출물

Next.js의 `output: standalone`을 사용합니다. Docker builder 단계에서 의존성 설치, `pnpm check`, 프로덕션 빌드를 수행하고 runtime 단계에는 standalone 결과·정적 파일·public만 복사합니다. 실행은 비루트 사용자와 `node server.js`를 사용합니다.

공개 환경 변수는 빌드 시 전달하고 서버 전용 `API_BASE_URL`은 실행 환경에 설정합니다. 소스맵 업로드 토큰은 BuildKit secret으로 주입합니다. 외부 의존성을 조회하지 않는 `GET /health`를 상태 확인에 사용합니다.

프론트엔드 배포 흐름에는 GitHub Actions와 ECR 이미지 빌드가 포함됩니다. 개발 배포는 동일 이미지 digest를 V2 ECS와 V3 EKS GitOps 흐름에 사용하며, 환경별 절차와 보류 정책은 [프로젝트 결정 사항](./project-decisions.md)에서 확인합니다.

### 오류 수집과 사용자 행동 분석

Sentry는 설정값이 있는 프로덕션에서 브라우저·서버·Edge 오류를 수집합니다. 전역 렌더링 오류에는 재시도 UI를 제공하며, 사용자 정보·쿠키·헤더·본문·URL 쿼리·로컬 변수의 자동 수집과 성능 추적·Session Replay는 비활성화합니다.

Clarity는 프로젝트 ID가 있는 프로덕션에서 세션 녹화와 히트맵 분석에 사용합니다. 로컬에서는 수집하지 않으며 동의·마스킹 정책은 실제 운영 설정과 함께 검토해야 합니다.

Next 설정에는 프레임 삽입 제한, MIME sniffing 방지, Referrer Policy, HSTS와 카메라·마이크·위치 제한 헤더를 적용하고 `X-Powered-By`를 비활성화합니다.

상세: [분석과 모니터링](./analytics-and-monitoring.md) · [Dockerfile](../Dockerfile) · [Next 설정](../next.config.ts)

## 변경 시 확인할 사항

- 패키지 설치와 실행에는 pnpm을 사용합니다.
- 스타일은 `*.module.scss`, 클래스는 camelCase로 작성합니다.
- API·상태·UI 변경 시 관련 도메인 문서를 함께 갱신합니다.
- 변경 후 `pnpm check`, 라우팅·빌드 설정·의존성 변경 시 `pnpm build`를 실행합니다.
- 상세 코드 배치와 이름 규칙은 [개발 규칙](./conventions.md)을 따릅니다.
