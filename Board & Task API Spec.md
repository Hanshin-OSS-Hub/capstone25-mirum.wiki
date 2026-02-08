# 📝 API Specification

## A. Board

### 0️⃣ 보드 관리 (Board CRUD)
프로젝트 내에 여러 개의 보드(예: 기획팀 보드, 개발팀 보드)를 운영할 경우 필요합니다.

*   **Create**: `POST /api/boards` (프로젝트 ID 포함)
*   **Read**: `GET /api/projects/{projectId}/boards` (보드 목록)
*   **Update**: `PUT /api/boards/{boardId}` (이름 수정 등)
*   **Delete**: `DELETE /api/boards/{boardId}` (보드 삭제 시 내부 Task 처리)

## B. Task

### 1️⃣ 작업 목록 조회 (Summary)
프로젝트(또는 보드)의 모든 작업을 요약해서 조회합니다.

*   **Endpoint**: `GET /api/tasks/{projectId}` (또는 `/api/projects/{projectId}/tasks`)
*   **Response Body**: `List<TaskSummaryDTO>`

```java
public class TaskSummaryDTO {
    // 작업 카드 기본 정보
    private Long taskId;          // 작업 카드 고유 ID
    private String title;         // 작업 카드 제목
    private String description;   // 작업 설명
    private String status;        // TODO, IN_PROGRESS, DONE, DELETED
    private List<String> tags;    // "tag1,tag2" -> ["tag1", "tag2"]

    // 날짜 정보
    private LocalDate createdAt;  // 생성일
    private LocalDate updatedAt;  // 수정일
    private LocalDate dueDate;    // 마감일
    
    // 담당자 정보
    private Long assigneeId;    
    private String assigneeName;
}
```

### 2️⃣ 작업 상세 조회 (Detail)
특정 작업의 전체 정보를 조회합니다.

*   **Endpoint**: `GET /api/task/{taskId}`
*   **Response Body**: `TaskDetailDTO`

```java
public class TaskDetailDTO {
    // 외래키
    private Long boardId;
    
    // 작업 카드 기본 정보
    private Long taskId;         // 작업 카드 고유 ID
    private String title;        // 작업 카드 제목
    private String description;  // 작업 설명
    private String status;       // TODO, IN_PROGRESS, DONE, DELETED
    private List<String> tags;   // "tag1,tag2" -> ["tag1", "tag2"]
    private String notes;        // 마크다운 전체 내용
    
    // 날짜 정보
    private LocalDate createdAt;  // 생성일
    private LocalDate updatedAt;  // 수정일
    private LocalDate dueDate;    // 마감일
    
    // 담당자 정보
    private Long assigneeId;
    private String assigneeName;
    private String assigneeProfileImage;
}
```

### 3️⃣ 작업 카드 생성
*   **Create**: `POST /api/task`

```java
public class TaskRequestDTO {
    // 외래키
    private Long boardId;       
    private Long projectId;     // 검증용

    // 작업 카드 기본 정보
    private Long taskId;         // 작업 카드 고유 ID
    private String title;        // 작업 카드 제목
    private String description;  // 작업 설명
    private String status;       // TODO, IN_PROGRESS, DONE, DELETED
    private List<String> tags;   // "tag1,tag2" -> ["tag1", "tag2"]
    private String notes;        // 마크다운 전체 내용
    
    private Long assigneeId;     // 담당자 지정
    private LocalDate dueDate;
}
```

### 4️⃣ 작업 카드 수정
*   **Update**: `PUT /api/task/{taskId}` (또는 `PATCH`)

```java
public class TaskUpdateRequestDTO {
    // 외래키
    private Long boardId;    
    private Long projectId;     // 검증용

    // 작업 카드 기본 정보
    private Long taskId;         // 작업 카드 고유 ID
    private String title;        // 작업 카드 제목
    private String description;  // 작업 설명
    private String status;       // TODO, IN_PROGRESS, DONE, DELETED
    private List<String> tags;   // "tag1,tag2" -> ["tag1", "tag2"]
    private String notes;        // 마크다운 수정 내용
    
    private Long assigneeId;     // 담당자 변경?
    private LocalDate dueDate;   // 마감일 변경
}
```

### 5️⃣ 작업 카드 삭제 (Soft Delete)
DB에서 완전히 지우지 않고 상태만 변경하여, 실수로 삭제했을 때 복구할 수 있도록 합니다.

*   **Endpoint**: `DELETE /api/tasks/{taskId}`
*   **Logic**:
    1.  해당 `taskId`의 `isDeleted` 값을 `true`로 업데이트합니다.
    2.  또는 `status`를 `DELETED`로 변경합니다. (둘 중 하나 선택)
    3.  목록 조회 API에서는 `isDeleted = false` 인 항목만 가져오도록 필터링합니다.

---
