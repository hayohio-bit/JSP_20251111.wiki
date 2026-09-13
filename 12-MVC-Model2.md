# 12. MVC 모델 2

**MVC(Model-View-Controller)** 는 애플리케이션을 데이터 처리, 화면 표시, 흐름 제어의 세 역할로 나누는 설계 방식입니다. 이 레포지토리는 `web-study-08` 부터 `web-study-11` 까지 같은 기능을 서로 다른 구조로 구현하면서 그 발전 과정을 보여 줍니다.

## 1. 세 가지 구성 요소

| 구성 요소 | 역할 | JSP 환경에서의 구현 |
|-----------|------|---------------------|
| Model | 데이터를 담고 처리하는 부분 | DTO(`BoardVO`), DAO(`BoardDAO`) |
| View | 결과를 화면으로 표현하는 부분 | JSP |
| Controller | 요청을 받아 Model 을 호출하고 View 를 선택하는 부분 | 서블릿 |

핵심 원칙은 **View 는 Model 에 직접 접근하지 않고, Controller 가 넘겨준 데이터만 표시한다**는 것입니다.

## 2. Model 1 과 Model 2

### 2.1 Model 1

JSP 하나가 요청 수신, 로직 처리, 화면 출력을 모두 담당하는 구조입니다.

```
브라우저 ──요청──> [JSP] ──> [DAO/DTO] ──> DB
브라우저 <──응답──  (같은 JSP 가 화면까지 출력)
```

레포지토리의 `web-study-08/src/main/webapp/01_allMember.jsp` 가 이 형태입니다.

```jsp
<%@page import="java.sql.PreparedStatement"%>
<%@page import="java.sql.DriverManager"%>
...
<%!
	Connection conn = null;
	PreparedStatement pstmt = null;
	ResultSet rs  = null;

	String url = "jdbc:oracle:thin:@localhost:1521:xe";
	String uid = "test";
	String pass = "1234";
	String sql = "select * from member";
%>
...
	<%
		try{
			Class.forName("oracle.jdbc.driver.OracleDriver");
			conn = DriverManager.getConnection(url, uid, pass);
			pstmt = conn.prepareStatement(sql);
			rs = pstmt.executeQuery();

			while(rs.next()){
				out.println("<tr>");
				out.println("<td>" + rs.getString("name")  +"</td>");
				...
			}
		}catch(Exception e){
			e.printStackTrace();
		}finally{
			rs.close();
			pstmt.close();
			conn.close();
		}
	%>
```

이 한 파일 안에 접속 정보, SQL, 결과 처리, HTML 출력이 모두 들어 있습니다.

Model 1 의 문제는 다음과 같습니다.

- 화면 디자인을 바꾸려면 JDBC 코드가 섞인 파일을 편집해야 합니다.
- 같은 조회 로직이 필요한 화면이 생기면 코드를 복사해야 합니다.
- 접속 정보가 여러 JSP 에 흩어져, 비밀번호가 바뀌면 전부 찾아 고쳐야 합니다.
- 선언문에 `Connection` 을 두어 모든 요청이 공유하므로, 동시 접속 시 오작동합니다([[04-JSP-Basics]] 문서 3.2 절 참조).

장점도 있습니다. 파일 하나만 보면 되므로 작성과 이해가 빠릅니다. 화면 몇 개짜리 소규모 페이지에는 여전히 쓰입니다.

### 2.2 Model 2

컨트롤러를 서블릿으로 분리한 구조입니다.

```
브라우저 ──요청──> [Servlet(Controller)] ──> [DAO(Model)] ──> DB
                          │                      │
                          │  <─ DTO 목록 ────────┘
                          │
                          ├─ request.setAttribute()
                          └─ forward ──> [JSP(View)] ──응답──> 브라우저
```

| 구분 | Model 1 | Model 2 |
|------|---------|---------|
| 요청을 받는 주체 | JSP | 서블릿 |
| 비즈니스 로직 위치 | JSP 안의 스크립틀릿 | 서블릿과 Model 클래스 |
| JSP 의 역할 | 로직과 화면 모두 | 화면만 |
| 초기 개발 속도 | 빠름 | 느림 (파일 수가 늘어남) |
| 유지보수 | 어려움 | 쉬움 |
| 분업 | 어려움 | 가능 |
| 적합한 규모 | 소규모 | 중대형 |

## 3. 이 레포지토리의 3 단계 발전 과정

같은 상품 관리 기능을 세 가지 구조로 구현한 프로젝트가 나란히 있습니다. 순서대로 비교하면 각 단계가 무엇을 해결했는지 드러납니다.

### 3.1 1 단계: 기능마다 서블릿 하나 (`web-study-10`)

```java
// web-study-10/src/main/java/com/saeyan/controller/ProductListServlet.java
@WebServlet("/productList.do")
public class ProductListServlet extends HttpServlet {

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		ProductDAO pdao = ProductDAO.getInstance();
		List<ProductVO> list  = pdao.selectAllProuducts();
		request.setAttribute("productList", list);

		request.getRequestDispatcher("product/productList.jsp")
		       .forward(request, response);
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		doGet(request, response);
	}
}
```

이 프로젝트에는 네 개의 서블릿이 있습니다.

| 서블릿 | 담당 기능 |
|--------|-----------|
| `ProductListServlet` | 목록 조회 |
| `ProductWriteServlet` | 등록 |
| `ProductUpdateServlet` | 수정 |
| `ProductDeleteServlet` | 삭제 |

Model 1 의 문제는 해결했습니다. JSP 에서 JDBC 가 사라지고 화면만 남았습니다. 그러나 새로운 문제가 생깁니다.

- 기능이 늘어날 때마다 서블릿 클래스가 하나씩 늘어납니다. 게시판, 회원, 주문까지 만들면 수십 개가 됩니다.
- 모든 기능에 공통으로 필요한 처리(인코딩 설정, 로그인 검사, 접근 로그)를 서블릿마다 반복해야 합니다.
- URL 이 `productList.do`, `productWrite.do` 처럼 흩어져 전체 구조를 한눈에 파악하기 어렵습니다.

### 3.2 2 단계: 프런트 컨트롤러 도입 (`web-study-10_11`)

서블릿 하나가 모든 요청을 받고, `command` 파라미터로 처리할 작업을 구분합니다.

```java
// web-study-10_11/src/main/java/com/saeyan/controller/ProductServlet.java
@WebServlet("/ProductServlet")
public class ProductServlet extends HttpServlet {

	protected void doGet(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		String command = request.getParameter("command");

		ActionFactory af = ActionFactory.getInstance();
		Action action = af.getAction(command);
		if (action != null) {
			action.execute(request, response);
		}
	}

	protected void doPost(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {
		request.setCharacterEncoding("utf-8");
		doGet(request, response);
	}
}
```

**프런트 컨트롤러(Front Controller) 패턴**은 모든 요청이 거쳐 가는 단일 진입점을 두는 설계입니다. 요청을 받는 지점이 하나뿐이므로 공통 처리를 한 곳에 작성하면 됩니다. 위 코드의 `request.setCharacterEncoding("utf-8")` 이 그 예입니다. 1 단계에서는 네 개 서블릿에 각각 써야 했던 코드입니다.

### 3.3 `Action` 인터페이스와 `ActionFactory`

프런트 컨트롤러가 각 기능을 직접 구현하면 그 자체가 거대해집니다. 그래서 기능 하나를 클래스 하나로 만들고, 공통 인터페이스로 묶습니다.

```java
// web-study-11/src/main/java/com/saeyan/controller/action/Action.java
public interface Action {
	public void execute(HttpServletRequest request,
			HttpServletResponse response) throws ServletException, IOException;
}
```

```java
// web-study-11/src/main/java/com/saeyan/controller/action/BoardListAction.java
public class BoardListAction implements Action {

	@Override
	public void execute(HttpServletRequest request, HttpServletResponse response)
			throws ServletException, IOException {

		String url = "/board/boardList.jsp";

		BoardDAO bdao = BoardDAO.getInstance();
		List<BoardVO> list = bdao.selectAllBoards();

		request.setAttribute("boardList", list);
		request.getRequestDispatcher(url).forward(request, response);
	}
}
```

`command` 문자열을 실제 `Action` 구현체로 변환하는 일은 `ActionFactory` 가 담당합니다.

```java
// web-study-11/src/main/java/com/saeyan/controller/ActionFactory.java
public class ActionFactory {

	private static ActionFactory instanse = new ActionFactory();

	private ActionFactory() {
	}

	public static ActionFactory getInstance() {
		return instanse;
	}

	public Action getAction(String command) {
		Action action = null;

		if(command.equals("board_list")) {
			action =  new BoardListAction();
		}else if(command.equals("board_write_form")) {
			action = new BoardWriteFormAction();
		}else if(command.equals("board_write")) {
			action = new BoardWriteAction();
		}else if(command.equals("board_view")) {
			action = new BoardViewAction();
		}else if(command.equals("board_check_pass_form")) {
			action = new BoardCheckPassFormAction();
		}else if(command.equals("board_check_pass")) {
			action = new BoardCheckAction();
		}else if(command.equals("board_delete")) {
			action = new BoardDeleteAction();
		}else if(command.equals("board_update_form")) {
			action = new BoardUpdateFormAction();
		}else if(command.equals("board_update")) {
			action = new BoardUpdateAction();
		}

		return action;
	}
}
```

이 구조는 두 가지 설계 패턴의 조합입니다.

- **커맨드 패턴(Command Pattern)**: 각 요청 처리를 `execute()` 메서드 하나를 가진 객체로 표현합니다. 프런트 컨트롤러는 그 객체가 무슨 일을 하는지 몰라도 `execute()` 만 호출하면 됩니다.
- **팩토리 패턴(Factory Pattern)**: 객체를 생성하는 책임을 별도 클래스에 모읍니다. 새 기능을 추가할 때 `ActionFactory` 한 곳만 수정하면 됩니다.

### 3.4 기능을 추가하는 절차

`web-study-11` 구조에서 "조회수 상위 게시글" 기능을 추가한다면 다음 세 단계만 거칩니다.

1. `BoardDAO` 에 `selectPopularBoards()` 메서드를 추가합니다.
2. `Action` 을 구현한 `BoardPopularAction` 클래스를 만듭니다.
3. `ActionFactory.getAction()` 에 `else if(command.equals("board_popular"))` 분기를 추가합니다.

기존 클래스 중에서는 `ActionFactory` 하나만 수정합니다. `BoardServlet` 은 손대지 않습니다.

## 4. `web-study-11` 게시판의 전체 구조

```
web-study-11/src/main/
├── java/
│   ├── com/saeyan/controller/
│   │   ├── BoardServlet.java              ← 프런트 컨트롤러
│   │   ├── ActionFactory.java             ← command → Action 변환
│   │   └── action/
│   │       ├── Action.java                ← 공통 인터페이스
│   │       ├── BoardListAction.java        ← 목록 조회
│   │       ├── BoardViewAction.java        ← 상세 조회
│   │       ├── BoardWriteFormAction.java   ← 등록 폼 표시
│   │       ├── BoardWriteAction.java       ← 등록 처리
│   │       ├── BoardCheckPassFormAction.java ← 비밀번호 확인 폼
│   │       ├── BoardCheckAction.java       ← 비밀번호 확인 처리
│   │       ├── BoardUpdateFormAction.java  ← 수정 폼 표시
│   │       ├── BoardUpdateAction.java      ← 수정 처리
│   │       └── BoardDeleteAction.java      ← 삭제 처리
│   ├── com/saeyan/dao/BoardDAO.java       ← Model: SQL 실행
│   ├── com/saeyan/dto/BoardVO.java        ← Model: 데이터 그릇
│   └── util/DBManager.java                ← 연결과 반납 유틸리티
└── webapp/
    ├── index.jsp
    ├── board/                              ← View
    │   ├── boardList.jsp
    │   ├── boardView.jsp
    │   ├── boardWrite.jsp
    │   ├── boardUpdate.jsp
    │   ├── boardCheckPass.jsp
    │   └── checkSuccess.jsp
    ├── css/board.css
    ├── script/board.js
    └── WEB-INF/
        ├── web.xml
        └── lib/
```

**Action 클래스 이름의 `Form` 유무에 주목하십시오.** `BoardWriteFormAction` 은 등록 화면을 보여 주기만 하고, `BoardWriteAction` 은 폼이 전송한 데이터를 실제로 저장합니다. 화면 표시와 데이터 처리를 별도 Action 으로 나누는 관례입니다.

## 5. 요청 한 건의 전체 흐름 추적

`BoardServlet?command=board_list` 요청을 처음부터 끝까지 따라가겠습니다.

| 순서 | 실행되는 코드 | 하는 일 |
|------|--------------|---------|
| 1 | 브라우저 | `GET /web-study-11/BoardServlet?command=board_list` 전송 |
| 2 | Tomcat | URL 매핑 `@WebServlet("/BoardServlet")` 확인 후 `BoardServlet.doGet()` 호출 |
| 3 | `BoardServlet.doGet()` | `request.getParameter("command")` 로 `"board_list"` 획득 |
| 4 | `ActionFactory.getAction("board_list")` | `new BoardListAction()` 반환 |
| 5 | `BoardListAction.execute()` | `BoardDAO.getInstance()` 호출 |
| 6 | `BoardDAO.selectAllBoards()` | `DBManager.getConnection()` 으로 연결 생성 |
| 7 | `BoardDAO.selectAllBoards()` | `select * from board order by num desc` 실행 |
| 8 | `BoardDAO.selectAllBoards()` | `ResultSet` 의 각 행을 `BoardVO` 로 변환해 `List` 에 적재 |
| 9 | `BoardDAO.selectAllBoards()` | `DBManager.close()` 로 자원 반납 후 `List` 반환 |
| 10 | `BoardListAction.execute()` | `request.setAttribute("boardList", list)` |
| 11 | `BoardListAction.execute()` | `forward("/board/boardList.jsp")` |
| 12 | `boardList.jsp` | `<c:forEach items="${boardList}">` 로 목록 출력 |
| 13 | Tomcat | 생성된 HTML 을 응답 본문으로 전송 |
| 14 | 브라우저 | 화면 표시 |

이 표의 각 행이 어느 계층에 속하는지 확인하십시오. 2~4 는 Controller, 5~9 는 Model, 10~11 은 Controller 가 다시, 12 는 View 입니다. **Model 은 HTTP 를 전혀 모르고, View 는 SQL 을 전혀 모릅니다.**

## 6. 이 구조의 개선 여지

레포지토리의 구현은 학습 단계로서 완결되어 있지만, 실무 관점에서 보완할 점이 있습니다.

### 6.1 `command` 가 `null` 일 때

```java
// ActionFactory.getAction()
if(command.equals("board_list")) {
```

`BoardServlet` 을 `command` 파라미터 없이 호출하면 `command` 가 `null` 이 되어 `NullPointerException` 이 발생합니다. 다음과 같이 순서를 바꾸면 방어됩니다.

```java
if ("board_list".equals(command)) {
```

문자열 상수를 앞에 두면 `command` 가 `null` 이어도 `equals()` 가 `false` 를 반환할 뿐 예외가 발생하지 않습니다.

### 6.2 `if` 연쇄를 `Map` 으로 대체

분기가 아홉 개까지 늘어나면 가독성이 떨어집니다. `Map` 으로 바꾸면 분기문이 사라집니다.

```java
public class ActionFactory {
    private static final Map<String, Action> ACTIONS = new HashMap<>();

    static {
        ACTIONS.put("board_list", new BoardListAction());
        ACTIONS.put("board_write_form", new BoardWriteFormAction());
        ACTIONS.put("board_write", new BoardWriteAction());
        // ...
    }

    public Action getAction(String command) {
        return ACTIONS.get(command);   // 없으면 null 반환
    }
}
```

Action 객체가 상태를 가지지 않으므로 미리 만들어 재사용해도 무방합니다. `switch` 문의 문자열 지원(Java 7 이상)을 쓰는 방법도 있습니다.

### 6.3 `action` 이 `null` 일 때의 처리

```java
// BoardServlet.doGet()
if (action != null) {
    action.execute(request, response);
}
```

잘못된 `command` 가 전달되면 아무 응답도 생성되지 않아 브라우저에 빈 화면이 표시됩니다. 오류 화면으로 보내거나 404 를 응답하는 편이 낫습니다.

```java
if (action != null) {
    action.execute(request, response);
} else {
    response.sendError(HttpServletResponse.SC_NOT_FOUND);
}
```

### 6.4 Action 이 이동 방식까지 결정하는 구조

현재는 각 Action 이 `forward` 나 `sendRedirect` 를 직접 호출합니다. 이동 대상과 방식을 반환값으로 돌려주고 프런트 컨트롤러가 이동을 수행하게 바꾸면, 이동 방식의 규칙을 한 곳에서 관리할 수 있습니다. Struts 프레임워크의 `ActionForward` 가 그런 구조입니다.

```java
public class ActionForward {
    private boolean redirect;
    private String path;
    // getter, setter
}

public interface Action {
    ActionForward execute(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException;
}
```

### 6.5 공통 처리는 필터로

로그인 검사처럼 여러 Action 에 공통으로 필요한 처리는 필터에 두면 프런트 컨트롤러조차 수정하지 않아도 됩니다. [[14-Filter-Listener-Error]] 문서를 참조하십시오.

## 7. Spring MVC 와의 관계

이 레포지토리의 구조는 Spring MVC 의 축소판입니다. 대응 관계는 다음과 같습니다.

| `web-study-11` | Spring MVC | 역할 |
|----------------|-----------|------|
| `BoardServlet` | `DispatcherServlet` | 모든 요청을 받는 단일 진입점 |
| `ActionFactory` | `HandlerMapping` | 요청을 처리할 객체를 찾음 |
| `Action` 구현체 | `@Controller` 의 메서드 | 실제 요청 처리 |
| `request.setAttribute()` + `forward` | `Model` + 뷰 이름 반환 | 데이터 전달과 화면 선택 |
| `BoardDAO` | `@Repository` | 데이터 접근 |
| `BoardVO` | `@Entity` 또는 DTO | 데이터 보관 |

Spring 은 `ActionFactory` 의 `if` 연쇄를 애노테이션(`@RequestMapping`)으로 대체하고, DAO 객체의 생성과 주입을 컨테이너가 처리합니다. **지금 이 구조를 직접 만들어 보면 Spring 을 배울 때 각 구성 요소가 무엇을 대신해 주는지 이해할 수 있습니다.**

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| Model 1 구조 | `web-study-08/src/main/webapp/01_allMember.jsp` |
| 기능별 서블릿 | `web-study-10/src/main/java/com/saeyan/controller/ProductListServlet.java` |
| 프런트 컨트롤러 (상품) | `web-study-10_11/src/main/java/com/saeyan/controller/ProductServlet.java` |
| 프런트 컨트롤러 (게시판) | `web-study-11/src/main/java/com/saeyan/controller/BoardServlet.java` |
| Action 인터페이스 | `web-study-11/src/main/java/com/saeyan/controller/action/Action.java` |
| Action 구현체 | `web-study-11/src/main/java/com/saeyan/controller/action/BoardListAction.java` |
| 팩토리 | `web-study-11/src/main/java/com/saeyan/controller/ActionFactory.java` |
| View | `web-study-11/src/main/webapp/board/boardList.jsp` |

## 다음 문서

[[13-File-Upload]] 에서 `cos.jar` 를 이용한 파일 업로드를 다룹니다.
