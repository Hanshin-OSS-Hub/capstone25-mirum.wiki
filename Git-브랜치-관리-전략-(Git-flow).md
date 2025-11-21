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

프론트엔드와 백엔드 개발자는 하나의 기능 개발을 위해 이 브랜치를 공유하며 함께 작업. (자세한 이유는 아래에)

개발이 완료되면 develop 브랜치로 Pull Request(PR).

브랜치명 예시: `feature/login`, `feature/kanban-board`

<br>

`fix/수정내용`: 🐛 버그 수정

develop 브랜치에서 발생한 버그를 수정할 때 사용합니다. develop에서 생성하고, 수정이 완료되면 develop으로 PR을 보냅니다.

브랜치명 예시: `fix/login-css-error`

<br>


## 자세한 이유 (모노 레포)
### 왜 하나의 feature 브랜치를 공유하나요?
> 내가 작업하지 않는 코드(프론트/백엔드)를 매번 pull 해야 하는 것이 비효율적으로 보일 수 있습니다.
하지만 이는 프로젝트의 안정성을 극적으로 높이는, 의도된 동작 방식입니다.

1. 항상 통합된 최신 상태 유지

> pull 할 때마다 내 컴퓨터에는 항상 최신 버전의 프론트엔드와 백엔드 코드가 함께 존재하게 됩니다.
이는 각자 자신의 컴퓨터에서 프론트엔드와 백엔드를 모두 실행시켜, 기능의 전체 흐름(End-to-End)을 미리 테스트해볼 수 있다는 강력한 장점을 가집니다.
"내 컴퓨터에서는 됐는데, 합치니까 안 돼요"라는 가장 흔한 문제를 원천적으로 방지합니다.

2. 버전 불일치 문제 원천 차단

> git pull 한 번으로 모든 코드가 항상 동일한 최신 버전으로 동기화되므로, 프론트엔드 개발자가 구버전의 백엔드 API를 기준으로 작업하는 등의 버전 불일치 문제가 발생할 수 없습니다.
이는 마치 자동차를 만들 때, 엔진과 차체를 하나의 공장에서 계속 맞춰보며 함께 만드는 것과 같습니다.