# 17. 자주 겪는 오류와 해결

실습 중 마주치는 오류를 증상별로 정리했습니다. 오류 메시지의 일부를 이 문서에서 검색해 해당 항목을 찾으십시오.

## 0. 원인을 좁히는 순서

무엇을 고칠지 정하기 전에 다음 순서로 범위를 좁히십시오. 이 과정을 건너뛰고 코드를 고치기 시작하면 시간이 더 걸립니다.

1. **오류가 화면에 표시됩니까, 아니면 화면은 정상인데 값만 잘못 나옵니까?** 전자라면 2 번, 후자라면 4 번으로 가십시오.
2. **HTTP 상태 코드를 확인하십시오.** 404 는 경로 문제, 500 은 서버 코드의 예외, 405 는 메서드 불일치입니다.
3. **Eclipse 의 Console 뷰를 확인하십시오.** 500 오류의 실제 원인은 여기에 스택 트레이스로 기록됩니다. 자기가 작성한 클래스 이름이 처음 나오는 줄의 행 번호가 문제 지점입니다.
4. **브라우저 개발자 도구(`F12`)의 Network 탭을 확인하십시오.** 요청이 실제로 어떤 URL 로, 어떤 파라미터와 함께 전송되었는지 확인할 수 있습니다.

---

## 1. 서버가 기동되지 않음

### 1.1 `Address already in use: bind` / `Port 8080 required by Tomcat is already in use`

**원인**: 8080 포트를 다른 프로그램이 이미 사용하고 있습니다. 이전에 실행한 Tomcat 이 완전히 종료되지 않은 경우가 가장 흔합니다.

**조치**

먼저 그 포트를 쓰는 프로세스를 확인합니다.

```bash
# Windows
netstat -ano | findstr :8080
```

출력의 마지막 열이 프로세스 ID 입니다. 작업 관리자의 세부 정보 탭에서 그 ID 를 찾아 종료하거나, 다음 명령으로 종료합니다.

```bash
taskkill /F /PID <프로세스ID>
```

다른 프로그램이 그 포트를 계속 써야 한다면 Tomcat 의 포트를 바꾸십시오. Servers 뷰에서 서버를 더블클릭해 `HTTP/1.1` 의 Port 를 수정하거나, `Servers/Tomcat v9.0 Server at localhost-config/server.xml` 의 `<Connector port="8080" ...>` 을 수정합니다.

### 1.2 `Server Tomcat v9.0 Server at localhost failed to start`

**원인**: 여러 가지가 있으므로 Console 뷰를 확인해야 합니다. 자주 보는 것은 다음과 같습니다.

| Console 의 메시지 | 원인 |
|-------------------|------|
| `java.lang.UnsupportedClassVersionError` | 컴파일에 쓴 Java 버전이 서버의 JRE 버전보다 높음 |
| `The APR based Apache Tomcat Native library ... was not found` | 경고일 뿐이며 기동 실패의 원인이 아님 |
| `Error configuring application listener` | `web.xml` 에 선언한 리스너 클래스를 찾지 못함 |

**조치**: 서버를 오른쪽 클릭해 `Clean...` 을 실행한 뒤 다시 기동하십시오. 그래도 실패하면 프로젝트를 `Project` → `Clean` 으로 재컴파일합니다.

### 1.3 서버 시작 시간 초과

**원인**: 기본 제한 시간(45 초) 안에 기동을 마치지 못했습니다. 느린 장비에서 발생합니다.

**조치**: Servers 뷰에서 서버를 더블클릭하고 `Timeouts` 항목의 Start 값을 늘리십시오.

---

## 2. 404 Not Found

### 2.1 JSP 파일을 찾지 못함

**확인 순서**

1. 주소창의 컨텍스트 경로가 프로젝트 이름과 일치합니까? (`/web-study-11/...`)
2. 파일이 `src/main/webapp` 아래에 있습니까? `src/main/java` 아래에 만들었다면 웹에서 접근할 수 없습니다.
3. 파일 이름의 대소문자가 정확합니까? Windows 파일 시스템은 대소문자를 구분하지 않지만, 서블릿 컨테이너는 구분합니다.
4. 경로에 `WEB-INF` 가 포함되어 있지 않습니까? `WEB-INF` 아래의 자원은 브라우저가 직접 요청할 수 없습니다.

### 2.2 서블릿을 찾지 못함

**확인 순서**

1. `@WebServlet("/add")` 의 값과 요청 URL 이 일치합니까? 앞의 `/` 가 빠지면 배포 시점에 오류가 발생합니다.
2. 서블릿 클래스가 컴파일되었습니까? `build/classes` 또는 배포 디렉터리의 `WEB-INF/classes` 아래에 `.class` 파일이 있는지 확인하십시오.
3. 프로젝트를 서버에 추가했습니까? Servers 뷰에서 서버를 펼쳐 프로젝트가 목록에 있는지 확인합니다.
4. 서블릿 클래스를 새로 만들었거나 매핑을 수정했다면 **서버를 재기동해야 합니다.** JSP 와 달리 Java 클래스는 자동으로 다시 적재되지 않습니다.

### 2.3 CSS 와 이미지가 적용되지 않음

**원인**: 상대 경로로 지정한 CSS 가 현재 요청 URL 을 기준으로 해석되기 때문입니다.

```jsp
<%-- boardList.jsp 안에서 --%>
<link rel="stylesheet" type="text/css" href="css/board.css">
```

`boardList.jsp` 를 직접 요청하면 `/web-study-11/board/css/board.css` 를 찾아 404 가 됩니다. 실제 파일은 `/web-study-11/css/board.css` 에 있습니다.

**조치**: 컨텍스트 경로를 기준으로 지정하십시오.

```jsp
<link rel="stylesheet" type="text/css"
      href="${pageContext.request.contextPath}/css/board.css">
```

`forward` 로 도달한 경우에는 브라우저가 인식하는 URL 이 컨트롤러의 URL (`/web-study-11/BoardServlet`) 이므로, 상대 경로의 기준이 또 달라집니다. **정적 자원 경로는 항상 `${pageContext.request.contextPath}` 로 시작하도록 작성하십시오.**

---

## 3. 405 Method Not Allowed

**메시지**: `HTTP Status 405 – Method Not Allowed`

**원인**: 폼이 POST 로 전송했는데 서블릿에 `doPost()` 가 없거나, 반대의 경우입니다. `HttpServlet` 이 제공하는 기본 `doGet()`, `doPost()` 가 405 를 응답하도록 구현되어 있습니다.

**조치**: 해당 메서드를 추가하십시오. 두 방식을 같게 처리한다면 다음 형태로 충분합니다.

```java
protected void doPost(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
    doGet(request, response);
}
```

`@Override` 를 붙였는데 오류가 난다면 메서드 시그니처의 철자를 확인하십시오. `doPost` 를 `doPOST` 로 적으면 재정의가 아니라 새 메서드가 되어 호출되지 않습니다.

---

## 4. 500 Internal Server Error

500 오류는 서버 코드에서 예외가 발생했다는 뜻이며, 그 자체로는 원인을 알려 주지 않습니다. **반드시 Console 뷰의 스택 트레이스를 확인하십시오.**

### 4.1 `java.lang.NullPointerException`

가장 흔한 예외이며, `null` 인 참조로 메서드를 호출하거나 필드에 접근할 때 발생합니다.

| 전형적인 원인 | 확인할 것 |
|---------------|-----------|
| `request.getParameter("name")` 이 `null` | 폼의 `name` 속성 철자, Network 탭의 Payload |
| `request.getAttribute("key")` 가 `null` | 컨트롤러를 거치지 않고 JSP 를 직접 실행했는지 |
| `session.getAttribute("loginUser")` 가 `null` | 로그인하지 않은 상태로 접근했는지 |
| `command.equals(...)` 에서 `command` 가 `null` | `command` 파라미터 없이 서블릿을 호출했는지 |

**예방하는 작성 습관**

```java
// 문자열 비교에서는 null 일 가능성이 없는 쪽을 앞에 둡니다.
if ("board_list".equals(command)) { ... }

// 형변환 전에 null 을 확인합니다.
Object obj = session.getAttribute("loginUser");
if (obj != null) {
    MemberVO mvo = (MemberVO) obj;
}
```

### 4.2 `java.lang.NumberFormatException: For input string: ""` 또는 `null`

**원인**: `Integer.parseInt()` 에 숫자로 변환할 수 없는 값이 전달되었습니다. 입력란을 비워 두고 전송했거나 파라미터 자체가 없는 경우입니다.

**조치**

```java
String ageParam = request.getParameter("age");
int age = 0;
if (ageParam != null && ageParam.matches("\\d+")) {
    age = Integer.parseInt(ageParam);
}
```

레포지토리의 `web-study-08/src/main/webapp/02_addMember.jsp` 에 같은 형태의 방어 코드가 있으니 참고하십시오.

### 4.3 `java.lang.ClassNotFoundException: com.mysql.cj.jdbc.Driver`

**원인**: JDBC 드라이버 jar 가 실행 시점의 클래스 경로에 없습니다.

**조치**

1. `mysql-connector-j-8.3.0.jar` 가 `src/main/webapp/WEB-INF/lib/` 안에 있는지 확인합니다.
2. Eclipse 의 `Build Path` 에만 추가하고 `WEB-INF/lib` 에 복사하지 않으면 **컴파일은 성공하지만 실행 시점에 이 오류가 발생합니다.** 컴파일 시점의 클래스 경로는 Eclipse 가, 실행 시점의 클래스 경로는 Tomcat 이 구성하기 때문입니다.
3. jar 를 추가한 뒤에는 서버를 재기동하십시오.

Oracle 을 쓰는 프로젝트에서 같은 오류가 나면 `ojdbc8-23.2.0.0.jar` 를 확인하고, 클래스 이름이 `oracle.jdbc.driver.OracleDriver` 인지 확인합니다.

### 4.4 `java.sql.SQLException: Access denied for user 'jdbctest'@'localhost'`

**원인**: 데이터베이스 계정이 없거나 비밀번호가 다릅니다.

**조치**: MySQL 에 접속해 계정과 권한을 확인하십시오.

```sql
create user 'jdbctest'@'localhost' identified by '1234';
grant all privileges on edudb.* to 'jdbctest'@'localhost';
flush privileges;
```

### 4.5 `java.sql.SQLSyntaxErrorException: Unknown database 'edudb'`

**원인**: JDBC URL 에 지정한 스키마가 없습니다.

**조치**

```sql
create database edudb default character set utf8mb4;
```

### 4.6 `java.sql.SQLSyntaxErrorException: Table 'edudb.board' doesn't exist`

**원인**: 테이블을 만들지 않았습니다. [[15-Project-Walkthrough]] 문서의 각 프로젝트 절에 테이블 정의문을 정리해 두었습니다.

### 4.7 `The server time zone value '...' is unrecognized`

**원인**: MySQL Connector/J 8 이 서버의 시간대 설정을 해석하지 못했습니다.

**조치**: JDBC URL 에 `serverTimezone` 을 추가하십시오. 레포지토리의 `DBManager` 에 이미 적용되어 있습니다.

```java
"jdbc:mysql://localhost:3306/edudb?serverTimezone=Asia/Seoul"
```

### 4.8 `java.sql.SQLException: Before start of result set`

**원인**: `ResultSet` 의 커서가 첫 행 앞에 있는 상태에서 `getString()` 등을 호출했습니다.

**조치**: `rs.next()` 를 먼저 호출하십시오.

```java
if (rs.next()) {                 // 결과가 한 행일 때
    String name = rs.getString("name");
}

while (rs.next()) {              // 결과가 여러 행일 때
    ...
}
```

### 4.9 `java.lang.IllegalStateException: Cannot forward after response has been committed`

**원인**: 응답이 이미 브라우저로 전송되기 시작한 뒤에 `forward()` 나 `sendRedirect()` 를 호출했습니다. `sendRedirect()` 뒤에 `return` 을 쓰지 않아 아래 코드가 계속 실행된 경우가 대부분입니다.

**조치**

```java
if (loginUser == null) {
    response.sendRedirect("login.do");
    return;                         // 이 줄이 반드시 필요합니다
}
```

[[07-Page-Navigation]] 문서 7 절에 설명이 있습니다.

### 4.10 `org.apache.jasper.JasperException: ... cannot be resolved to a type`

**원인**: JSP 안에서 사용한 클래스를 `import` 하지 않았습니다.

**조치**: `page` 지시자에 `import` 를 추가하십시오.

```jsp
<%@ page import="java.util.List, com.saeyan.dto.BoardVO" %>
```

---

## 5. 한글이 깨짐

증상별로 원인이 다르므로 먼저 **어디에서 깨지는지** 구분하십시오.

### 5.1 JSP 파일에 직접 쓴 한글이 깨짐

**원인**: 파일을 저장한 문자 집합과 `pageEncoding` 이 다릅니다.

**조치**

1. JSP 첫 줄을 확인합니다.

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
```

2. Eclipse 의 `Window` → `Preferences` → `General` → `Workspace` → `Text file encoding` 을 UTF-8 로 설정합니다.
3. 이미 깨진 채로 저장된 파일은 설정을 바꿔도 복구되지 않습니다. 해당 부분을 다시 입력해야 합니다.

### 5.2 POST 로 전송한 파라미터가 깨짐

**원인**: 요청 본문의 문자 집합을 지정하지 않았습니다.

**조치**: `getParameter()` 를 **호출하기 전에** 인코딩을 설정하십시오.

```java
request.setCharacterEncoding("utf-8");
String title = request.getParameter("title");    // 순서를 바꾸면 적용되지 않습니다
```

여러 서블릿에 반복해서 쓰지 않으려면 필터로 만드십시오([[14-Filter-Listener-Error]] 문서 1.2 절).

### 5.3 GET 으로 전송한 파라미터가 깨짐

**원인**: URL 의 문자 집합 해석 설정이 다릅니다. `request.setCharacterEncoding()` 은 GET 파라미터에 영향을 주지 않습니다.

**조치**: `server.xml` 의 `Connector` 에 `URIEncoding` 을 추가하십시오.

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443"
           URIEncoding="UTF-8" />
```

Tomcat 8.0 이상은 기본값이 UTF-8 이므로 대개 필요하지 않습니다.

### 5.4 데이터베이스에 저장된 한글이 깨짐

**원인**: 데이터베이스, 테이블, 연결 중 어느 한 곳의 문자 집합이 다릅니다.

**조치**

```sql
-- 현재 설정 확인
show variables like 'char%';

-- 스키마 생성 시
create database edudb default character set utf8mb4 collate utf8mb4_unicode_ci;

-- 기존 테이블 변경
alter table board convert to character set utf8mb4 collate utf8mb4_unicode_ci;
```

**깨진 채로 저장된 데이터는 설정을 바꾸어도 복구되지 않습니다.** 설정을 먼저 고치고 데이터를 다시 입력하십시오.

### 5.5 서블릿이 출력한 한글이 깨짐

**원인**: 응답의 문자 집합을 지정하지 않았거나, `getWriter()` 를 호출한 뒤에 지정했습니다.

**조치**

```java
response.setContentType("text/html; charset=utf-8");   // 반드시 먼저
PrintWriter out = response.getWriter();                // 그 다음
```

순서가 중요한 이유는 [[03-Servlet]] 문서 5 절에 설명했습니다.

---

## 6. EL 과 JSTL 이 동작하지 않음

### 6.1 `${name}` 이 글자 그대로 출력됨

| 확인할 것 | 조치 |
|-----------|------|
| `web.xml` 의 `version` 속성 | 2.4 이상이어야 합니다. 이 레포지토리는 4.0 입니다 |
| `page` 지시자의 `isELIgnored` | `true` 이면 `false` 로 바꾸거나 속성을 삭제합니다 |
| 파일 확장자 | `.jsp` 여야 합니다. `.html` 에서는 EL 이 평가되지 않습니다 |

### 6.2 `<c:forEach>` 가 글자 그대로 출력됨

**원인**: `taglib` 지시자가 없거나 `prefix` 가 다릅니다.

**조치**

```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
```

### 6.3 `The absolute uri: http://java.sun.com/jsp/jstl/core cannot be resolved`

**원인**: JSTL 라이브러리가 클래스 경로에 없습니다.

**조치**

1. `jstl.jar` 와 `standard.jar` 가 `WEB-INF/lib` 에 모두 있는지 확인합니다. **JSTL 1.1 은 두 파일이 함께 있어야 합니다.**
2. 서버를 재기동합니다.
3. 다른 프로젝트에서 복사해 올 때는 두 파일을 함께 가져오십시오. `jstl.jar` 만 복사하면 TLD 파일이 없어 같은 오류가 계속됩니다.

### 6.4 태그는 동작하는데 `${}` 가 평가되지 않음

**원인**: JSTL 1.0 의 URI 를 사용했습니다.

```jsp
<%-- 잘못된 형태 (JSTL 1.0) --%>
<%@ taglib prefix="c" uri="http://java.sun.com/jstl/core"%>

<%-- 올바른 형태 (JSTL 1.1 이상) --%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
```

`/jsp/` 가 포함되어 있는지 확인하십시오.

### 6.5 `javax.el.PropertyNotFoundException: Property 'title' not found on type ...`

**원인**: DTO 에 해당 이름의 getter 가 없습니다. EL 은 필드가 아니라 getter 를 호출합니다.

**조치**: `${board.title}` 을 쓰려면 `getTitle()` 이 있어야 합니다. Eclipse 의 `Source` → `Generate Getters and Setters` 로 생성하십시오. 메서드 이름의 대소문자도 확인합니다. `getTitle()` 이어야 하며 `gettitle()` 은 인식되지 않습니다.

### 6.6 `<fmt:formatDate>` 에서 `ClassCastException`

**원인**: `value` 에 지정한 값이 `java.util.Date` 계열이 아닙니다. DTO 의 날짜 필드를 `String` 으로 선언한 경우입니다.

**조치**: DTO 의 필드를 `java.sql.Timestamp` 로 선언하고, DAO 에서 `rs.getTimestamp("writedate")` 로 읽으십시오. `BoardVO` 가 그 형태입니다.

---

## 7. 화면은 정상인데 값이 잘못 나옴

### 7.1 목록이 비어 있음

**확인 순서**

1. 컨트롤러가 `request.setAttribute("boardList", list)` 로 담은 이름과 JSP 의 `items="${boardList}"` 의 이름이 같습니까?
2. DAO 의 SQL 을 데이터베이스 클라이언트에서 직접 실행했을 때 결과가 나옵니까?
3. DAO 에서 예외가 발생해 빈 리스트가 반환되지는 않았습니까? Console 뷰의 스택 트레이스를 확인하십시오. `e.printStackTrace()` 만 하고 넘어가는 구조이므로 화면에는 오류가 드러나지 않습니다.

### 7.2 값이 `null` 로 표시됨

`<%= request.getAttribute("name") %>` 는 값이 없으면 `null` 이라는 글자를 출력합니다. EL 을 쓰면 빈 문자열이 출력됩니다.

```jsp
${name}
```

### 7.3 파일 업로드 폼의 텍스트 값이 `null`

**원인**: `enctype="multipart/form-data"` 인 요청에서는 `request.getParameter()` 가 동작하지 않습니다.

**조치**: `MultipartRequest.getParameter()` 를 사용하거나 `@MultipartConfig` 를 지정하십시오. [[13-File-Upload]] 문서 1.3 절에 설명이 있습니다.

### 7.4 등록 후 새로 고침 하면 같은 글이 또 등록됨

**원인**: 등록 처리 후 `forward` 로 목록을 표시했습니다. 주소창에 POST 요청이 남아 있어 새로 고침 시 재전송됩니다.

**조치**: `sendRedirect` 로 바꾸십시오([[07-Page-Navigation]] 문서 4 절).

### 7.5 연도가 한 해 어긋남

**원인**: `<fmt:formatDate>` 의 패턴에 대문자 `YYYY` 를 사용했습니다. 주 기준 연도이므로 연말과 연초에 달력 연도와 다릅니다.

**조치**: 소문자 `yyyy` 로 바꾸십시오.

```jsp
<fmt:formatDate value="${board.writedate}" pattern="yyyy-MM-dd" />
```

### 7.6 시각이 12 시간제로 표시됨

**원인**: 패턴에 소문자 `hh` 를 사용했습니다.

**조치**: 24 시간제는 대문자 `HH` 입니다.

---

## 8. 수정한 내용이 반영되지 않음

| 수정한 파일 | 반영 방법 |
|-------------|-----------|
| `.jsp` | 저장만 하면 다음 요청에 반영됩니다 |
| `.java` | 서버 재기동 또는 프로젝트 재배포 |
| `web.xml` | 서버 재기동 |
| `WEB-INF/lib` 의 jar | 서버 재기동 |
| `.css`, `.js` | 저장 후 브라우저 강력 새로 고침 (`Ctrl+F5`) |

**JSP 를 수정했는데도 옛 화면이 나온다면** 브라우저 캐시를 의심하십시오. `Ctrl+F5` 로 캐시를 무시하고 다시 요청합니다.

**Java 파일을 수정했는데 반영되지 않는다면** 다음을 차례로 시도하십시오.

1. Servers 뷰에서 서버 오른쪽 클릭 → `Restart`
2. `Project` → `Clean...` → 해당 프로젝트 선택
3. Servers 뷰에서 서버 오른쪽 클릭 → `Clean...`
4. 서버에서 프로젝트를 제거한 뒤 다시 추가 (`Add and Remove...`)

Eclipse 의 `Project` → `Build Automatically` 가 해제되어 있으면 소스를 고쳐도 컴파일되지 않습니다. 이 설정을 먼저 확인하십시오.

---

## 9. 세션 관련 문제

### 9.1 로그인했는데 다른 화면에서 로그아웃 상태로 인식됨

| 확인할 것 | 설명 |
|-----------|------|
| 브라우저의 쿠키 차단 | 개발자 도구 Application 탭에서 `JSESSIONID` 가 있는지 확인 |
| 시크릿 창과 일반 창을 섞어 사용 | 두 창은 쿠키를 공유하지 않으므로 세션이 다릅니다 |
| 컨텍스트 경로가 다른 프로젝트 | 세션은 웹 애플리케이션 단위로 관리됩니다 |
| `session.invalidate()` 를 실수로 호출 | 로그아웃 코드가 다른 경로에서 실행되고 있는지 확인 |

### 9.2 일정 시간이 지나면 로그아웃됨

**원인**: 세션 타임아웃입니다. 기본값은 30 분이며 마지막 요청 이후를 기준으로 계산합니다.

**조치**: `web.xml` 에서 조정하십시오.

```xml
<session-config>
    <session-timeout>60</session-timeout>
</session-config>
```

단위가 **분**이라는 점에 유의하십시오. `session.setMaxInactiveInterval()` 은 **초** 단위입니다.

---

## 10. 오류를 기록하는 형식

이 문서에 없는 오류를 해결했다면 다음 형식으로 기록해 두십시오. 같은 오류를 다시 만났을 때 재조사할 필요가 없어집니다.

```
[날짜] 한 줄 요약
증상: 화면에 보인 것, 콘솔에 나온 메시지
확인한 것: 어디를 열어 무엇을 보았는지
원인: 무엇이 잘못되어 있었는지
해결: 무엇을 어떻게 고쳤는지
```

기록할 때 **원인과 추정을 구분하십시오.** 여러 가지를 동시에 바꾸어 해결되었다면 어느 것이 원인인지 확정되지 않은 상태이므로, 그 사실을 함께 적어 두는 편이 정확합니다.

## 다음 문서

[[18-Reference]] 에 용어집과 문법 요약을 정리했습니다.
