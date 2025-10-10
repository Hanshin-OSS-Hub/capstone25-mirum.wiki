제목 예시: [Frontend] CORS 정책 위반 에러 발생

- **발생일:** 2025-10-10
- **작성자:** 김미룸
- **난이도:** ★★★☆☆ (3/5)
- **상태:** 해결 완료
- **키워드:** `#Frontend`, `#CORS`, `#Network`, `#Axios`
---

### 겪고 있는 문제 (The Problem)

> - **어떤 작업을 하던 중**에 문제가 발생했는지 구체적인 상황을 작성해주세요.
> - **무엇을 기대했는지**(Expected)와 **실제로 나타난 현상**(Actual)을 비교하여 설명해주세요.
> - 화면에 나타난 **에러 메시지 전문**이 있다면 그대로 복사해서 붙여넣어 주세요.

 예시: 로컬 환경에서 프론트엔드(React) 서버를 띄우고, 백엔드 API 서버로 로그인 요청(Axios)을 보냈으나, 브라우저 콘솔에 CORS(Cross-Origin Resource Sharing) 정책 위반 에러가 발생하며 요청이 실패함.

<br>

### 시도해본 것들 (What I've Tried)

> 문제 해결을 위해 시도했던 방법들을 순서대로 기록합니다. (성공 여부와 관계없이)

1.  프론트엔드 `package.json`에 `"proxy": "http://백엔드주소"` 추가 후 재시작 -> 실패.
2.  Axios 요청 헤더에 `Access-Control-Allow-Origin: *` 추가 -> 브라우저에서 차단되어 실패.
3.  백엔드 서버 측에서 모든 요청을 허용하도록 설정하는 방법을 구글링함.

<br>

### 원인 분석 (Root Cause Analysis)

> 문제의 근본적인 원인을 분석하고 기록합니다.

- 브라우저는 보안상의 이유로, 기본적으로 스크립트에서 시작된 cross-origin HTTP 요청을 제한함. (SOP - Same-Origin Policy)
- 현재 프론트엔드 서버(`http://localhost:3000`)와 백엔드 서버(`http://localhost:8080`)의 Origin(Port)이 다르기 때문에, 백엔드 서버에서 명시적으로 프론트엔드 서버의 요청을 허용해 주지 않으면 브라우저가 요청을 차단하는 것이 정상적인 동작임.

<br>

### 해결 방법 (Solution)

> 최종적으로 문제를 해결한 방법을 구체적으로 작성합니다. (코드 블록 적극 활용)

- 백엔드(Spring Boot) 서버의 CORS 정책을 설정하여, 특정 Origin의 요청을 허용하도록 변경함.

1.  `WebConfig` 클래스 생성
2.  `addCorsMappings` 메소드를 오버라이드하여 CORS 설정 추가

```java
@Configuration
public class WebConfig implements WebMvcConfigurer {

    @Override
    public void addCorsMappings(CorsRegistry registry) {
        registry.addMapping("/**") // 모든 요청에 대해
                .allowedOrigins("http://localhost:3000") // 프론트엔드 서버 주소 허용
                .allowedMethods("GET", "POST", "PUT", "DELETE", "PATCH")
                .allowedHeaders("*")
                .allowCredentials(true);
    }
}
```

<br>

### 참고 자료 (References)

> 문제 해결에 도움이 되었던 블로그, 공식 문서, Stack Overflow 링크 등을 첨부합니다.

- [Spring Boot CORS 설정 방법](https://www.google.com/search?q=%EB%A7%81%ED%81%AC...)

- [MDN - CORS (Cross-Origin Resource Sharing)](https://www.google.com/search?q=%EB%A7%81%ED%81%AC...)


