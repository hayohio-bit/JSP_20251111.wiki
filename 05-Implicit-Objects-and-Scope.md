# 05. 내장 객체와 스코프

**내장 객체(Implicit Object)** 는 JSP 페이지에서 선언 없이 바로 사용할 수 있는 객체입니다. [[04-JSP-Basics]] 문서 2.1 절에서 본 것처럼, 컨테이너가 JSP 를 번역할 때 `_jspService()` 메서드 안에 이 객체들을 지역 변수로 선언해 주기 때문에 사용할 수 있습니다.

## 1. 9 개 내장 객체

| 객체 | 실제 타입 | 역할 |
|------|-----------|------|
| `request` | `javax.servlet.http.HttpServletRequest` | 클라이언트의 요청 정보. 파라미터, 헤더, 쿠키 조회 |
| `response` | `javax.servlet.http.HttpServletResponse` | 서버의 응답 제어. 리다이렉트, 헤더 설정, 쿠키 추가 |
| `out` | `javax.servlet.jsp.JspWriter` | 응답 본문에 문자를 기록하는 출력 스트림 |
| `session` | `javax.servlet.http.HttpSession` | 사용자별 데이터 보관 |
| `application` | `javax.servlet.ServletContext` | 웹 애플리케이션 전체가 공유하는 데이터와 설정 |
| `pageContext` | `javax.servlet.jsp.PageContext` | 다른 내장 객체에 접근하는 통로이자 모든 스코프를 다루는 객체 |
| `config` | `javax.servlet.ServletConfig` | 이 JSP 에 지정된 초기화 파라미터 |
| `page` | `java.lang.Object` (실제로는 `this`) | 현재 JSP 의 서블릿 인스턴스 자신 |
| `exception` | `java.lang.Throwable` | 발생한 예외. `isErrorPage="true"` 인 페이지에서만 사용 가능 |

내장 객체는 `_jspService()` 안의 지역 변수이므로 **스크립틀릿(`<% %>`)과 표현식(`<%= %>`)에서만 사용할 수 있고, 선언문(`<%! %>`)에서는 사용할 수 없습니다.** 선언문은 메서드 밖의 클래스 멤버 영역으로 번역되기 때문입니다.

## 2. `request`

가장 자주 사용하는 내장 객체입니다.

### 2.1 요청 정보 조회

```jsp
<%-- web-study-04/src/main/webapp/01_requestInfo.jsp --%>
컨텍스트 패스 : <%= request.getContextPath() %><br>
요청방식 : <%= request.getMethod() %><br>
요청한 URL : <%= request.getRequestURL() %><br>
요청한 URI : <%= request.getRequestURI() %><br>
서버의 이름 : <%= request.getServerName() %><br>
프로토콜 : <%=request.getProtocol() %><br>
```

| 메서드 | 반환하는 값의 예 |
|--------|------------------|
| `getContextPath()` | `/web-study-04` |
| `getMethod()` | `GET` 또는 `POST` |
| `getRequestURL()` | `http://localhost:8080/web-study-04/01_requestInfo.jsp` |
| `getRequestURI()` | `/web-study-04/01_requestInfo.jsp` |
| `getServerName()` | `localhost` |
| `getServerPort()` | `8080` |
| `getProtocol()` | `HTTP/1.1` |
| `getRemoteAddr()` | `0:0:0:0:0:0:0:1` (접속한 클라이언트의 IP) |
| `getQueryString()` | `command=board_list` |

### 2.2 파라미터와 속성의 차이

이 두 가지를 혼동하는 경우가 많으므로 명확히 구분하십시오.

| 구분 | 파라미터 (Parameter) | 속성 (Attribute) |
|------|---------------------|------------------|
| 만드는 주체 | 클라이언트 (폼 전송, URL 질의 문자열) | 서버 코드 |
| 값의 타입 | 항상 `String` 또는 `String[]` | 어떤 객체든 가능 |
| 조회 | `getParameter()`, `getParameterValues()` | `getAttribute()` |
| 설정 | 불가능 | `setAttribute()` |
| 삭제 | 불가능 | `removeAttribute()` |

```java
// 파라미터: 클라이언트가 보낸 값을 읽기만 합니다.
String userid = request.getParameter("userid");

// 속성: 서버가 값을 담고, forward 로 이어지는 다음 자원이 꺼내 씁니다.
request.setAttribute("message", "로그인에 성공하였습니다.");
```

## 3. `response`

응답을 제어합니다. 가장 자주 쓰는 것은 리다이렉트입니다.

```jsp
<%-- web-study-05/src/main/webapp/10_testLogin.jsp --%>
<%
if(id.equals(id2) && pwd.equals(pwd2)){
	session.setAttribute("loginUser", name);
	response.sendRedirect("10_main.jsp");
}else{
	response.sendRedirect("10_loginForm.jsp");
}
%>
```

| 메서드 | 역할 |
|--------|------|
| `sendRedirect(String)` | 302 상태 코드와 `Location` 헤더를 응답해 브라우저가 다른 주소를 다시 요청하게 함 |
| `setContentType(String)` | 응답의 `Content-Type` 헤더 설정 |
| `setHeader(String, String)` | 임의의 응답 헤더 설정 |
| `addCookie(Cookie)` | `Set-Cookie` 헤더 추가 |
| `sendError(int)` | 지정한 상태 코드의 오류 응답 전송 |
| `getWriter()` | 문자 출력 스트림 반환 |

## 4. `out`

응답 본문에 문자를 기록합니다.

```jsp
<%-- web-study-03/src/main/webapp/myCount.jsp --%>
<%
	int count=0;
	out.println("count : ");
	out.println(++count);
%>
```

`out` 의 타입인 `JspWriter` 는 `response.getWriter()` 가 반환하는 `PrintWriter` 를 감싸 버퍼링 기능을 추가한 것입니다. JSP 안에서 두 스트림을 섞어 쓰면 출력 순서가 뒤바뀌므로, JSP 에서는 `out` 만 사용하십시오.

`out.println()` 의 줄바꿈은 응답 본문의 줄바꿈 문자일 뿐이며 브라우저 화면에는 줄바꿈으로 표시되지 않습니다. 화면에서 줄을 바꾸려면 `<br>` 태그를 출력해야 합니다.

> 실무에서는 스크립틀릿 안의 `out.println()` 보다 표현식이나 EL 을 사용합니다. HTML 구조가 Java 문자열 안에 숨지 않기 때문입니다.

## 5. `session`

사용자마다 별도로 유지되는 저장 공간입니다.

```jsp
<%-- web-study-05/src/main/webapp/04_setSession.jsp --%>
<%
	session.setAttribute("id", "pinksung");
	session.setAttribute("pwd", "test1234");
	session.setAttribute("age", 20);
%>
```

```jsp
<%-- web-study-05/src/main/webapp/05_getSession.jsp --%>
<%
	String id = (String)session.getAttribute("id");
	String pwd = (String)session.getAttribute("pwd");
	int age = (Integer)session.getAttribute("age");
%>
id: <%= id %> <br>
```

`05_getSession.jsp` 는 `04_setSession.jsp` 를 먼저 실행한 뒤에만 정상 동작합니다. 세션에 값이 없으면 `getAttribute()` 가 `null` 을 반환하고, `age` 를 `int` 로 언박싱하는 지점에서 `NullPointerException` 이 발생합니다. 레포지토리의 소스 마지막 줄에도 같은 취지의 주석이 달려 있습니다.

세션의 동작 원리와 로그인 구현은 [[08-Session-and-Cookie]] 문서에서 자세히 다룹니다.

## 6. `application`

웹 애플리케이션 전체가 공유하는 저장 공간이자 서버 환경 정보를 제공하는 객체입니다.

| 메서드 | 역할 |
|--------|------|
| `setAttribute(name, value)` | 전역 데이터 저장 |
| `getAttribute(name)` | 전역 데이터 조회 |
| `getInitParameter(name)` | `web.xml` 의 `<context-param>` 값 조회 |
| `getRealPath(path)` | 웹 경로를 파일 시스템의 실제 경로로 변환 |
| `getServerInfo()` | 서버 이름과 버전 |
| `log(String)` | 서버 로그에 기록 |

`getRealPath()` 는 파일 업로드에서 저장 위치를 결정할 때 사용합니다. [[13-File-Upload]] 문서를 참조하십시오.

방문자 수 집계처럼 모든 사용자가 함께 갱신하는 값을 `application` 에 두면, 여러 스레드가 동시에 접근하므로 동기화를 고려해야 합니다.

## 7. `pageContext`

다른 모든 내장 객체에 접근할 수 있는 통로이며, 스코프를 가로질러 속성을 다루는 메서드를 제공합니다.

```jsp
<%
    HttpServletRequest req = (HttpServletRequest) pageContext.getRequest();
    HttpSession ses = pageContext.getSession();
    ServletContext ctx = pageContext.getServletContext();
%>
```

EL 에서 컨텍스트 경로를 얻을 때 자주 사용합니다.

```jsp
<link rel="stylesheet" href="${pageContext.request.contextPath}/css/board.css">
```

이 표현식은 `pageContext.getRequest().getContextPath()` 를 호출한 것과 같습니다.

스코프를 지정해 속성을 다루는 메서드도 있습니다.

```jsp
<%
    pageContext.setAttribute("key", value, PageContext.SESSION_SCOPE);
    Object v = pageContext.findAttribute("key");  // 네 스코프를 차례로 검색
%>
```

## 8. `config`, `page`, `exception`

- `config` 는 이 JSP 의 초기화 파라미터를 조회합니다. `config.getInitParameter("이름")` 형태로 사용하며, JSP 에서는 거의 쓰이지 않습니다.
- `page` 는 현재 JSP 의 서블릿 인스턴스 자신을 가리키며 타입이 `Object` 입니다. 실제로 쓸 일은 거의 없습니다.
- `exception` 은 `isErrorPage="true"` 로 선언한 페이지에서만 사용할 수 있고, 그 페이지로 넘어오게 만든 예외 객체를 담고 있습니다.

```jsp
<%@ page isErrorPage="true" contentType="text/html; charset=UTF-8" %>
<h2>오류가 발생했습니다.</h2>
<p>메시지: <%= exception.getMessage() %></p>
```

에러 페이지 설정 방법은 [[14-Filter-Listener-Error]] 문서에 정리했습니다.

## 9. 4 대 스코프

**스코프(Scope)** 는 `setAttribute()` 로 저장한 데이터가 유효하게 유지되는 범위입니다. 저장한 객체와 꺼내는 객체가 같은 스코프여야 값을 읽을 수 있습니다.

| 스코프 | 저장하는 객체 | 유효 범위 | 소멸 시점 |
|--------|---------------|-----------|-----------|
| page | `pageContext` | 현재 JSP 페이지 안에서만 | 페이지 실행이 끝날 때 |
| request | `request` | 하나의 요청이 처리되는 동안. `forward` 로 이어진 자원까지 포함 | 응답이 전송될 때 |
| session | `session` | 같은 브라우저의 연속된 요청들 | 타임아웃 또는 `invalidate()` |
| application | `application` | 웹 애플리케이션 전체, 모든 사용자 | 애플리케이션 종료 또는 재배포 |

### 9.1 각 스코프를 선택하는 기준

| 저장할 데이터 | 적절한 스코프 | 이유 |
|---------------|---------------|------|
| DB 에서 조회한 목록을 화면에 넘김 | request | 이번 응답을 그리는 데에만 필요합니다 |
| 처리 결과 메시지 | request | 한 번 보여 주고 사라져야 합니다 |
| 로그인한 사용자 정보 | session | 여러 요청에 걸쳐 유지되어야 합니다 |
| 장바구니 | session | 사용자별로 다르고 여러 요청에 걸칩니다 |
| 공지 사항 캐시, 접속자 수 | application | 모든 사용자에게 동일합니다 |

**필요 이상으로 넓은 스코프를 사용하지 마십시오.** 게시글 목록을 session 에 담으면 그 사용자가 다른 화면으로 이동한 뒤에도 메모리에 남아 있게 되고, 목록이 갱신되어도 옛 데이터가 보이는 문제가 생깁니다.

### 9.2 request 스코프와 `forward` 의 관계

request 스코프가 "하나의 요청 동안" 유효하다는 말의 의미를 정확히 이해해야 합니다.

```java
// web-study-11/src/main/java/com/saeyan/controller/action/BoardListAction.java
List<BoardVO> list = bdao.selectAllBoards();
request.setAttribute("boardList", list);
request.getRequestDispatcher(url).forward(request, response);
```

`forward` 는 **같은 요청 객체를 그대로** 대상 JSP 에 넘깁니다. 그래서 `boardList` 속성이 `boardList.jsp` 에서 `${boardList}` 로 조회됩니다.

반면 `sendRedirect` 는 브라우저가 새 요청을 보내게 하므로 요청 객체가 새로 만들어지고, 이전 요청의 속성은 사라집니다. 리다이렉트 이후에도 값을 전달하려면 session 에 담거나 URL 질의 문자열로 넘겨야 합니다. 자세한 비교는 [[07-Page-Navigation]] 문서에 있습니다.

### 9.3 EL 의 스코프 검색 순서

EL 에서 스코프를 명시하지 않고 `${boardList}` 라고 쓰면, 컨테이너는 다음 순서로 검색해 처음 찾은 값을 사용합니다.

```
page → request → session → application
```

같은 이름의 속성이 여러 스코프에 있으면 좁은 쪽이 우선합니다. 특정 스코프를 지정하려면 다음과 같이 작성합니다.

```jsp
${requestScope.boardList}
${sessionScope.loginUser}
${applicationScope.visitCount}
```

## 10. 스코프별 속성 조작 메서드 정리

네 스코프 모두 같은 이름의 메서드를 제공합니다.

```java
객체.setAttribute(String name, Object value);   // 저장
Object v = 객체.getAttribute(String name);       // 조회, 없으면 null
객체.removeAttribute(String name);               // 삭제
Enumeration<String> names = 객체.getAttributeNames();  // 이름 목록
```

`getAttribute()` 의 반환형이 `Object` 이므로 스크립틀릿에서는 형변환이 필요합니다.

```jsp
<%
    MemberVO mvo = (MemberVO) session.getAttribute("loginUser");
    String name = mvo.getName();
%>
```

EL 을 사용하면 형변환이 사라지고, 값이 없을 때 예외 대신 빈 문자열이 출력됩니다.

```jsp
${loginUser.name}
```

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| `request` 정보 조회 | `web-study-04/src/main/webapp/01_requestInfo.jsp` |
| `out` 사용 | `web-study-03/src/main/webapp/myCount.jsp` |
| `session` 에 저장 | `web-study-05/src/main/webapp/04_setSession.jsp` |
| `session` 에서 조회 | `web-study-05/src/main/webapp/05_getSession.jsp` |
| request 스코프와 `forward` | `web-study-11/src/main/java/com/saeyan/controller/action/BoardListAction.java` |
| request 스코프를 EL 로 조회 | `web-study-11/src/main/webapp/board/boardList.jsp` |

## 다음 문서

[[06-Action-Tags-and-JavaBeans]] 에서 XML 형태의 JSP 액션 태그와 자바빈즈 규약을 다룹니다.
