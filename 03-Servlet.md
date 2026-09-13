# 03. 서블릿

**서블릿(Servlet)** 은 웹 요청을 처리하기 위해 서블릿 컨테이너가 관리하는 Java 클래스입니다. JSP 는 최종적으로 서블릿으로 번역되어 실행되므로, 서블릿의 동작을 먼저 이해하면 JSP 의 동작도 자연스럽게 이해할 수 있습니다.

## 1. 서블릿 클래스의 기본 형태

```java
// web-study-01/src/main/java/unit01/AdditionServlet01.java
package unit01;

import java.io.PrintWriter;
import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

@WebServlet("/add")                                  // (1) URL 매핑
public class AdditionServlet01 extends HttpServlet { // (2) HttpServlet 상속
    private static final long serialVersionUID = 1L; // (3) 직렬화 식별자

    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {   // (4) GET 요청 처리

        int num1 = 20;
        int num2 = 10;
        int add = num1 + num2;

        PrintWriter out = response.getWriter();      // (5) 응답 출력 스트림

        out.println("<html><head><title>Addition</title></head>");
        out.println("<body>");
        out.println(num1 + " + " + num2 + " = " + add);
        out.println("</body>");
        out.println("</html>");
    }

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        doGet(request, response);                    // (6) POST 를 GET 처리로 위임
    }
}
```

각 부분의 의미는 다음과 같습니다.

1. `@WebServlet("/add")` 는 이 클래스가 `/add` 경로의 요청을 처리한다고 서블릿 컨테이너에 알리는 애노테이션입니다.
2. `HttpServlet` 은 HTTP 프로토콜에 특화된 추상 클래스이며, `service()` 메서드가 요청의 HTTP 메서드를 판별해 `doGet()`, `doPost()` 등으로 분기하는 구현을 이미 가지고 있습니다.
3. `serialVersionUID` 는 직렬화(객체를 바이트 배열로 변환하는 작업) 시 클래스의 호환성을 식별하는 값입니다. `HttpServlet` 이 `Serializable` 을 구현하기 때문에 선언하며, 없어도 동작에는 지장이 없고 컴파일 경고만 발생합니다.
4. `doGet()` 은 브라우저가 GET 방식으로 요청했을 때 컨테이너가 호출하는 메서드입니다.
5. `response.getWriter()` 는 응답 본문에 문자를 기록하는 `PrintWriter` 를 반환합니다.
6. `doPost()` 에서 `doGet()` 을 호출하면 GET 과 POST 를 같은 로직으로 처리하게 됩니다.

## 2. 서블릿 관련 클래스의 상속 관계

```
javax.servlet.Servlet (인터페이스)
        ↑ 구현
javax.servlet.GenericServlet (추상 클래스, 프로토콜 독립)
        ↑ 상속
javax.servlet.http.HttpServlet (추상 클래스, HTTP 전용)
        ↑ 상속
AdditionServlet01 (개발자가 작성하는 클래스)
```

`GenericServlet` 은 `service(ServletRequest, ServletResponse)` 라는 프로토콜에 무관한 메서드만 정의합니다. `HttpServlet` 이 그 위에 HTTP 메서드별 분기를 추가했기 때문에, 웹 개발에서는 `HttpServlet` 을 상속합니다.

## 3. 서블릿 생명주기

서블릿 컨테이너는 서블릿 인스턴스를 다음 순서로 관리합니다.

| 단계 | 호출되는 메서드 | 호출 횟수 | 수행하는 일 |
|------|-----------------|-----------|-------------|
| 적재와 인스턴스 생성 | 기본 생성자 | 1 회 | 클래스를 메모리에 올리고 객체를 생성 |
| 초기화 | `init(ServletConfig)` | 1 회 | 데이터베이스 연결 준비, 설정 파일 읽기 등 |
| 요청 처리 | `service()` → `doGet()` / `doPost()` | 요청마다 | 실제 업무 처리 |
| 소멸 | `destroy()` | 1 회 | 자원 반납 |

### 3.1 인스턴스는 하나만 생성됩니다

서블릿 컨테이너는 하나의 서블릿 클래스에 대해 인스턴스를 **하나만** 생성하고, 여러 요청이 동시에 들어오면 그 하나의 인스턴스를 여러 스레드가 공유해 `service()` 를 호출합니다. 이 방식을 단일 인스턴스 다중 스레드 모델이라고 부릅니다.

이 구조에서 비롯되는 중요한 결과가 있습니다. **서블릿 클래스의 인스턴스 변수(필드)는 모든 요청이 공유합니다.** 따라서 다음과 같은 코드는 여러 사용자가 동시에 접속하면 값이 뒤섞입니다.

```java
@WebServlet("/count")
public class BadServlet extends HttpServlet {
    private int count = 0;              // 모든 요청이 공유하는 필드

    protected void doGet(HttpServletRequest request, HttpServletResponse response) {
        count++;                        // 두 스레드가 동시에 실행하면 증가분이 유실될 수 있음
        response.getWriter().println(count);
    }
}
```

요청마다 독립적인 값은 반드시 메서드 안의 지역 변수로 선언해야 합니다. `AdditionServlet01` 의 `num1`, `num2`, `add` 가 지역 변수인 것은 이 원칙을 따른 결과입니다.

### 3.2 `init()` 과 `destroy()` 를 재정의하는 방법

```java
@WebServlet("/example")
public class ExampleServlet extends HttpServlet {
    private static final long serialVersionUID = 1L;

    @Override
    public void init() throws ServletException {
        // 인스턴스 생성 직후 한 번만 실행됩니다.
        System.out.println("ExampleServlet 초기화");
    }

    @Override
    public void destroy() {
        // 서버 종료나 애플리케이션 재배포 시 한 번만 실행됩니다.
        System.out.println("ExampleServlet 소멸");
    }
}
```

`init()` 은 인자가 없는 형태와 `init(ServletConfig config)` 형태 두 가지가 있습니다. 인자가 있는 형태를 재정의할 때는 반드시 `super.init(config)` 를 먼저 호출해야 합니다. `GenericServlet` 이 전달받은 `ServletConfig` 를 필드에 보관하는 작업을 그 안에서 수행하기 때문이며, 이를 생략하면 이후 `getServletConfig()` 가 `null` 을 반환합니다. 인자가 없는 `init()` 은 `super.init(config)` 가 끝난 뒤에 호출되도록 설계되어 있으므로 이런 주의가 필요하지 않습니다.

### 3.3 첫 요청이 느린 이유

서블릿 인스턴스는 기본적으로 해당 URL 에 첫 요청이 들어온 시점에 생성됩니다. 따라서 첫 요청은 클래스 적재, 인스턴스 생성, `init()` 실행을 모두 거치므로 두 번째 요청보다 느립니다. 서버 기동 시점에 미리 생성하려면 `loadOnStartup` 을 지정합니다.

```java
@WebServlet(urlPatterns = "/example", loadOnStartup = 1)
```

값이 0 이상이면 기동 시점에 생성하며, 숫자가 작을수록 먼저 생성됩니다.

## 4. `service()` 의 분기 동작

`HttpServlet.service()` 는 다음과 같은 방식으로 동작합니다(핵심만 옮긴 것이며 실제 구현에는 캐시 처리 등이 더 있습니다).

```java
protected void service(HttpServletRequest req, HttpServletResponse resp) {
    String method = req.getMethod();
    if (method.equals("GET"))          doGet(req, resp);
    else if (method.equals("POST"))    doPost(req, resp);
    else if (method.equals("PUT"))     doPut(req, resp);
    else if (method.equals("DELETE"))  doDelete(req, resp);
    // ... 그 밖의 메서드
}
```

`HttpServlet` 이 기본으로 제공하는 `doGet()`, `doPost()` 는 405 Method Not Allowed 오류를 응답하도록 구현되어 있습니다. 그래서 POST 로 전송하는 폼을 만들어 놓고 `doPost()` 를 작성하지 않으면 405 오류가 발생합니다.

`service()` 를 직접 재정의하면 GET 과 POST 구분 없이 모든 요청을 한 곳에서 처리할 수 있지만, 그렇게 하면 `HttpServlet` 이 제공하는 분기 기능을 잃게 되므로 권장되지 않습니다.

## 5. 요청 파라미터 처리

```java
// web-study-02/src/main/java/unit05/ParamServlet.java
protected void doGet(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {

    response.setContentType("text/html; charset=utf-8");   // (1)

    String id = request.getParameter("id");                 // (2)
    int age = Integer.parseInt(request.getParameter("age")); // (3)

    PrintWriter out = response.getWriter();                  // (4)

    out.println("<html><body>");
    out.println("당신이 입력한 정보입니다.<br>");
    out.println("아이디 : ");
    out.println(id);
    out.println("<br>나이 : ");
    out.println(age);
    out.println("<br><a href='Javascript:history.go(-1)'>다시</a>");
    out.println("</body></html>");
}
```

1. `setContentType()` 은 응답의 `Content-Type` 헤더를 설정합니다. `charset=utf-8` 부분이 있어야 브라우저가 응답 본문을 UTF-8 로 해석하며, 이것을 생략하면 한글이 깨집니다. **이 호출은 반드시 `getWriter()` 호출 이전에 실행해야 합니다.** `getWriter()` 가 반환하는 `PrintWriter` 는 호출 시점의 문자 집합을 사용해 문자를 바이트로 변환하도록 생성되기 때문에, 이후에 문자 집합을 바꾸어도 이미 생성된 `PrintWriter` 에는 반영되지 않습니다.
2. `getParameter()` 는 파라미터 값을 문자열로 반환하며, 해당 이름의 파라미터가 없으면 `null` 을 반환합니다.
3. 숫자로 사용하려면 `Integer.parseInt()` 로 변환합니다. 변환 실패 시의 예외 처리는 [[02-Web-Basics]] 문서의 6 절에 정리했습니다.
4. `getWriter()` 는 문자 데이터를 기록하는 스트림을, `getOutputStream()` 은 이진 데이터를 기록하는 스트림을 반환합니다. 한 응답에서 두 가지를 동시에 사용하면 `IllegalStateException` 이 발생합니다.

### POST 요청의 한글 처리

POST 로 전송된 파라미터는 요청 본문에 들어 있으므로, 읽기 전에 본문의 문자 집합을 지정해야 합니다.

```java
request.setCharacterEncoding("utf-8");
String title = request.getParameter("title");
```

순서를 바꾸어 `getParameter()` 를 먼저 호출하면 인코딩 설정이 적용되지 않습니다. 컨테이너가 첫 `getParameter()` 호출 시점에 요청 본문 전체를 해석해 내부 맵에 저장해 두고, 이후 호출에서는 그 맵을 조회하기 때문입니다.

## 6. 서블릿에서 HTML 을 직접 작성하는 방식의 한계

위 예제처럼 `out.println()` 으로 HTML 을 조립하는 방식에는 다음 문제가 있습니다.

- HTML 태그가 Java 문자열 안에 들어가므로 구조를 눈으로 파악하기 어렵습니다.
- 따옴표를 이스케이프하거나 작은따옴표로 대체해야 합니다. 예제의 `href='Javascript:history.go(-1)'` 가 그런 경우입니다.
- 화면 디자인을 수정할 때마다 Java 코드를 다시 컴파일하고 배포해야 합니다.
- 화면 담당자와 로직 담당자가 같은 파일을 수정하게 되어 분업이 어렵습니다.

이 문제를 해결하기 위해 만들어진 기술이 JSP 입니다. JSP 는 HTML 을 그대로 작성하고 필요한 부분에만 Java 코드를 삽입하는 방식이며, 컨테이너가 그것을 다시 서블릿으로 번역합니다. 자세한 내용은 [[04-JSP-Basics]] 문서에서 다룹니다.

최종적인 역할 분담은 다음과 같이 정리됩니다.

| 기술 | 담당 역할 |
|------|-----------|
| 서블릿 | 요청을 받고 흐름을 제어하는 컨트롤러 |
| JSP | 결과를 화면으로 출력하는 뷰 |
| 일반 Java 클래스 (DAO, DTO) | 데이터 처리와 보관을 담당하는 모델 |

이 구조가 MVC 패턴이며 [[12-MVC-Model2]] 문서에서 설명합니다.

## 7. 서블릿에서 다음 화면으로 넘기기

서블릿이 처리 결과를 JSP 에 넘겨 화면을 그리게 하는 방법은 `forward` 입니다.

```java
// web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java
protected void doGet(HttpServletRequest request, HttpServletResponse response)
        throws ServletException, IOException {
    request.getRequestDispatcher("member/login.jsp")
           .forward(request, response);
}
```

`RequestDispatcher` 는 요청을 서버 내부의 다른 자원으로 전달하는 객체입니다. `forward()` 를 호출하면 현재 서블릿의 처리가 중단되고 대상 JSP 가 실행되며, 브라우저 주소창의 URL 은 바뀌지 않습니다.

데이터를 함께 전달할 때는 `request` 객체에 속성을 담습니다.

```java
// 같은 파일의 doPost()
request.setAttribute("message", "로그인에 성공하였습니다.");
RequestDispatcher dis = request.getRequestDispatcher(url);
dis.forward(request, response);
```

JSP 에서는 `${message}` 로 꺼내 씁니다. `forward` 와 `sendRedirect` 의 차이는 [[07-Page-Navigation]] 문서에서 자세히 비교합니다.

## 8. 초기화 파라미터

서블릿마다 다른 설정 값을 코드 밖에서 주입하는 방법입니다.

```java
@WebServlet(
    urlPatterns = "/example",
    initParams = {
        @WebInitParam(name = "pageSize", value = "10")
    }
)
public class ExampleServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response) {
        String pageSize = getServletConfig().getInitParameter("pageSize");
    }
}
```

애플리케이션 전체에서 공유할 값은 `web.xml` 의 컨텍스트 파라미터로 선언합니다.

```xml
<context-param>
  <param-name>adminEmail</param-name>
  <param-value>admin@example.com</param-value>
</context-param>
```

```java
String adminEmail = getServletContext().getInitParameter("adminEmail");
```

JSP 에서는 EL 의 `${initParam.adminEmail}` 로 조회합니다.

## 9. 레포지토리의 서블릿 목록

| 프로젝트 | 클래스 | URL 매핑 | 하는 일 |
|----------|--------|----------|---------|
| `web-study-01` | `unit01.AdditionServlet01` | `/add` | 고정된 두 수의 덧셈 결과 출력 |
| `web-study-01` | `unit03.AdditionServlet03` | 소스 참조 | 덧셈 예제의 변형 |
| `web-study-02` | `unit01.HelloServlet` | 소스 참조 | 최소 형태의 서블릿 |
| `web-study-02` | `unit05.ParamServlet` | `/ParamServlet` | 요청 파라미터 출력 |
| `web-study-09` | `com.saeyan.controller.LoginServlet` | `/login.do` | 로그인 처리 |
| `web-study-09` | `com.saeyan.controller.JoinSevlet` | 소스 참조 | 회원 가입 처리 |
| `web-study-09` | `com.saeyan.controller.IdCheckServlet` | 소스 참조 | 아이디 중복 확인 |
| `web-study-09` | `com.saeyan.controller.LogoutServlet` | 소스 참조 | 로그아웃 처리 |
| `web-study-09` | `com.saeyan.controller.UpdateServlet` | 소스 참조 | 회원 정보 수정 |
| `web-study-10` | `com.saeyan.controller.Product*Servlet` | 소스 참조 | 상품 목록, 등록, 수정, 삭제를 기능별 서블릿으로 분리 |
| `web-study-10_11` | `com.saeyan.controller.ProductServlet` | 소스 참조 | 하나의 서블릿이 `command` 로 분기 |
| `web-study-11` | `com.saeyan.controller.BoardServlet` | `/BoardServlet` | 게시판 전체를 하나의 프런트 컨트롤러로 처리 |

`web-study-09` 에서 `web-study-11` 로 가면서 "기능마다 서블릿 하나"에서 "서블릿 하나가 명령을 분배"하는 구조로 변화합니다. 이 변화의 이유는 [[12-MVC-Model2]] 문서에서 설명합니다.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| 가장 단순한 서블릿 | `web-study-01/src/main/java/unit01/AdditionServlet01.java` |
| 파라미터 처리 | `web-study-02/src/main/java/unit05/ParamServlet.java` |
| `forward` 로 JSP 호출 | `web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java` |
| 프런트 컨트롤러 | `web-study-11/src/main/java/com/saeyan/controller/BoardServlet.java` |

## 다음 문서

[[04-JSP-Basics]] 에서 JSP 가 서블릿으로 번역되는 과정과 JSP 문법을 다룹니다.
