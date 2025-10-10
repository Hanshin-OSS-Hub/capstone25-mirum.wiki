# 1. 브랜치 전략 (Branching Strategy)

```
main/  <- Git 레포지토리의 최상위(root) 폴더
│
├── .github/
│   ├── ISSUE_TEMPLATE/
│   │   ├── feature-request.md
│   │   └── bug-report.md
│   └── PULL_REQUEST_TEMPLATE.md
│
├── backend/  <- 백엔드 프로젝트 폴더
│   ├── src/
│   ├── build.gradle  (또는 pom.xml 등)
│   └── README.md     (백엔드 개발 환경 세팅 방법)
│
├── frontend/  <- 프론트엔드 프로젝트 폴더
│   ├── src/
│   ├── public/
│   ├── package.json
│   └── README.md     (프론트엔드 개발 환경 세팅 방법)
│
├── docs/      <- 기획, 디자인, 회의록 등 문서 폴더 (선택 사항)
│   └── weekly-meeting-2025-10-10.md
│
├── .gitignore <- 공통 .gitignore 파일
└── README.md  <- 프로젝트 전체 소개 파일
```

### - main<br>
안정된 버전만을 관리하는 브랜치. develop 브랜치에서 테스트 후 병합(Merge)<br>
### - develop<br>
모든 기능 개발은 이 브랜치에서.<br>
### - feature/[기능이름 - 이슈번호]<br>
새로운 기능을 개발할 때 사용하는 브랜치. develop 브랜치에서 생성, 개발이 완료되면 develop 브랜치로 Pull Request.<br>
예시: feature/login-ui, feature/task-card-api<br>
### - fix/[수정내용 - 이슈번호]<br>
버그 수정할 때 사용하는 브랜치.<br>
## ⚠️ 중요<br>
main과 develop 브랜치에는 절대로 **직접 커밋(Commit)하지 않습니다.**<br>


# 2. 커밋 메시지 규칙 (Commit Message Convention)

**타입: 제목**

타입 종류

feat - 새로운 기능 추가<br>
fix - 버그 수정<br>
docs - 문서 수정 (README.md 등)<br>
refactor - 코드 리팩토링 (기능 변경 없이 코드 구조 개선)<br>
test - 테스트 코드 추가 또는 수정<br>
chore - 기타 등등 (코드 포맷팅, 세미콜론 etc.)<br>

예시<br>
feat: 로그인 페이지 UI 구현<br>
fix: 칸반보드 카드 이동 시 발생하는 렌더링 오류 수정<br>
docs: 팀 그라운드 룰에 Git 규칙 추가<br>


# 3. Pull Request (PR) 규칙

명확한 제목: 어떤 기능에 대한 PR인지 알 수 있도록 작성하기. (보통 대표 커밋 메시지와 동일)<br>
리뷰어 지정: 팀장 포함 최소 2명 이상의 팀원을 리뷰어(Reviewer)로 지정하기.<br>
지정된 리뷰어의 승인(Approve)을 받은 후 Merge 전에 **반드시 카톡에 알리기** --> Merge 이후에는 되돌리기 힘들어요 ㅠㅠ<br>
PR을 생성한 본인이 직접 병합(Merge). 