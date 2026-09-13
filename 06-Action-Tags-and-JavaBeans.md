# 06. 액션 태그와 자바빈즈

**액션 태그(Action Tag)** 는 JSP 가 기본으로 제공하는 XML 형식의 태그입니다. 스크립틀릿으로 작성하던 일부 작업을 태그 형태로 바꾸어, JSP 안의 Java 코드를 줄이는 것이 목적입니다.

## 1. 액션 태그 목록

| 태그 | 역할 |
|------|------|
| `<jsp:include>` | 다른 페이지의 실행 결과를 현재 위치에 포함 |
| `<jsp:forward>` | 다른 페이지로 요청을 전달 |
| `<jsp:param>` | `include`, `forward` 에 파라미터를 추가로 전달 |
| `<jsp:useBean>` | 자바빈즈 객체를 생성하거나 기존 객체를 조회 |
| `<jsp:setProperty>` | 자바빈즈의 속성 값 설정 |
| `<jsp:getProperty>` | 자바빈즈의 속성 값 출력 |
| `<jsp:plugin>` | 애플릿 삽입 (현재는 사용하지 않음) |

액션 태그는 XML 문법을 따르므로 **시작 태그와 종료 태그가 반드시 짝을 이루어야 합니다.** 내용이 없으면 `<jsp:include page="a.jsp" />` 처럼 빈 태그 형태로 닫습니다.

## 2. `<jsp:include>` 와 `include` 지시자의 차이

두 가지 모두 다른 파일을 포함하지만 동작 시점과 방식이 다릅니다.

| 구분 | `<%@ include file="..." %>` | `<jsp:include page="..." />` |
|------|---------------------------|------------------------------|
| 이름 | include 지시자 | include 액션 태그 |
| 포함 시점 | 번역 시점 | 요청 처리 시점 (매 요청마다) |
| 포함 대상 | 대상 파일의 **소스 코드** | 대상 파일의 **실행 결과** |
| 번역 결과 | 하나의 서블릿으로 합쳐짐 | 별도의 서블릿 두 개가 각각 실행됨 |
| 변수 공유 | 공유함 | 공유하지 않음 |
| 속성 지정 | `file` (정적 문자열만 가능) | `page` (EL 이나 표현식으로 동적 지정 가능) |
| 파라미터 전달 | 불가능 | `<jsp:param>` 으로 가능 |
| 대상 확장자 | `.jsp`, `.html`, 그 밖의 텍스트 파일 | `.jsp`, `.html`, 서블릿 |

### 2.1 선택 기준

- **include 지시자**를 쓰는 경우: 내용이 거의 바뀌지 않는 머리말과 꼬리말처럼, 변수를 공유해야 하고 매 요청마다 별도 실행이 필요 없는 조각.
- **include 액션 태그**를 쓰는 경우: 포함할 파일의 경로가 조건에 따라 달라지거나, 포함 대상이 자체적인 로직을 실행해야 하는 경우.

### 2.2 사용 예

```jsp
<%-- 정적 포함: header.jsp 의 소스가 이 자리에 삽입되어 함께 번역됩니다. --%>
<%@ include file="/common/header.jsp" %>

<%-- 동적 포함: menu.jsp 가 별도로 실행되고 그 출력 결과만 삽입됩니다. --%>
<jsp:include page="/common/menu.jsp">
    <jsp:param name="current" value="board" />
</jsp:include>
```

`<jsp:param>` 으로 전달한 값은 포함되는 페이지에서 `request.getParameter("current")` 또는 `${param.current}` 로 읽습니다. 이 파라미터는 포함되는 페이지가 실행되는 동안에만 추가되며, 원래 요청의 파라미터를 덮어쓰지 않습니다.

## 3. `<jsp:forward>`

현재 페이지의 처리를 중단하고 다른 페이지로 요청을 넘깁니다.

```jsp
<jsp:forward page="/board/boardList.jsp">
    <jsp:param name="msg" value="등록되었습니다" />
</jsp:forward>
```

이는 스크립틀릿으로 다음과 같이 작성한 것과 같은 동작입니다.

```jsp
<%
    request.getRequestDispatcher("/board/boardList.jsp").forward(request, response);
%>
```

`forward` 는 브라우저 주소창을 바꾸지 않고 서버 내부에서 요청을 넘깁니다. 자세한 동작과 `sendRedirect` 와의 차이는 [[07-Page-Navigation]] 문서에 있습니다.

## 4. 자바빈즈

**자바빈즈(JavaBeans)** 는 데이터를 담아 계층 사이에서 주고받기 위한 Java 클래스이며, 다음 네 가지 규약을 따릅니다.

1. `public` 클래스일 것
2. 인자가 없는 `public` 기본 생성자를 가질 것
3. 모든 필드를 `private` 으로 선언할 것
4. 각 필드마다 `getXxx()` / `setXxx()` 메서드를 제공할 것 (`boolean` 타입은 `isXxx()` 도 허용)

이 규약이 필요한 이유는, JSP 컨테이너와 EL 이 **리플렉션(실행 중에 클래스의 구조를 조사해 메서드를 호출하는 기능)** 으로 객체를 다루기 때문입니다. 컨테이너는 필드 이름을 직접 읽지 않고, 정해진 이름 규칙의 메서드를 찾아 호출합니다.

### 4.1 레포지토리의 자바빈즈

```java
// web-study-09/src/main/java/com/saeyan/dto/MemberVO.java
package com.saeyan.dto;

public class MemberVO {

	private String name;
	private String userid;
	private String pwd;
	private String email;
	private String phone;
	private int admin;

	public String getName() {
		return name;
	}
	public void setName(String name) {
		this.name = name;
	}
	public String getUserid() {
		return userid;
	}
	public void setUserid(String userid) {
		this.userid = userid;
	}
	// ... 나머지 필드의 getter 와 setter

	@Override
	public String toString() {
		return "MemberVo [name=" + name + ", userid=" + userid + ", pwd=" + pwd
				+ ", email=" + email + ", phone=" + phone + ", admin=" + admin + "]";
	}
}
```

이 클래스에는 생성자를 하나도 작성하지 않았습니다. Java 는 생성자를 하나도 선언하지 않은 클래스에 인자 없는 기본 생성자를 자동으로 추가하므로 규약 2 를 만족합니다. **인자가 있는 생성자를 하나라도 작성하면 기본 생성자가 자동으로 추가되지 않으므로, 그때는 기본 생성자를 직접 선언해야 합니다.**

Eclipse 에서는 필드만 작성한 뒤 `Source` → `Generate Getters and Setters` 로 접근자 메서드를 한 번에 생성할 수 있습니다.

### 4.2 VO, DTO, 빈이라는 이름

같은 형태의 클래스를 프로젝트마다 다른 이름으로 부릅니다.

| 이름 | 원래 의미 |
|------|-----------|
| VO (Value Object) | 값 자체로 동등성을 판단하며 변경되지 않는 객체 |
| DTO (Data Transfer Object) | 계층 사이에서 데이터를 옮기기 위한 객체 |
| 빈 (Bean) | 자바빈즈 규약을 따르는 객체 |

이 레포지토리는 클래스 이름에 `VO` 접미어를 붙이면서 패키지 이름은 `dto` 로 두었습니다(`com.saeyan.dto.MemberVO`). 엄밀한 구분보다는 교재의 관례를 따른 것이며, 실제 역할은 DTO 입니다.

## 5. `<jsp:useBean>`

자바빈즈 객체를 생성하거나, 지정한 스코프에 이미 있으면 그것을 가져옵니다.

```jsp
<jsp:useBean id="member" class="com.saeyan.dto.MemberVO" scope="request" />
```

| 속성 | 설명 |
|------|------|
| `id` | 생성한 객체를 참조할 이름. 스크립틀릿에서 변수명으로도 사용 가능 |
| `class` | 생성할 클래스의 완전한 이름 (패키지 포함) |
| `scope` | `page`(기본값), `request`, `session`, `application` |
| `type` | `id` 변수의 선언 타입. 인터페이스나 상위 클래스를 지정할 때 사용 |
| `beanName` | 직렬화된 빈을 적재할 때 사용. `class` 대신 지정 |

이 태그의 동작은 다음 스크립틀릿과 같습니다.

```jsp
<%
    MemberVO member = (MemberVO) request.getAttribute("member");
    if (member == null) {
        member = new MemberVO();
        request.setAttribute("member", member);
    }
%>
```

즉 **없으면 만들고 있으면 재사용**합니다. 이 성질 때문에 컨트롤러가 이미 담아 둔 객체를 뷰에서 그대로 받아 쓸 수 있습니다.

## 6. `<jsp:setProperty>` 와 `<jsp:getProperty>`

### 6.1 값 하나씩 설정

```jsp
<jsp:setProperty name="member" property="name" value="홍길동" />
```

`name` 은 `<jsp:useBean>` 의 `id` 와 같은 값이어야 하며, `property` 는 setter 메서드 이름에서 `set` 을 떼고 첫 글자를 소문자로 바꾼 것입니다. 위 태그는 `member.setName("홍길동")` 을 호출합니다.

### 6.2 요청 파라미터를 자동으로 채우기

`property="*"` 를 지정하면, 요청 파라미터의 이름과 빈의 속성 이름을 대조해 일치하는 것을 모두 설정합니다.

```jsp
<jsp:useBean id="member" class="com.saeyan.dto.MemberVO" />
<jsp:setProperty name="member" property="*" />
```

폼이 다음과 같다면, 위 두 줄만으로 여섯 개의 setter 가 모두 호출됩니다.

```html
<form action="join.jsp" method="post">
  <input type="text" name="name">
  <input type="text" name="userid">
  <input type="password" name="pwd">
  <input type="text" name="email">
  <input type="text" name="phone">
  <input type="hidden" name="admin" value="0">
  <input type="submit" value="가입">
</form>
```

같은 일을 스크립틀릿으로 쓰면 다음과 같습니다.

```jsp
<%
    MemberVO member = new MemberVO();
    member.setName(request.getParameter("name"));
    member.setUserid(request.getParameter("userid"));
    member.setPwd(request.getParameter("pwd"));
    member.setEmail(request.getParameter("email"));
    member.setPhone(request.getParameter("phone"));
    member.setAdmin(Integer.parseInt(request.getParameter("admin")));
%>
```

`property="*"` 방식은 코드가 짧아지는 대신 다음 점에 주의해야 합니다.

- 파라미터 값은 문자열인데 빈의 속성이 `int` 인 경우, 컨테이너가 자동으로 변환합니다. 변환할 수 없는 값이면 예외가 발생합니다.
- 파라미터가 전송되지 않은 속성은 setter 를 호출하지 않고 건너뜁니다.
- 폼에 없는 파라미터를 사용자가 임의로 추가해 보내면 의도하지 않은 속성까지 설정될 수 있습니다. 권한 값처럼 사용자가 바꾸면 안 되는 필드가 있는 클래스에는 사용하지 마십시오.

### 6.3 값 출력

```jsp
<jsp:getProperty name="member" property="name" />
```

`member.getName()` 을 호출해 그 결과를 출력합니다.

## 7. 액션 태그와 EL 의 관계

`<jsp:getProperty>` 는 EL 로 더 짧게 쓸 수 있습니다.

```jsp
<%-- 액션 태그 --%>
<jsp:getProperty name="member" property="name" />

<%-- EL --%>
${member.name}
```

두 표현은 같은 `getName()` 을 호출하지만 차이가 있습니다.

| 구분 | `<jsp:getProperty>` | EL `${member.name}` |
|------|---------------------|---------------------|
| 대상이 `null` 일 때 | `NullPointerException` 발생 | 빈 문자열 출력 |
| 스코프 검색 | `name` 에 해당하는 빈이 지정 스코프에 없으면 오류 | page → request → session → application 순서로 자동 검색 |
| 중첩 속성 | 불가능 | `${board.writer.name}` 처럼 가능 |

EL 이 모든 면에서 간결하므로, 현재는 `<jsp:getProperty>` 대신 EL 을 사용합니다. 이 레포지토리의 뷰 코드도 EL 을 사용합니다.

```jsp
<%-- web-study-11/src/main/webapp/board/boardList.jsp --%>
<td>${board.num }</td>
<td>${board.name}</td>
```

## 8. 액션 태그의 현재 위치

`<jsp:useBean>` 과 `<jsp:setProperty>` 는 Model 1 구조, 즉 JSP 가 컨트롤러 역할까지 겸하던 시기의 기술입니다. 컨트롤러를 서블릿으로 분리한 Model 2 구조에서는 서블릿이 파라미터를 읽어 DTO 를 만들고 `request.setAttribute()` 로 넘기므로, JSP 안에서 빈을 생성할 일이 없습니다.

이 레포지토리의 `web-study-09` 이후 코드도 액션 태그 대신 서블릿에서 DTO 를 구성합니다.

```java
// web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java
MemberVO mvo = mdao.getMember(userid);
HttpSession session = request.getSession();
session.setAttribute("loginUser", mvo);
```

정리하면 다음과 같습니다.

| 태그 | 현재 권장 여부 |
|------|----------------|
| `<jsp:include>`, `<jsp:param>` | 사용 가능. 화면 조각을 조합할 때 유용 |
| `<jsp:forward>` | 서블릿에서 `RequestDispatcher` 로 처리하는 편이 일반적 |
| `<jsp:useBean>`, `<jsp:setProperty>`, `<jsp:getProperty>` | Model 2 에서는 사용하지 않음. EL 로 대체 |
| `<jsp:plugin>` | 사용하지 않음 |

기존 코드를 읽기 위해 문법은 알아 두되, 새로 작성하는 코드에서는 EL 과 JSTL 을 사용하십시오.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| 자바빈즈 규약을 따르는 DTO | `web-study-09/src/main/java/com/saeyan/dto/MemberVO.java` |
| `Timestamp` 필드를 가진 DTO | `web-study-11/src/main/java/com/saeyan/dto/BoardVO.java` |
| 서블릿에서 DTO 를 만들어 스코프에 담기 | `web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java` |
| EL 로 빈 속성 출력 | `web-study-11/src/main/webapp/board/boardList.jsp` |

## 다음 문서

[[07-Page-Navigation]] 에서 `forward` 와 `sendRedirect` 의 차이를 다룹니다.
