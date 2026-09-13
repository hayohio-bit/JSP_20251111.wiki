# 04. JSP 기초와 동작 원리

**JSP(JavaServer Pages)** 는 HTML 문서 안에 Java 코드를 삽입해 동적인 화면을 생성하는 기술입니다. [[03-Servlet]] 문서에서 본 것처럼 서블릿에서 HTML 을 문자열로 조립하는 방식은 화면 구조를 파악하기 어렵습니다. JSP 는 그 관계를 뒤집어, HTML 을 그대로 작성하고 필요한 곳에만 Java 코드를 넣습니다.

## 1. 가장 단순한 JSP

```jsp
<%-- web-study-01/src/main/webapp/helloworld.jsp --%>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
<!DOCTYPE html>
<html>
<head>
<meta charset="UTF-8">
<title>Insert title here</title>
</head>
<body>
	<h1>Hello World!!!</h1>
</body>
</html>
```

첫 두 줄을 제외하면 일반 HTML 파일과 동일합니다. Eclipse 에서 JSP 파일을 생성하면 이 형태가 기본으로 만들어집니다.

## 2. JSP 가 실행되는 과정

JSP 는 그 자체로 실행되지 않습니다. 서블릿 컨테이너가 JSP 를 **서블릿 소스로 번역한 뒤 컴파일해서 실행**합니다. 전체 과정은 일곱 단계입니다.

| 단계 | 이름 | 수행 내용 |
|------|------|-----------|
| 1 | 번역 (Translation) | `.jsp` 파일을 `.java` 서블릿 소스로 변환 |
| 2 | 컴파일 (Compilation) | `.java` 를 `.class` 로 컴파일 |
| 3 | 클래스 적재 (Class Loading) | `.class` 를 JVM 메모리에 적재 |
| 4 | 인스턴스 생성 (Instantiation) | 서블릿 객체 생성 |
| 5 | 초기화 (Initialization) | `jspInit()` 호출 |
| 6 | 요청 처리 (Request Processing) | 요청마다 `_jspService()` 호출 |
| 7 | 소멸 (Destruction) | `jspDestroy()` 호출 |

1 번부터 5 번까지는 해당 JSP 에 **첫 요청이 들어왔을 때 한 번만** 수행됩니다. 이후 요청은 6 번만 수행하므로, 첫 요청만 느리고 두 번째부터는 서블릿과 성능 차이가 없습니다.

JSP 파일을 수정하면 컨테이너가 원본 파일의 수정 시각과 번역 결과의 수정 시각을 비교해, 원본이 더 최근이면 1 번부터 다시 수행합니다. 그래서 JSP 를 고치고 저장만 해도 다음 요청에 반영됩니다.

### 2.1 번역 결과를 직접 확인하는 방법

Tomcat 은 번역한 `.java` 와 `.class` 를 작업 디렉터리에 남깁니다. Eclipse 에서 관리하는 Tomcat 이라면 다음 경로 아래에 생성됩니다.

```
<워크스페이스>/.metadata/.plugins/org.eclipse.wst.server.core/tmp0/work/Catalina/localhost/<컨텍스트경로>/org/apache/jsp/
```

여기에 `helloworld_jsp.java` 와 `helloworld_jsp.class` 가 있습니다. `helloworld_jsp.java` 를 열어 보면 대략 다음과 같은 구조입니다.

```java
public final class helloworld_jsp extends org.apache.jasper.runtime.HttpJspBase {

    public void _jspService(HttpServletRequest request, HttpServletResponse response)
            throws java.io.IOException, ServletException {

        PageContext pageContext = null;
        HttpSession session = null;
        ServletContext application = null;
        ServletConfig config = null;
        JspWriter out = null;
        Object page = this;
        // ... 내장 객체들이 여기서 지역 변수로 선언됩니다.

        response.setContentType("text/html; charset=UTF-8");
        out = pageContext.getOut();

        out.write("<!DOCTYPE html>\n");
        out.write("<html>\n");
        out.write("<head>\n");
        // ... HTML 이 out.write() 호출로 바뀌어 있습니다.
    }
}
```

**이 번역 결과를 보면 JSP 의 여러 규칙이 설명됩니다.**

- HTML 텍스트는 `out.write()` 호출로 바뀝니다. 그래서 JSP 도 결국 서블릿이며 성능 차이가 없습니다.
- `request`, `response`, `out`, `session` 같은 **내장 객체가 `_jspService()` 안의 지역 변수로 선언**됩니다. 그래서 별도 선언 없이 바로 쓸 수 있고, 동시에 메서드 안에서만 유효합니다.
- 스크립틀릿(`<% %>`)에 작성한 코드는 `_jspService()` 안에 그대로 들어갑니다. 그래서 스크립틀릿에서는 내장 객체를 쓸 수 있습니다.
- 선언문(`<%! %>`)에 작성한 코드는 `_jspService()` **밖의 클래스 멤버**로 들어갑니다. 그래서 선언문에서는 내장 객체를 쓸 수 없습니다.

### 2.2 생명주기 메서드

| 메서드 | 호출 시점 | 재정의 가능 여부 |
|--------|-----------|------------------|
| `jspInit()` | 인스턴스 생성 후 1 회 | 가능. 선언문에 작성 |
| `_jspService(request, response)` | 요청마다 | 불가능. 컨테이너가 자동 생성하므로 직접 작성하면 번역 오류가 발생 |
| `jspDestroy()` | 소멸 시 1 회 | 가능. 선언문에 작성 |

```jsp
<%!
    public void jspInit() {
        System.out.println("JSP 초기화");
    }

    public void jspDestroy() {
        System.out.println("JSP 소멸");
    }
%>
```

## 3. 스크립팅 요소

JSP 안에 Java 코드를 넣는 문법은 네 가지입니다.

| 태그 | 이름 | 번역 결과에서의 위치 | 용도 |
|------|------|---------------------|------|
| `<%@ ... %>` | 지시자 (Directive) | 클래스 선언과 import 문 등 | 페이지 설정 |
| `<%! ... %>` | 선언문 (Declaration) | 클래스의 멤버 영역 | 필드와 메서드 선언 |
| `<% ... %>` | 스크립틀릿 (Scriptlet) | `_jspService()` 메서드 안 | 일반 Java 문장 |
| `<%= ... %>` | 표현식 (Expression) | `out.print(...)` 의 인자 | 값 출력 |
| `<%-- ... --%>` | JSP 주석 | 번역 결과에 포함되지 않음 | 설명 |

### 3.1 스크립틀릿과 표현식

```jsp
<%-- web-study-01/src/main/webapp/addition2.jsp --%>
<body>
	<%
		int num1 = 10;
		int num2 = 20;
		int add = num1 + num2;
	%>

	<%= num1 %> + <%= num2 %> = <%= add %>
</body>
```

스크립틀릿 안의 문장에는 세미콜론이 필요하지만, **표현식에는 세미콜론을 붙이지 않습니다.** `<%= num1 %>` 이 번역 결과에서 `out.print(num1);` 로 바뀌기 때문입니다. `<%= num1; %>` 이라고 쓰면 `out.print(num1;);` 가 되어 번역 오류가 발생합니다.

표현식이 받는 것은 값이므로, 값을 만들어 내지 않는 문장(`if`, `for`, 대입문)은 표현식에 넣을 수 없습니다.

### 3.2 선언문

선언문은 클래스의 멤버 영역으로 번역됩니다.

```jsp
<%!
    // web-study-08/src/main/webapp/01_allMember.jsp 에서 인용
    Connection conn = null;
    PreparedStatement pstmt = null;
    ResultSet rs = null;

    String url = "jdbc:oracle:thin:@localhost:1521:xe";
    String uid = "test";
    String pass = "1234";
    String sql = "select * from member";
%>
```

> **선언문으로 선언한 변수는 모든 요청이 공유합니다.** 클래스의 인스턴스 필드로 번역되고, [[03-Servlet]] 문서 3.1 절에서 본 것처럼 서블릿 인스턴스는 하나만 생성되기 때문입니다. 위 예제처럼 `Connection` 을 선언문에 두면 두 사용자가 동시에 접속했을 때 한쪽이 `conn.close()` 를 호출한 직후 다른 쪽이 그 연결을 사용하려다 `SQLException` 이 발생할 수 있습니다. 학습용 예제이므로 그대로 두었지만, 실제로는 스크립틀릿 안의 지역 변수로 선언해야 합니다.

지역 변수와 멤버 변수의 차이를 확인하는 예제가 레포지토리에 있습니다.

```jsp
<%-- web-study-03/src/main/webapp/myCount.jsp --%>
<%
	int count=0;
	out.println("count : ");
	out.println(++count);
%>
```

`count` 가 스크립틀릿 안의 지역 변수이므로, 새로 고침을 몇 번 하든 항상 `1` 이 출력됩니다. 같은 변수를 선언문(`<%! int count=0; %>`)으로 옮기면 요청할 때마다 값이 1 씩 증가합니다. 두 가지를 직접 실행해 비교해 보십시오.

### 3.3 주석의 세 가지 종류

```jsp
<!-- HTML 주석: 번역 결과에 포함되며 브라우저로 전송됩니다. 사용자가 소스 보기로 확인할 수 있습니다. -->

<%-- JSP 주석: 번역 단계에서 제거되어 브라우저로 전송되지 않습니다. --%>

<%
    // Java 한 줄 주석
    /* Java 여러 줄 주석 */
%>
```

주석 안에 비밀번호나 내부 경로를 적어야 할 때는 반드시 JSP 주석을 사용하십시오. HTML 주석은 사용자에게 그대로 노출됩니다.

## 4. 지시자

### 4.1 `page` 지시자

페이지 전체에 적용되는 설정을 지정합니다.

| 속성 | 설명 | 기본값 |
|------|------|--------|
| `language` | 스크립팅 언어 | `java` |
| `contentType` | 응답의 `Content-Type` 헤더. 브라우저가 응답을 해석할 문자 집합을 결정 | `text/html` |
| `pageEncoding` | JSP **소스 파일 자체**의 문자 집합. 컨테이너가 파일을 읽을 때 사용 | `contentType` 의 charset 또는 ISO-8859-1 |
| `import` | 사용할 패키지와 클래스 | 없음 |
| `session` | `session` 내장 객체 사용 여부 | `true` |
| `buffer` | 응답 버퍼 크기 | `8kb` |
| `autoFlush` | 버퍼가 가득 찼을 때 자동 전송 여부 | `true` |
| `errorPage` | 예외 발생 시 이동할 페이지 | 없음 |
| `isErrorPage` | 이 페이지가 에러 처리 페이지인지 여부 | `false` |
| `isELIgnored` | EL 표현식을 무시할지 여부 | `false` |
| `trimDirectiveWhitespaces` | 지시자가 남기는 빈 줄 제거 여부 | `false` |

`contentType` 과 `pageEncoding` 은 역할이 다릅니다. `pageEncoding` 은 **서버가 `.jsp` 파일을 읽을 때** 적용하는 문자 집합이고, `contentType` 의 charset 은 **브라우저가 응답을 해석할 때** 적용하는 문자 집합입니다. 파일은 UTF-8 로 저장했는데 `pageEncoding` 이 다르면 JSP 안에 직접 쓴 한글이 깨지고, `contentType` 의 charset 이 다르면 출력 결과 전체가 깨집니다.

`import` 는 여러 번 선언할 수 있고, 쉼표로 나열할 수도 있습니다.

```jsp
<%-- web-study-03/src/main/webapp/06_import.jsp --%>
<%@page import="java.text.SimpleDateFormat"%>
<%@page import="java.util.Calendar" %>
<%@ page language="java" contentType="text/html; charset=UTF-8"
    pageEncoding="UTF-8"%>
```

```jsp
<%-- 쉼표로 나열하는 형태 --%>
<%@ page import="java.util.*, java.text.SimpleDateFormat" %>
```

Eclipse 에서 스크립틀릿 안의 클래스명에 커서를 두고 `Ctrl+Shift+O` 를 누르면 `import` 지시자가 자동으로 추가됩니다.

### 4.2 `include` 지시자

다른 파일의 **소스 코드**를 현재 파일에 합칩니다.

```jsp
<%@ include file="header.jsp" %>
```

번역 단계에서 `header.jsp` 의 내용이 이 위치에 문자 그대로 삽입된 뒤 전체가 하나의 서블릿으로 번역됩니다. 결과적으로 변수 영역을 공유하므로, `header.jsp` 에서 선언한 변수를 이 파일에서 그대로 사용할 수 있습니다. 반대로 같은 이름의 변수를 양쪽에서 선언하면 중복 선언 오류가 발생합니다.

`<jsp:include>` 액션 태그와의 차이는 [[06-Action-Tags-and-JavaBeans]] 문서에서 비교합니다.

### 4.3 `taglib` 지시자

커스텀 태그 라이브러리를 사용하겠다고 선언합니다.

```jsp
<%-- web-study-11/src/main/webapp/board/boardList.jsp --%>
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt"%>
```

`uri` 는 태그 라이브러리를 식별하는 값이고, `prefix` 는 이 페이지에서 해당 라이브러리의 태그 앞에 붙일 접두어입니다. 선언 후에는 `<c:forEach>`, `<fmt:formatDate>` 처럼 사용합니다. 자세한 내용은 [[10-JSTL]] 문서에 정리했습니다.

## 5. 요청 속성을 JSP 에서 꺼내 쓰기

서블릿이 `request.setAttribute()` 로 담은 값을 JSP 에서 꺼내는 예제입니다.

```jsp
<%-- web-study-01/src/main/webapp/addition03.jsp --%>
<%
	int num1 = (Integer)request.getAttribute("n1");
	int num2 = (Integer)request.getAttribute("n2");
	int add = (Integer)request.getAttribute("sum");
%>

<%= num1 %> + <%= num2 %> = <%= add %>
```

`getAttribute()` 의 반환형은 `Object` 이므로 원래 타입으로 형변환해야 합니다. `(Integer)` 로 변환한 뒤 `int` 변수에 대입하는 과정에서 자동 언박싱이 일어납니다.

**이 코드는 `addition03.jsp` 를 브라우저에서 직접 실행하면 실패합니다.** 속성 `n1` 이 없어 `getAttribute()` 가 `null` 을 반환하고, `null` 을 `int` 로 언박싱하는 과정에서 `NullPointerException` 이 발생하기 때문입니다. 반드시 이 값을 설정하는 서블릿(`AdditionServlet03`)을 거쳐 `forward` 로 도달해야 정상 동작합니다.

같은 일을 EL 로 작성하면 형변환과 `null` 처리가 사라집니다.

```jsp
${n1} + ${n2} = ${sum}
```

EL 은 `null` 을 빈 문자열로 출력하므로 예외가 발생하지 않습니다. 자세한 내용은 [[09-EL]] 문서에 있습니다.

## 6. 스크립틀릿을 줄여 나가는 방향

JSP 안에 Java 코드를 많이 넣으면 서블릿에서 HTML 을 조립할 때와 같은 문제가 다시 발생합니다. 화면 담당자가 읽기 어려워지고, 로직이 여러 JSP 에 흩어져 재사용되지 않습니다.

이 레포지토리의 프로젝트 번호를 따라가면 그 개선 과정이 드러납니다.

| 단계 | 대표 파일 | 화면에 있는 코드 |
|------|-----------|------------------|
| 스크립틀릿에 로직과 JDBC 를 모두 작성 | `web-study-08/src/main/webapp/01_allMember.jsp` | DB 연결, SQL 실행, 결과 출력이 전부 JSP 안에 있음 |
| 로직을 서블릿과 DAO 로 분리하고 JSP 는 출력만 담당 | `web-study-11/src/main/webapp/board/boardList.jsp` | EL 과 JSTL 만 사용하고 스크립틀릿이 없음 |

최종 형태인 `boardList.jsp` 에는 `<% %>` 가 한 곳도 없습니다.

```jsp
<c:forEach var="board" items="${boardList }">
	<tr class="record" align="center">
		<td>${board.num }</td>
		<td>${board.title }</td>
		<td>${board.name}</td>
		<td><fmt:formatDate value="${board.writedate}" pattern="YYYY-MM-dd" /></td>
		<td>${board.readcount}</td>
	</tr>
</c:forEach>
```

이 형태를 목표로 삼고 학습을 진행하십시오.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| 최소 형태의 JSP | `web-study-01/src/main/webapp/helloworld.jsp` |
| 스크립틀릿과 표현식 | `web-study-01/src/main/webapp/addition2.jsp` |
| 요청 속성 꺼내기 | `web-study-01/src/main/webapp/addition03.jsp` |
| `import` 지시자 | `web-study-03/src/main/webapp/06_import.jsp` |
| 지역 변수와 멤버 변수의 차이 | `web-study-03/src/main/webapp/myCount.jsp` |
| 스크립틀릿이 없는 JSP | `web-study-11/src/main/webapp/board/boardList.jsp` |

## 다음 문서

[[05-Implicit-Objects-and-Scope]] 에서 JSP 가 자동으로 제공하는 9 개 내장 객체와 데이터의 유효 범위를 다룹니다.
