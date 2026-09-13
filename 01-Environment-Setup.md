# 01. 개발 환경 구축

이 문서는 JSP 실습에 필요한 프로그램을 설치하고, 동적 웹 프로젝트의 디렉터리 구조가 각각 어떤 역할을 하는지 설명합니다.

## 1. 구성 요소와 각각의 역할

JSP 를 실행하려면 세 가지 프로그램이 필요하며, 각각의 역할은 다음과 같습니다.

| 프로그램 | 역할 | 이 레포지토리의 버전 |
|----------|------|---------------------|
| JDK (Java Development Kit) | Java 소스를 바이트코드로 컴파일하고 실행하는 도구 모음입니다. Tomcat 자체도 Java 로 작성되어 있으므로 JDK 가 없으면 Tomcat 이 기동하지 않습니다. | 21 |
| WAS (Web Application Server) | 웹 브라우저의 HTTP 요청을 받아 서블릿과 JSP 를 실행하고, 그 결과를 HTTP 응답으로 되돌려 주는 서버 프로그램입니다. | Apache Tomcat 9.0 |
| IDE (통합 개발 환경) | 소스 편집, 컴파일, 서버 기동, 디버깅을 한 화면에서 수행하는 도구입니다. | Eclipse IDE for Enterprise Java and Web Developers |

**서블릿 컨테이너**라는 용어가 자주 등장하는데, 이는 WAS 안에서 서블릿 객체의 생성, 초기화, 요청 전달, 소멸을 관리하는 부분을 가리킵니다. Tomcat 은 서블릿 컨테이너이면서 동시에 HTTP 요청을 직접 수신하는 웹 서버 기능도 포함합니다.

## 2. Tomcat 버전 선택이 중요한 이유

Tomcat 9 와 Tomcat 10 이상은 서블릿 API 의 **패키지 이름**이 다릅니다. 이 차이 때문에 버전을 잘못 선택하면 코드가 컴파일되지 않거나 실행 시점에 클래스를 찾지 못합니다.

| 구분 | Tomcat 9.0.x | Tomcat 10.1.x |
|------|--------------|---------------|
| Servlet 사양 | 4.0 | 6.0 |
| JSP 사양 | 2.3 | 3.1 |
| EL 사양 | 3.0 | 5.0 |
| 패키지 이름 | `javax.servlet.*` | `jakarta.servlet.*` |
| 최소 Java 버전 | 8 이상 | 11 이상 |

> 위 표의 내용은 Apache Tomcat 공식 문서의 버전 대조표(<https://tomcat.apache.org/whichversion.html>)에서 확인했습니다.

패키지 이름이 바뀐 배경은 다음과 같습니다. Java EE 사양의 관리 주체가 Oracle 에서 Eclipse Foundation 으로 이관되면서 이름이 Jakarta EE 로 변경되었고, 상표권 문제로 `javax` 라는 패키지 접두어를 계속 사용할 수 없게 되었습니다. 그 결과 Servlet 5.0 부터 모든 패키지 접두어가 `jakarta` 로 바뀌었습니다.

이 레포지토리의 모든 서블릿은 다음과 같이 `javax` 를 사용합니다.

```java
// web-study-01/src/main/java/unit01/AdditionServlet01.java
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
```

따라서 **Tomcat 9.0.x 를 설치해야 합니다.** Tomcat 10 이상에서 실행하려면 모든 `javax.servlet` 을 `jakarta.servlet` 으로 바꾸고, JSTL 도 `jakarta.servlet.jsp.jstl` 을 사용하는 버전으로 교체해야 합니다.

## 3. 설치 절차

### 3.1 JDK 설치

1. JDK 21 을 내려받아 설치합니다. 배포판은 Eclipse Temurin, Oracle JDK, Amazon Corretto 중 무엇이든 무방합니다.
2. 설치 후 명령 프롬프트에서 확인합니다.

```bash
java -version
javac -version
```

두 명령이 모두 `21` 로 시작하는 버전을 출력하면 설치가 정상입니다. `javac` 명령을 찾지 못한다면 JRE 만 설치되었거나 환경 변수 `PATH` 에 JDK 의 `bin` 디렉터리가 등록되지 않은 상태입니다.

### 3.2 Eclipse 설치

Eclipse 설치 관리자에서 **Eclipse IDE for Enterprise Java and Web Developers** 패키지를 선택합니다. 일반 Java 개발자용 패키지에는 동적 웹 프로젝트(Dynamic Web Project)와 서버 연동 기능이 포함되어 있지 않습니다.

### 3.3 Tomcat 설치와 Eclipse 연동

1. <https://tomcat.apache.org/download-90.cgi> 에서 9.0.x 의 zip 또는 Windows Service Installer 를 내려받아 압축을 풉니다.
2. Eclipse 에서 `Window` → `Show View` → `Servers` 를 선택해 Servers 뷰를 엽니다.
3. Servers 뷰의 빈 영역을 클릭하고 `Apache` → `Tomcat v9.0 Server` 를 선택합니다.
4. Tomcat 설치 디렉터리와 JRE (JDK 21) 를 지정합니다.

연동이 완료되면 워크스페이스에 `Servers` 프로젝트가 생성됩니다. 이 레포지토리에도 해당 프로젝트가 포함되어 있습니다.

```
Servers/Tomcat v9.0 Server at localhost-config/
├── server.xml          # 포트 번호, Connector, Host 설정
├── context.xml         # 모든 웹 애플리케이션에 공통 적용되는 컨텍스트 설정
├── web.xml             # 서블릿 컨테이너의 기본 서블릿과 MIME 타입 매핑
├── tomcat-users.xml    # 관리자 화면 계정
├── catalina.properties # 클래스 로더 경로 등 Tomcat 전역 속성
└── catalina.policy     # 보안 관리자를 사용할 때의 권한 정책
```

### 3.4 포트 번호 변경

Tomcat 의 기본 HTTP 포트는 8080 입니다. 다른 프로그램이 8080 을 이미 사용 중이면 Tomcat 이 기동하지 못하고 `Address already in use` 오류가 발생합니다. 이때 `server.xml` 의 다음 부분을 수정합니다.

```xml
<Connector port="8080" protocol="HTTP/1.1"
           connectionTimeout="20000"
           redirectPort="8443" />
```

`port` 속성의 값을 8090 등으로 바꾸면 접속 주소도 `http://localhost:8090/...` 으로 바뀝니다.

## 4. 동적 웹 프로젝트의 디렉터리 구조

Eclipse 에서 `File` → `New` → `Dynamic Web Project` 로 프로젝트를 생성하면 다음 구조가 만들어집니다. 이 레포지토리의 `web-study-11` 을 예로 들겠습니다.

```
web-study-11/
├── .project          # Eclipse 프로젝트 정의 (프로젝트 이름, 빌더, 네이처)
├── .classpath        # 컴파일에 사용할 클래스 경로
├── .settings/        # 프로젝트별 설정 (Java 버전, 웹 모듈 버전, 서버 런타임)
└── src/main/
    ├── java/                     # Java 소스. 컴파일 결과는 WEB-INF/classes 로 이동
    │   ├── com/saeyan/controller/
    │   ├── com/saeyan/dao/
    │   ├── com/saeyan/dto/
    │   └── util/
    └── webapp/                   # 배포 대상 루트 (Document Root)
        ├── index.jsp             # 브라우저에서 직접 접근 가능
        ├── board/                # 브라우저에서 직접 접근 가능
        ├── css/
        ├── script/
        ├── META-INF/
        │   └── MANIFEST.MF
        └── WEB-INF/              # 브라우저에서 직접 접근 불가
            ├── web.xml           # 배포 서술자 (Deployment Descriptor)
            ├── lib/              # 이 애플리케이션에서만 사용할 jar
            │   ├── jstl.jar
            │   ├── standard.jar
            │   ├── cos.jar
            │   └── mysql-connector-j-8.3.0.jar
            └── classes/          # 컴파일된 .class (빌드 시 자동 생성)
```

### 4.1 `WEB-INF` 디렉터리의 성격

`WEB-INF` 는 서블릿 사양이 정한 **보호 디렉터리**입니다. 서블릿 컨테이너는 이 디렉터리 아래의 파일을 클라이언트의 직접 요청으로 제공하지 않습니다. 브라우저에서 `http://localhost:8080/web-study-11/WEB-INF/web.xml` 을 요청하면 404 응답이 돌아옵니다.

이 규칙 덕분에 다음 두 가지가 가능합니다.

- 데이터베이스 접속 정보가 담긴 클래스 파일(`WEB-INF/classes`)과 라이브러리(`WEB-INF/lib`)를 외부에서 내려받을 수 없습니다.
- JSP 파일을 `WEB-INF` 안에 두면 URL 을 직접 입력해서는 접근할 수 없고, 서버 내부의 `forward` 를 거쳐야만 실행됩니다. MVC 구조에서 뷰(View)를 컨트롤러 없이 실행하지 못하도록 강제할 때 사용하는 기법입니다.

이 레포지토리에도 해당 사례가 있습니다. `web-study-05/src/main/webapp/WEB-INF/10_logout.jsp` 는 `WEB-INF` 안에 있으므로 브라우저 주소창으로는 실행할 수 없습니다.

### 4.2 `WEB-INF/lib` 와 `build path` 의 관계

`WEB-INF/lib` 에 jar 파일을 넣으면 Tomcat 이 애플리케이션을 기동할 때 해당 jar 를 자동으로 클래스 경로에 추가합니다. Eclipse 의 `Build Path` 에만 jar 를 추가하고 `WEB-INF/lib` 에 복사하지 않으면, 컴파일은 성공하지만 실행 시점에 `ClassNotFoundException` 이 발생합니다. 컴파일 시점의 클래스 경로와 실행 시점의 클래스 경로가 서로 다른 주체(Eclipse 와 Tomcat)에 의해 구성되기 때문입니다.

## 5. 컨텍스트 경로와 접속 주소

**컨텍스트 경로(Context Path)** 는 하나의 Tomcat 서버에 배포된 여러 웹 애플리케이션을 구분하는 URL 접두어입니다. Eclipse 의 동적 웹 프로젝트에서는 기본적으로 프로젝트 이름이 컨텍스트 경로가 됩니다.

```
http://localhost:8080/web-study-11/board/boardList.jsp
       └─ 호스트 ─┘ └포트┘└ 컨텍스트 경로 ┘└─ 리소스 경로 ─┘
```

컨텍스트 경로는 `.settings/org.eclipse.wst.common.component` 파일의 `context-root` 속성에서 변경할 수 있습니다. JSP 안에서 컨텍스트 경로를 얻으려면 `request.getContextPath()` 또는 EL 의 `${pageContext.request.contextPath}` 를 사용합니다.

```jsp
<%-- web-study-04/src/main/webapp/01_requestInfo.jsp --%>
컨텍스트 패스 : <%= request.getContextPath() %><br>
```

정적 자원을 참조할 때 컨텍스트 경로를 직접 문자열로 적으면 프로젝트 이름이 바뀔 때마다 모든 링크를 수정해야 합니다. 다음과 같이 작성하면 그런 수정이 필요하지 않습니다.

```jsp
<link rel="stylesheet" href="${pageContext.request.contextPath}/css/board.css">
```

## 6. 프로젝트 실행과 재배포

1. 실행할 JSP 파일을 마우스 오른쪽 버튼으로 클릭합니다.
2. `Run As` → `Run on Server` 를 선택합니다.
3. 등록해 둔 Tomcat v9.0 서버를 선택합니다.

JSP 파일만 수정한 경우에는 저장만 해도 다음 요청에서 반영됩니다. JSP 는 요청이 들어올 때 서블릿으로 번역되며, Tomcat 이 원본 파일의 수정 시각을 확인해 변경이 있으면 다시 번역하기 때문입니다.

반면 Java 소스(`.java`)를 수정한 경우에는 애플리케이션을 다시 적재해야 합니다. Servers 뷰에서 서버를 오른쪽 클릭하고 `Restart` 를 선택하거나, 프로젝트를 `Clean` 한 뒤 다시 배포합니다. `web.xml` 을 수정한 경우에도 마찬가지로 재기동이 필요하며, `context.xml` 에 등록된 `<WatchedResource>WEB-INF/web.xml</WatchedResource>` 설정에 의해 Tomcat 이 이를 감지해 자동으로 다시 적재하기도 합니다.

## 7. 한글이 깨지지 않도록 하는 초기 설정

한글 깨짐은 문자를 바이트로 바꾸는 인코딩과 바이트를 문자로 되돌리는 디코딩이 서로 다른 문자 집합을 사용할 때 발생합니다. 처음부터 다음 네 지점을 모두 UTF-8 로 맞추어 두면 대부분의 문제가 발생하지 않습니다.

1. **Eclipse 워크스페이스 인코딩**: `Window` → `Preferences` → `General` → `Workspace` → `Text file encoding` 을 UTF-8 로 설정합니다.
2. **JSP 파일 기본 인코딩**: `Preferences` → `Web` → `JSP Files` → `Encoding` 을 UTF-8 로 설정합니다.
3. **JSP 페이지 지시자**: 모든 JSP 첫 줄에 다음을 작성합니다.

```jsp
<%@ page language="java" contentType="text/html; charset=UTF-8" pageEncoding="UTF-8"%>
```

4. **POST 요청 파라미터 디코딩**: 요청 본문의 파라미터를 읽기 **전에** 인코딩을 지정합니다.

```java
// web-study-11/src/main/java/com/saeyan/controller/BoardServlet.java
request.setCharacterEncoding("utf-8");
```

`request.setCharacterEncoding()` 은 반드시 첫 번째 `request.getParameter()` 호출 이전에 실행되어야 합니다. 한 번 파라미터를 읽으면 컨테이너가 그 시점의 인코딩으로 요청 본문 전체를 해석해 내부에 저장하기 때문에, 이후에 인코딩을 바꾸어도 이미 해석된 값은 바뀌지 않습니다.

GET 방식은 파라미터가 URL 에 포함되므로 `request.setCharacterEncoding()` 의 영향을 받지 않습니다. Tomcat 8.0 이상은 URI 를 기본적으로 UTF-8 로 해석하므로 별도 설정 없이 동작하지만, 명시하려면 `server.xml` 의 `Connector` 에 `URIEncoding="UTF-8"` 을 추가합니다.

모든 요청에 인코딩을 일괄 적용하는 방법은 [[14-Filter-Listener-Error]] 문서의 인코딩 필터 절에 정리했습니다.

## 8. 이 레포지토리의 `.gitignore` 와 커밋되지 않는 파일

`build/` 디렉터리에 생성되는 `.class` 파일은 소스로부터 언제든 다시 만들 수 있으므로 원칙적으로 버전 관리 대상이 아닙니다. 이 레포지토리에는 `web-study-01/build/classes/` 아래의 `.class` 파일이 일부 커밋되어 있는데, 이는 `.gitignore` 가 추가되기 이전에 커밋되었기 때문으로 보입니다(추정이며, 커밋 이력은 확인하지 않았습니다).

마찬가지로 `.metadata/` 는 Eclipse 워크스페이스의 개인 설정과 색인 파일을 담는 디렉터리이므로 보통 버전 관리에서 제외합니다.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| Java 버전과 서버 런타임 | `web-study-01/.settings/org.eclipse.wst.common.project.facet.core.xml` |
| Tomcat 서버 설정 | `Servers/Tomcat v9.0 Server at localhost-config/server.xml` |
| 컨텍스트 경로 설정 | `web-study-11/.settings/org.eclipse.wst.common.component` |
| 요청 정보 출력 예제 | `web-study-04/src/main/webapp/01_requestInfo.jsp` |

## 다음 문서

[[02-Web-Basics]] 에서 브라우저의 요청이 Tomcat 에 도달해 응답이 만들어지기까지의 과정을 살펴봅니다.
