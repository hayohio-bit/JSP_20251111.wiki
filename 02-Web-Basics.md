# 02. 웹 애플리케이션 동작 원리

이 문서는 브라우저가 보낸 요청이 Tomcat 에 도달해 응답이 만들어지기까지의 과정과, 그 과정에서 등장하는 HTTP 의 개념을 정리합니다. 이 내용을 이해해야 서블릿과 JSP 의 API 가 왜 그런 형태인지 파악할 수 있습니다.

## 1. 정적 자원과 동적 자원

| 구분 | 정적 자원 | 동적 자원 |
|------|-----------|-----------|
| 예시 | `.html`, `.css`, `.js`, 이미지 | `.jsp`, 서블릿 |
| 처리 방식 | 파일 내용을 그대로 응답 본문에 담아 전송 | 서버에서 코드를 실행해 결과 문자열을 생성한 뒤 전송 |
| 요청자별 결과 | 항상 동일 | 요청 파라미터, 세션, 데이터베이스 상태에 따라 달라짐 |

`ExampleStyle/src/main/webapp/Button_Styles.html` 은 정적 자원이고, `web-study-11/src/main/webapp/board/boardList.jsp` 는 데이터베이스에서 읽은 게시글 목록에 따라 내용이 달라지는 동적 자원입니다.

## 2. 요청 한 건이 처리되는 순서

브라우저 주소창에 `http://localhost:8080/web-study-11/BoardServlet?command=board_list` 를 입력했을 때 벌어지는 일을 순서대로 서술하면 다음과 같습니다.

1. 브라우저가 `localhost` 의 8080 포트로 TCP 연결을 맺고 HTTP 요청 메시지를 전송합니다.
2. Tomcat 의 `Connector` 가 요청을 수신하고, HTTP 요청 메시지를 파싱해 `HttpServletRequest` 객체를 생성합니다. 동시에 응답을 담을 빈 `HttpServletResponse` 객체를 생성합니다.
3. Tomcat 이 URL 의 `/web-study-11` 부분을 보고 해당 컨텍스트 경로에 배포된 웹 애플리케이션을 찾습니다.
4. 남은 경로 `/BoardServlet` 을 URL 매핑 규칙과 대조해 처리할 서블릿을 결정합니다. 이 예에서는 `@WebServlet("/BoardServlet")` 이 붙은 `BoardServlet` 클래스입니다.
5. 서블릿 인스턴스가 아직 없으면 생성하고 `init()` 을 한 번 호출합니다. 이미 있으면 그 인스턴스를 재사용합니다.
6. 요청의 HTTP 메서드가 GET 이므로 `service()` 가 `doGet(request, response)` 을 호출합니다.
7. `doGet()` 안에서 개발자가 작성한 코드가 실행되어 `response` 객체에 출력 내용을 기록합니다.
8. Tomcat 이 `response` 객체의 내용을 HTTP 응답 메시지로 조립해 브라우저에 전송합니다.
9. 브라우저가 응답 본문의 HTML 을 해석해 화면에 그립니다.

이 과정에서 3 번과 4 번이 URL 과 코드를 연결하는 지점이고, 7 번이 개발자가 작성하는 부분입니다.

## 3. HTTP 요청 메시지의 구조

HTTP 요청 메시지는 시작 줄, 헤더, 빈 줄, 본문의 네 부분으로 구성됩니다.

```http
POST /web-study-11/BoardServlet HTTP/1.1      ← 시작 줄 (메서드, 경로, 프로토콜 버전)
Host: localhost:8080                           ← 헤더 시작
Content-Type: application/x-www-form-urlencoded
Content-Length: 48
Cookie: JSESSIONID=A1B2C3D4E5F6
User-Agent: Mozilla/5.0 ...
                                               ← 빈 줄 (헤더의 끝을 표시)
command=board_write&name=홍길동&title=제목      ← 본문
```

서블릿 API 는 이 구조를 그대로 반영한 메서드를 제공합니다.

| HTTP 요소 | 대응하는 메서드 |
|-----------|-----------------|
| 메서드 (GET, POST) | `request.getMethod()` |
| 요청 경로 | `request.getRequestURI()`, `request.getRequestURL()` |
| 프로토콜 버전 | `request.getProtocol()` |
| 헤더 | `request.getHeader("이름")`, `request.getHeaderNames()` |
| Cookie 헤더 | `request.getCookies()` |
| 본문의 파라미터 | `request.getParameter("이름")` |

이 레포지토리에 해당 메서드를 직접 출력해 보는 예제가 있습니다.

```jsp
<%-- web-study-04/src/main/webapp/01_requestInfo.jsp --%>
컨텍스트 패스 : <%= request.getContextPath() %><br>
요청방식 : <%= request.getMethod() %><br>
요청한 URL : <%= request.getRequestURL() %><br>
요청한 URI : <%= request.getRequestURI() %><br>
서버의 이름 : <%= request.getServerName() %><br>
프로토콜 : <%=request.getProtocol() %><br>
```

`getRequestURL()` 은 프로토콜과 호스트를 포함한 전체 주소(`http://localhost:8080/web-study-04/01_requestInfo.jsp`)를 반환하고, `getRequestURI()` 는 호스트 이후의 경로(`/web-study-04/01_requestInfo.jsp`)만 반환합니다.

## 4. HTTP 응답 메시지의 구조

```http
HTTP/1.1 200 OK                                ← 상태 줄
Content-Type: text/html;charset=UTF-8          ← 헤더
Set-Cookie: JSESSIONID=A1B2C3D4E5F6; Path=/web-study-11; HttpOnly
Content-Length: 1024
                                               ← 빈 줄
<!DOCTYPE html><html>...                       ← 본문
```

| HTTP 요소 | 대응하는 메서드 |
|-----------|-----------------|
| 상태 코드 | `response.setStatus(200)`, `response.sendError(404)` |
| `Content-Type` 헤더 | `response.setContentType("text/html; charset=UTF-8")` |
| `Location` 헤더와 302 상태 | `response.sendRedirect("경로")` |
| `Set-Cookie` 헤더 | `response.addCookie(cookie)` |
| 본문 | `response.getWriter().println("문자열")` |

### 자주 보게 되는 상태 코드

| 코드 | 이름 | 이 코드를 보게 되는 상황 |
|------|------|--------------------------|
| 200 | OK | 정상 처리 |
| 302 | Found | `sendRedirect()` 호출. 브라우저에 다른 주소로 다시 요청하라고 지시 |
| 404 | Not Found | URL 에 해당하는 자원이 없음. 컨텍스트 경로 오타, 파일 경로 오타, URL 매핑 누락 |
| 405 | Method Not Allowed | 폼이 POST 로 전송했는데 서블릿에 `doPost()` 가 없음 |
| 500 | Internal Server Error | 서블릿이나 JSP 실행 중 예외 발생. 원인은 Tomcat 콘솔의 스택 트레이스에 기록됨 |

## 5. GET 과 POST

| 구분 | GET | POST |
|------|-----|------|
| 파라미터 위치 | URL 의 질의 문자열(query string) | 요청 본문(body) |
| 주소창 노출 | 노출됨 | 노출되지 않음 |
| 길이 제한 | 브라우저와 서버가 정한 URL 길이 제한을 받음 | 사실상 제한이 없음 |
| 북마크와 새로 고침 | 가능 | 재전송 확인 대화 상자가 나타남 |
| 용도 | 조회 | 등록, 수정, 삭제 |
| 파일 업로드 | 불가 | `enctype="multipart/form-data"` 와 함께 가능 |
| 서블릿의 처리 메서드 | `doGet()` | `doPost()` |

HTML 폼에서 전송 방식을 지정하는 부분은 `method` 속성입니다.

```html
<form action="BoardServlet" method="post">
  <input type="hidden" name="command" value="board_write">
  <input type="text" name="title">
  <input type="submit" value="등록">
</form>
```

`method` 를 생략하면 GET 이 적용됩니다.

### 이 레포지토리의 처리 방식

`web-study-02/src/main/java/unit05/ParamServlet.java` 는 `doGet()` 과 `doPost()` 에 같은 내용을 각각 작성했습니다. 반면 `web-study-01/src/main/java/unit01/AdditionServlet01.java` 는 중복을 피하는 방식으로 작성했습니다.

```java
protected void doPost(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
    doGet(request, response);
}
```

`web-study-11/src/main/java/com/saeyan/controller/BoardServlet.java` 는 여기에 인코딩 설정을 추가해, POST 요청에만 필요한 처리를 먼저 수행한 뒤 공통 로직으로 넘깁니다.

```java
protected void doPost(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
    request.setCharacterEncoding("utf-8");
    doGet(request, response);
}
```

## 6. 요청 파라미터 읽기

| 메서드 | 반환형 | 사용하는 상황 |
|--------|--------|---------------|
| `request.getParameter("이름")` | `String` | 값이 하나인 파라미터. 해당 이름이 없으면 `null` 반환 |
| `request.getParameterValues("이름")` | `String[]` | 체크박스처럼 같은 이름으로 여러 값이 전송되는 경우. 없으면 `null` 반환 |
| `request.getParameterNames()` | `Enumeration<String>` | 전송된 모든 파라미터 이름을 순회 |
| `request.getParameterMap()` | `Map<String, String[]>` | 전체 파라미터를 맵으로 조회 |

파라미터 값은 항상 문자열입니다. 숫자로 사용하려면 변환해야 합니다.

```java
// web-study-02/src/main/java/unit05/ParamServlet.java
String id = request.getParameter("id");
int age = Integer.parseInt(request.getParameter("age"));
```

> **이 코드가 실패하는 조건을 확인하십시오.** `age` 파라미터가 전송되지 않으면 `getParameter()` 가 `null` 을 반환하고, `Integer.parseInt(null)` 은 `NumberFormatException` 을 던집니다. 사용자가 숫자가 아닌 문자를 입력한 경우에도 같은 예외가 발생합니다. 실무 코드라면 다음과 같이 방어해야 합니다.
>
> ```java
> String ageParam = request.getParameter("age");
> int age = 0;
> if (ageParam != null && ageParam.matches("\\d+")) {
>     age = Integer.parseInt(ageParam);
> }
> ```

## 7. URL 매핑

URL 과 서블릿을 연결하는 방법은 두 가지입니다.

### 7.1 애노테이션 방식 (Servlet 3.0 이상)

```java
// web-study-01/src/main/java/unit01/AdditionServlet01.java
@WebServlet("/add")
public class AdditionServlet01 extends HttpServlet {
```

이 설정에 의해 `http://localhost:8080/web-study-01/add` 요청이 `AdditionServlet01` 로 전달됩니다.

### 7.2 `web.xml` 방식

```xml
<servlet>
  <servlet-name>addition</servlet-name>
  <servlet-class>unit01.AdditionServlet01</servlet-class>
</servlet>
<servlet-mapping>
  <servlet-name>addition</servlet-name>
  <url-pattern>/add</url-pattern>
</servlet-mapping>
```

`<servlet-name>` 은 두 요소를 연결하는 식별자이며, 두 곳에 같은 값을 적어야 합니다.

### 7.3 두 방식의 선택 기준

| 기준 | 애노테이션 | `web.xml` |
|------|-----------|-----------|
| 설정 위치 | 클래스 바로 위 | 별도 파일 |
| 매핑 확인 | 클래스를 하나씩 열어 확인 | 한 파일에서 전체 조회 |
| 배포 후 변경 | 소스 수정 후 재컴파일 필요 | XML 수정 후 재기동만 하면 됨 |
| 초기화 파라미터 | `@WebInitParam` 사용 | `<init-param>` 사용 |

이 레포지토리는 모두 애노테이션 방식을 사용합니다. `web.xml` 은 `welcome-file-list` 설정만 담고 있습니다.

### 7.4 URL 패턴의 종류

| 패턴 | 이름 | 매칭 대상 |
|------|------|-----------|
| `/add` | 정확한 경로 매핑 | `/add` 요청만 |
| `/board/*` | 경로 접두어 매핑 | `/board/` 로 시작하는 모든 요청 |
| `*.do` | 확장자 매핑 | `.do` 로 끝나는 모든 요청 |
| `/` | 기본 서블릿 | 다른 어떤 패턴에도 매칭되지 않은 모든 요청 |

`web-study-09` 의 서블릿들은 `@WebServlet("/login.do")` 처럼 `.do` 를 붙인 정확한 경로 매핑을 사용합니다. 이는 확장자 매핑처럼 보이지만 실제로는 정확한 경로 매핑이며, 컨트롤러 역할의 URL 임을 눈으로 구분하기 위한 관례입니다.

## 8. `welcome-file-list`

컨텍스트 경로까지만 입력하고 파일 이름을 생략했을 때 어떤 파일을 대신 실행할지 지정하는 설정입니다.

```xml
<!-- web-study-01/src/main/webapp/WEB-INF/web.xml -->
<welcome-file-list>
  <welcome-file>index.html</welcome-file>
  <welcome-file>index.jsp</welcome-file>
  <welcome-file>index.htm</welcome-file>
  ...
</welcome-file-list>
```

Tomcat 은 목록의 위에서부터 차례로 파일의 존재 여부를 확인하고, 처음 발견한 파일을 실행합니다. `web-study-01` 에는 `index.jsp` 가 있으므로 `http://localhost:8080/web-study-01/` 요청은 `index.jsp` 를 실행합니다.

## 9. HTTP 는 상태를 기억하지 않습니다

HTTP 는 요청 한 건을 처리하고 나면 그 요청에 관한 정보를 서버가 유지하지 않는 **무상태(stateless)** 프로토콜입니다. 같은 사용자가 연속해서 두 번 요청해도 서버는 두 요청이 같은 사용자의 것인지 알 수 없습니다.

로그인 상태를 유지하려면 요청 사이에 정보를 이어 주는 별도의 수단이 필요하며, 그 수단이 쿠키와 세션입니다. 자세한 내용은 [[08-Session-and-Cookie]] 문서에 정리했습니다.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| 요청 정보 출력 | `web-study-04/src/main/webapp/01_requestInfo.jsp` |
| GET 과 POST 를 각각 처리 | `web-study-02/src/main/java/unit05/ParamServlet.java` |
| POST 를 GET 으로 위임 | `web-study-11/src/main/java/com/saeyan/controller/BoardServlet.java` |
| `welcome-file-list` | `web-study-01/src/main/webapp/WEB-INF/web.xml` |

## 다음 문서

[[03-Servlet]] 에서 서블릿 클래스의 생명주기와 작성 방법을 다룹니다.
