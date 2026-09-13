# 18. 참고 자료

용어집과 문법 요약표를 모았습니다. 개념을 처음 배울 때는 해당 번호의 문서를, 문법이 기억나지 않을 때는 이 문서를 참조하십시오.

## 1. 용어집

### 1.1 서버와 실행 환경

| 용어 | 뜻 |
|------|-----|
| WAS (Web Application Server) | 서블릿과 JSP 를 실행하고 그 결과를 HTTP 응답으로 반환하는 서버 프로그램. Tomcat, JBoss, WebLogic 등 |
| 서블릿 컨테이너 | WAS 안에서 서블릿의 생성, 초기화, 요청 전달, 소멸을 관리하는 부분 |
| 웹 서버 | 정적 파일을 그대로 전송하는 서버. Apache HTTP Server, Nginx 등 |
| 컨텍스트 경로 (Context Path) | 하나의 서버에 배포된 여러 웹 애플리케이션을 구분하는 URL 접두어 |
| 배포 서술자 (Deployment Descriptor) | 웹 애플리케이션의 설정을 담은 `WEB-INF/web.xml` |
| WAR (Web Application Archive) | 웹 애플리케이션 전체를 하나로 묶은 배포 파일 |
| 문서 루트 (Document Root) | 브라우저가 접근할 수 있는 파일들의 최상위 디렉터리. 이 레포지토리에서는 `src/main/webapp` |

### 1.2 HTTP

| 용어 | 뜻 |
|------|-----|
| 무상태 (Stateless) | 요청 사이에 서버가 이전 요청의 정보를 유지하지 않는 성질 |
| 요청 파라미터 (Parameter) | 클라이언트가 보낸 이름과 값의 쌍. 항상 문자열 |
| 속성 (Attribute) | 서버 코드가 스코프에 저장한 객체 |
| 질의 문자열 (Query String) | URL 의 `?` 뒤에 오는 `이름=값&이름=값` 부분 |
| URL 인코딩 | URL 에 쓸 수 없는 문자를 `%XX` 형태로 변환하는 처리 |
| MIME 타입 | 데이터의 형식을 나타내는 문자열. `text/html`, `image/jpeg` 등 |

### 1.3 JSP 와 서블릿

| 용어 | 뜻 |
|------|-----|
| 번역 (Translation) | JSP 파일을 서블릿 Java 소스로 변환하는 단계 |
| 스크립팅 요소 | JSP 안에 Java 코드를 넣는 문법. 지시자, 선언문, 스크립틀릿, 표현식 |
| 내장 객체 (Implicit Object) | JSP 에서 선언 없이 쓸 수 있는 9 개 객체 |
| 스코프 (Scope) | 속성이 유효하게 유지되는 범위. page, request, session, application |
| 포워드 (Forward) | 서버 내부에서 다른 자원으로 요청을 넘기는 이동 |
| 리다이렉트 (Redirect) | 브라우저에 다른 주소를 다시 요청하라고 지시하는 이동 |
| 자바빈즈 (JavaBeans) | 기본 생성자와 getter/setter 를 갖춘 데이터 클래스 규약 |

### 1.4 데이터베이스

| 용어 | 뜻 |
|------|-----|
| JDBC | Java 에서 데이터베이스에 접속해 SQL 을 실행하기 위한 표준 API |
| JDBC 드라이버 | 특정 데이터베이스 제품과 통신하는 JDBC 구현체 |
| 커넥션 풀 (Connection Pool) | 데이터베이스 연결을 미리 만들어 두고 빌려주는 방식 |
| DAO (Data Access Object) | SQL 실행과 결과 변환을 담당하는 클래스 |
| DTO (Data Transfer Object) | 계층 사이에서 데이터를 옮기는 클래스 |
| VO (Value Object) | 값 자체로 동등성을 판단하는 객체. 이 레포지토리에서는 DTO 와 같은 뜻으로 사용 |
| SQL 인젝션 | 입력값에 SQL 구문을 넣어 질의의 의미를 바꾸는 공격 |
| 트랜잭션 | 여러 SQL 을 전부 성공하거나 전부 취소되도록 묶는 단위 |
| 커넥션 누수 | 사용을 마친 연결을 닫지 않아 사용 가능한 연결이 소진되는 현상 |

### 1.5 구조와 패턴

| 용어 | 뜻 |
|------|-----|
| MVC | 애플리케이션을 Model, View, Controller 로 나누는 설계 방식 |
| Model 1 | JSP 가 로직과 화면을 모두 담당하는 구조 |
| Model 2 | 서블릿이 컨트롤러를 맡고 JSP 는 화면만 담당하는 구조 |
| 프런트 컨트롤러 | 모든 요청이 거쳐 가는 단일 진입점 |
| 커맨드 패턴 | 요청 처리 하나를 객체로 표현하는 설계 패턴 |
| 팩토리 패턴 | 객체 생성 책임을 별도 클래스에 모으는 설계 패턴 |
| 싱글턴 패턴 | 클래스의 인스턴스를 하나만 만들어 공유하는 설계 패턴 |
| PRG 패턴 | POST 처리 후 리다이렉트를 거쳐 GET 으로 결과를 보여 주는 규칙 |

### 1.6 보안

| 용어 | 뜻 |
|------|-----|
| XSS (Cross-Site Scripting) | 입력값에 스크립트를 넣어 다른 사용자의 브라우저에서 실행시키는 공격 |
| 세션 고정 | 공격자가 아는 세션 ID 를 피해자에게 사용하게 만들어 세션을 가로채는 공격 |
| HttpOnly | 자바스크립트에서 쿠키에 접근하지 못하게 하는 속성 |
| 허용 목록 (Allowlist) | 허용할 항목만 나열하는 검증 방식. 차단 목록보다 안전 |

---

## 2. JSP 문법 요약

### 2.1 스크립팅 요소

| 문법 | 이름 | 번역 결과에서의 위치 |
|------|------|---------------------|
| `<%@ ... %>` | 지시자 | 클래스 선언과 import |
| `<%! ... %>` | 선언문 | 클래스의 멤버 영역 |
| `<% ... %>` | 스크립틀릿 | `_jspService()` 메서드 안 |
| `<%= ... %>` | 표현식 | `out.print(...)` 의 인자 |
| `<%-- ... --%>` | JSP 주석 | 포함되지 않음 |

### 2.2 `page` 지시자의 주요 속성

```jsp
<%@ page language="java"
         contentType="text/html; charset=UTF-8"
         pageEncoding="UTF-8"
         import="java.util.*, com.saeyan.dto.BoardVO"
         session="true"
         errorPage="/error/error.jsp"
         isErrorPage="false"
         isELIgnored="false" %>
```

### 2.3 액션 태그

```jsp
<jsp:include page="/common/header.jsp">
    <jsp:param name="key" value="value" />
</jsp:include>

<jsp:forward page="/board/list.jsp" />

<jsp:useBean id="member" class="com.saeyan.dto.MemberVO" scope="request" />
<jsp:setProperty name="member" property="*" />
<jsp:getProperty name="member" property="name" />
```

---

## 3. 내장 객체 요약

| 객체 | 타입 | 주요 메서드 |
|------|------|-------------|
| `request` | `HttpServletRequest` | `getParameter()`, `setAttribute()`, `getRequestDispatcher()`, `getSession()`, `setCharacterEncoding()` |
| `response` | `HttpServletResponse` | `sendRedirect()`, `setContentType()`, `addCookie()`, `getWriter()` |
| `out` | `JspWriter` | `print()`, `println()` |
| `session` | `HttpSession` | `setAttribute()`, `getAttribute()`, `invalidate()`, `setMaxInactiveInterval()` |
| `application` | `ServletContext` | `setAttribute()`, `getInitParameter()`, `getRealPath()` |
| `pageContext` | `PageContext` | `setAttribute()`, `findAttribute()`, `getRequest()` |
| `config` | `ServletConfig` | `getInitParameter()` |
| `page` | `Object` | 사용하지 않음 |
| `exception` | `Throwable` | `getMessage()`. `isErrorPage="true"` 에서만 사용 가능 |

### 3.1 스코프 요약

| 스코프 | 객체 | 유효 범위 |
|--------|------|-----------|
| page | `pageContext` | 현재 페이지 |
| request | `request` | 하나의 요청. `forward` 포함 |
| session | `session` | 같은 브라우저의 연속 요청 |
| application | `application` | 애플리케이션 전체 |

---

## 4. EL 요약

### 4.1 내장 객체

| 객체 | 용도 |
|------|------|
| `param`, `paramValues` | 요청 파라미터 |
| `header`, `headerValues` | 요청 헤더 |
| `cookie` | 쿠키 (`${cookie.name.value}`) |
| `initParam` | `web.xml` 의 `<context-param>` |
| `pageScope`, `requestScope`, `sessionScope`, `applicationScope` | 각 스코프의 속성 |
| `pageContext` | `${pageContext.request.contextPath}` |

### 4.2 연산자

| 종류 | 연산자 |
|------|--------|
| 산술 | `+` `-` `*` `/`(`div`) `%`(`mod`) |
| 비교 | `==`(`eq`) `!=`(`ne`) `<`(`lt`) `>`(`gt`) `<=`(`le`) `>=`(`ge`) |
| 논리 | `&&`(`and`) `\|\|`(`or`) `!`(`not`) |
| 빈 값 | `empty` |
| 삼항 | `조건 ? 참 : 거짓` |

### 4.3 자주 쓰는 표현

```jsp
${pageContext.request.contextPath}       <%-- 컨텍스트 경로 --%>
${param.userid}                          <%-- 요청 파라미터 --%>
${sessionScope.loginUser.name}           <%-- 세션의 객체 속성 --%>
${empty boardList}                       <%-- 비었는지 확인 --%>
${not empty loginUser}                   <%-- 값이 있는지 확인 --%>
${board.readcount > 100 ? "인기" : ""}    <%-- 조건 분기 --%>
```

---

## 5. JSTL 요약

### 5.1 taglib 지시자

```jsp
<%@ taglib prefix="c"   uri="http://java.sun.com/jsp/jstl/core"%>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt"%>
<%@ taglib prefix="fn"  uri="http://java.sun.com/jsp/jstl/functions"%>
```

### 5.2 Core 태그

```jsp
<c:set var="name" value="값" scope="request" />
<c:remove var="name" scope="session" />
<c:out value="${board.title}" default="제목 없음" />

<c:if test="${not empty loginUser}"> ... </c:if>

<c:choose>
    <c:when test="${score >= 90}">A</c:when>
    <c:otherwise>F</c:otherwise>
</c:choose>

<c:forEach var="board" items="${boardList}" varStatus="s">
    ${s.count} : ${board.title}
</c:forEach>

<c:forEach var="i" begin="1" end="10" step="1">${i}</c:forEach>

<c:forTokens var="f" items="사과,바나나" delims=",">${f}</c:forTokens>

<c:url var="u" value="/BoardServlet">
    <c:param name="command" value="board_list" />
</c:url>

<c:redirect url="/BoardServlet" />
<c:import url="/common/header.jsp" />
<c:catch var="err"> ... </c:catch>
```

### 5.3 `varStatus` 속성

| 속성 | 값 |
|------|-----|
| `index` | 0 부터의 인덱스 |
| `count` | 1 부터의 순번 |
| `first` | 첫 번째이면 `true` |
| `last` | 마지막이면 `true` |

### 5.4 Formatting 태그

```jsp
<fmt:formatDate value="${board.writedate}" pattern="yyyy-MM-dd HH:mm" />
<fmt:formatNumber value="${product.price}" pattern="#,###" />
<fmt:formatNumber value="${rate}" type="percent" />
<fmt:parseDate value="${str}" pattern="yyyy-MM-dd" var="d" />
<fmt:setTimeZone value="Asia/Seoul" />
```

#### 날짜 패턴 문자

| 문자 | 의미 |
|------|------|
| `yyyy` | 연도 (달력 연도). 대문자 `YYYY` 는 주 기준 연도이므로 사용하지 마십시오 |
| `MM` | 월 |
| `dd` | 일 |
| `HH` | 24 시간제 시각. 소문자 `hh` 는 12 시간제 |
| `mm` | 분 |
| `ss` | 초 |
| `E` | 요일 |
| `a` | 오전/오후 |

### 5.5 Functions

```jsp
${fn:length(boardList)}
${fn:substring(board.title, 0, 20)}
${fn:replace(str, "\n", "<br>")}
${fn:toUpperCase(str)}
${fn:escapeXml(board.content)}
${fn:contains(str, "검색어")}
${fn:trim(str)}
${fn:split(str, ",")}
```

---

## 6. 서블릿 API 요약

### 6.1 서블릿 작성

```java
@WebServlet("/board.do")
public class BoardServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    @Override
    public void init() throws ServletException { }

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException { }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        request.setCharacterEncoding("utf-8");
        doGet(request, response);
    }

    @Override
    public void destroy() { }
}
```

### 6.2 필터 작성

```java
@WebFilter("/*")
public class EncodingFilter implements Filter {
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {
        request.setCharacterEncoding("UTF-8");
        chain.doFilter(request, response);
    }
}
```

### 6.3 리스너 작성

```java
@WebListener
public class AppInitListener implements ServletContextListener {
    @Override
    public void contextInitialized(ServletContextEvent sce) { }
    @Override
    public void contextDestroyed(ServletContextEvent sce) { }
}
```

### 6.4 URL 패턴

| 패턴 | 매칭 대상 |
|------|-----------|
| `/add` | 정확히 `/add` |
| `/board/*` | `/board/` 로 시작하는 모든 요청 |
| `*.do` | `.do` 로 끝나는 모든 요청 |
| `/` | 다른 패턴에 매칭되지 않은 모든 요청 |

---

## 7. JDBC 요약

### 7.1 드라이버와 URL

| 데이터베이스 | 드라이버 클래스 | URL 형식 |
|-------------|-----------------|----------|
| MySQL 8 | `com.mysql.cj.jdbc.Driver` | `jdbc:mysql://호스트:3306/스키마?serverTimezone=Asia/Seoul` |
| Oracle | `oracle.jdbc.driver.OracleDriver` | `jdbc:oracle:thin:@호스트:1521:SID` |

### 7.2 기본 형태

```java
try (Connection con = DBManager.getConnection();
     PreparedStatement pstmt = con.prepareStatement(
             "select * from board where num = ?")) {

    pstmt.setInt(1, num);

    try (ResultSet rs = pstmt.executeQuery()) {
        if (rs.next()) {
            BoardVO vo = new BoardVO();
            vo.setNum(rs.getInt("num"));
            vo.setTitle(rs.getString("title"));
            vo.setWritedate(rs.getTimestamp("writedate"));
        }
    }
} catch (SQLException e) {
    e.printStackTrace();
}
```

### 7.3 실행 메서드

| 메서드 | SQL | 반환 |
|--------|-----|------|
| `executeQuery()` | `SELECT` | `ResultSet` |
| `executeUpdate()` | `INSERT`, `UPDATE`, `DELETE` | 영향받은 행 수 (`int`) |

### 7.4 값 설정과 조회

| 타입 | 설정 | 조회 |
|------|------|------|
| 정수 | `setInt(1, v)` | `getInt("col")` |
| 문자열 | `setString(1, v)` | `getString("col")` |
| 실수 | `setDouble(1, v)` | `getDouble("col")` |
| 시각 | `setTimestamp(1, v)` | `getTimestamp("col")` |

자리표시자의 번호는 **1 부터** 시작합니다.

---

## 8. `web.xml` 요약

```xml
<?xml version="1.0" encoding="UTF-8"?>
<web-app xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xmlns="http://xmlns.jcp.org/xml/ns/javaee"
         xsi:schemaLocation="http://xmlns.jcp.org/xml/ns/javaee
                             http://xmlns.jcp.org/xml/ns/javaee/web-app_4_0.xsd"
         version="4.0">

  <display-name>web-study-11</display-name>

  <welcome-file-list>
    <welcome-file>index.jsp</welcome-file>
  </welcome-file-list>

  <context-param>
    <param-name>adminEmail</param-name>
    <param-value>admin@example.com</param-value>
  </context-param>

  <session-config>
    <session-timeout>30</session-timeout>   <!-- 단위: 분 -->
  </session-config>

  <error-page>
    <error-code>404</error-code>
    <location>/error/404.jsp</location>
  </error-page>
  <error-page>
    <exception-type>java.lang.Throwable</exception-type>
    <location>/error/error.jsp</location>
  </error-page>

  <filter>
    <filter-name>encodingFilter</filter-name>
    <filter-class>filter.EncodingFilter</filter-class>
  </filter>
  <filter-mapping>
    <filter-name>encodingFilter</filter-name>
    <url-pattern>/*</url-pattern>
  </filter-mapping>

</web-app>
```

---

## 9. 버전 대조표

| 구성 요소 | 이 레포지토리 | 확인 방법 |
|-----------|--------------|-----------|
| Java | 21 | `.settings/org.eclipse.wst.common.project.facet.core.xml` |
| Tomcat | 9.0 | 같은 파일의 `<runtime name>` |
| Servlet | 4.0 | `web.xml` 의 `version` 속성 |
| JSP | 2.3 | Tomcat 9 가 구현하는 사양 |
| EL | 3.0 | 같음 |
| JSTL | 1.1.2 | `jstl.jar` 의 `META-INF/MANIFEST.MF` |
| MySQL Connector/J | 8.3.0 | `WEB-INF/lib` 의 파일 이름 |
| Oracle JDBC | ojdbc8 23.2.0.0 | 같음 |

### Tomcat 버전별 사양

| Tomcat | Servlet | JSP | EL | 네임스페이스 | 최소 Java |
|--------|---------|-----|-----|-------------|-----------|
| 9.0.x | 4.0 | 2.3 | 3.0 | `javax.*` | 8 |
| 10.1.x | 6.0 | 3.1 | 5.0 | `jakarta.*` | 11 |

> 출처: <https://tomcat.apache.org/whichversion.html>

---

## 10. 외부 자료

| 자료 | 주소 |
|------|------|
| Apache Tomcat 버전 대조표 | <https://tomcat.apache.org/whichversion.html> |
| Apache Tomcat 9 문서 | <https://tomcat.apache.org/tomcat-9.0-doc/> |
| Jakarta Servlet 사양 | <https://jakarta.ee/specifications/servlet/> |
| Jakarta Pages (JSP) 사양 | <https://jakarta.ee/specifications/pages/> |
| MySQL Connector/J 문서 | <https://dev.mysql.com/doc/connector-j/en/> |
| Oracle JDBC 문서 | <https://docs.oracle.com/en/database/oracle/oracle-database/> |
| MDN Web Docs (한국어) | <https://developer.mozilla.org/ko/> |

## 위키 전체 목차

[[Home]] 문서에 학습 순서대로 정리된 전체 목차가 있습니다.
