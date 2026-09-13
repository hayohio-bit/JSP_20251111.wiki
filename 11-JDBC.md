# 11. JDBC 데이터베이스 연동

**JDBC(Java Database Connectivity)** 는 Java 프로그램이 데이터베이스에 접속해 SQL 을 실행하기 위한 표준 API 입니다. 데이터베이스 제품마다 내부 통신 방식이 다르지만, JDBC 인터페이스를 통해 같은 코드로 다룰 수 있습니다.

## 1. 이 레포지토리가 사용하는 데이터베이스

프로젝트 번호에 따라 사용하는 데이터베이스가 다릅니다.

| 프로젝트 | 데이터베이스 | 드라이버 jar | 드라이버 클래스 |
|----------|-------------|-------------|-----------------|
| `web-study-08`, `web-study-09` | Oracle Database XE | `ojdbc8-23.2.0.0.jar` | `oracle.jdbc.driver.OracleDriver` |
| `web-study-10`, `web-study-10_11`, `web-study-11` | MySQL | `mysql-connector-j-8.3.0.jar` | `com.mysql.cj.jdbc.Driver` |

접속 정보도 각각 다릅니다.

```java
// Oracle: web-study-09/src/main/java/com/saeyan/dao/MemberDAO.java
Class.forName("oracle.jdbc.driver.OracleDriver");
con = DriverManager.getConnection(
        "jdbc:oracle:thin:@localhost:1521:xe",
        "test",
        "1234");
```

```java
// MySQL: web-study-11/src/main/java/util/DBManager.java
Class.forName("com.mysql.cj.jdbc.Driver");
con = DriverManager.getConnection(
        "jdbc:mysql://localhost:3306/edudb?serverTimezone=Asia/Seoul",
        "jdbctest",
        "1234");
```

> 위 계정과 비밀번호는 학습용 로컬 데이터베이스의 것이며 레포지토리에 그대로 커밋되어 있습니다. 실무 프로젝트에서는 접속 정보를 소스 코드에 넣지 않고 설정 파일이나 환경 변수로 분리하며, 그 파일을 버전 관리에서 제외합니다.

### 1.1 JDBC URL 의 구조

```
jdbc:mysql://localhost:3306/edudb?serverTimezone=Asia/Seoul
 │    │       │         │     │        └ 연결 속성
 │    │       │         │     └ 데이터베이스(스키마) 이름
 │    │       │         └ 포트 번호
 │    │       └ 호스트
 │    └ 하위 프로토콜 (데이터베이스 종류)
 └ 프로토콜
```

```
jdbc:oracle:thin:@localhost:1521:xe
 │     │     │     │         │    └ SID (서비스 식별자)
 │     │     │     │         └ 포트 번호
 │     │     │     └ 호스트
 │     │     └ 드라이버 유형 (thin 은 순수 Java 구현)
 │     └ 하위 프로토콜
 └ 프로토콜
```

MySQL URL 의 `serverTimezone=Asia/Seoul` 은 서버와 클라이언트의 시간대를 맞추는 속성입니다. 이 속성이 없으면 Connector/J 8 에서 `The server time zone value ... is unrecognized` 오류가 발생할 수 있고, 날짜 값이 시간대 차이만큼 어긋나 저장됩니다.

## 2. JDBC 프로그래밍의 여섯 단계

```java
// 1. 드라이버 적재
Class.forName("com.mysql.cj.jdbc.Driver");

// 2. 연결 생성
Connection con = DriverManager.getConnection(url, user, password);

// 3. SQL 전송 객체 생성
PreparedStatement pstmt = con.prepareStatement("select * from board where num = ?");

// 4. 파라미터 바인딩
pstmt.setInt(1, num);

// 5. 실행과 결과 처리
ResultSet rs = pstmt.executeQuery();
while (rs.next()) {
    String title = rs.getString("title");
}

// 6. 자원 반납 (역순)
rs.close();
pstmt.close();
con.close();
```

### 2.1 `Class.forName()` 이 하는 일

`Class.forName("com.mysql.cj.jdbc.Driver")` 는 드라이버 클래스를 JVM 메모리에 적재합니다. 드라이버 클래스의 `static` 초기화 블록에는 자기 자신을 `DriverManager` 에 등록하는 코드가 들어 있어서, 적재되는 순간 등록이 완료됩니다. 이후 `DriverManager.getConnection(url, ...)` 은 등록된 드라이버 중 그 URL 을 처리할 수 있는 것을 찾아 연결을 생성합니다.

JDBC 4.0 이상에서는 jar 안의 `META-INF/services/java.sql.Driver` 파일을 통해 자동 등록되므로 `Class.forName()` 을 생략해도 동작합니다. 다만 명시적으로 적어 두면 드라이버 jar 가 없을 때 `ClassNotFoundException` 으로 원인이 즉시 드러나는 장점이 있어, 학습 단계에서는 그대로 두는 편이 낫습니다.

### 2.2 `Statement` 와 `PreparedStatement`

| 구분 | `Statement` | `PreparedStatement` |
|------|-------------|---------------------|
| SQL 작성 | 문자열을 이어 붙여 완성 | `?` 자리표시자를 사용 |
| 값 설정 | 문자열 연결 | `setInt()`, `setString()` 등 |
| SQL 인젝션 | 취약 | 안전 |
| 같은 SQL 반복 실행 | 매번 파싱 | 파싱 결과 재사용 가능 |
| 값의 따옴표 처리 | 직접 처리해야 함 | 자동 처리 |

**`PreparedStatement` 를 사용하십시오.** 이유는 SQL 인젝션 방어입니다.

다음은 `Statement` 를 쓴 취약한 코드입니다.

```java
// 사용해서는 안 되는 형태
String sql = "select * from member where userid = '" + userid + "'";
Statement stmt = con.createStatement();
ResultSet rs = stmt.executeQuery(sql);
```

사용자가 `userid` 입력란에 다음을 넣으면 어떻게 되는지 따라가 보십시오.

```
' or '1'='1
```

완성된 SQL 은 다음과 같습니다.

```sql
select * from member where userid = '' or '1'='1'
```

`'1'='1'` 은 항상 참이므로 **회원 전체가 조회됩니다.** 로그인 검사에 이 방식을 썼다면 비밀번호 없이 로그인이 성립합니다.

`PreparedStatement` 는 SQL 의 구조를 먼저 데이터베이스에 전달해 파싱을 끝낸 뒤, 값을 별도로 전달합니다. 그래서 값 안에 따옴표나 SQL 키워드가 들어 있어도 구조가 바뀌지 않고 단순한 문자열로 취급됩니다.

```java
// web-study-09/src/main/java/com/saeyan/dao/MemberDAO.java
String sql = "select pwd from member where userid = ?";
pstmt = con.prepareStatement(sql);
pstmt.setString(1, userid);
rs = pstmt.executeQuery();
```

`setString(1, userid)` 의 `1` 은 SQL 문에 등장하는 `?` 의 순번이며, **0 이 아니라 1 부터 시작합니다.**

| 컬럼 타입 | 설정 메서드 | 조회 메서드 |
|-----------|-------------|-------------|
| 정수 | `setInt(idx, v)` | `getInt("컬럼명")` |
| 실수 | `setDouble(idx, v)` | `getDouble("컬럼명")` |
| 문자열 | `setString(idx, v)` | `getString("컬럼명")` |
| 날짜와 시각 | `setTimestamp(idx, v)` | `getTimestamp("컬럼명")` |
| 날짜만 | `setDate(idx, v)` | `getDate("컬럼명")` |

### 2.3 `executeQuery()` 와 `executeUpdate()`

| 메서드 | 사용하는 SQL | 반환값 |
|--------|-------------|--------|
| `executeQuery()` | `SELECT` | `ResultSet` (조회 결과) |
| `executeUpdate()` | `INSERT`, `UPDATE`, `DELETE` | `int` (영향받은 행 수) |

`executeUpdate()` 의 반환값으로 처리 성공 여부를 판단할 수 있습니다.

```java
// web-study-09/src/main/java/com/saeyan/dao/MemberDAO.java
result = pstmt.executeUpdate();   // 1 이면 한 행이 추가된 것
```

### 2.4 `ResultSet` 다루기

`ResultSet` 은 조회 결과를 담고 있으며, 처음에는 커서가 **첫 행 앞**을 가리킵니다. `next()` 를 호출해야 첫 행으로 이동하며, 이동에 성공하면 `true` 를 반환합니다.

```java
// 결과가 여러 행일 때
while (rs.next()) {
    BoardVO vo = new BoardVO();
    vo.setNum(rs.getInt("num"));
    vo.setName(rs.getString("name"));
    list.add(vo);
}

// 결과가 최대 한 행일 때
if (rs.next()) {
    mvo.setName(rs.getString("name"));
}
```

`rs.next()` 를 호출하지 않고 바로 `rs.getString()` 을 호출하면 `SQLException: Before start of result set` 이 발생합니다.

## 3. 자원 반납

`Connection`, `Statement`, `ResultSet` 은 모두 데이터베이스 서버의 자원을 점유합니다. 닫지 않으면 사용 가능한 연결이 점차 소진되어, 일정 시간 뒤 새로운 연결 요청이 모두 실패합니다. 이를 **커넥션 누수(Connection Leak)** 라고 합니다.

반납은 반드시 `finally` 블록에서 수행하고, **생성한 순서의 역순**으로 닫습니다.

```java
// web-study-09/src/main/java/com/saeyan/dao/MemberDAO.java
} finally {
    try {
        rs.close();
        pstmt.close();
        con.close();
    } catch (Exception e) {
        e.printStackTrace();
    }
}
```

`web-study-10` 이후에는 이 코드를 `DBManager` 클래스로 추출해 중복을 없앴습니다.

```java
// web-study-11/src/main/java/util/DBManager.java
public static void close(Connection con, Statement stmt, ResultSet rs) {
    try {
        rs.close();
        stmt.close();
        con.close();
    } catch(Exception e) {
        e.printStackTrace();
    }
}

public static void close(Connection con, Statement stmt) {
    try {
        stmt.close();
        con.close();
    } catch(Exception e) {
        e.printStackTrace();
    }
}
```

`SELECT` 에는 `ResultSet` 이 있고 `INSERT`, `UPDATE`, `DELETE` 에는 없으므로 메서드를 두 개로 오버로딩했습니다. 사용하는 쪽은 다음과 같습니다.

```java
// web-study-10/src/main/java/com/saeyan/dao/ProductDAO.java
} finally {
    DBManager.close(con, pstmt, rs);
}
```

> **이 `close()` 구현에는 한계가 있습니다.** `rs.close()` 에서 예외가 발생하면 그 아래의 `stmt.close()` 와 `con.close()` 가 실행되지 않아 연결이 남습니다. `con` 이 `null` 인 경우(연결 실패)에도 `NullPointerException` 이 발생합니다. 각 호출을 개별 `try` 로 감싸거나, 아래 3.1 절의 try-with-resources 를 사용하면 이 문제가 해결됩니다.

### 3.1 try-with-resources

Java 7 부터 `AutoCloseable` 을 구현한 객체를 `try` 의 괄호 안에서 선언하면, 블록을 벗어날 때 자동으로 `close()` 가 호출됩니다. `Connection`, `Statement`, `ResultSet` 은 모두 `AutoCloseable` 을 구현합니다.

```java
public List<BoardVO> selectAllBoards() {
    String sql = "select * from board order by num desc";
    List<BoardVO> list = new ArrayList<>();

    try (Connection con = DBManager.getConnection();
         PreparedStatement pstmt = con.prepareStatement(sql);
         ResultSet rs = pstmt.executeQuery()) {

        while (rs.next()) {
            BoardVO vo = new BoardVO();
            vo.setNum(rs.getInt("num"));
            vo.setName(rs.getString("name"));
            list.add(vo);
        }
    } catch (SQLException e) {
        e.printStackTrace();
    }
    return list;
}
```

`finally` 블록이 사라지고, 선언의 역순으로 자동 반납되며, 중간에 예외가 발생해도 나머지가 모두 닫힙니다. 이 프로젝트는 Java 21 을 사용하므로 이 문법을 쓸 수 있습니다. 기존 코드를 이 형태로 바꿔 보는 것을 연습 과제로 삼으십시오.

## 4. 커넥션 풀

`DriverManager.getConnection()` 은 호출할 때마다 데이터베이스에 새 연결을 만듭니다. 연결 생성에는 네트워크 통신과 인증 절차가 포함되어 수십 밀리초가 걸리므로, 요청이 많아지면 이 비용이 누적됩니다.

**커넥션 풀(Connection Pool)** 은 연결을 미리 여러 개 만들어 보관해 두고, 요청이 올 때 빌려주었다가 반납받는 방식입니다. `close()` 호출이 실제로 연결을 끊는 것이 아니라 풀에 반환하는 동작으로 바뀝니다.

Tomcat 에서 설정하려면 `context.xml` 에 `<Resource>` 를 선언합니다.

```xml
<!-- META-INF/context.xml -->
<Context>
  <Resource name="jdbc/edudb"
            auth="Container"
            type="javax.sql.DataSource"
            driverClassName="com.mysql.cj.jdbc.Driver"
            url="jdbc:mysql://localhost:3306/edudb?serverTimezone=Asia/Seoul"
            username="jdbctest"
            password="1234"
            maxTotal="20"
            maxIdle="10"
            maxWaitMillis="10000" />
</Context>
```

`DBManager` 를 다음과 같이 바꾸면 나머지 DAO 코드는 수정할 필요가 없습니다.

```java
public class DBManager {
    public static Connection getConnection() {
        Connection con = null;
        try {
            Context initCtx = new InitialContext();
            DataSource ds = (DataSource) initCtx.lookup("java:comp/env/jdbc/edudb");
            con = ds.getConnection();
        } catch (Exception e) {
            e.printStackTrace();
        }
        return con;
    }
    // close() 는 그대로 사용합니다.
}
```

`DBManager.getConnection()` 이라는 하나의 지점에서만 연결 방식을 정의했기 때문에 이 교체가 가능합니다. 이것이 DAO 에서 연결 생성 코드를 분리해 두는 실질적인 이득입니다.

이 레포지토리는 커넥션 풀을 사용하지 않고 `DriverManager` 를 직접 호출합니다. 학습 단계에서는 문제가 없지만, 실제 서비스에서는 커넥션 풀이 필수입니다.

## 5. DAO 와 DTO

### 5.1 역할 분담

| 클래스 | 이름의 의미 | 역할 | 이 레포지토리의 예 |
|--------|-------------|------|-------------------|
| DTO / VO | Data Transfer Object | 한 행의 데이터를 담는 그릇. 필드와 getter/setter 만 가짐 | `MemberVO`, `ProductVO`, `BoardVO` |
| DAO | Data Access Object | SQL 실행과 결과를 DTO 로 변환하는 일을 담당 | `MemberDAO`, `ProductDAO`, `BoardDAO` |

이렇게 나누면 다음 이점이 있습니다.

- SQL 이 DAO 한 곳에만 있으므로 테이블 구조가 바뀌었을 때 수정 범위가 좁습니다.
- 서블릿과 JSP 는 SQL 을 몰라도 됩니다.
- 같은 조회 로직을 여러 컨트롤러에서 재사용합니다.

### 5.2 DTO 와 테이블의 대응

`ProductVO` 의 주석에 대응하는 테이블 정의가 함께 적혀 있습니다.

```java
// web-study-10/src/main/java/com/saeyan/dto/ProductVO.java
/*
 * create table product(
	code int  auto_increment primary key,
    name varchar(100),
    price int,
    pictureurl varchar(50),
    description varchar(1000)
);
 */

public class ProductVO {
	private Integer code;
	private String name;
	private Integer price;
	private String description;
	private String pictureUrl;
	// getter, setter 생략
}
```

컬럼 `pictureurl` 과 필드 `pictureUrl` 의 표기가 다른 점에 유의하십시오. 데이터베이스는 소문자 표기를, Java 는 낙타 표기법을 쓰는 관례 차이 때문이며, DAO 에서 명시적으로 연결해 줍니다.

```java
vo.setPictureUrl(rs.getString("pictureurl"));
```

`BoardVO` 는 날짜 컬럼을 `java.sql.Timestamp` 로 선언했습니다.

```java
// web-study-11/src/main/java/com/saeyan/dto/BoardVO.java
private int num;
private String name;
private String email;
private String pass;
private String title;
private String content;
private int readcount;
private Timestamp writedate;
```

이 타입이어야 화면에서 `<fmt:formatDate>` 로 형식을 지정할 수 있습니다. [[10-JSTL]] 문서 4.1 절을 참조하십시오.

### 5.3 DAO 의 싱글턴 패턴

이 레포지토리의 모든 DAO 는 같은 형태를 씁니다.

```java
// web-study-11/src/main/java/com/saeyan/dao/BoardDAO.java
public class BoardDAO {

	private static BoardDAO instance = new BoardDAO();   // 1. 클래스 적재 시 인스턴스 하나 생성

	private BoardDAO() {}                                // 2. 외부에서 new 를 쓰지 못하도록 private

	public static BoardDAO getInstance() {               // 3. 그 인스턴스를 얻는 유일한 통로
		return instance;
	}

	public List<BoardVO> selectAllBoards() { ... }
}
```

**싱글턴 패턴(Singleton Pattern)** 은 클래스의 인스턴스를 하나만 만들어 공유하는 설계 방식입니다. `private` 생성자로 외부 생성을 막고, `static` 필드에 보관한 인스턴스를 `getInstance()` 로 제공합니다.

DAO 에 이 패턴을 적용하는 이유는, DAO 가 **상태를 가지지 않기 때문**입니다. 모든 메서드가 지역 변수만 사용하고 인스턴스 필드에 값을 저장하지 않으므로, 여러 스레드가 같은 인스턴스를 동시에 호출해도 서로 간섭하지 않습니다. 요청마다 새 객체를 만들 이유가 없으므로 하나만 만들어 씁니다.

**만약 DAO 에 인스턴스 필드를 추가한다면 이 전제가 깨집니다.** 예를 들어 `private Connection con;` 을 필드로 선언하면 두 요청이 같은 연결을 공유하게 되어, 한쪽이 닫은 연결을 다른 쪽이 사용하려다 예외가 발생합니다. DAO 의 모든 변수는 반드시 메서드 안의 지역 변수여야 합니다. 위 코드에서 `Connection con = null;` 이 메서드 안에 있는 것을 확인하십시오.

사용하는 쪽은 다음과 같습니다.

```java
// web-study-09/src/main/java/com/saeyan/controller/LoginServlet.java
MemberDAO mdao = MemberDAO.getInstance();
boolean result = mdao.userCheck(userid, pwd);
```

## 6. DAO 메서드의 전형적인 형태

### 6.1 목록 조회

```java
// web-study-10/src/main/java/com/saeyan/dao/ProductDAO.java
public List<ProductVO> selectAllProuducts() {

	Connection con = null;
	PreparedStatement pstmt = null;
	ResultSet rs = null;
	String sql = "select * from product order by code desc";

	List<ProductVO> list = new ArrayList<ProductVO>();
	ProductVO vo = null;

	try {
		con = DBManager.getConnection();      // 1. 연결
		pstmt = con.prepareStatement(sql);    // 2. SQL 전송 객체 생성
		rs = pstmt.executeQuery();            // 3. 실행

		while (rs.next()) {                   // 4. 행마다 VO 생성
			vo = new ProductVO();
			vo.setCode(rs.getInt("code"));
			vo.setName(rs.getString("name"));
			vo.setPrice(rs.getInt("price"));
			vo.setPictureUrl(rs.getString("pictureurl"));
			vo.setDescription(rs.getString("description"));
			list.add(vo);
		}
	} catch (Exception e) {
		e.printStackTrace();
	} finally {
		DBManager.close(con, pstmt, rs);      // 5. 반납
	}
	return list;
}
```

조회 결과가 없어도 `null` 이 아니라 **빈 리스트**를 반환한다는 점이 중요합니다. 호출하는 쪽에서 `null` 검사 없이 바로 반복할 수 있습니다.

### 6.2 단건 조회

```java
// web-study-09/src/main/java/com/saeyan/dao/MemberDAO.java
public MemberVO getMember(String userid) {

	MemberVO mvo = new MemberVO();
	String sql = "select * from member where userid = ?";
	// ... 변수 선언 생략

	try {
		con = getConnection();
		pstmt = con.prepareStatement(sql);
		pstmt.setString(1, userid);
		rs = pstmt.executeQuery();

		if(rs.next()) {
			mvo.setName(rs.getString("name"));
			mvo.setUserid(rs.getString("userid"));
			// ... 나머지 필드
		}
	} catch(Exception e) {
		e.printStackTrace();
	} finally { /* 반납 */ }

	return mvo;
}
```

> **이 메서드에는 검토할 점이 있습니다.** 조회 결과가 없어도 모든 필드가 `null` 인 `MemberVO` 객체를 반환합니다. 호출하는 쪽에서는 "회원이 없음"과 "회원은 있으나 값이 비어 있음"을 구분할 수 없습니다. 결과가 없을 때 `null` 을 반환하거나 `Optional<MemberVO>` 를 반환하도록 바꾸면 그 구분이 가능해집니다.

### 6.3 존재 여부 확인

```java
// web-study-09/src/main/java/com/saeyan/dao/MemberDAO.java
public int confirmID(String userid) {
	// result : -1 아이디 사용 가능
	// result : 1 아이디 사용 불가(중복)
	int result = -1;

	String sql = "select userid from member where userid = ?";
	// ...
	if(rs.next()) {
		result = 1;
	}
	return result;
}
```

반환값의 의미가 주석에만 적혀 있어 호출하는 쪽에서 `-1` 과 `1` 의 뜻을 기억해야 합니다. `boolean` 을 반환하거나 상수를 정의하면 읽기 쉬워집니다.

### 6.4 등록

```java
public int insertMember(MemberVO mvo) {
	int result = -1;
	String sql = "insert into member values(?,?,?,?,?,?)";
	// ...
	pstmt.setString(1, mvo.getName());
	pstmt.setString(2, mvo.getUserid());
	pstmt.setString(3, mvo.getPwd());
	pstmt.setString(4, mvo.getEmail());
	pstmt.setString(5, mvo.getPhone());
	pstmt.setInt(6, mvo.getAdmin());

	result = pstmt.executeUpdate();
	return result;
}
```

> `insert into member values(?,?,?,?,?,?)` 처럼 컬럼 이름을 생략하면, 테이블에 컬럼이 추가되거나 순서가 바뀌는 순간 이 SQL 이 실패합니다. 다음과 같이 컬럼을 명시하는 편이 안전합니다.
>
> ```sql
> insert into member(name, userid, pwd, email, phone, admin) values(?,?,?,?,?,?)
> ```

## 7. 연결 확인용 코드

데이터베이스 설정이 올바른지 먼저 확인하는 최소한의 코드가 레포지토리에 있습니다.

```jsp
<%-- web-study-10/src/main/webapp/DBtest.jsp --%>
<%@page import="util.DBManager"%>
<%@page import="java.sql.Connection"%>
<%
  Connection con = DBManager.getConnection();
  System.out.println("con : " + con);
%>
```

이 JSP 를 실행한 뒤 Eclipse 의 Console 뷰를 확인하십시오.

| 출력 | 의미 |
|------|------|
| `con : com.mysql.cj.jdbc.ConnectionImpl@...` | 연결 성공 |
| `con : null` | 연결 실패. 예외 스택 트레이스가 위쪽에 함께 출력됩니다 |

DAO 를 작성하기 전에 이 단계를 먼저 통과시키면, 이후 오류가 SQL 문제인지 연결 문제인지 구분할 수 있습니다.

## 8. 트랜잭션

여러 SQL 을 하나의 단위로 묶어, 전부 성공하거나 전부 취소되도록 처리하는 기능입니다. 주문 처리처럼 재고 차감과 주문 등록이 함께 성공해야 하는 경우에 필요합니다.

JDBC 는 기본적으로 자동 커밋 모드이며, `executeUpdate()` 한 번이 끝날 때마다 즉시 확정됩니다. 묶으려면 자동 커밋을 끕니다.

```java
Connection con = null;
try {
    con = DBManager.getConnection();
    con.setAutoCommit(false);              // 자동 커밋 해제

    // 여러 SQL 실행
    updateStock(con, productCode, count);
    insertOrder(con, orderVO);

    con.commit();                          // 전부 성공했을 때 확정
} catch (Exception e) {
    if (con != null) {
        try { con.rollback(); } catch (SQLException ex) { ex.printStackTrace(); }
    }
    e.printStackTrace();
} finally {
    if (con != null) {
        try { con.setAutoCommit(true); con.close(); } catch (SQLException ex) { ex.printStackTrace(); }
    }
}
```

**같은 `Connection` 객체를 사용하는 SQL 만 하나의 트랜잭션으로 묶입니다.** 각 DAO 메서드가 내부에서 따로 연결을 생성하면 트랜잭션이 성립하지 않으므로, 연결을 인자로 전달하는 구조가 필요합니다. 이 레포지토리의 DAO 는 각 메서드가 자체적으로 연결을 만들므로 트랜잭션을 적용할 수 없는 구조입니다.

## 9. 실습용 테이블 정의

레포지토리의 DTO 주석과 DAO 의 SQL 에서 확인한 테이블 구조입니다.

```sql
-- MySQL: web-study-10, web-study-10_11
create table product(
    code int auto_increment primary key,
    name varchar(100),
    price int,
    pictureurl varchar(50),
    description varchar(1000)
);
```

```sql
-- MySQL: web-study-11
-- BoardVO 의 필드와 BoardDAO 의 조회 컬럼에서 확인한 구조입니다.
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

```sql
-- Oracle: web-study-08, web-study-09
-- MemberVO 의 필드와 MemberDAO 의 SQL 에서 확인한 구조입니다.
create table member(
    name varchar2(20),
    userid varchar2(20) primary key,
    pwd varchar2(20),
    email varchar2(50),
    phone varchar2(20),
    admin number(1) default 0
);
```

> `board` 와 `member` 테이블의 정의문은 레포지토리에 포함되어 있지 않아, DTO 의 필드 타입과 DAO 가 사용하는 컬럼 이름으로부터 재구성한 것입니다. 컬럼의 길이와 제약 조건은 실제 실습 환경과 다를 수 있습니다.

## 10. JDBC 이후의 기술

JDBC 코드를 직접 작성하면 연결, 반납, 결과 변환이 매번 반복됩니다. 이를 줄이기 위한 기술이 차례로 등장했습니다.

| 기술 | 방식 | 특징 |
|------|------|------|
| JDBC | SQL 과 자원 관리를 모두 직접 작성 | 동작 원리를 그대로 드러냄 |
| Spring JDBC (`JdbcTemplate`) | 자원 관리를 프레임워크가 담당 | SQL 은 직접 작성 |
| MyBatis | SQL 을 XML 이나 애노테이션으로 분리 | 결과를 객체에 자동 매핑 |
| JPA / Hibernate | 객체와 테이블을 자동으로 대응 | SQL 을 직접 쓰지 않는 경우가 많음 |

**JDBC 를 먼저 익히십시오.** 뒤의 기술들은 모두 내부적으로 JDBC 를 사용하므로, 문제가 발생했을 때 원인을 파악하려면 이 계층을 알아야 합니다.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| JSP 안에 JDBC 를 직접 작성 (초기 형태) | `web-study-08/src/main/webapp/01_allMember.jsp` |
| Oracle 연결과 DAO | `web-study-09/src/main/java/com/saeyan/dao/MemberDAO.java` |
| MySQL 연결 유틸리티 | `web-study-11/src/main/java/util/DBManager.java` |
| MySQL 을 사용하는 DAO | `web-study-10/src/main/java/com/saeyan/dao/ProductDAO.java` |
| 게시판 DAO | `web-study-11/src/main/java/com/saeyan/dao/BoardDAO.java` |
| 연결 확인 | `web-study-10/src/main/webapp/DBtest.jsp`, `web-study-11/src/main/webapp/DBTest.jsp` |

## 다음 문서

[[12-MVC-Model2]] 에서 지금까지의 구성 요소를 하나의 구조로 조립하는 방법을 다룹니다.
