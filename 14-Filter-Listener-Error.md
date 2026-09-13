# 14. 필터, 리스너, 에러 처리

이 문서는 개별 서블릿이나 JSP 가 아니라 **애플리케이션 전체에 공통으로 적용되는 처리**를 다룹니다. 같은 코드를 여러 파일에 반복해서 쓰는 상황을 없애는 것이 목적입니다.

## 1. 필터

**필터(Filter)** 는 요청이 서블릿에 도달하기 전과 응답이 브라우저로 나가기 전에 끼어들어 동작하는 구성 요소입니다.

```
브라우저 ──> [필터 1] ──> [필터 2] ──> [서블릿/JSP]
브라우저 <── [필터 1] <── [필터 2] <──────┘
```

### 1.1 `Filter` 인터페이스

```java
public interface Filter {
    void init(FilterConfig filterConfig) throws ServletException;
    void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException;
    void destroy();
}
```

Servlet 3.0 이상에서는 `init()` 과 `destroy()` 가 기본 메서드로 제공되므로 `doFilter()` 만 구현해도 됩니다.

`doFilter()` 의 구조를 정확히 이해하십시오.

```java
public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
        throws IOException, ServletException {

    // (1) 요청이 서블릿에 도달하기 전에 실행되는 부분

    chain.doFilter(request, response);   // (2) 다음 필터 또는 서블릿 호출

    // (3) 서블릿의 처리가 끝난 뒤 실행되는 부분
}
```

`chain.doFilter()` 를 호출하지 않으면 요청이 서블릿에 전달되지 않고 여기서 멈춥니다. 접근 차단은 이 성질을 이용해 구현합니다.

### 1.2 인코딩 필터

[[01-Environment-Setup]] 문서 7 절에서 본 `request.setCharacterEncoding("utf-8")` 을 모든 서블릿에 반복해서 쓰지 않으려면 필터로 만듭니다.

```java
package filter;

import java.io.IOException;
import javax.servlet.*;
import javax.servlet.annotation.WebFilter;

@WebFilter("/*")     // 모든 요청에 적용
public class EncodingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        request.setCharacterEncoding("UTF-8");
        response.setContentType("text/html; charset=UTF-8");

        chain.doFilter(request, response);
    }
}
```

필터는 서블릿보다 먼저 실행되므로, `getParameter()` 가 호출되기 전에 인코딩이 설정된다는 조건이 보장됩니다.

### 1.3 로그인 확인 필터

[[08-Session-and-Cookie]] 문서에서 본 `10_main.jsp` 의 로그인 검사를 필터로 옮기면, 보호가 필요한 모든 화면에 자동으로 적용됩니다.

```java
@WebFilter("/board/*")     // /board/ 로 시작하는 모든 요청에 적용
public class LoginCheckFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        HttpServletRequest req = (HttpServletRequest) request;
        HttpServletResponse res = (HttpServletResponse) response;

        HttpSession session = req.getSession(false);

        if (session == null || session.getAttribute("loginUser") == null) {
            res.sendRedirect(req.getContextPath() + "/login.do");
            return;                          // chain.doFilter() 를 호출하지 않아 요청이 여기서 중단됩니다
        }

        chain.doFilter(request, response);
    }
}
```

`Filter` 의 인자 타입이 `ServletRequest` 이므로 HTTP 관련 메서드를 쓰려면 `HttpServletRequest` 로 형변환해야 합니다.

### 1.4 실행 시간 측정 필터

`chain.doFilter()` 전후에 코드를 두는 구조를 활용한 예입니다.

```java
@WebFilter("/*")
public class TimingFilter implements Filter {

    @Override
    public void doFilter(ServletRequest request, ServletResponse response, FilterChain chain)
            throws IOException, ServletException {

        long start = System.currentTimeMillis();

        chain.doFilter(request, response);

        long elapsed = System.currentTimeMillis() - start;
        String uri = ((HttpServletRequest) request).getRequestURI();
        System.out.println(uri + " : " + elapsed + "ms");
    }
}
```

### 1.5 필터 등록과 실행 순서

애노테이션으로 등록하면 실행 순서를 지정할 수 없습니다. 순서가 중요하면 `web.xml` 에 선언하십시오. **`<filter-mapping>` 요소가 나열된 순서대로 실행됩니다.**

```xml
<filter>
  <filter-name>encodingFilter</filter-name>
  <filter-class>filter.EncodingFilter</filter-class>
  <init-param>
    <param-name>encoding</param-name>
    <param-value>UTF-8</param-value>
  </init-param>
</filter>
<filter-mapping>
  <filter-name>encodingFilter</filter-name>
  <url-pattern>/*</url-pattern>
</filter-mapping>

<filter>
  <filter-name>loginCheckFilter</filter-name>
  <filter-class>filter.LoginCheckFilter</filter-class>
</filter>
<filter-mapping>
  <filter-name>loginCheckFilter</filter-name>
  <url-pattern>/board/*</url-pattern>
</filter-mapping>
```

인코딩 필터가 먼저 실행되어야 로그인 필터에서 파라미터를 올바르게 읽을 수 있으므로, 이 순서가 타당합니다.

`<init-param>` 값은 `init()` 에서 읽습니다.

```java
private String encoding;

@Override
public void init(FilterConfig config) throws ServletException {
    encoding = config.getInitParameter("encoding");
}
```

### 1.6 필터와 `forward`

필터는 기본적으로 브라우저의 직접 요청에만 적용되고, `forward` 로 이어진 내부 이동에는 적용되지 않습니다. 적용 대상을 바꾸려면 `dispatcherTypes` 를 지정합니다.

```java
@WebFilter(urlPatterns = "/*",
           dispatcherTypes = {DispatcherType.REQUEST, DispatcherType.FORWARD})
```

| `DispatcherType` | 적용 대상 |
|------------------|-----------|
| `REQUEST` (기본) | 브라우저의 직접 요청 |
| `FORWARD` | `RequestDispatcher.forward()` 로 이동한 요청 |
| `INCLUDE` | `RequestDispatcher.include()` 로 포함된 요청 |
| `ERROR` | 에러 페이지로 이동한 요청 |
| `ASYNC` | 비동기 처리 요청 |

## 2. 리스너

**리스너(Listener)** 는 애플리케이션, 세션, 요청의 생명주기에서 특정 사건이 발생할 때 호출되는 구성 요소입니다.

### 2.1 주요 리스너 인터페이스

| 인터페이스 | 감지하는 사건 |
|-----------|---------------|
| `ServletContextListener` | 애플리케이션 시작과 종료 |
| `ServletContextAttributeListener` | application 스코프 속성의 추가, 변경, 제거 |
| `HttpSessionListener` | 세션 생성과 소멸 |
| `HttpSessionAttributeListener` | session 스코프 속성의 변경 |
| `ServletRequestListener` | 요청 처리의 시작과 종료 |

### 2.2 애플리케이션 시작 시 초기화

```java
@WebListener
public class AppInitListener implements ServletContextListener {

    @Override
    public void contextInitialized(ServletContextEvent sce) {
        // 애플리케이션이 기동될 때 한 번 실행됩니다.
        System.out.println("애플리케이션 시작");
        sce.getServletContext().setAttribute("visitCount", 0);
    }

    @Override
    public void contextDestroyed(ServletContextEvent sce) {
        // 종료되거나 재배포될 때 한 번 실행됩니다.
        System.out.println("애플리케이션 종료");
    }
}
```

데이터베이스 커넥션 풀 초기화, 설정 파일 적재, 공통 코드 캐시 생성처럼 첫 요청 이전에 끝내야 할 작업을 여기에 둡니다.

### 2.3 접속자 수 집계

```java
@WebListener
public class SessionCountListener implements HttpSessionListener {

    private static int activeSessions = 0;

    @Override
    public synchronized void sessionCreated(HttpSessionEvent se) {
        activeSessions++;
        se.getSession().getServletContext()
          .setAttribute("activeSessions", activeSessions);
    }

    @Override
    public synchronized void sessionDestroyed(HttpSessionEvent se) {
        activeSessions--;
        se.getSession().getServletContext()
          .setAttribute("activeSessions", activeSessions);
    }
}
```

여러 요청이 동시에 이 메서드를 호출할 수 있으므로 `synchronized` 로 동기화했습니다. 동기화하지 않으면 두 스레드가 동시에 `activeSessions++` 를 실행할 때 증가분 하나가 유실될 수 있습니다.

화면에서는 `${applicationScope.activeSessions}` 로 조회합니다.

## 3. 에러 처리

기본 상태에서 예외가 발생하면 Tomcat 이 스택 트레이스가 포함된 화면을 표시합니다. 이 화면에는 클래스 이름, 파일 경로, 소스의 행 번호가 노출되어 서버 구조가 드러납니다. 운영 환경에서는 반드시 자체 에러 페이지로 교체해야 합니다.

### 3.1 JSP 단위 지정: `errorPage` 와 `isErrorPage`

```jsp
<%-- 예외가 발생할 수 있는 페이지 --%>
<%@ page contentType="text/html; charset=UTF-8" errorPage="/error/error.jsp" %>
```

```jsp
<%-- /error/error.jsp --%>
<%@ page contentType="text/html; charset=UTF-8" isErrorPage="true" %>
<!DOCTYPE html>
<html>
<body>
    <h2>요청을 처리하는 중 오류가 발생했습니다.</h2>
    <p>잠시 후 다시 시도해 주십시오.</p>

    <%-- 개발 중에만 표시하십시오. --%>
    <pre><%= exception %></pre>
</body>
</html>
```

`isErrorPage="true"` 를 지정한 페이지에서만 `exception` 내장 객체를 사용할 수 있습니다([[05-Implicit-Objects-and-Scope]] 문서 8 절 참조).

이 방식은 페이지마다 `errorPage` 를 지정해야 하므로 누락되기 쉽습니다.

### 3.2 애플리케이션 전체 지정: `web.xml`

```xml
<web-app ...>
  <!-- HTTP 상태 코드별 지정 -->
  <error-page>
    <error-code>404</error-code>
    <location>/error/404.jsp</location>
  </error-page>
  <error-page>
    <error-code>500</error-code>
    <location>/error/500.jsp</location>
  </error-page>

  <!-- 예외 타입별 지정 -->
  <error-page>
    <exception-type>java.lang.NullPointerException</exception-type>
    <location>/error/npe.jsp</location>
  </error-page>
  <error-page>
    <exception-type>java.lang.Throwable</exception-type>
    <location>/error/error.jsp</location>
  </error-page>
</web-app>
```

`java.lang.Throwable` 을 지정하면 모든 예외가 이 페이지로 이동하므로, 누락 없이 처리하는 안전망이 됩니다. 상태 코드와 예외 타입이 모두 해당할 때는 예외 타입 지정이 우선합니다.

### 3.3 에러 페이지에서 사용할 수 있는 정보

에러 페이지로 이동할 때 컨테이너가 request 스코프에 다음 속성을 담아 줍니다.

| 속성 이름 | 담긴 값 |
|-----------|---------|
| `javax.servlet.error.status_code` | HTTP 상태 코드 |
| `javax.servlet.error.exception_type` | 예외의 클래스 |
| `javax.servlet.error.message` | 예외 메시지 |
| `javax.servlet.error.exception` | 예외 객체 |
| `javax.servlet.error.request_uri` | 오류가 발생한 요청 URI |
| `javax.servlet.error.servlet_name` | 오류가 발생한 서블릿 이름 |

```jsp
<%@ page contentType="text/html; charset=UTF-8" isErrorPage="true" %>
<p>상태 코드: ${requestScope['javax.servlet.error.status_code']}</p>
<p>요청 경로: ${requestScope['javax.servlet.error.request_uri']}</p>
```

속성 이름에 점이 포함되어 있으므로 EL 에서 대괄호 표기를 사용해야 합니다([[09-EL]] 문서 3.2 절 참조).

### 3.4 에러 페이지 설계 시 유의할 점

- **에러 페이지 자체에서 예외가 발생하지 않게 하십시오.** 데이터베이스 조회나 세션 접근을 넣지 말고, 정적인 내용만 표시하는 편이 안전합니다.
- **스택 트레이스를 사용자에게 노출하지 마십시오.** 예외 정보는 서버 로그에 기록하고, 화면에는 안내 문구만 표시합니다.
- 에러 페이지의 경로를 `WEB-INF` 아래에 두면 사용자가 직접 접근할 수 없습니다. 컨테이너의 내부 이동은 `WEB-INF` 제한을 받지 않으므로 정상 동작합니다.

### 3.5 예외를 어디에서 처리할 것인가

이 레포지토리의 DAO 는 예외를 잡아 콘솔에 출력하고 넘어갑니다.

```java
// web-study-11/src/main/java/com/saeyan/dao/BoardDAO.java
} catch (Exception e) {
    e.printStackTrace();
}
```

이 방식은 학습 단계에서 원인을 빨리 확인할 수 있지만, 실제로는 다음 문제가 있습니다.

- 호출한 쪽은 조회가 실패했는지 결과가 원래 없는지 구분할 수 없습니다. 빈 리스트가 반환되므로 화면에는 "게시글이 없습니다"로 표시됩니다.
- 사용자에게 오류를 알릴 수 없습니다.
- `printStackTrace()` 는 표준 오류 스트림에만 출력하므로 로그 파일에 남지 않을 수 있습니다.

예외를 상위로 전달하고 컨트롤러나 에러 페이지에서 한 번에 처리하는 편이 낫습니다.

```java
public List<BoardVO> selectAllBoards() throws SQLException {
    // 예외를 잡지 않고 그대로 전달합니다.
}
```

## 4. 공통 처리를 어디에 둘 것인지 판단하는 기준

| 하려는 일 | 두어야 할 위치 |
|-----------|----------------|
| 모든 요청의 인코딩 설정 | 필터 |
| 특정 경로의 로그인 검사 | 필터 |
| 요청 처리 시간 기록 | 필터 |
| 애플리케이션 기동 시 초기화 | `ServletContextListener` |
| 접속자 수 집계 | `HttpSessionListener` |
| 예외 발생 시 대체 화면 | `web.xml` 의 `<error-page>` |
| 화면의 머리말과 꼬리말 | `<%@ include %>` 또는 `<jsp:include>` |

이 표의 항목들은 모두 **여러 곳에 같은 코드를 쓰지 않기 위한 수단**이라는 공통점이 있습니다. 같은 코드가 세 곳 이상에 반복된다면 위 중 어디에 둘 수 있는지 검토하십시오.

## 5. 필터, 리스너와 프런트 컨트롤러의 관계

[[12-MVC-Model2]] 문서의 프런트 컨트롤러도 공통 처리를 한곳에 모으는 수단입니다. 세 가지의 적용 범위가 다릅니다.

| 구성 요소 | 적용 범위 | 예 |
|-----------|-----------|-----|
| 리스너 | 애플리케이션과 세션의 생명주기 | 기동 시 초기화 |
| 필터 | URL 패턴에 해당하는 모든 요청 (정적 자원 포함) | 인코딩, 인증 |
| 프런트 컨트롤러 | 해당 서블릿으로 매핑된 요청만 | command 분배 |

정적 자원 요청에도 적용해야 하는 처리라면 필터를 쓰고, 컨트롤러를 거치는 요청에만 필요하다면 프런트 컨트롤러에 두는 것이 기준입니다.

## 레포지토리에서 확인하기

이 레포지토리에는 필터와 리스너를 사용하는 코드가 없습니다. 다음 파일들이 필터로 옮기기에 적합한 중복 코드를 담고 있으므로, 직접 필터를 만들어 보는 연습 대상으로 삼으십시오.

| 옮길 대상 | 현재 위치 |
|-----------|-----------|
| `request.setCharacterEncoding("utf-8")` | `web-study-11/src/main/java/com/saeyan/controller/BoardServlet.java` |
| 같은 코드 | `web-study-10_11/src/main/java/com/saeyan/controller/ProductServlet.java` |
| 로그인 확인 | `web-study-05/src/main/webapp/10_main.jsp` |

## 다음 문서

[[15-Project-Walkthrough]] 에서 `web-study-01` 부터 `web-study-11` 까지 각 프로젝트를 순서대로 해설합니다.
