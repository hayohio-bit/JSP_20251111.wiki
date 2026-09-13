# 08. 세션과 쿠키

[[02-Web-Basics]] 문서 9 절에서 본 것처럼 HTTP 는 요청 사이에 상태를 유지하지 않습니다. 로그인한 사용자를 다음 요청에서도 알아보려면 별도의 수단이 필요하며, 그 수단이 쿠키와 세션입니다.

## 1. 쿠키

**쿠키(Cookie)** 는 서버가 브라우저에 저장하도록 지시하는 작은 문자열 데이터입니다. 브라우저는 저장한 쿠키를 같은 서버로 보내는 모든 요청의 `Cookie` 헤더에 자동으로 실어 보냅니다.

### 1.1 동작 순서

1. 서버가 응답에 `Set-Cookie: name=value` 헤더를 포함시킵니다.
2. 브라우저가 그 값을 저장합니다.
3. 이후 같은 서버로 요청할 때마다 브라우저가 `Cookie: name=value` 헤더를 자동으로 붙입니다.
4. 서버가 그 헤더를 읽어 이전 요청과의 연관성을 파악합니다.

### 1.2 쿠키 생성

```java
Cookie cookie = new Cookie("lastVisit", "2026-09-14");
cookie.setMaxAge(60 * 60 * 24 * 7);   // 유효 기간 7 일 (초 단위)
cookie.setPath("/");                   // 이 경로 이하의 모든 요청에 전송
cookie.setHttpOnly(true);              // 자바스크립트에서 접근 차단
cookie.setSecure(true);                // HTTPS 요청에만 전송
response.addCookie(cookie);            // 응답에 Set-Cookie 헤더 추가
```

| 메서드 | 설명 |
|--------|------|
| `setMaxAge(int)` | 유효 기간(초). 양수면 그 기간 동안 파일로 저장, 0 이면 즉시 삭제, 음수(기본값 -1)면 브라우저를 닫을 때까지만 메모리에 유지 |
| `setPath(String)` | 이 경로로 시작하는 요청에만 쿠키를 전송. 기본값은 쿠키를 만든 요청의 디렉터리 |
| `setDomain(String)` | 쿠키를 전송할 도메인 |
| `setHttpOnly(boolean)` | `true` 면 자바스크립트의 `document.cookie` 로 읽을 수 없음 |
| `setSecure(boolean)` | `true` 면 HTTPS 연결에서만 전송 |

### 1.3 쿠키 읽기

`request.getCookies()` 는 배열을 반환하므로 원하는 이름을 직접 찾아야 합니다.

```java
Cookie[] cookies = request.getCookies();
String lastVisit = null;

if (cookies != null) {                       // 쿠키가 하나도 없으면 null 을 반환합니다
    for (Cookie c : cookies) {
        if (c.getName().equals("lastVisit")) {
            lastVisit = c.getValue();
            break;
        }
    }
}
```

`getCookies()` 가 빈 배열이 아니라 `null` 을 반환할 수 있다는 점에 유의하십시오. `null` 검사를 빠뜨리면 `NullPointerException` 이 발생합니다.

JSP 에서는 EL 로 간단히 조회할 수 있습니다.

```jsp
${cookie.lastVisit.value}
```

`${cookie.lastVisit}` 는 `Cookie` 객체 자체를 가리키므로, 값을 얻으려면 `.value` 를 붙여야 합니다.

### 1.4 쿠키 삭제

삭제 메서드는 없습니다. 같은 이름과 같은 경로로 유효 기간이 0 인 쿠키를 다시 보내면 브라우저가 해당 쿠키를 제거합니다.

```java
Cookie cookie = new Cookie("lastVisit", "");
cookie.setMaxAge(0);
cookie.setPath("/");     // 생성할 때 지정한 경로와 같아야 합니다
response.addCookie(cookie);
```

`setPath()` 값이 생성 시점과 다르면 브라우저가 다른 쿠키로 인식해 삭제되지 않습니다.

### 1.5 쿠키의 제약

- 이름과 값에 한글, 공백, 쉼표, 세미콜론을 직접 넣을 수 없습니다. `URLEncoder.encode(value, "UTF-8")` 로 인코딩해 저장하고, 읽을 때 `URLDecoder.decode()` 로 되돌립니다.
- 값의 크기가 4KB 정도로 제한됩니다.
- 브라우저에 평문으로 저장되고 사용자가 내용을 확인하거나 변조할 수 있습니다. **비밀번호나 권한 정보를 쿠키에 담지 마십시오.**
- 브라우저 설정으로 차단될 수 있습니다.

## 2. 세션

**세션(Session)** 은 데이터를 서버 메모리에 저장하고, 브라우저에는 그 저장 공간을 식별하는 열쇠만 쿠키로 넘기는 방식입니다.

### 2.1 동작 원리

1. `request.getSession()` 이 처음 호출되면 컨테이너가 세션 객체를 만들고 고유한 세션 ID 를 부여합니다.
2. 컨테이너가 응답에 `Set-Cookie: JSESSIONID=<세션ID>` 헤더를 자동으로 추가합니다.
3. 브라우저는 이후 요청마다 `Cookie: JSESSIONID=...` 를 보냅니다.
4. 컨테이너가 그 ID 로 서버에 보관된 세션 객체를 찾아 `request.getSession()` 의 반환값으로 제공합니다.

즉 **세션도 내부적으로는 쿠키를 사용합니다.** 다만 브라우저에 저장되는 것은 의미 없는 식별자 문자열뿐이고, 실제 데이터는 서버에 남습니다.

### 2.2 쿠키와 세션의 비교

| 구분 | 쿠키 | 세션 |
|------|------|------|
| 저장 위치 | 브라우저 | 서버 메모리 |
| 저장 가능한 타입 | 문자열만 | 모든 Java 객체 |
| 용량 | 4KB 내외 | 서버 메모리가 허용하는 범위 |
| 보안 | 사용자가 확인·변조 가능 | 서버에 있어 직접 접근 불가 |
| 서버 부하 | 없음 | 접속자 수에 비례해 메모리 사용 |
| 브라우저를 닫으면 | `setMaxAge` 가 양수면 유지 | 기본 설정에서는 소멸 |
| 주 용도 | 자동 로그인 식별자, 최근 본 상품, 팝업 숨김 기간 | 로그인 상태, 장바구니, 임시 작업 데이터 |

### 2.3 세션 사용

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
```

JSP 에서는 `session` 이 내장 객체이므로 바로 쓸 수 있습니다. 서블릿에서는 `request` 에서 얻어야 합니다.

```java
// web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java
HttpSession session = request.getSession();
session.setAttribute("loginUser", mvo);
```

### 2.4 세션 관련 메서드

| 메서드 | 설명 |
|--------|------|
| `setAttribute(name, value)` | 값 저장 |
| `getAttribute(name)` | 값 조회. 없으면 `null` |
| `removeAttribute(name)` | 특정 값 삭제 |
| `invalidate()` | 세션 전체를 무효화. 로그아웃에 사용 |
| `getId()` | 세션 ID 문자열 |
| `setMaxInactiveInterval(int)` | 마지막 접근 이후 세션을 유지할 시간(초) |
| `getMaxInactiveInterval()` | 위 설정 값 조회 |
| `getCreationTime()` | 세션 생성 시각 (1970 년 기준 밀리초) |
| `getLastAccessedTime()` | 마지막 접근 시각 |
| `isNew()` | 이번 요청에서 새로 생성된 세션이면 `true` |

### 2.5 `getSession()` 과 `getSession(false)`

```java
HttpSession session = request.getSession();        // 없으면 새로 생성
HttpSession session = request.getSession(true);    // 위와 동일
HttpSession session = request.getSession(false);   // 없으면 null 반환, 생성하지 않음
```

로그인 여부만 확인하는 코드에서는 `getSession(false)` 를 사용하는 편이 적절합니다. 그렇게 하지 않으면 확인 과정에서 불필요한 세션이 생성되어 서버 메모리를 차지합니다.

```java
HttpSession session = request.getSession(false);
if (session == null || session.getAttribute("loginUser") == null) {
    response.sendRedirect("login.do");
    return;
}
```

### 2.6 세션 타임아웃

세션은 서버 메모리를 차지하므로 사용하지 않는 세션을 일정 시간 뒤 제거합니다. 기준은 **마지막 접근 이후 경과 시간**이며, 요청이 있을 때마다 초기화됩니다.

`web.xml` 에서 애플리케이션 전체에 지정합니다. 단위는 **분**입니다.

```xml
<session-config>
    <session-timeout>30</session-timeout>
</session-config>
```

코드에서 세션별로 지정할 수도 있습니다. 이때 단위는 **초**입니다.

```java
session.setMaxInactiveInterval(1800);   // 30 분
```

값을 음수로 지정하면 시간 제한 없이 유지되지만, 메모리가 계속 증가하므로 사용하지 마십시오.

## 3. 세션을 이용한 로그인 구현

레포지토리의 `web-study-05` 에는 세션만으로 구성한 최소 형태의 로그인 예제가 있습니다. 네 개의 파일이 하나의 흐름을 이룹니다.

### 3.1 인증 처리

```jsp
<%-- web-study-05/src/main/webapp/10_testLogin.jsp --%>
<%
//우리 서버 가입한 회원 정보
String id = "test";
String pwd = "test1234";
String name = "홍길동";

String id2 = request.getParameter("id");
String pwd2 = request.getParameter("pwd");

if(id.equals(id2) && pwd.equals(pwd2)){
	session.setAttribute("loginUser", name);
	response.sendRedirect("10_main.jsp");
}else{
	response.sendRedirect("10_loginForm.jsp");
}
%>
```

인증에 성공하면 세션에 사용자 정보를 담고 메인 화면으로 리다이렉트합니다. 실패하면 로그인 폼으로 되돌립니다.

> **이 코드에서 눈여겨볼 점이 두 가지 있습니다.**
>
> 1. `id.equals(id2)` 는 서버에 저장된 값을 기준으로 비교하므로 `id2` 가 `null` 이어도 예외가 발생하지 않습니다. 순서를 바꾸어 `id2.equals(id)` 로 쓰면 파라미터가 없을 때 `NullPointerException` 이 발생합니다. **문자열 비교에서는 `null` 일 가능성이 없는 쪽을 앞에 두십시오.**
> 2. 회원 정보를 JSP 안에 문자열로 적어 두었습니다. 학습용 예제이므로 그렇게 한 것이며, 실제로는 데이터베이스에서 조회해야 합니다. 그 형태는 `web-study-09` 에 있습니다.

### 3.2 로그인 확인이 필요한 화면

```jsp
<%-- web-study-05/src/main/webapp/10_main.jsp --%>
<%
	if(session.getAttribute("loginUser")==null){
		response.sendRedirect("10_loginForm.jsp");
	}else{
%>
	<%= session.getAttribute("loginUser")%>님 안녕하세요!! <br>
	저희 홈페이지 방문을 환영합니다.

	<form method="post" action="10_logout.jsp">
	<input type="submit" value="로그아웃">
	</form>
<%
	}
%>
```

세션에 값이 없으면 로그인 폼으로 돌려보냅니다. 로그인이 필요한 모든 화면에 이 검사를 반복해서 넣어야 하는데, 이 중복을 없애는 방법이 필터입니다. [[14-Filter-Listener-Error]] 문서를 참조하십시오.

> 이 코드에는 [[07-Page-Navigation]] 문서 7 절에서 설명한 문제가 잠재해 있습니다. `sendRedirect()` 뒤에 `return` 이 없지만, `else` 블록으로 감싸 두었기 때문에 아래 내용이 출력되지 않아 결과적으로 동작합니다. `else` 없이 작성했다면 리다이렉트 응답을 보낸 뒤에도 HTML 출력이 이어져 `IllegalStateException` 이 발생합니다.

### 3.3 로그아웃

```jsp
<%-- web-study-05/src/main/webapp/10_logout.jsp --%>
<%
	session.invalidate();
%>

<script type="text/javascript">
	alert("로그아웃 되었습니다.");
	location.href = "10_loginForm.jsp";
</script>
```

`invalidate()` 는 세션 객체 전체를 무효화하고 그 안의 모든 속성을 제거합니다. 특정 값만 지우려면 `removeAttribute()` 를 사용합니다.

## 4. 데이터베이스와 연동한 로그인

`web-study-09` 에서는 인증 정보를 데이터베이스에서 조회합니다.

```java
// web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java
protected void doPost(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {

    String userid = request.getParameter("userid");
    String pwd = request.getParameter("pwd");
    String url = "member/login.jsp";

    MemberDAO mdao = MemberDAO.getInstance();

    boolean result = mdao.userCheck(userid, pwd);

    if(result == true) {
        MemberVO mvo = mdao.getMember(userid);

        HttpSession session = request.getSession();
        session.setAttribute("loginUser", mvo);        // 객체 전체를 세션에 저장
        request.setAttribute("message", "로그인에 성공하였습니다.");
        url = "main.jsp";
    }else {
        request.setAttribute("message", "로그인에 실패하였습니다.");
        url = "member/login.jsp";
    }

    RequestDispatcher dis = request.getRequestDispatcher(url);
    dis.forward(request, response);
}
```

`web-study-05` 와 비교하면 다음 두 가지가 달라졌습니다.

1. 세션에 문자열이 아니라 `MemberVO` 객체 전체를 담습니다. 이후 화면에서 `${loginUser.name}`, `${loginUser.email}` 처럼 필요한 항목을 꺼내 쓸 수 있습니다.
2. 인증 로직이 JSP 에서 서블릿과 DAO 로 이동했습니다. 화면과 로직이 분리되어 같은 인증 로직을 여러 화면에서 재사용할 수 있습니다.

## 5. 세션 사용 시 주의할 점

### 5.1 세션에 담는 객체의 크기

세션은 서버 메모리를 사용합니다. 동시 접속자가 1,000 명이고 각 세션이 1MB 를 쓰면 1GB 가 필요합니다. 조회 결과 목록처럼 큰 데이터는 세션이 아니라 request 스코프에 담으십시오.

### 5.2 비밀번호를 세션에 담지 마십시오

```java
session.setAttribute("loginUser", mvo);   // mvo 안에 pwd 필드가 들어 있습니다
```

위 코드는 `MemberVO` 의 `pwd` 필드까지 세션에 보관합니다. 서버 메모리에 있으므로 브라우저로 유출되지는 않지만, 실수로 `${loginUser.pwd}` 를 출력하면 화면에 노출됩니다. 실무에서는 세션에 담기 전에 비밀번호 필드를 `null` 로 비우거나, 화면 표시용 필드만 가진 별도 클래스를 사용합니다.

### 5.3 세션 고정 공격

로그인 전후로 세션 ID 를 바꾸지 않으면, 공격자가 미리 알고 있는 세션 ID 를 피해자에게 사용하게 만들어 로그인 상태를 가로챌 수 있습니다. 이를 세션 고정(Session Fixation) 공격이라고 합니다. 인증 성공 직후 세션을 새로 만드는 것이 방어책입니다.

```java
if (result) {
    HttpSession oldSession = request.getSession(false);
    if (oldSession != null) {
        oldSession.invalidate();        // 기존 세션 폐기
    }
    HttpSession session = request.getSession(true);   // 새 세션 생성
    session.setAttribute("loginUser", mvo);
}
```

### 5.4 쿠키를 사용할 수 없는 환경

브라우저가 쿠키를 차단하면 `JSESSIONID` 가 전달되지 않아 세션이 유지되지 않습니다. 이때를 위한 대안이 URL 재작성(URL Rewriting)이며, 세션 ID 를 URL 뒤에 붙이는 방식입니다.

```java
String url = response.encodeURL("BoardServlet?command=board_list");
```

`encodeURL()` 은 쿠키를 사용할 수 있으면 원래 URL 을 그대로 반환하고, 사용할 수 없으면 `;jsessionid=...` 를 덧붙입니다. 현재는 대부분의 브라우저가 쿠키를 지원하므로 자주 쓰이지 않으며, 세션 ID 가 주소창과 로그에 노출되는 문제가 있어 보안상 권장되지 않습니다.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| 세션에 값 저장 | `web-study-05/src/main/webapp/04_setSession.jsp` |
| 세션에서 값 조회 | `web-study-05/src/main/webapp/05_getSession.jsp` |
| 로그인 폼 | `web-study-05/src/main/webapp/10_loginForm.jsp` |
| 인증 처리 | `web-study-05/src/main/webapp/10_testLogin.jsp` |
| 로그인 확인이 있는 화면 | `web-study-05/src/main/webapp/10_main.jsp` |
| 로그아웃 | `web-study-05/src/main/webapp/10_logout.jsp` |
| DB 연동 로그인 | `web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java` |
| 로그아웃 서블릿 | `web-study-09/src/main/java/com/saeyan/controller/LogoutServlet.java` |

## 다음 문서

[[09-EL]] 에서 스크립틀릿 없이 값을 출력하는 Expression Language 를 다룹니다.
