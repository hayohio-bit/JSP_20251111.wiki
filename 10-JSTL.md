# 10. JSTL (JSP Standard Tag Library)

**JSTL** 은 조건문, 반복문, 날짜 형식 변환처럼 JSP 에서 반복적으로 필요한 기능을 태그로 제공하는 표준 태그 라이브러리입니다. [[09-EL]] 문서의 EL 이 값의 출력을 담당한다면, JSTL 은 흐름 제어와 변환을 담당합니다. 두 가지를 함께 쓰면 스크립틀릿을 완전히 없앨 수 있습니다.

## 1. 이 레포지토리의 JSTL 버전

`WEB-INF/lib` 에 두 개의 jar 가 함께 들어 있습니다.

| 파일 | Specification-Version | Implementation-Version | 내용 |
|------|----------------------|------------------------|------|
| `jstl.jar` | 1.1 | 1.1.2 | JSTL API (`javax.servlet.jsp.jstl` 패키지) |
| `standard.jar` | 1.1 | 1.1.2 | Jakarta Taglibs 의 구현체와 TLD 파일 |

> 위 버전은 각 jar 의 `META-INF/MANIFEST.MF` 를 직접 열어 확인했습니다. `standard.jar` 안의 `META-INF/c.tld` 에도 `<tlib-version>1.1</tlib-version>` 로 기재되어 있습니다.

JSTL 1.2 는 두 파일이 `jstl-1.2.jar` 하나로 통합되어 있습니다. 따라서 **jar 가 두 개면 1.1, 하나면 1.2** 라고 구분할 수 있습니다. 레포지토리 루트의 `README.md` 에는 Maven 의존성이 1.2 로 기재되어 있으나, 실제 프로젝트에 포함된 것은 1.1.2 입니다. 문법과 URI 는 두 버전이 동일하므로 실습에는 차이가 없습니다.

Maven 을 사용하는 프로젝트라면 다음과 같이 선언합니다.

```xml
<!-- JSTL 1.2 (Tomcat 9, javax 네임스페이스) -->
<dependency>
    <groupId>javax.servlet</groupId>
    <artifactId>jstl</artifactId>
    <version>1.2</version>
</dependency>
```

Tomcat 10 이상에서는 `jakarta.servlet.jsp.jstl` 를 사용하는 별도 아티팩트가 필요합니다.

## 2. 다섯 개의 라이브러리

| 라이브러리 | 접두어 | URI | 담당 기능 |
|-----------|--------|-----|-----------|
| Core | `c` | `http://java.sun.com/jsp/jstl/core` | 변수, 조건, 반복, URL |
| Formatting | `fmt` | `http://java.sun.com/jsp/jstl/fmt` | 날짜와 숫자 형식, 다국어 |
| Functions | `fn` | `http://java.sun.com/jsp/jstl/functions` | 문자열 처리 함수 |
| SQL | `sql` | `http://java.sun.com/jsp/jstl/sql` | 데이터베이스 조회 |
| XML | `x` | `http://java.sun.com/jsp/jstl/xml` | XML 파싱과 변환 |

사용하려면 JSP 상단에 `taglib` 지시자로 선언합니다.

```jsp
<%@ taglib prefix="c" uri="http://java.sun.com/jsp/jstl/core"%>
<%@ taglib prefix="fmt" uri="http://java.sun.com/jsp/jstl/fmt"%>
<%@ taglib prefix="fn" uri="http://java.sun.com/jsp/jstl/functions"%>
```

`prefix` 값은 임의로 정할 수 있지만, 위의 관례를 따르는 것이 일반적입니다.

> **URI 의 `jsp` 부분에 유의하십시오.** `http://java.sun.com/jstl/core` 는 JSTL 1.0 의 URI 이고, `http://java.sun.com/jsp/jstl/core` 가 JSTL 1.1 이상의 URI 입니다. 1.0 URI 를 쓰면 EL 이 평가되지 않고 문자열 그대로 출력되거나 태그를 찾지 못하는 오류가 발생합니다.

## 3. Core 라이브러리

### 3.1 값 출력: `<c:out>`

```jsp
<c:out value="${board.title}" />
<c:out value="${board.title}" default="제목 없음" />
<c:out value="${board.content}" escapeXml="false" />
```

| 속성 | 설명 | 기본값 |
|------|------|--------|
| `value` | 출력할 값 | 필수 |
| `default` | `value` 가 `null` 이거나 비었을 때 대신 출력할 값 | 없음 |
| `escapeXml` | HTML 특수문자를 엔티티로 변환할지 여부 | `true` |

`${board.title}` 과의 차이는 `escapeXml` 의 기본 동작입니다. `<c:out>` 은 `<`, `>`, `&`, `'`, `"` 를 변환하므로 XSS 공격을 막습니다. 자세한 내용은 [[09-EL]] 문서 8 절에 있습니다.

레포지토리의 최초 JSTL 예제도 `<c:out>` 입니다.

```jsp
<%-- web-study-07/src/main/webapp/10_jstl.jsp --%>
<%@ taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c" %>
...
	<c:out value="Hello World!"></c:out><br>
	Hello World!
```

### 3.2 변수 설정: `<c:set>`

```jsp
<c:set var="total" value="${price * count}" />
<c:set var="name" value="홍길동" scope="session" />

<%-- 태그 본문을 값으로 사용 --%>
<c:set var="message">
    안녕하세요, ${loginUser.name}님
</c:set>

<%-- 객체의 속성을 설정 --%>
<c:set target="${member}" property="name" value="홍길동" />
```

| 속성 | 설명 |
|------|------|
| `var` | 저장할 변수 이름 |
| `value` | 저장할 값. 생략하면 태그 본문이 값이 됨 |
| `scope` | `page`(기본), `request`, `session`, `application` |
| `target` | 값을 설정할 대상 객체 (`var` 대신 사용) |
| `property` | `target` 객체의 속성 이름 |

### 3.3 변수 삭제: `<c:remove>`

```jsp
<c:remove var="message" scope="session" />
```

`scope` 를 생략하면 네 스코프 모두에서 해당 이름의 속성을 제거합니다.

### 3.4 조건 하나: `<c:if>`

```jsp
<c:if test="${not empty loginUser}">
    ${loginUser.name}님 안녕하세요.
</c:if>

<c:if test="${loginUser.admin == 1}">
    <a href="admin.do">관리자 메뉴</a>
</c:if>
```

**`<c:if>` 에는 `else` 가 없습니다.** 두 갈래로 나누려면 조건을 반대로 한 `<c:if>` 를 하나 더 쓰거나 `<c:choose>` 를 사용합니다.

`test` 속성의 결과를 변수에 담아 재사용할 수도 있습니다.

```jsp
<c:if test="${not empty boardList}" var="hasBoard" />
```

### 3.5 여러 갈래 조건: `<c:choose>`

```jsp
<c:choose>
    <c:when test="${score >= 90}">A</c:when>
    <c:when test="${score >= 80}">B</c:when>
    <c:when test="${score >= 70}">C</c:when>
    <c:otherwise>F</c:otherwise>
</c:choose>
```

Java 의 `if` / `else if` / `else` 와 같은 구조입니다. 위에서부터 평가해 처음으로 `true` 인 `<c:when>` 만 실행하고 나머지는 건너뜁니다. 모두 `false` 이면 `<c:otherwise>` 가 실행됩니다.

`<c:choose>` 의 직접적인 자식으로는 `<c:when>` 과 `<c:otherwise>` 만 올 수 있습니다. 그 사이에 HTML 이나 공백 외의 다른 태그를 넣으면 오류가 발생합니다.

### 3.6 반복: `<c:forEach>`

가장 많이 쓰는 태그입니다.

```jsp
<%-- web-study-11/src/main/webapp/board/boardList.jsp --%>
<c:forEach var="board" items="${boardList }">
	<tr class="record" align="center">
		<td>${board.num }</td>
		<td>${board.title }</td>
		<td>${board.name}</td>
	</tr>
</c:forEach>
```

| 속성 | 설명 |
|------|------|
| `items` | 반복할 대상. 배열, `Collection`, `Map`, `Iterator`, 쉼표로 구분된 문자열 |
| `var` | 현재 원소를 담을 변수 이름 |
| `varStatus` | 반복 상태 정보를 담을 변수 이름 |
| `begin` | 시작 인덱스 (0 부터) |
| `end` | 종료 인덱스 (포함) |
| `step` | 증가 폭 |

`items` 없이 `begin` 과 `end` 만 쓰면 횟수 기반 반복이 됩니다.

```jsp
<c:forEach var="i" begin="1" end="10">
    ${i}
</c:forEach>
```

#### `varStatus` 의 속성

```jsp
<c:forEach var="board" items="${boardList}" varStatus="status">
    <tr class="${status.index % 2 == 0 ? 'even' : 'odd'}">
        <td>${status.count}</td>
        <td>${board.title}</td>
    </tr>
</c:forEach>
```

| 속성 | 값 |
|------|-----|
| `index` | 0 부터 시작하는 인덱스 |
| `count` | 1 부터 시작하는 순번 |
| `first` | 첫 번째 원소이면 `true` |
| `last` | 마지막 원소이면 `true` |
| `current` | 현재 원소 (`var` 와 같은 값) |
| `begin`, `end`, `step` | 태그에 지정한 값 |

번호를 매길 때는 `count`, 줄무늬 배경을 만들 때는 `index`, 구분자를 넣을 때는 `last` 를 사용합니다.

```jsp
<c:forEach var="tag" items="${tagList}" varStatus="s">
    ${tag}<c:if test="${not s.last}">, </c:if>
</c:forEach>
```

#### `Map` 반복

```jsp
<c:forEach var="entry" items="${paramMap}">
    ${entry.key} = ${entry.value}<br>
</c:forEach>
```

### 3.7 문자열 분리 반복: `<c:forTokens>`

```jsp
<c:forTokens var="fruit" items="사과,바나나,포도" delims=",">
    ${fruit}<br>
</c:forTokens>
```

`delims` 에 지정한 문자들을 구분자로 삼아 문자열을 나눈 뒤 반복합니다. 구분자를 여러 개 지정할 수도 있습니다(`delims=",;"`).

### 3.8 URL 생성: `<c:url>`

```jsp
<c:url var="viewUrl" value="/BoardServlet">
    <c:param name="command" value="board_view" />
    <c:param name="num" value="${board.num}" />
</c:url>

<a href="${viewUrl}">${board.title}</a>
```

`<c:url>` 은 두 가지 처리를 자동으로 수행합니다.

1. `value` 가 `/` 로 시작하면 앞에 컨텍스트 경로를 붙입니다. 위 예의 결과는 `/web-study-11/BoardServlet?command=board_view&num=3` 입니다.
2. `<c:param>` 의 값을 URL 인코딩합니다. 한글이나 공백이 포함되어도 안전합니다.

`var` 를 생략하면 결과를 그 자리에 바로 출력합니다.

```jsp
<a href="<c:url value='/BoardServlet'/>?command=board_list">목록</a>
```

### 3.9 리다이렉트: `<c:redirect>`

```jsp
<c:redirect url="/BoardServlet">
    <c:param name="command" value="board_list" />
</c:redirect>
```

`response.sendRedirect()` 와 같은 동작이며, `<c:url>` 과 마찬가지로 컨텍스트 경로를 자동으로 붙입니다.

### 3.10 외부 자원 포함: `<c:import>`

```jsp
<c:import url="/common/header.jsp" />
<c:import url="https://example.com/notice.txt" var="notice" />
```

`<jsp:include>` 와 달리 **다른 서버의 자원도 가져올 수 있습니다.** 가져온 내용을 변수에 담아 가공할 수도 있습니다.

### 3.11 예외 처리: `<c:catch>`

```jsp
<c:catch var="err">
    ${10 / 0}
</c:catch>
<c:if test="${not empty err}">
    오류가 발생했습니다: ${err.message}
</c:if>
```

본문에서 예외가 발생하면 `var` 에 지정한 변수에 예외 객체를 담고, 페이지 실행은 중단하지 않고 계속합니다.

## 4. Formatting 라이브러리

### 4.1 날짜 형식: `<fmt:formatDate>`

```jsp
<%-- web-study-11/src/main/webapp/board/boardList.jsp --%>
<td><fmt:formatDate value="${board.writedate}" pattern="YYYY-MM-dd" /></td>
```

| 속성 | 설명 |
|------|------|
| `value` | `java.util.Date` 또는 그 하위 타입 (`java.sql.Timestamp` 포함) |
| `pattern` | 출력 형식 문자열 |
| `type` | `date`, `time`, `both` |
| `dateStyle`, `timeStyle` | `short`, `medium`, `long`, `full` |
| `var` | 결과를 출력하지 않고 변수에 저장 |

`value` 에는 `Date` 계열 객체만 지정할 수 있습니다. `BoardVO` 의 `writedate` 필드가 `java.sql.Timestamp` 타입이므로 그대로 전달됩니다.

```java
// web-study-11/src/main/java/com/saeyan/dto/BoardVO.java
private Timestamp writedate;
```

DTO 의 날짜 필드를 `String` 으로 선언했다면 `<fmt:formatDate>` 를 쓸 수 없고 `ClassCastException` 이 발생합니다. DAO 에서 `rs.getString("writedate")` 가 아니라 `rs.getTimestamp("writedate")` 로 읽어야 하는 이유가 여기에 있습니다.

#### 패턴 문자

| 문자 | 의미 | 예 |
|------|------|-----|
| `yyyy` | 연도 4 자리 | 2026 |
| `MM` | 월 2 자리 | 09 |
| `dd` | 일 2 자리 | 14 |
| `HH` | 24 시간제 시각 | 15 |
| `hh` | 12 시간제 시각 | 03 |
| `mm` | 분 | 30 |
| `ss` | 초 | 45 |
| `a` | 오전/오후 | 오후 |
| `E` | 요일 | 월 |

> **레포지토리의 `pattern="YYYY-MM-dd"` 는 의도와 다른 결과를 낼 수 있습니다.** 대문자 `YYYY` 는 ISO 8601 의 주 기준 연도(week-based year)를 뜻하며, 연말과 연초의 특정 날짜에서 달력 연도와 한 해 차이가 납니다. 예를 들어 2025 년 12 월 29 일은 2026 년의 첫 주에 속하므로 `YYYY` 로는 2026 으로 출력됩니다. 달력 연도를 출력하려면 소문자 `yyyy` 를 사용하십시오. 같은 이유로 시각을 출력할 때 `hh` 를 쓰면 12 시간제여서 오후 3 시가 `03` 으로 나옵니다. 24 시간제는 대문자 `HH` 입니다.

### 4.2 숫자 형식: `<fmt:formatNumber>`

```jsp
<fmt:formatNumber value="${product.price}" pattern="#,###" />원
<fmt:formatNumber value="${rate}" type="percent" />
<fmt:formatNumber value="${amount}" type="currency" currencySymbol="₩" />
```

| `type` 값 | 결과 |
|-----------|------|
| `number` (기본) | 1,234,567 |
| `currency` | ₩1,234,567 |
| `percent` | 45% |

`pattern="#,###"` 은 세 자리마다 쉼표를 넣습니다. 상품 가격이나 금액을 표시할 때 사용합니다.

### 4.3 파싱: `<fmt:parseDate>`, `<fmt:parseNumber>`

```jsp
<fmt:parseDate value="${dateStr}" pattern="yyyy-MM-dd" var="parsedDate" />
<fmt:parseNumber value="${numStr}" var="parsedNum" />
```

문자열을 `Date` 나 숫자로 변환합니다. DTO 의 날짜 필드가 문자열인 경우 화면에서 변환해 쓸 수 있지만, 모델을 올바른 타입으로 만드는 편이 낫습니다.

### 4.4 로케일과 타임존

```jsp
<fmt:setLocale value="ko_KR" />
<fmt:setTimeZone value="Asia/Seoul" />
```

`<fmt:formatDate>` 와 `<fmt:formatNumber>` 의 결과가 예상과 다를 때는 서버의 기본 로케일과 타임존을 확인하십시오.

### 4.5 다국어 메시지

```jsp
<fmt:setBundle basename="messages" />
<fmt:message key="login.title" />
```

`WEB-INF/classes` 아래에 `messages_ko.properties`, `messages_en.properties` 를 두면 브라우저의 언어 설정에 따라 해당 파일의 값을 출력합니다.

## 5. Functions 라이브러리

EL 안에서 호출하는 함수 모음입니다.

```jsp
<%@ taglib prefix="fn" uri="http://java.sun.com/jsp/jstl/functions"%>
```

| 함수 | 반환 | 설명 |
|------|------|------|
| `fn:length(obj)` | `int` | 문자열 길이 또는 컬렉션 크기 |
| `fn:contains(str, sub)` | `boolean` | 포함 여부 |
| `fn:containsIgnoreCase(str, sub)` | `boolean` | 대소문자 무시 포함 여부 |
| `fn:startsWith(str, prefix)` | `boolean` | 접두어 일치 여부 |
| `fn:endsWith(str, suffix)` | `boolean` | 접미어 일치 여부 |
| `fn:indexOf(str, sub)` | `int` | 위치. 없으면 -1 |
| `fn:substring(str, begin, end)` | `String` | 부분 문자열 |
| `fn:substringBefore(str, sub)` | `String` | 특정 문자열 앞부분 |
| `fn:substringAfter(str, sub)` | `String` | 특정 문자열 뒷부분 |
| `fn:replace(str, before, after)` | `String` | 치환 |
| `fn:split(str, delims)` | `String[]` | 분리 |
| `fn:join(array, sep)` | `String` | 결합 |
| `fn:trim(str)` | `String` | 앞뒤 공백 제거 |
| `fn:toLowerCase(str)` | `String` | 소문자 변환 |
| `fn:toUpperCase(str)` | `String` | 대문자 변환 |
| `fn:escapeXml(str)` | `String` | HTML 특수문자 이스케이프 |

자주 쓰는 형태는 제목 줄임과 줄바꿈 변환입니다.

```jsp
<%-- 제목이 20 자를 넘으면 잘라서 표시 --%>
<c:choose>
    <c:when test="${fn:length(board.title) > 20}">
        ${fn:substring(board.title, 0, 20)}...
    </c:when>
    <c:otherwise>${board.title}</c:otherwise>
</c:choose>

<%-- 게시글 내용의 줄바꿈을 <br> 로 변환 --%>
${fn:replace(fn:escapeXml(board.content), newLine, "<br>")}
```

두 번째 예에서 `fn:escapeXml` 을 먼저 적용한 뒤 `<br>` 로 치환하는 순서가 중요합니다. 순서를 바꾸면 삽입한 `<br>` 까지 이스케이프되어 글자로 표시됩니다.

## 6. SQL 라이브러리

`<sql:query>` 와 `<sql:update>` 로 JSP 에서 직접 데이터베이스를 조회할 수 있습니다.

```jsp
<sql:setDataSource var="ds" driver="com.mysql.cj.jdbc.Driver"
    url="jdbc:mysql://localhost:3306/edudb" user="jdbctest" password="1234" />

<sql:query var="rs" dataSource="${ds}">
    select * from board order by num desc
</sql:query>

<c:forEach var="row" items="${rs.rows}">
    ${row.num} / ${row.title}<br>
</c:forEach>
```

> **이 라이브러리는 학습 목적으로만 사용하십시오.** 데이터베이스 접속 정보와 SQL 문이 화면 파일에 들어가므로, MVC 구조가 무너지고 화면 담당자가 데이터베이스 구조까지 알게 됩니다. 이 레포지토리도 SQL 라이브러리를 사용하지 않고 DAO 클래스로 데이터 접근을 분리합니다. [[11-JDBC]] 문서를 참조하십시오.

## 7. XML 라이브러리

`<x:parse>`, `<x:out>`, `<x:forEach>` 로 XML 문서를 다룹니다. XPath 표현식을 사용합니다. 현재는 JSON 이 널리 쓰이면서 사용 빈도가 낮아졌으므로, 이 위키에서는 존재만 언급합니다.

## 8. 스크립틀릿을 JSTL 로 바꾸는 대응표

| 스크립틀릿 | JSTL 과 EL |
|-----------|------------|
| `<% if (cond) { %> ... <% } %>` | `<c:if test="${cond}"> ... </c:if>` |
| `<% if (a) {...} else {...} %>` | `<c:choose><c:when test="${a}">...</c:when><c:otherwise>...</c:otherwise></c:choose>` |
| `<% for (Board b : list) { %> ... <% } %>` | `<c:forEach var="b" items="${list}"> ... </c:forEach>` |
| `<% for (int i=0;i<10;i++) { %>` | `<c:forEach var="i" begin="0" end="9">` |
| `<%= board.getTitle() %>` | `${board.title}` |
| `<% String s = "x"; %>` | `<c:set var="s" value="x" />` |
| `<% response.sendRedirect("a.jsp"); %>` | `<c:redirect url="/a.jsp" />` |

## 9. JSTL 이 동작하지 않을 때

| 증상 | 원인 | 조치 |
|------|------|------|
| `<c:forEach>` 가 글자 그대로 출력됨 | `taglib` 지시자 누락 또는 URI 오타 | 지시자와 URI 확인 |
| `The absolute uri ... cannot be resolved` | `jstl.jar`, `standard.jar` 가 `WEB-INF/lib` 에 없음 | jar 를 복사하고 서버 재기동 |
| `${...}` 가 평가되지 않고 그대로 출력됨 | JSTL 1.0 URI (`http://java.sun.com/jstl/core`) 사용 | `/jsp/` 가 포함된 URI 로 수정 |
| `javax.el.PropertyNotFoundException` | DTO 에 해당 이름의 getter 가 없음 | getter 이름 확인 |
| 목록이 비어 보임 | 컨트롤러가 담은 속성 이름과 `items` 의 이름이 다름 | `setAttribute()` 의 이름과 대조 |

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| 최초의 JSTL 예제 | `web-study-07/src/main/webapp/10_jstl.jsp` |
| 폼과 결과 처리 | `web-study-07/src/main/webapp/13_fruitSelectForm.jsp`, `13_fruitSelect.jsp` |
| `<c:forEach>` 와 `<fmt:formatDate>` | `web-study-11/src/main/webapp/board/boardList.jsp` |
| 상품 목록 | `web-study-10/src/main/webapp/product/productList.jsp` |
| JSTL jar 위치 | `web-study-07/src/main/webapp/WEB-INF/lib/` |

## 다음 문서

[[11-JDBC]] 에서 데이터베이스 연동을 다룹니다.
