# 1. 브랜치 전략 (Branching Strategy)

```
mirum-project/                          <- 📂 최상위 레포지토리 폴더
├── .github/                            <- 📂 GitHub 템플릿 및 워크플로우
│
├── backend/                            <- 📂 Java Spring 백엔드 프로젝트
│   ├── build.gradle (or pom.xml)
│   └── src/
│       ├── main/
│       │   ├── java/
│       │   │   └── com/mirum/project/  <- ☕️ 소스 코드
│       │   └── resources/              <- 📄 설정 파일 (application.yml)
│       └── test/
│           └── java/
│               └── com/mirum/project/  <- 🧪 백엔드 테스트 코드
│
├── frontend/                           <- 📂 React 프론트엔드 프로젝트
│   ├── package.json
│   ├── public/
│   │   └── index.html
│   └── src/
│       ├── __tests__/                  <- 🧪 프론트엔드 테스트 코드
│       ├── components/        
│       ├── pages/
│       └── App.js
│
├── .gitignore                          <- 🚫 버전 관리 제외 목록
└── README.md                           <- 📖 프로젝트 전체 소개
```
## ⚠️ 중요<br>
main과 develop 브랜치에는 절대로 **직접 커밋(Commit)하지 않습니다.**
---
<br>

`main`: 🌳 출시 가능한 최종 버전

오직 배포 가능한 안정된 버전만을 관리하는 브랜치. develop 브랜치에서 최종 테스트 후 병합(Merge)

<br>

`develop`: 🛠️ 다음 버전 개발의 중심

모든 기능 개발이 완료되면 이곳으로 통합(merge).

팀의 메인 개발 라인.

<br>

`feature/기능이름`: ✨ 새로운 기능 개발

새로운 기능을 개발할 때 사용하는 브랜치. 항상 develop 브랜치에서 생성.

프론트엔드와 백엔드 개발자는 하나의 기능 개발을 위해 이 브랜치를 공유하며 함께 작업. (자세한 이유는 아래 '4. 핵심 원칙' 참고)

개발이 완료되면 develop 브랜치로 Pull Request(PR).

브랜치명 예시: `feature/login`, `feature/kanban-board`

<br>

`fix/수정내용`: 🐛 버그 수정

develop 브랜치에서 발생한 버그를 수정할 때 사용합니다. develop에서 생성하고, 수정이 완료되면 develop으로 PR을 보냅니다.

브랜치명 예시: `fix/login-css-error`

<br>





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