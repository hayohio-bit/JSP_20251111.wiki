# JSP 학습 위키

이 위키는 `JSP_20251111` 레포지토리의 실습 프로젝트(`web-study-01` ~ `web-study-11`)를 기준으로, JSP 기반 웹 개발에 필요한 기술 스택 전체를 단계별로 정리한 문서입니다. 각 문서는 개념 설명과 함께 이 레포지토리에 실제로 존재하는 코드를 근거로 제시합니다.

## 이 레포지토리의 기술 스택

아래 표의 버전은 레포지토리에 포함된 설정 파일과 라이브러리 파일을 직접 확인한 결과입니다.

| 구성 요소 | 버전 | 확인한 근거 |
|-----------|------|-------------|
| Java | 21 | `web-study-*/.settings/org.eclipse.wst.common.project.facet.core.xml` 의 `<installed facet="java" version="21"/>` |
| WAS (웹 애플리케이션 서버) | Apache Tomcat 9.0 | 같은 파일의 `<runtime name="Apache Tomcat v9.0"/>`, `Servers/Tomcat v9.0 Server at localhost-config/` |
| Servlet 사양 | 4.0 | `WEB-INF/web.xml` 의 `version="4.0"`, 프로젝트 패싯 `jst.web 4.0` |
| JSP 사양 | 2.3 | Tomcat 9.0 이 구현하는 사양 (Apache Tomcat 공식 버전 대조표) |
| EL (Expression Language) 사양 | 3.0 | 같은 대조표 |
| 패키지 네임스페이스 | `javax.*` | 모든 서블릿 소스의 `import javax.servlet.*` |
| JSTL | 1.1.2 (Jakarta Taglibs Standard) | `WEB-INF/lib/jstl.jar`, `standard.jar` 의 `META-INF/MANIFEST.MF` 에 기재된 `Implementation-Version: 1.1.2` |
| Oracle JDBC 드라이버 | `ojdbc8-23.2.0.0.jar` | `web-study-08`, `web-study-09` 의 `WEB-INF/lib/` |
| MySQL JDBC 드라이버 | `mysql-connector-j-8.3.0.jar` | `web-study-10`, `web-study-10_11`, `web-study-11` 의 `WEB-INF/lib/` |
| 파일 업로드 라이브러리 | `cos.jar` (`com.oreilly.servlet.MultipartRequest`) | `web-study-10` 이후 프로젝트의 `WEB-INF/lib/`, jar 내부 클래스 목록 |
| IDE | Eclipse IDE for Enterprise Java and Web Developers | `.project`, `.settings/`, `.metadata/` |

> **Tomcat 9 와 Tomcat 10 이상의 차이를 먼저 확인하십시오.** Tomcat 9 는 `javax.servlet` 패키지를 사용하고, Tomcat 10.1 이상은 `jakarta.servlet` 패키지를 사용합니다. 이 레포지토리의 코드를 Tomcat 10 이상에서 실행하면 `ClassNotFoundException` 이 발생합니다. 자세한 내용은 [[01-Environment-Setup]] 문서에 정리했습니다.

## 학습 순서

아래 순서는 앞 문서의 개념을 뒤 문서가 전제하도록 배열했습니다. 처음 학습한다면 번호 순서대로 읽으십시오.

### 1부. 기반

1. [[01-Environment-Setup]] — JDK, Eclipse, Tomcat 설치와 동적 웹 프로젝트 구조
2. [[02-Web-Basics]] — HTTP 요청과 응답, GET 과 POST, 컨텍스트 경로, `WEB-INF` 의 의미
3. [[03-Servlet]] — 서블릿 생명주기, `HttpServlet` 상속, URL 매핑, 파라미터 처리

### 2부. JSP 문법

4. [[04-JSP-Basics]] — JSP 가 서블릿으로 번역되는 과정, 스크립팅 요소, 지시자
5. [[05-Implicit-Objects-and-Scope]] — 9 개 내장 객체와 4 대 스코프
6. [[06-Action-Tags-and-JavaBeans]] — 액션 태그와 자바빈즈 규약
7. [[07-Page-Navigation]] — `forward` 와 `sendRedirect` 의 차이

### 3부. 상태 관리와 표현 계층

8. [[08-Session-and-Cookie]] — 세션과 쿠키를 이용한 로그인 구현
9. [[09-EL]] — Expression Language
10. [[10-JSTL]] — JSTL Core, Formatting, Functions

### 4부. 데이터베이스와 아키텍처

11. [[11-JDBC]] — JDBC 연결, `PreparedStatement`, DAO 와 DTO 분리
12. [[12-MVC-Model2]] — Model 1 과 Model 2, 프런트 컨트롤러, Action 패턴
13. [[13-File-Upload]] — `cos.jar` 를 이용한 파일 업로드
14. [[14-Filter-Listener-Error]] — 필터, 리스너, 에러 페이지 처리

### 5부. 실습과 정리

15. [[15-Project-Walkthrough]] — `web-study-01` ~ `web-study-11` 각 프로젝트 해설
16. [[16-Learning-Roadmap]] — 학습 방법, 단계별 점검 목록, 이후 진로
17. [[17-Troubleshooting]] — 자주 발생하는 오류와 해결 절차
18. [[18-Reference]] — 용어집과 참고 자료

## 이 위키를 사용하는 방법

- **개념을 처음 배울 때**: 해당 번호의 문서를 읽고, 문서 끝의 "레포지토리에서 확인하기" 절에 적힌 파일을 Eclipse 에서 열어 직접 실행합니다.
- **문법이 기억나지 않을 때**: [[18-Reference]] 의 용어집이나 [[09-EL]], [[10-JSTL]] 의 표를 참조합니다.
- **오류가 발생했을 때**: [[17-Troubleshooting]] 에서 오류 메시지로 검색합니다.

## 레포지토리의 README 와의 관계

레포지토리 루트의 `README.md` 에도 JSP 문법 요약이 있습니다. `README.md` 는 한 화면에서 훑어보는 요약표의 역할을 하고, 이 위키는 개념의 동작 원리와 실습 코드 연결을 담당합니다. 두 문서의 내용이 어긋나는 경우에는 위키를 기준으로 삼으십시오. 위키는 라이브러리 파일의 실제 버전을 확인한 뒤 작성했습니다.
