# 07. 페이지 이동: forward 와 sendRedirect

처리를 마친 뒤 다음 화면으로 넘기는 방법은 두 가지이며, 동작 원리가 완전히 다릅니다. 이 차이를 정확히 구분하지 못하면 "데이터를 담았는데 화면에 나오지 않는다", "새로 고침 할 때마다 글이 중복 등록된다" 같은 문제를 해결할 수 없습니다.

## 1. 두 방식의 동작 비교

### 1.1 `forward`

```java
request.getRequestDispatcher("board/boardList.jsp").forward(request, response);
```

1. 서블릿이 `forward()` 를 호출합니다.
2. 서블릿 컨테이너가 **서버 내부에서** 대상 자원(JSP 또는 다른 서블릿)을 실행합니다.
3. 대상 자원이 `request` 와 `response` 객체를 **그대로 물려받습니다.**
4. 대상 자원이 만든 출력이 원래 요청의 응답 본문이 되어 브라우저에 전송됩니다.

브라우저 입장에서는 요청을 한 번 보냈고 응답을 한 번 받았을 뿐입니다. 주소창의 URL 은 바뀌지 않습니다.

```
브라우저 ──요청──> [서블릿] ──내부 이동──> [JSP]
브라우저 <──────────────응답 1회──────────────
```

### 1.2 `sendRedirect`

```java
response.sendRedirect("10_main.jsp");
```

1. 서블릿이 `sendRedirect()` 를 호출합니다.
2. 컨테이너가 상태 코드 302 와 `Location: 10_main.jsp` 헤더를 담은 응답을 브라우저에 보냅니다.
3. 브라우저가 `Location` 헤더의 주소로 **새 요청을 보냅니다.**
4. 서버가 그 새 요청을 처음부터 처리해 응답합니다.

요청과 응답이 두 번씩 오갑니다. 주소창의 URL 은 새 주소로 바뀝니다.

```
브라우저 ──요청 1──> [서블릿]
브라우저 <─302 + Location─
브라우저 ──요청 2──> [10_main.jsp]
브라우저 <─────응답 2─────
```

## 2. 비교표

| 구분 | `forward` | `sendRedirect` |
|------|-----------|----------------|
| 호출 주체 | `RequestDispatcher` | `HttpServletResponse` |
| 이동 처리 위치 | 서버 내부 | 브라우저 |
| HTTP 요청 횟수 | 1 회 | 2 회 |
| 주소창 URL | 변하지 않음 | 이동한 주소로 바뀜 |
| `request` 객체 | 그대로 유지 | 새로 생성 (이전 속성 소멸) |
| request 스코프 데이터 전달 | 가능 | 불가능 |
| 이동 가능한 대상 | 같은 애플리케이션 안의 자원만 | 외부 사이트를 포함한 모든 주소 |
| `WEB-INF` 안의 자원 | 접근 가능 | 접근 불가 |
| 속도 | 상대적으로 빠름 | 왕복이 한 번 더 있어 상대적으로 느림 |
| 새로 고침 시 | 직전 요청이 다시 실행됨 | 이동한 주소만 다시 요청됨 |

## 3. 선택 기준

### 3.1 `forward` 를 사용하는 경우

**조회 결과를 화면에 그릴 때** 사용합니다. request 스코프로 데이터를 넘겨야 하기 때문입니다.

```java
// web-study-11/src/main/java/com/saeyan/controller/action/BoardListAction.java
public void execute(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {

    String url = "/board/boardList.jsp";

    BoardDAO bdao = BoardDAO.getInstance();
    List<BoardVO> list = bdao.selectAllBoards();

    request.setAttribute("boardList", list);          // request 스코프에 저장

    request.getRequestDispatcher(url).forward(request, response);  // 같은 request 를 전달
}
```

`boardList.jsp` 에서 `${boardList}` 로 조회할 수 있는 이유는 요청 객체가 동일하기 때문입니다.

처리 결과 메시지를 함께 넘길 때도 같은 방식입니다.

```java
// web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java
if(result == true) {
    MemberVO mvo = mdao.getMember(userid);
    HttpSession session = request.getSession();
    session.setAttribute("loginUser", mvo);
    request.setAttribute("message", "로그인에 성공하였습니다.");
    url = "main.jsp";
}else {
    request.setAttribute("message", "로그인에 실패하였습니다.");
    url = "member/login.jsp";
}

RequestDispatcher dis = request.getRequestDispatcher(url);
dis.forward(request, response);
```

### 3.2 `sendRedirect` 를 사용하는 경우

**등록, 수정, 삭제를 처리한 뒤** 사용합니다. 이유는 다음 절에서 설명합니다.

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

이 코드가 `forward` 가 아니라 `sendRedirect` 를 쓴 것은 타당합니다. 로그인 정보를 session 에 담았으므로 request 스코프로 전달할 데이터가 없고, 주소창이 `10_testLogin.jsp` 로 남아 있으면 사용자가 새로 고침 할 때 로그인 처리가 다시 실행되기 때문입니다.

외부 사이트로 이동할 때도 `sendRedirect` 만 가능합니다.

```java
response.sendRedirect("https://www.example.com");
```

## 4. 등록 처리 후 `forward` 를 쓰면 안 되는 이유

게시글 등록을 처리한 뒤 `forward` 로 목록 화면을 보여 준다고 가정합니다.

```java
// 권장하지 않는 형태
bdao.insertBoard(vo);
request.getRequestDispatcher("/board/boardList.jsp").forward(request, response);
```

이때 브라우저 주소창에는 등록을 요청했던 URL(`BoardServlet?command=board_write`)이 그대로 남아 있고, 전송 방식은 POST 입니다. 사용자가 `F5` 를 눌러 새로 고침 하면 브라우저는 **직전 요청을 그대로 다시 전송**하므로 같은 글이 한 번 더 등록됩니다.

`sendRedirect` 를 사용하면 이 문제가 발생하지 않습니다.

```java
// 권장하는 형태
bdao.insertBoard(vo);
response.sendRedirect("BoardServlet?command=board_list");
```

리다이렉트 이후 주소창에는 목록 조회 URL 이 남고, 새로 고침 하면 목록 조회만 다시 실행됩니다.

이 방식을 **PRG 패턴(Post / Redirect / Get)** 이라고 부릅니다. POST 로 데이터를 변경한 뒤 반드시 리다이렉트를 거쳐 GET 으로 결과 화면을 보여 주는 규칙입니다. 정리하면 다음과 같습니다.

| 작업 | 이동 방식 |
|------|-----------|
| 조회 (SELECT) | `forward` |
| 등록, 수정, 삭제 (INSERT, UPDATE, DELETE) | `sendRedirect` |

## 5. 리다이렉트로 데이터를 전달하는 방법

`sendRedirect` 는 요청 객체가 새로 만들어지므로 request 스코프로 값을 넘길 수 없습니다. 대안은 세 가지입니다.

### 5.1 URL 질의 문자열

```java
response.sendRedirect("BoardServlet?command=board_view&num=" + num);
```

한글을 포함할 때는 URL 인코딩이 필요합니다.

```java
String msg = URLEncoder.encode("등록되었습니다", "UTF-8");
response.sendRedirect("BoardServlet?command=board_list&msg=" + msg);
```

받는 쪽에서는 `${param.msg}` 로 조회합니다. 다만 값이 주소창에 그대로 노출되므로 사용자에게 보여도 무방한 값에만 사용하십시오.

### 5.2 세션

```java
session.setAttribute("message", "등록되었습니다");
response.sendRedirect("BoardServlet?command=board_list");
```

받는 화면에서 사용한 뒤에는 반드시 제거해야 합니다. 제거하지 않으면 다른 화면으로 이동했다가 돌아왔을 때 같은 메시지가 다시 표시됩니다.

```jsp
<c:if test="${not empty sessionScope.message}">
    <p>${sessionScope.message}</p>
    <c:remove var="message" scope="session" />
</c:if>
```

### 5.3 쿠키

세션과 유사하지만 값이 브라우저에 저장되므로 민감한 정보에는 적합하지 않습니다. 자세한 내용은 [[08-Session-and-Cookie]] 문서에 있습니다.

## 6. 경로 지정 규칙

`forward` 와 `sendRedirect` 는 경로를 해석하는 기준이 다릅니다. 이 차이 때문에 404 오류가 자주 발생합니다.

| 시작 문자 | `RequestDispatcher.forward()` 의 기준 | `sendRedirect()` 의 기준 |
|-----------|--------------------------------------|--------------------------|
| `/` 로 시작 | 컨텍스트 루트 (`/web-study-11`) | 서버 루트 (`http://localhost:8080`) |
| `/` 없이 시작 | 현재 요청 경로 기준 상대 경로 | 현재 요청 경로 기준 상대 경로 |

즉 `forward("/board/boardList.jsp")` 는 `/web-study-11/board/boardList.jsp` 를 가리키지만, `sendRedirect("/board/boardList.jsp")` 는 `http://localhost:8080/board/boardList.jsp` 를 가리켜 컨텍스트 경로가 빠집니다.

`sendRedirect` 에서 절대 경로를 쓰려면 컨텍스트 경로를 직접 붙여야 합니다.

```java
response.sendRedirect(request.getContextPath() + "/board/boardList.jsp");
```

이 레포지토리의 `BoardListAction` 이 `forward` 대상으로 `/board/boardList.jsp` 처럼 `/` 로 시작하는 경로를 쓴 것은 위 규칙에 부합합니다. 반면 `LoginServlet` 은 `member/login.jsp` 처럼 `/` 없이 썼는데, 이는 요청 URL 이 `/login.do` 여서 상대 경로 기준이 컨텍스트 루트와 같아졌기 때문에 동작합니다. 요청 URL 이 `/member/login.do` 처럼 한 단계 깊어지면 같은 코드가 404 오류를 일으킵니다. **`forward` 에는 `/` 로 시작하는 경로를 쓰는 편이 안전합니다.**

## 7. `sendRedirect` 이후에도 코드가 계속 실행됩니다

`sendRedirect()` 와 `forward()` 는 메서드 호출일 뿐이며 그 자리에서 메서드를 종료시키지 않습니다.

```java
// 문제가 있는 코드
if (loginUser == null) {
    response.sendRedirect("login.jsp");
}
String name = loginUser.getName();   // 여전히 실행되어 NullPointerException 발생
```

이동 후 아래 코드를 실행하지 않으려면 `return` 을 명시해야 합니다.

```java
if (loginUser == null) {
    response.sendRedirect("login.jsp");
    return;
}
String name = loginUser.getName();
```

또한 `forward()` 나 `sendRedirect()` 를 호출한 뒤 응답에 다시 출력하면 `IllegalStateException: Cannot forward after response has been committed` 또는 `Cannot call sendRedirect() after the response has been committed` 가 발생합니다. 응답이 이미 브라우저로 전송되기 시작한 뒤에는 방향을 바꿀 수 없기 때문입니다.

## 8. 자바스크립트를 이용한 이동

레포지토리에는 자바스크립트로 화면을 이동시키는 예제도 있습니다.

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

이 방식은 서버가 아니라 **브라우저가 페이지를 받은 뒤에** 이동을 수행합니다. 대화 상자로 안내 메시지를 보여 준 다음 이동해야 할 때 사용합니다.

| 방식 | 이동 주체 | 안내 메시지 표시 |
|------|-----------|------------------|
| `forward` | 서버 | 불가능 |
| `sendRedirect` | 브라우저 (302 응답 수신 즉시) | 불가능 |
| `location.href` | 브라우저 (스크립트 실행 시점) | `alert()` 로 가능 |

자바스크립트 방식은 사용자가 스크립트를 차단하면 동작하지 않고, 검색 엔진이 이동을 인식하지 못하므로 남용하지 마십시오.

## 9. `WEB-INF` 안의 JSP 와 이동 방식

`WEB-INF` 아래의 자원은 브라우저의 직접 요청으로는 접근할 수 없습니다. 따라서 다음과 같은 결과가 나타납니다.

| 이동 방식 | `WEB-INF/view/list.jsp` 접근 |
|-----------|------------------------------|
| `forward` | 가능. 서버 내부 이동이므로 제한이 적용되지 않습니다 |
| `sendRedirect` | 404 오류. 브라우저가 직접 요청하기 때문입니다 |

이 성질을 이용하면 뷰 JSP 를 컨트롤러 없이 실행하지 못하도록 강제할 수 있습니다. 레포지토리의 `web-study-05/src/main/webapp/WEB-INF/10_logout.jsp` 가 그 자리에 놓인 파일입니다.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| `forward` 로 데이터 전달 | `web-study-11/src/main/java/com/saeyan/controller/action/BoardListAction.java` |
| `forward` 로 메시지 전달 | `web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java` |
| `sendRedirect` 로 로그인 분기 | `web-study-05/src/main/webapp/10_testLogin.jsp` |
| 자바스크립트 이동 | `web-study-05/src/main/webapp/10_logout.jsp` |
| `WEB-INF` 안의 JSP | `web-study-05/src/main/webapp/WEB-INF/10_logout.jsp` |

## 다음 문서

[[08-Session-and-Cookie]] 에서 요청 사이에 상태를 유지하는 방법을 다룹니다.
