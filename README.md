# Keeper CTI Agent

Keeper CTI Agent는 Linux 서버 운영팀이 **어느 서버부터 패치해야 하는지** 판단하도록 돕는 취약점 분석 도구입니다. 설치된 패키지를 배포판의 공식 수정 기준과 대조하고, 지원하는 CVE는 실행 중인 서비스까지 확인합니다. 같은 CVE라도 서버별로 판정이 달라진 이유를 확인하고, 패치 뒤에 무엇이 바뀌었는지 추적할 수 있습니다.

현재 분석 대상은 **Ubuntu 22.04 LTS와 24.04 LTS의 Apache HTTP Server(`apache2`), MySQL 8.0(`mysql-8.0`) 계열 패키지**입니다.

## 점검에서 대응까지

- **여러 서버를 한 번에 점검합니다.** 등록한 자산을 선택해 일괄 분석을 실행하면 Worker가 SSH로 운영체제와 패키지를 수집합니다. 설치된 패키지에 맞춰 Ubuntu 보안 자료와 관련 Apache·Oracle 공지를 갱신하고, 서버별 판정을 하나의 보고서로 묶습니다.
- **먼저 조치할 항목을 찾습니다.** 우선 대응 목록에는 영향이 확인된 항목을 먼저 표시합니다. CISA의 실제 악용 취약점 목록(KEV) 등재 여부와 NVD에서 확인한 심각도(CVSS)도 정렬에 반영합니다. 각 항목에서 사용한 자료의 출처와 기준 시각을 열어볼 수 있습니다.
- **판정 이유를 묻고 근거를 확인합니다.** 분석 결과에서 바로 AI에 판정 이유나 후속 점검 항목을 물을 수 있습니다. 답변에 붙은 인용을 누르면 해당 서버의 판정 기록이나 공식 자료를 확인할 수 있습니다.
- **패치 결과를 공유하고 다시 점검합니다.** 여러 서버의 결과를 하나의 Markdown 보고서로 내려받을 수 있습니다. 예약 점검에서는 자산마다 첫 정상 결과를 기준으로 저장합니다. 다음 회차부터는 최근의 비교 가능한 결과와 대조해 새로 영향을 받는 항목과 수정이 확인된 항목을 표시합니다.

```mermaid
flowchart LR
    hosts["서버 패키지와 실행 기록"] --> verdict["자산별 영향 판정"]
    advisories["Ubuntu와 공급사 보안 공지"] --> verdict
    verdict --> priority["대응 우선순위"]
    threat["CISA KEV · NVD CVSS"] --> priority
    priority --> report["통합 대응 보고서"]
    verdict -.-> ai["AI 설명과 근거 인용"]
```

## 같은 CVE를 서버별로 비교하기

Ubuntu 24.04에서 Apache HTTP/2 취약점 `CVE-2024-27316`의 공식 수정 버전은 `2.4.58-1ubuntu8.1`입니다. 두 서버에서 `apache2-bin`을 점검한 결과를 보면 패치가 필요한 쪽과 그 이유를 함께 읽을 수 있습니다. [Ubuntu 공식 수정 기준](https://ubuntu.com/security/CVE-2024-27316)

| 설치 버전 | 판정 | 확인한 근거 |
| --- | --- | --- |
| `2.4.58-1ubuntu8` | **영향 있음** | 설치 버전이 수정 기준보다 낮음. 실행 파일과 HTTP/2 모듈의 해시(SHA-256)가 공식 패키지 안의 각 파일 해시와 일치하며, 로컬 서비스가 HTTP/2로 응답함 |
| `2.4.58-1ubuntu8.19` | **수정 기준 충족** | 설치된 소스 버전이 같은 릴리스의 공식 수정 버전 이상임 |

이 HTTP/2 실행 검증은 Ubuntu 24.04 amd64의 해당 Apache 패키지에 적용됩니다. 수정 기준이나 필요한 실행 근거가 부족하면 **추가 확인 필요**로 표시합니다. 규칙 엔진이 판정을 저장한 뒤 AI가 그 근거와 대응 방향을 설명합니다. [판정 기준](docs/assessment.md) · [공식 파일과 실행 근거 검증](docs/package-verification.md)

## 시작하기

**로컬 실행**에는 Python 3.12, `uv`, Node.js 24와 npm이 필요합니다.

```bash
git clone https://github.com/Keeper-BM/cti-agent.git
cd cti-agent
python scripts/dev.py
```

실행기가 `.env` 생성, 의존성 설치, DB 마이그레이션을 마치면 API, Worker, 웹을 시작합니다. 기본 로컬 환경에서는 `.env`에 생성된 `DEV_API_TOKEN`으로 웹에 연결합니다. 팀 계정으로 운영하려면 `uv run python -m scripts.manage_users admin`으로 첫 관리자를 만들고, `.env`에서 `AUTH_MODE=accounts`로 바꾼 뒤 다시 실행합니다. [로컬 웹](http://127.0.0.1:5173) · [API 문서](http://127.0.0.1:8000/api/docs) · [계정 설정](docs/operations.md)

| 사용할 기능 | 설정 |
| --- | --- |
| 서버 연결 | 백엔드에 허용할 IP·포트와 SSH 인증키를 설정합니다. 웹의 **자산**에서 서버를 등록하고 SSH 프로필과 호스트 키 지문을 저장한 뒤 **SSH 연결 확인**을 누릅니다. [SSH 설정](docs/ssh-collection.md) |
| AI 설명과 질문 | 질문과 관련 분석 기록, 공식 자료 발췌를 외부 BAZE API에 전달합니다. 서버의 `.env`에 `LLM_API_KEY`를 추가하고 API와 Worker를 재시작합니다. 기본 모델은 `gpt-6-luna`이며, 규칙 기반 점검과 보고서는 AI 키 없이도 사용할 수 있습니다. [설정 예시](.env.example) |
| 정기 점검 | **분석 예약 → 새 예약**에서 SSH가 설정된 자산과 한국 표준시(KST) 기준 실행 시각을 지정합니다. 예약한 점검을 처리하려면 Worker가 실행 중이어야 합니다. [일괄 분석과 예약](docs/analysis-workspace.md) |

## 구성과 문서

웹은 React와 TypeScript, API는 FastAPI로 구현했습니다. Python Worker가 수집과 판정, 보고서 생성을 처리합니다. 로컬 개발 환경은 SQLite를, Docker Compose 배포는 PostgreSQL을 사용합니다. AI 질문의 기본 검색 방식은 TF-IDF이며 BGE-M3도 선택할 수 있습니다. [아키텍처](docs/architecture.md) · [검색 설정](docs/dense-retrieval.md)

- [Docker Compose와 환경 변수](docs/configuration.md) · [HTTPS 배포](docs/https-deployment.md)
- [보안 자료 수집](docs/security-sources.md) · [JSON·CSV 패키지 입력](docs/inventory-import.md) · [보고서](docs/reports.md)
- [개발 및 테스트](CONTRIBUTING.md) · [API 계약](docs/api-contracts.md) · [문서 전체 목록](docs/README.md)
