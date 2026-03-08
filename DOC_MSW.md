# 🛠️ MSW (Mock Service Worker) 도입 및 고도화 보고서

## 1. 도입 배경 (Background)
- **초기 문제점:** `Home.jsx`, `Project.jsx` 등 주요 페이지 컴포넌트 내부에 테스트용 더미 데이터와 로직이 혼재되어 코드가 복잡해짐.
- **백엔드 의존성 제거:** 프론트엔드 컴포넌트 렌더링 테스트나 기능 개발을 할 때마다 매번 Spring Boot 서버를 실행해야 하는 번거로움이 있었음. API가 완성되지 않은 상태에서도 독립적인 개발 환경을 구축할 필요성 대두.
- **목표:** 백엔드 API가 완성되기 전까지 프론트엔드 개발을 막힘없이 진행하고, 실제 API와 유사한 환경을 구축.

## 2. 주요 구현 사항 (Key Implementations)

### 2.1 Centralized Mock Database (`src/mocks/database.js`)
- **싱글톤 패턴 적용:** ES Modules의 캐싱 특성을 활용하여, `database.js`에서 객체를 `export` 함으로써 애플리케이션 전역에서 **단일 메모리 인스턴스**를 공유하도록 구현.
- **데이터 구조:** `users`, `projects`, `deleted_projects`, `invitations` 배열을 관리하며 핸들러 간 데이터 일관성 보장.

### 2.2 도메인별 핸들러 구현 (`src/mocks/api/`)
- **공통 모듈 (`common.js`):** 응답 래퍼(`successResponse`) 및 토큰 유틸(`createToken`) 공통화.
- **인증 (`auth.js`):** 회원가입, 로그인, 토큰 재발급, **회원 탈퇴 방지(Constraint)** 로직 구현.
- **프로젝트 (`project.js`):**
    - **Soft Delete:** 삭제 시 `deleted_projects`로 이동 및 `isDeleted` 플래그 설정.
    - **Restore:** 복구 시 다시 `projects`로 이동.
    - **Leader 자동 할당:** 생성 시 토큰을 파싱하여 생성자를 리더로 등록.
- **멤버/초대 (`member.js`, `invitation.js`):** 초대 목록 조회, 수락/거절에 따른 멤버 추가 로직 구현.

## 3. 트러블 슈팅 (Troubleshooting)

### 3.1 데이터 동기화 실패 (Data Inconsistency)
- **증상:** `auth.js`(인증)와 `project.js`(프로젝트)가 서로 다른 로컬 변수를 사용하여, 회원가입 후 프로젝트 초대가 불가능하거나 유저 정보를 찾지 못하는 문제 발생.
- **원인:** 각 핸들러 파일에서 `let users = database.users` 형태로 **값 복사/별도 참조**를 사용하여 데이터가 공유되지 않음.
- **해결:** 모든 핸들러에서 `database.users`와 같이 **직접 참조**하는 방식으로 변경하여 싱글톤 인스턴스를 공유하도록 수정.

<del>
### 3.2 DELETE 요청 시 400 Bad Request
- **증상:** 멤버 추방/탈퇴 시 400 에러 발생.
- **원인:** 일부 환경에서 `DELETE` 메서드에 Body를 포함할 경우 처리가 불안정함.
- **해결:**
    - 방법 1: `POST .../delete` 형태로 메서드 변경.
    - 방법 2: Query Parameter (`?targetName=...`) 사용.
</del>

### 3.3 필드명 불일치
- **증상:** 초대 목록이 화면에 렌더링되지 않음.
- **원인:** Mock 데이터는 `invitedName`인데 컴포넌트는 `inviteeName`을 참조.
- **해결:** 컴포넌트(`MemberManagementModal.jsx`)의 매핑 로직 수정.

## 4. Mock API Code Reading Guide

이 가이드는 `src/mocks/api/` 폴더 내의 핸들러 코드를 처음 읽는 개발자가 로직을 빠르게 파악할 수 있도록 돕는 요약본입니다.

### 4.1 공통 패턴 (Common Patterns)

*   **응답 표준화 (Standardized Response):**
    *   모든 핸들러는 `common.js`의 `successResponse(data, status)`와 `errorResponse(message, status)`를 사용합니다.
    *   항상 `{ success: boolean, message: string, data: any }` 형태의 통일된 JSON 포맷을 반환하여 프론트엔드에서 일관된 처리가 가능합니다.

*   **싱글톤 DB (Singleton Database):**
    *   `database.js`에서 `export`된 `database` 객체를 직접 import하여 사용합니다.
    *   어떤 핸들러 파일에서 데이터를 수정하든(`push`, `splice` 등), 메모리 상의 동일한 객체를 참조하므로 모든 곳에 즉시 반영됩니다 (Data Sync).

*   **인증 미들웨어 흉내 (Auth Middleware Simulation):**
    *   각 핸들러 도입부에서 `Authorization` 헤더 유무를 체크합니다.
    *   `parseUsername(token)` 유틸리티를 사용하여 토큰에서 유저 ID를 추출하고, 이를 통해 인증 및 인가(Authorization)를 수행합니다.

### 4.2 파일별 핵심 로직 요약 (Key Logic by File)

#### 🔐 `auth.js` (인증 & 유저 관리)
*   **ID 생성 전략:** `Math.max(...ids) + 1` 방식을 사용하여, 유저 삭제 후 다시 생성할 때도 ID가 중복되지 않도록 안전하게 처리합니다.
*   **Cascade Constraint (탈퇴 방지):** 회원 탈퇴 요청 시, `database.projects`를 전수 조사하여 해당 유저가 멤버로 참여 중인 프로젝트가 하나라도 있으면 탈퇴를 막고 `409 Conflict` 에러를 반환합니다.

#### 📁 `project.js` (프로젝트 관리)
*   **Soft Delete (논리적 삭제):** 프로젝트 삭제 시 데이터를 완전히 지우지 않습니다. `isDeleted: true` 플래그를 설정하고 `deleted_projects` 배열로 이동시켜 복구 가능성을 열어둡니다.
*   **Restore (복구):** 복구 시 다시 `projects` 배열로 이동시키며, `updateDate`를 현재 시간으로 갱신하여 목록의 최신순 정렬에 반영되도록 합니다.
*   **Dynamic Query:** `GET /projects` 요청 시 쿼리 파라미터 `?deleted=true`의 유무에 따라 '활성 프로젝트'와 '삭제된 프로젝트'를 분기하여 반환합니다.

#### 👥 `member.js` (멤버 관리)
*   **Safe Delete:** 멤버 삭제 시 `DELETE` 메서드를 사용하지만, Body를 보내지 않고 Query Parameter (`?targetName=...`)를 사용하여 브라우저/프록시 호환성 문제를 원천 차단했습니다.
*   **Validation:** 초대 시 '이미 존재하는 멤버인지', '유효한 유저인지', '존재하는 프로젝트인지' 3단계 검증을 거칩니다.

#### 💌 `invitation.js` (초대장 관리)
*   **Filtering:** `GET /received` 호출 시 `invitedName === me` 조건으로 필터링하여, 나에게 온 초대만 정확히 보여줍니다.
*   **Transaction-like Operation:** 초대 수락 시 ①초대 상태 변경(`ACCEPTED`)과 ②프로젝트 멤버 추가가 동시에 이루어지도록 구현하여 데이터 무결성을 유지합니다.

## 5. 테스트 방법 및 기능 시나리오 (Test Scenarios)

### 🔑 테스트 계정 정보
- **기존 유저 (리더):** `qwer` / `1234`
- **신규 유저 (초대 대상):** `newbie` / `1234`

### 시나리오 1: Onboarding (프로젝트 생성)
1.  `newbie` 계정으로 로그인 (`POST /api/login`)
2.  새 프로젝트 생성 (`POST /api/project`)
    - 프로젝트명: `자유롭게 작성`****
3.  **✅ Check Point:**
    - 프로젝트 목록 화면에서 생성된 프로젝트 확인.
    - 생성된 프로젝트 상세 화면에서 멤버 목록 확인.
    - `newbie`가 **LEADER** 권한으로 등록되어 있는가?

### 시나리오 2: Collaboration (초대 및 수락)
*(MSW 환경 특성상 실시간 동기화가 되지 않으므로, 발송과 수락 과정을 분리하여 테스트합니다.)*

**2-1. 초대 발송 (리더 관점)**
1.  `qwer` 계정으로 로그인.
2.  `qwer`가 소유한 프로젝트의 멤버 관리 모달 열기.
3.  `newbie` 아이디 입력 후 초대 버튼 클릭 (`POST /api/invitations`).
4.  **✅ Check Point:**
    - "초대가 전송되었습니다" 알림(Toast/Alert)이 뜨는가?

**2-2. 초대 수락 (멤버 관점)**
1.  로그아웃 후 `newbie` 계정으로 로그인.
2.  헤더의 알림 아이콘 클릭하여 초대 목록 확인 (`GET /api/invitations/received`).
3.  `qwer`가 보낸 초대 확인 후 '수락' 클릭 (`POST .../accept`).
4.  **✅ Check Point:**
    - `newbie`의 대시보드(내 프로젝트 목록)에 `qwer`가 초대한 프로젝트가 추가되었는가?
    - 해당 프로젝트 멤버 목록에 `newbie`가 **MEMBER** 권한으로 추가되었는가?

### 시나리오 3: Soft Delete & Restore (삭제 및 복구)
1.  `qwer` 계정으로 로그인하여 본인의 프로젝트 삭제 (`DELETE`)
2.  대시보드 하단 "휴지통" 섹션 확인.
3.  삭제된 프로젝트의 "복구하기" 버튼 클릭 (`POST .../restore`)
4.  **✅ Check Point:**
    - 삭제한 프로젝트가 프로젝트가 사라지고, "내 프로젝트" 목록에서 사라지고 휴지통으로 이동하는가?
    - 휴지통에서 프로젝트가 사라지고, 다시 "내 프로젝트" 목록 상단에 나타나는가?
    - `updateDate`가 삭제 시점으로 갱신되고, 이를 기준으로 휴지통에서 최신순으로 정렬되었는가?


## 6. 향후 개선점 (Future Improvements)
- [ ] **토큰 고도화:** Base64 인코딩을 적용하여 실제 JWT 구조 모방.
- [ ] **미들웨어 도입:** 핸들러별 중복되는 인증 로직(`Authorization` 헤더 검사)을 고차 함수로 분리.

## 📘  JS 문법 및 개념 (Learned Concepts)

| 메서드 | 용도 | 예시 |
| :--- | :--- | :--- |
| **`find`** | 단일 요소 조회 | `database.users.find(u => u.id === 1)` |
| **`findIndex`** | 수정/삭제 위치 파악 | `database.projects.findIndex(p => p.id === 1)` |
| **`filter`** | 조건 검색 (목록) | `database.invitations.filter(i => i.status === 'INVITED')` |
| **`map`** | DTO 변환 | `projects.map(p => ({ id: p.id, name: p.name }))` |
| **`some`** | 존재 여부 확인 | `users.some(u => u.username === 'newbie')` |
| **`splice`** | 요소 삭제/추가 | `database.projects.splice(index, 1)` (인덱스 위치에서 1개 제거) |
