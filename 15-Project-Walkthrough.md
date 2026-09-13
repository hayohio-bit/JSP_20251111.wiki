# 15. 실습 프로젝트 해설

이 문서는 레포지토리의 각 프로젝트가 어떤 주제를 다루는지, 어떤 순서로 실습해야 하는지 정리합니다. 프로젝트 번호는 학습 진도를 뜻하며, 뒤로 갈수록 구조가 정교해집니다.

## 전체 개요

| 프로젝트 | 주제 | 데이터베이스 | 관련 위키 문서 |
|----------|------|-------------|----------------|
| `ExampleStyle` | HTML 과 CSS 실습 | 없음 | - |
| `web-study-01` | 서블릿 작성과 JSP 첫 실행 | 없음 | [[03-Servlet]], [[04-JSP-Basics]] |
| `web-study-02` | 폼 전송과 요청 파라미터 | 없음 | [[02-Web-Basics]] |
| `web-study-03` | 지시자와 스크립팅 요소 | 없음 | [[04-JSP-Basics]] |
| `web-study-04` | 내장 객체와 스코프 | 없음 | [[05-Implicit-Objects-and-Scope]] |
| `web-study-05` | 세션을 이용한 로그인 | 없음 | [[08-Session-and-Cookie]] |
| `web-study-07` | JSTL 과 EL | 없음 | [[09-EL]], [[10-JSTL]] |
| `web-study-08` | JSP 안에서 JDBC 사용 (Model 1) | Oracle | [[11-JDBC]], [[12-MVC-Model2]] |
| `web-study-09` | 서블릿과 DAO 분리, 회원 관리 | Oracle | [[11-JDBC]], [[12-MVC-Model2]] |
| `web-study-10` | 기능별 서블릿으로 상품 CRUD | MySQL | [[12-MVC-Model2]] |
| `web-study-10_11` | 프런트 컨트롤러 도입 | MySQL | [[12-MVC-Model2]] |
| `web-study-11` | 게시판 전체를 Model 2 로 구현 | MySQL | [[12-MVC-Model2]] |

> 번호 06 에 해당하는 프로젝트는 레포지토리에 없습니다. 교재의 단원 번호와 프로젝트 번호가 일대일로 대응하지 않는 것으로 보입니다.

---

## ExampleStyle

HTML 과 CSS 를 다루는 프로젝트입니다.

| 파일 | 내용 |
|------|------|
| `src/main/webapp/Button_Styles.html` | 버튼에 적용하는 CSS 스타일 예제 |

JSP 는 없고 정적 HTML 만 있습니다. [[02-Web-Basics]] 문서 1 절의 정적 자원에 해당합니다.

---

## web-study-01: 첫 서블릿과 첫 JSP

| 파일 | 다루는 내용 |
|------|-------------|
| `src/main/java/unit01/AdditionServlet01.java` | `@WebServlet` 매핑, `doGet()`, `PrintWriter` 로 HTML 출력 |
| `src/main/java/unit03/AdditionServlet03.java` | 서블릿에서 계산하고 JSP 로 `forward` |
| `src/main/webapp/helloworld.jsp` | 최소 형태의 JSP |
| `src/main/webapp/addition2.jsp` | 스크립틀릿과 표현식으로 계산 결과 출력 |
| `src/main/webapp/addition03.jsp` | `request.getAttribute()` 로 서블릿이 넘긴 값 수신 |
| `src/main/webapp/index.jsp` | 시작 화면 |
| `src/main/webapp/WEB-INF/web.xml` | `welcome-file-list` |

### 실습 순서

1. `helloworld.jsp` 를 `Run on Server` 로 실행해 서버 연동을 확인합니다.
2. `AdditionServlet01` 을 실행하고 `http://localhost:8080/web-study-01/add` 로 접근합니다.
3. `addition2.jsp` 를 실행해 같은 결과를 JSP 로 만들어 봅니다. 서블릿의 `out.println()` 과 JSP 의 HTML 작성을 비교하십시오.
4. `AdditionServlet03` 을 실행합니다. 이 서블릿이 값을 계산해 `request` 에 담고 `addition03.jsp` 로 `forward` 합니다.

### 확인할 것

`addition03.jsp` 를 브라우저에서 직접 실행하면 `NullPointerException` 이 발생합니다. `request.getAttribute("n1")` 이 `null` 을 반환하고, 그것을 `int` 로 언박싱하기 때문입니다. **반드시 서블릿을 거쳐야 하는 JSP** 라는 점을 이 실패를 통해 확인하십시오. [[04-JSP-Basics]] 문서 5 절에 설명이 있습니다.

---

## web-study-02: 폼 전송

| 파일 | 다루는 내용 |
|------|-------------|
| `src/main/webapp/05_param.jsp` | 입력 폼. POST 방식으로 `ParamServlet` 에 전송 |
| `src/main/java/unit05/ParamServlet.java` | `getParameter()` 로 값 수신, `doGet()` 과 `doPost()` 를 각각 구현 |
| `src/main/webapp/param.js` | 폼 검증 스크립트 |
| `src/main/java/unit01/HelloServlet.java` | 최소 형태의 서블릿 |

```jsp
<%-- 05_param.jsp --%>
<form method="post" action="ParamServlet">
<!-- <form method="get" action="ParamServlet"> -->
	아이디 : <input type="text" name="id"><br>
	나 &nbsp;&nbsp; 이 : <input type="text" name="age"><br>
	<input type="submit" value="전송">
</form>
```

### 확인할 것

1. 주석 처리된 `method="get"` 줄로 바꿔 실행한 뒤 주소창을 확인하십시오. `ParamServlet?id=test&age=20` 처럼 값이 노출됩니다. POST 로 되돌리면 주소창에 값이 나타나지 않습니다.
2. 아이디 입력란에 한글을 넣고 POST 로 전송하면 글자가 깨집니다. `ParamServlet.doPost()` 의 첫 줄에 `request.setCharacterEncoding("utf-8");` 을 추가해 해결하십시오. 이때 **`getParameter()` 호출보다 앞에** 두어야 합니다([[03-Servlet]] 문서 5 절 참조).
3. 나이 입력란을 비우고 전송하면 `NumberFormatException` 이 발생합니다. `Integer.parseInt(null)` 이 원인입니다.

---

## web-study-03: 지시자와 스크립팅 요소

| 파일 | 다루는 내용 |
|------|-------------|
| `src/main/webapp/06_import.jsp` | `import` 지시자, `Calendar` 와 `SimpleDateFormat` |
| `src/main/webapp/myCount.jsp` | 스크립틀릿 안의 지역 변수 |

```jsp
<%-- 06_import.jsp --%>
<%@page import="java.text.SimpleDateFormat"%>
<%@page import="java.util.Calendar" %>
...
<%
	Calendar date = Calendar.getInstance();
	SimpleDateFormat today = new SimpleDateFormat("yyyy년 MM월 dd일");
	SimpleDateFormat now = new SimpleDateFormat("hh시 mm분 ss초");
%>
오늘은 <%=today.format(date.getTime()) %> 입니다. <br>
지금 시각은 <b><%=now.format(date.getTime()) %></b>
```

### 확인할 것

1. `import` 지시자 두 줄을 지우면 어떤 오류가 나는지 확인하십시오. 번역 단계에서 클래스를 찾지 못해 500 오류가 발생합니다.
2. 시각 패턴이 `hh` 로 되어 있어 12 시간제로 출력됩니다. 오후 3 시가 `03시` 로 표시되므로 `HH` 로 바꾸어 24 시간제와 비교해 보십시오.
3. `myCount.jsp` 를 여러 번 새로 고침 해도 `count` 는 항상 1 입니다. 변수를 선언문(`<%! int count=0; %>`)으로 옮긴 뒤 다시 새로 고침 하면 값이 증가합니다. **이 차이가 지역 변수와 인스턴스 필드의 차이**입니다([[04-JSP-Basics]] 문서 3.2 절 참조).

---

## web-study-04: 내장 객체와 스코프

| 파일 | 다루는 내용 |
|------|-------------|
| `src/main/webapp/01_requestInfo.jsp` | `request` 의 정보 조회 메서드 |
| `src/main/webapp/07_secondPage.jsp` | 네 스코프의 속성을 각각 조회 |

```jsp
<%-- 07_secondPage.jsp --%>
하나의 페이지 속성 : <%= pageContext.getAttribute("name") %> <br>
하나의 요청 속성 : <%= request.getAttribute("name") %> <br>
하나의 세션 속성 : <%= session.getAttribute("name") %> <br>
하나의 애플리케이션 속성 : <%= application.getAttribute("name") %> <br>
```

### 확인할 것

네 스코프에 같은 이름 `name` 으로 값을 저장한 뒤 페이지를 이동하면서 어느 값이 남아 있는지 관찰하는 것이 이 예제의 목적입니다. `07_secondPage.jsp` 만으로는 네 값이 모두 `null` 로 출력되므로, 앞에 다음과 같은 페이지를 직접 만들어 실행하십시오.

```jsp
<%-- 07_firstPage.jsp (직접 작성) --%>
<%@ page contentType="text/html; charset=UTF-8" %>
<%
    pageContext.setAttribute("name", "페이지 값");
    request.setAttribute("name", "요청 값");
    session.setAttribute("name", "세션 값");
    application.setAttribute("name", "애플리케이션 값");
%>
<a href="07_secondPage.jsp">링크로 이동</a>
<jsp:forward page="07_secondPage.jsp" />
```

`<a>` 링크로 이동하면 새 요청이 생기므로 page 와 request 속성이 사라지고, `<jsp:forward>` 로 이동하면 request 속성이 유지됩니다. 이 차이가 [[05-Implicit-Objects-and-Scope]] 문서 9.2 절의 내용입니다.

---

## web-study-05: 세션 로그인

| 파일 | 다루는 내용 |
|------|-------------|
| `src/main/webapp/04_setSession.jsp` | 세션에 값 저장 |
| `src/main/webapp/05_getSession.jsp` | 세션에서 값 조회 |
| `src/main/webapp/10_loginForm.jsp` | 로그인 폼 |
| `src/main/webapp/10_testLogin.jsp` | 인증 처리와 리다이렉트 |
| `src/main/webapp/10_main.jsp` | 로그인 확인 후 화면 표시 |
| `src/main/webapp/10_logout.jsp` | `session.invalidate()` |
| `src/main/webapp/WEB-INF/10_logout.jsp` | `WEB-INF` 안에 둔 같은 파일 |

### 실습 순서

1. `04_setSession.jsp` 를 실행한 뒤 `05_getSession.jsp` 를 실행합니다.
2. 순서를 반대로 해 보십시오. `05_getSession.jsp` 를 먼저 실행하면 `NullPointerException` 이 발생합니다.
3. `10_loginForm.jsp` 를 실행해 `test` / `test1234` 로 로그인합니다.
4. 로그인 성공 후 브라우저 개발자 도구의 Application 탭에서 `JSESSIONID` 쿠키를 확인하십시오.
5. 로그아웃한 뒤 `10_main.jsp` 를 직접 요청하면 로그인 폼으로 되돌아가는지 확인합니다.

### 확인할 것

`WEB-INF/10_logout.jsp` 를 브라우저에서 직접 요청해 보십시오.

```
http://localhost:8080/web-study-05/WEB-INF/10_logout.jsp
```

404 응답이 돌아옵니다. `WEB-INF` 아래의 자원은 클라이언트가 직접 요청할 수 없다는 규칙을 이 실험으로 확인할 수 있습니다([[01-Environment-Setup]] 문서 4.1 절 참조).

---

## web-study-07: EL 과 JSTL

| 파일 | 다루는 내용 |
|------|-------------|
| `src/main/webapp/10_jstl.jsp` | `taglib` 지시자와 `<c:out>` |
| `src/main/webapp/13_fruitSelectForm.jsp` | 선택 목록 폼 |
| `src/main/webapp/13_fruitSelect.jsp` | `<c:choose>` 로 다중 분기, `${param.fruit}` |
| `src/main/webapp/WEB-INF/lib/jstl.jar`, `standard.jar` | JSTL 1.1.2 라이브러리 |

```jsp
<%-- 13_fruitSelect.jsp --%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
...
	<c:choose>
		<c:when test="${param.fruit == 1 }">
			<span style="color:red">사과</span>
		</c:when>
		<c:when test="${param.fruit == 2 }">
			<span style="color:green">메론</span>
		</c:when>
		<c:when test="${param.fruit == 3 }">
			<span style="color:yellow">바나나</span>
		</c:when>
		<c:otherwise>
			<span style="color:blue">그 외</span>
		</c:otherwise>
	</c:choose>
```

### 확인할 것

1. `13_fruitSelectForm.jsp` 의 `<form>` 에 `method` 속성이 없으므로 GET 으로 전송됩니다. 주소창에서 `13_fruitSelect.jsp?fruit=2` 를 확인하십시오.
2. `${param.fruit}` 의 값은 문자열 `"2"` 인데 `== 2` 라는 숫자 비교가 성립합니다. EL 이 비교 대상 중 한쪽이 숫자이면 문자열을 숫자로 변환한 뒤 비교하기 때문입니다.
3. `taglib` 지시자를 지우고 실행하면 `<c:choose>` 가 글자 그대로 출력됩니다.
4. URI 를 JSTL 1.0 형식인 `http://java.sun.com/jstl/core` 로 바꾸면 태그를 찾지 못하는 오류가 발생합니다([[10-JSTL]] 문서 2 절 참조).

---

## web-study-08: Model 1 구조의 JDBC

| 파일 | 다루는 내용 |
|------|-------------|
| `src/main/webapp/01_allMember.jsp` | JSP 안에서 회원 전체 조회 |
| `src/main/webapp/02_addMemberForm.jsp` | 회원 가입 폼 |
| `src/main/webapp/02_addMember.jsp` | JSP 안에서 `INSERT` 실행 |
| `src/main/webapp/WEB-INF/lib/ojdbc8-23.2.0.0.jar` | Oracle JDBC 드라이버 |

### 사전 준비

Oracle Database XE 를 설치하고 `test` / `1234` 계정과 `member` 테이블을 준비해야 합니다.

```sql
create table member(
    name varchar2(20),
    userid varchar2(20) primary key,
    pwd varchar2(20),
    email varchar2(50),
    phone varchar2(20),
    admin number(1) default 0
);
```

> 이 테이블 정의문은 레포지토리에 없으며, `MemberVO` 의 필드와 `MemberDAO` 의 SQL 에서 재구성한 것입니다. 컬럼 길이는 실습 환경에 맞게 조정하십시오.

### 확인할 것

`02_addMember.jsp` 에는 다른 파일에 없는 방어 코드가 들어 있습니다.

```jsp
String adminParam = request.getParameter("admin");
int admin = 0; // 기본값 예시
if(adminParam != null && !adminParam.isEmpty()) {
    admin = Integer.parseInt(adminParam);
}
```

`web-study-02` 의 `ParamServlet` 이 `Integer.parseInt()` 를 그대로 호출해 예외가 발생했던 것과 비교하십시오. 파라미터가 없거나 비어 있을 때를 먼저 확인해 기본값을 사용하는 형태입니다.

### 이 프로젝트의 문제점을 직접 확인하기

`01_allMember.jsp` 의 선언문에 `Connection conn` 이 있습니다. 브라우저 두 개를 동시에 열고 같은 페이지를 반복해서 새로 고침 하면 `SQLException: 닫힌 연결` 같은 오류가 발생할 수 있습니다. 인스턴스 필드를 여러 요청이 공유하기 때문입니다. 이 문제를 해결하려면 선언문의 변수를 스크립틀릿 안의 지역 변수로 옮기십시오.

---

## web-study-09: 서블릿과 DAO 분리

| 파일 | 다루는 내용 |
|------|-------------|
| `controller/LoginServlet.java` | 로그인 처리 |
| `controller/LogoutServlet.java` | 로그아웃 |
| `controller/JoinSevlet.java` | 회원 가입 |
| `controller/IdCheckServlet.java` | 아이디 중복 확인 |
| `controller/UpdateServlet.java` | 회원 정보 수정 |
| `dao/MemberDAO.java` | 싱글턴 DAO, `PreparedStatement` |
| `dto/MemberVO.java` | 자바빈즈 규약을 따르는 DTO |
| `webapp/member/*.jsp` | 뷰 |
| `webapp/script/member.js` | 폼 검증 |

### `web-study-08` 과의 차이

| 항목 | `web-study-08` | `web-study-09` |
|------|----------------|----------------|
| SQL 위치 | JSP 안 | `MemberDAO` |
| 접속 정보 위치 | 각 JSP 의 선언문 | `MemberDAO.getConnection()` 한 곳 |
| 요청 수신 | JSP | 서블릿 |
| 데이터 전달 | 없음 (같은 파일) | `request.setAttribute()` 와 `forward` |
| 파일 수 | 적음 | 많음 |

### 실습 순서

1. `index.jsp` 를 실행합니다. `login.do` 링크만 있는 단순한 화면입니다.
2. 회원 가입 화면에서 계정을 만듭니다.
3. 로그인해 `main.jsp` 로 이동하는지 확인합니다.
4. Eclipse 에서 `LoginServlet.doPost()` 의 `boolean result = mdao.userCheck(userid, pwd);` 줄에 중단점(breakpoint)을 설정하고 `Debug on Server` 로 실행하십시오. 요청이 서블릿, DAO, JSP 를 어떤 순서로 거치는지 단계 실행으로 추적할 수 있습니다.

### 확인할 것

`MemberDAO.userCheck()` 의 SQL 을 `Statement` 방식으로 바꾸면 어떻게 되는지 실험해 보십시오.

```java
// 취약한 형태로 바꾸어 실험
String sql = "select pwd from member where userid = '" + userid + "'";
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery(sql);
```

아이디 입력란에 `' or '1'='1` 을 넣으면 결과가 어떻게 달라지는지 확인한 뒤, 반드시 `PreparedStatement` 로 되돌리십시오. [[11-JDBC]] 문서 2.2 절에 설명이 있습니다.

---

## web-study-10: 기능별 서블릿으로 CRUD

| 파일 | 다루는 내용 |
|------|-------------|
| `controller/ProductListServlet.java` | 목록 조회 |
| `controller/ProductWriteServlet.java` | 등록 |
| `controller/ProductUpdateServlet.java` | 수정 |
| `controller/ProductDeleteServlet.java` | 삭제 |
| `dao/ProductDAO.java` | 상품 DAO |
| `dto/ProductVO.java` | 상품 DTO |
| `util/DBManager.java` | 연결 생성과 자원 반납을 모은 유틸리티 |
| `webapp/DBtest.jsp` | 연결 확인 |
| `webapp/product/*.jsp` | 뷰 |
| `webapp/css/shopping.css` | 스타일 |

### 사전 준비

MySQL 에 `edudb` 스키마와 `jdbctest` 계정을 만들고 `product` 테이블을 생성합니다. 테이블 정의는 `ProductVO.java` 의 주석에 적혀 있습니다.

```sql
create table product(
    code int auto_increment primary key,
    name varchar(100),
    price int,
    pictureurl varchar(50),
    description varchar(1000)
);
```

### 실습 순서

1. **`DBtest.jsp` 를 가장 먼저 실행하십시오.** Console 뷰에 `con : com.mysql.cj.jdbc.ConnectionImpl@...` 이 출력되면 연결이 정상입니다. `con : null` 이면 이후 단계를 진행하지 말고 접속 정보부터 확인하십시오.
2. `index.jsp` 를 실행해 상품 목록으로 이동합니다.
3. 등록, 수정, 삭제를 차례로 수행합니다.

### 확인할 것

`web-study-09` 의 `MemberDAO` 와 `web-study-10` 의 `ProductDAO` 를 나란히 열어 비교하십시오. `MemberDAO` 는 연결 생성과 자원 반납을 클래스 안에 직접 작성했고, `ProductDAO` 는 그것을 `util.DBManager` 로 분리했습니다. 이 분리 덕분에 커넥션 풀로 교체할 때 `DBManager` 한 파일만 수정하면 됩니다([[11-JDBC]] 문서 4 절 참조).

---

## web-study-10_11: 프런트 컨트롤러 도입

| 파일 | 다루는 내용 |
|------|-------------|
| `controller/ProductServlet.java` | 단일 진입점. `command` 파라미터로 분기 |
| `controller/ActionFactory.java` | `command` 를 `Action` 구현체로 변환 |
| `controller/Action.java` | 공통 인터페이스 |
| `controller/ProductListAction.java` | 목록 조회 |
| `controller/ProductWriteFromAction.java` | 등록 폼 표시 |
| `controller/ProductwriteAction.java` | 등록 처리 |

`web-study-10` 과 기능은 같고 구조만 다릅니다. 두 프로젝트를 동시에 열고 다음을 대조하십시오.

| `web-study-10` | `web-study-10_11` |
|----------------|-------------------|
| `ProductListServlet` (`@WebServlet("/productList.do")`) | `ProductListAction` (`command=product_list`) |
| 네 개의 서블릿 | 하나의 서블릿 + 세 개의 Action |
| 각 서블릿에서 인코딩 설정 | `ProductServlet.doPost()` 한 곳에서 설정 |

### 확인할 것

`ProductListServlet.doGet()` 과 `ProductListAction.execute()` 의 본문이 거의 같습니다. 달라진 것은 **서블릿을 상속하는 대신 인터페이스를 구현한다**는 점뿐입니다. 이 변화로 클래스가 URL 매핑에서 자유로워지고, `ActionFactory` 가 생성 시점을 결정할 수 있게 되었습니다.

또한 클래스 이름의 표기가 일관되지 않은 점에도 유의하십시오. `ProductWriteFromAction` 은 `Form` 의 오타이고, `ProductwriteAction` 은 `w` 가 소문자입니다. 클래스 이름의 오타는 컴파일 오류를 내지 않으므로 발견하기 어렵습니다. 이름 규칙을 일관되게 지키는 습관이 필요합니다.

---

## web-study-11: 게시판 (최종 형태)

레포지토리에서 가장 완성된 구조입니다. 구성은 [[12-MVC-Model2]] 문서 4 절에 정리했습니다.

| 계층 | 파일 |
|------|------|
| 프런트 컨트롤러 | `controller/BoardServlet.java` |
| 팩토리 | `controller/ActionFactory.java` |
| 명령 인터페이스 | `controller/action/Action.java` |
| 명령 구현체 9 개 | `controller/action/Board*Action.java` |
| Model | `dao/BoardDAO.java`, `dto/BoardVO.java` |
| 연결 유틸리티 | `util/DBManager.java` |
| View | `webapp/board/*.jsp` |

### 사전 준비

```sql
create table board(
    num int auto_increment primary key,
    name varchar(20),
    email varchar(50),
    pass varchar(20),
    title varchar(100),
    content varchar(2000),
    readcount int default 0,
    writedate timestamp default current_timestamp
);
```

> 이 정의문도 레포지토리에 없으며, `BoardVO` 의 필드 타입과 `BoardDAO` 가 조회하는 컬럼 이름에서 재구성한 것입니다.

### 실습 순서

1. `DBTest.jsp` 로 연결을 확인합니다.
2. `index.jsp` 에서 게시판 목록으로 이동합니다.
3. 글을 등록하고 목록에 나타나는지 확인합니다.
4. 제목을 눌러 상세 화면으로 이동하고, 조회수가 증가하는지 확인합니다.
5. 비밀번호 확인 후 수정과 삭제를 수행합니다.

### 아홉 개 Action 의 호출 경로

| `command` | Action | 화면 전환 |
|-----------|--------|-----------|
| `board_list` | `BoardListAction` | 목록 표시 |
| `board_write_form` | `BoardWriteFormAction` | 등록 폼 표시 |
| `board_write` | `BoardWriteAction` | 등록 후 목록으로 |
| `board_view` | `BoardViewAction` | 상세 표시 |
| `board_check_pass_form` | `BoardCheckPassFormAction` | 비밀번호 입력 폼 |
| `board_check_pass` | `BoardCheckAction` | 비밀번호 검증 |
| `board_update_form` | `BoardUpdateFormAction` | 수정 폼 표시 |
| `board_update` | `BoardUpdateAction` | 수정 후 목록으로 |
| `board_delete` | `BoardDeleteAction` | 삭제 후 목록으로 |

### 확인할 것

1. **Console 로그로 흐름을 추적하십시오.** `BoardServlet` 과 `ActionFactory` 에 이미 출력문이 들어 있습니다.

```java
System.out.println("BoardServlet에서 요청을 받음을 확인" + command);
System.out.println("ActionFactory : " + command);
```

화면을 조작하면서 Console 뷰를 보면 어떤 `command` 가 전달되는지 실시간으로 확인할 수 있습니다.

2. **`command` 없이 호출해 보십시오.** `http://localhost:8080/web-study-11/BoardServlet` 을 요청하면 `ActionFactory.getAction()` 의 `command.equals()` 에서 `NullPointerException` 이 발생합니다. [[12-MVC-Model2]] 문서 6.1 절의 방법으로 수정해 보십시오.

3. **잘못된 `command` 를 보내 보십시오.** `BoardServlet?command=xxx` 를 요청하면 예외는 없지만 빈 화면이 표시됩니다. `action` 이 `null` 이어서 아무 응답도 생성되지 않기 때문입니다.

---

## 실습을 마친 뒤의 개선 과제

레포지토리의 코드를 그대로 실행하는 데 그치지 말고, 다음 과제를 직접 수행해 보십시오. 각 과제는 위키의 해당 문서에서 근거를 찾을 수 있습니다.

| 과제 | 대상 | 참조 문서 |
|------|------|-----------|
| 인코딩 설정을 필터로 옮기기 | `BoardServlet`, `ProductServlet` | [[14-Filter-Listener-Error]] |
| `ActionFactory` 의 `if` 연쇄를 `Map` 으로 대체 | `ActionFactory` | [[12-MVC-Model2]] 6.2 |
| `command` 가 `null` 일 때 방어 | `ActionFactory` | [[12-MVC-Model2]] 6.1 |
| DAO 를 try-with-resources 로 재작성 | `BoardDAO`, `ProductDAO` | [[11-JDBC]] 3.1 |
| 사용자 입력 출력에 `<c:out>` 적용 | `boardList.jsp`, `boardView.jsp` | [[09-EL]] 8 |
| 날짜 패턴 `YYYY` 를 `yyyy` 로 수정 | `boardList.jsp` | [[10-JSTL]] 4.1 |
| `insert` SQL 에 컬럼 이름 명시 | `MemberDAO.insertMember()` | [[11-JDBC]] 6.4 |
| 게시판 목록에 페이지 나누기 추가 | `BoardDAO`, `BoardListAction`, `boardList.jsp` | [[16-Learning-Roadmap]] |
| 파일 첨부 기능 추가 | `web-study-11` | [[13-File-Upload]] |
| 커넥션 풀로 교체 | `DBManager` | [[11-JDBC]] 4 |

## 다음 문서

[[16-Learning-Roadmap]] 에서 학습 방법과 이후 진로를 다룹니다.
