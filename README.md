<div align="center">

# AI 결재서류 자동작성

**DOCX 양식에 요청 내용과 영수증 정보를 채워 결재서류 초안을 만드는 웹서비스**

![React 18](https://img.shields.io/badge/React-18-087EA4?style=flat-square&logo=react&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![Claude API](https://img.shields.io/badge/Claude-API-D97757?style=flat-square)
![SQLAlchemy](https://img.shields.io/badge/SQLAlchemy-SQLite-B7472A?style=flat-square)

[공개 데모](https://claude-work-automation.vercel.app/) · [주요 기능](#주요-기능) · [문서 작성 흐름](#문서-작성-흐름) · [로컬 실행](#로컬-실행)

</div>

---

## 프로젝트 소개

기업에서 결재서류를 작성할 때는 영수증에서 필요한 정보를 옮기고, 사내 양식의 입력란을 채우고, 작성자의 부서와 업무에 맞는 결재선을 확인해야 합니다. 이 프로젝트는 그 과정을 웹 화면 하나로 연결합니다. **Claude API**로 요청 내용과 영수증 이미지에서 양식에 필요한 값을 추출하고, 등록된 결재 규칙을 바탕으로 결재선을 구성합니다. 작성자는 생성된 문서를 미리 보고 수정할 수 있습니다.

Claude Code를 활용한 업무 자동화 프로젝트이며, 웹서비스에서 문서와 이미지를 분석하는 호출은 백엔드에서 Claude API로 처리합니다.

## 주요 기능

| 기능 | 사용자가 할 수 있는 일 |
| --- | --- |
| 교육용 자동작성 | DOCX 양식을 업로드해 입력 필드를 분석하고, 자연어 설명과 영수증 이미지로 문서 초안을 만들어 봅니다. |
| 양식 관리 | DOCX를 HTML로 미리 보고, 입력 위치와 필드 매핑을 지정해 재사용할 양식으로 등록합니다. |
| 조직도 관리 | 조직원을 직접 등록하거나 조직도 이미지에서 추출한 조직원 정보를 미리 본 뒤 저장합니다. |
| 양식 규칙 관리 | 양식별 결재 규칙을 등록하거나 결재 가이드 PDF에서 추출한 규칙 초안을 검토해 저장합니다. |
| 결재서류 작성 | 저장된 양식을 선택하고 요청 내용, 작성자, 부서와 영수증 이미지를 입력합니다. 서비스가 양식에 값을 채우고 결재선과 수신자 정보를 구성합니다. |
| 문서 관리 및 이메일 | 작성한 문서를 목록에서 열어 수정하거나 삭제합니다. SMTP를 설정하면 편집한 문서를 이메일로 보낼 수 있습니다. |

## 문서 작성 흐름

```mermaid
flowchart TD
    T["DOCX 양식 변환·필드 매핑"]
    R["조직원·결재 규칙 등록"]
    U["요청 내용·영수증 입력"]
    A["Claude API로 입력값 추출"]
    D["양식 채우기·결재선 적용"]
    E["문서 미리보기·편집"]
    T --> D
    R --> D
    U --> A --> D --> E
```

- **양식과 입력값 매핑**을 저장해 같은 양식으로 여러 문서를 작성할 수 있게 했습니다.
- **결재선은 등록된 조직원과 결재 규칙을 조회**해 구성합니다. 이미지와 PDF에서 AI가 읽어낸 결과는 미리보기에서 확인한 뒤 등록합니다.
- **문서 작성과 이메일 발송**을 별도 단계로 구성해, 생성된 HTML을 확인하고 수정한 뒤 발송할 수 있게 했습니다.

## 기술 스택 및 구조

| 영역 | 기술 및 위치 |
| --- | --- |
| 프론트엔드 | React 18, Vite 5, Tailwind CSS 3 · [`frontend/src`](./frontend/src) |
| 백엔드 | Python, FastAPI, Uvicorn · [`backend/main.py`](./backend/main.py) |
| AI 연동 | Anthropic SDK, Claude API · [`backend/claude_service.py`](./backend/claude_service.py) |
| 문서 처리 | DOCX 변환 및 HTML 양식 처리 · [`docx_converter.py`](./backend/docx_converter.py), [`template_utils.py`](./backend/template_utils.py) |
| 데이터 저장 | SQLAlchemy, 로컬 기본 SQLite · [`backend/database.py`](./backend/database.py) |
| 배포 | Vercel 프론트엔드, Koyeb 백엔드 · [공개 데모](https://claude-work-automation.vercel.app/) |

<details>
<summary>주요 API 보기</summary>

| 메서드 | 경로 | 용도 |
| --- | --- | --- |
| POST | `/api/templates/preview-fields` | DOCX 양식 분석 및 필드 미리보기 |
| POST | `/api/templates/save-with-fields` | 필드 매핑과 함께 양식 저장 |
| POST | `/api/org-members/preview-image` | 조직도 이미지에서 조직원 정보 추출 |
| POST | `/api/approval-rules/preview-guide` | 결재 가이드 PDF에서 규칙 초안 추출 |
| POST | `/api/education/generate-once` | 교육용 문서 자동작성 |
| POST | `/api/process` | 등록된 양식과 결재 규칙을 사용해 문서 생성 및 저장 |
| GET | `/api/generated-documents` | 생성한 문서 목록 조회 |
| POST | `/api/send-email` | 편집된 결재서류 이메일 발송 |

</details>

## 로컬 실행

### 1. 저장소 내려받기

```powershell
git clone https://github.com/jykang712/claude_work_automation.git
cd claude_work_automation
```

### 2. 백엔드 실행

Python을 준비하고, 저장소 루트에서 아래 명령을 실행합니다.

```powershell
cd backend
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
```

Claude 기능을 쓰려면 `backend/.env` 파일에 API 키를 설정합니다. 실제 키는 Git에 커밋하지 않습니다.

```dotenv
ANTHROPIC_API_KEY=your_anthropic_api_key
FRONTEND_ORIGIN=http://localhost:5173
```

```powershell
.\.venv\Scripts\python.exe -m uvicorn main:app --reload --port 8000
```

- API 문서는 [http://localhost:8000/docs](http://localhost:8000/docs)에서 확인할 수 있습니다.
- `DATABASE_URL`을 생략하면 백엔드 실행 위치에 SQLite 파일 `templates.db`를 사용합니다.
- 실제 이메일 발송에는 `SMTP_HOST`, `SMTP_PORT`, `SMTP_USER`, `SMTP_PASS`를 설정합니다. `SMTP_FROM`은 선택 사항입니다. SMTP 미설정 시 서버는 문서의 발송 상태만 갱신합니다.

### 3. 프론트엔드 실행

Node.js와 npm을 준비합니다. 새 터미널을 열고 저장소 루트에서 아래 명령을 실행합니다.

```powershell
cd frontend
Copy-Item .env.example .env
npm ci
npm run dev
```

[http://localhost:5173](http://localhost:5173)으로 접속합니다. 예제 환경 파일의 `VITE_API_BASE` 기본값은 `http://localhost:8000`입니다.

### 4. 처음 사용하기

**교육용 자동작성** 탭에서 테스트용 DOCX를 올리고 **AI로 양식 분석**을 선택합니다. 분석 결과를 확인한 뒤 테스트용 요청 내용과 영수증 이미지로 초안을 만들어 봅니다. 양식과 결재 규칙을 저장해 다시 사용하려면 **양식 관리 → 조직도 관리 → 양식 규칙 관리 → 결재서류 작성** 순서로 진행합니다. 공개 데모에서는 가상 이름과 테스트용 문서를 사용하세요.

<!-- 실제 화면을 추가할 때 docs/images/demo.png를 커밋하고 아래 줄을 주석 밖에 넣으세요.
![AI 결재서류 자동작성 화면](./docs/images/demo.png)
-->
