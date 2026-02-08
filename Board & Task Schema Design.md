# 📝 Board & Task Schema Design

## 1. 검토 및 제안 사항 (Review Notes)

### 💡 Entity 설계 관련
1. **Tag 관리 방식**:
    *   **Option A (권장)**: `Tag` 테이블을 별도로 두고 `TaskTag`로 다대다 연결 (검색 및 필터링 유리)
    *   **Option B (간편)**: `Task` 테이블에 `tags` 컬럼을 두고 문자열(`"Design,Frontend"`) 혹은 JSON으로 저장.
    *   *결론*: 일단 MVP 단계에서는 **Option B(문자열/JSON)** 로 진행하고 추후 고도화.
2. **MemberId (담당자)**:
    *   실시간 공동 작업(동시 편집)은 논외로 하더라도, **"누가 이 일을 하는가(Assignee)"** 는 필수 정보입니다.
    *   따라서 `Task`의 `memberId`는 유지하는 것을 추천합니다.
3. **Board의 역할**:
    *   프로젝트 하나당 보드가 하나라면 `Board` 엔티티 없이 `Project`와 `Task`를 직접 연결할 수도 있습니다.
    *   하지만 추후 "백로그", "스프린트 보드" 등 확장을 고려한다면 `Board` 엔티티 유지는 좋은 선택입니다.
4.  **Markdown 메모장**:
    *   Task 내부에 단순 설명(`description`) 외에 별도의 **메모장(`notes`)** 기능이 필요합니다.
    *   DB에는 마크다운 **텍스트 원문**을 `LONGTEXT` (MySQL 기준) 타입으로 저장합니다.
    *   메모장에 포함된 이미지는 별도 파일 서버에 업로드하고, 텍스트에는 `![이미지](URL)` 형태의 링크만 저장하는 것이 가볍고 효율적입니다.

---

## 2. Revised Schema (Entity)

### 📋 Board Entity
프로젝트 내의 작업 공간 (칸반 보드 등)

| Field Name | Type | Key | Description |
| :--- | :--- | :--- | :--- |
| `boardId` | Long | **PK** | 보드 고유 ID |
| `projectId` | Long | **FK** | 소속 프로젝트 ID |
| `memberId` | Long | FK | 보드 생성자/관리자 (Optional) |
| `title` | String | | 보드 이름 (예: 메인 보드) |

### 📝 Task Entity
개별 작업 카드

| Field Name | Type | Key | Description                              |
| :--- | :--- | :--- |:-----------------------------------------|
| `taskId` | Long | **PK** | 작업 고유 ID                                 |
| `boardId` | Long | **FK** | 소속 보드 ID                                 |
| `memberId` | Long | FK | 담당자 (Assignee)                           |
| `title` | String | | 작업 제목                                    |
| `description` | Text | | 작업 간단 설명                                 |
| `notes` | LongText | | **(New) 마크다운 메모장 원문**                    |
| `status` | Enum | | `TODO`, `IN_PROGRESS`, `DONE`, `DELETED` |
| `tags` | String | | 태그 (예: "Design, Urgent")                 |
| `createdAt` | DateTime | | 생성일                                      |
| `updatedAt` | DateTime | | 수정일                                      |
| `isDeleted` | Boolean | | **(New) 삭제 여부 (Soft Delete)**            |

---

## 3. 💡 Special Topic: 마크다운 메모장 구현 전략

### 1) 데이터 저장 방식
*   **DB**: `notes` 컬럼에 마크다운 문법이 포함된 문자열 그대로 저장합니다.
    *   예: `# 회의록\n- 안건 1\n- 안건 2`
*   **Frontend**: 조회 시 `react-markdown` 같은 라이브러리를 사용하여 렌더링합니다.

### 2) 이미지 처리 (Image Upload)
마크다운 작성 중 이미지를 붙여넣을 때의 처리 흐름입니다.

1.  **이미지 업로드 API**: 사용자가 이미지를 붙여넣으면 프론트엔드에서 즉시 이미지를 서버로 전송합니다.
    *   `POST /api/files/upload` (Multipart/form-data)
2.  **URL 반환**: 서버는 이미지를 S3나 로컬 스토리지에 저장하고, 접근 가능한 **URL**을 반환합니다.
    *   Return: `{ "url": "https://cdn.mirum.com/images/task-123-image.png" }`
3.  **마크다운 삽입**: 프론트엔드 에디터는 반환받은 URL을 이용해 마크다운 텍스트에 이미지 태그를 삽입합니다.
    *   `![설명](https://cdn.mirum.com/images/task-123-image.png)`
4.  **최종 저장**: 사용자가 '저장' 버튼을 누르면, 이미지 파일 자체가 아닌 **텍스트**(**URL 포함**)만 `Task` API로 전송됩니다.

## 4. 💡 Q&A: Tags & Board CRUD

### Q1. tags가 String 배열이라면 Entity에 어떻게 표현해?
JPA(Hibernate)를 사용한다면 `@ElementCollection`이나 `AttributeConverter`를 사용할 수 있습니다.

**방법 A: `@ElementCollection` (별도 테이블 생성)**
가장 정석적인 방법으로, `task_tags`라는 별도 테이블이 자동 생성되어 관리됩니다.
 ```java
 @ElementCollection
 @CollectionTable(name = "task_tags", joinColumns = @JoinColumn(name = "task_id"))
 @Column(name = "tag")
 private List<String> tags = new ArrayList<>();
 ```

**방법 B: `AttributeConverter` (단일 컬럼에 JSON/String 저장)**
DB에는 `"tag1,tag2"` 문자열로 저장하고, 자바에서는 `List<String>`으로 사용합니다. MVP 단계에서 간편합니다.
 ```java
 @Convert(converter = StringListConverter.class)
 private List<String> tags;
 ```

### Q2. 보드 자체에 대한 CRUD는 안필요해?
네, 필요합니다! 프로젝트 생성 시 기본 보드(Main Board)가 하나 생성되더라도, 추후 **"백로그"**, **"아카이브"**, **"스프린트 보드"** 등으로 확장하려면 보드에 대한 CRUD API도 있어야 합니다.