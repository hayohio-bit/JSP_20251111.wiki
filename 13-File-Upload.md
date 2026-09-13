# 13. 파일 업로드

파일 업로드는 일반 폼 전송과 요청 형식이 달라 `request.getParameter()` 로 값을 읽을 수 없습니다. 이 문서는 그 이유와 처리 방법을 설명합니다.

## 1. `multipart/form-data`

### 1.1 일반 폼 전송

```html
<form action="write.do" method="post">
  <input type="text" name="title" value="공지">
</form>
```

요청 본문은 다음과 같이 이름과 값을 `&` 로 이어 붙인 문자열입니다.

```
Content-Type: application/x-www-form-urlencoded

title=%EA%B3%B5%EC%A7%80&name=%ED%99%8D%EA%B8%B8%EB%8F%99
```

이 형식은 모든 값을 문자열로 인코딩하므로, 이미지 같은 이진 데이터를 담으면 크기가 크게 늘어나고 손상될 수 있습니다.

### 1.2 파일을 포함한 폼 전송

```html
<form action="write.do" method="post" enctype="multipart/form-data">
  <input type="text" name="title" value="공지">
  <input type="file" name="attach">
  <input type="submit" value="등록">
</form>
```

`enctype="multipart/form-data"` 를 지정하면 요청 본문이 경계 문자열로 구분된 여러 부분(part)으로 나뉩니다.

```
Content-Type: multipart/form-data; boundary=----WebKitFormBoundaryABC123

------WebKitFormBoundaryABC123
Content-Disposition: form-data; name="title"

공지
------WebKitFormBoundaryABC123
Content-Disposition: form-data; name="attach"; filename="photo.jpg"
Content-Type: image/jpeg

(이진 데이터)
------WebKitFormBoundaryABC123--
```

각 부분이 자기 이름과 형식을 헤더로 가지므로, 문자와 이진 데이터를 함께 담을 수 있습니다.

### 1.3 `getParameter()` 가 `null` 을 반환하는 이유

`request.getParameter()` 는 `application/x-www-form-urlencoded` 형식만 해석합니다. `multipart/form-data` 요청에서는 본문을 파싱하지 못해 **파일이 아닌 일반 텍스트 필드까지 `null` 을 반환합니다.**

파일 업로드 폼을 만든 뒤 "제목이 `null` 로 들어온다"는 문제를 겪는다면 원인이 이것입니다. 해결책은 multipart 요청을 해석할 수 있는 수단을 사용하는 것이며, 이 레포지토리는 `cos.jar` 를 사용합니다.

## 2. 사용 가능한 세 가지 방법

| 방법 | 필요한 라이브러리 | 이 레포지토리 |
|------|------------------|---------------|
| cos (`com.oreilly.servlet`) | `cos.jar` | `web-study-10` 이후에 포함됨 |
| Apache Commons FileUpload | `commons-fileupload.jar`, `commons-io.jar` | 사용하지 않음 |
| Servlet 3.0 표준 (`@MultipartConfig` + `Part`) | 없음 (컨테이너 내장) | 사용하지 않음 |

`cos.jar` 는 `web-study-10`, `web-study-10_11`, `web-study-11` 의 `WEB-INF/lib` 에 들어 있습니다. 다만 이 세 프로젝트의 소스에서 실제로 사용하는 코드는 확인되지 않았습니다. 교재의 다음 단원을 대비해 미리 추가해 둔 것으로 보입니다.

## 3. cos 라이브러리

### 3.1 `MultipartRequest` 의 생성자와 메서드

`cos.jar` 의 클래스를 직접 조사해 확인한 공개 API 입니다.

```java
// 생성자 (자주 쓰는 형태)
MultipartRequest(HttpServletRequest request, String saveDirectory)
MultipartRequest(HttpServletRequest request, String saveDirectory, int maxPostSize)
MultipartRequest(HttpServletRequest request, String saveDirectory, int maxPostSize, String encoding)
MultipartRequest(HttpServletRequest request, String saveDirectory, int maxPostSize,
                 String encoding, FileRenamePolicy policy)
```

| 메서드 | 반환형 | 설명 |
|--------|--------|------|
| `getParameter(String name)` | `String` | 일반 텍스트 필드의 값 |
| `getParameterValues(String name)` | `String[]` | 값이 여러 개인 필드 |
| `getParameterNames()` | `Enumeration` | 텍스트 필드 이름 목록 |
| `getFilesystemName(String name)` | `String` | 서버에 **실제로 저장된** 파일 이름 |
| `getOriginalFileName(String name)` | `String` | 사용자가 올린 **원래** 파일 이름 |
| `getContentType(String name)` | `String` | 파일의 MIME 타입 |
| `getFile(String name)` | `File` | 저장된 파일의 `File` 객체 |
| `getFileNames()` | `Enumeration` | 파일 필드 이름 목록 |

**`getFilesystemName()` 과 `getOriginalFileName()` 이 다를 수 있다는 점이 중요합니다.** 같은 이름의 파일이 이미 존재하면 `DefaultFileRenamePolicy` 가 이름을 바꾸어 저장하기 때문입니다.

### 3.2 `MultipartRequest` 는 생성 시점에 저장을 끝냅니다

`new MultipartRequest(...)` 를 호출하는 순간 요청 본문을 해석하고 파일을 지정한 디렉터리에 저장합니다. 별도의 저장 메서드가 없으며, 생성 이후의 메서드들은 저장 결과를 조회할 뿐입니다.

이 때문에 **`MultipartRequest` 객체는 요청당 한 번만 생성해야 합니다.** 두 번 생성하면 이미 소비된 요청 본문을 다시 읽으려다 실패합니다.

### 3.3 `DefaultFileRenamePolicy`

같은 이름의 파일이 있을 때 덮어쓰지 않고 이름을 바꾸는 정책입니다. `photo.jpg` 가 이미 있으면 `photo1.jpg`, `photo2.jpg` 순으로 이름을 바꾸어 저장합니다.

`FileRenamePolicy` 는 인터페이스이므로 직접 구현해 정책을 바꿀 수 있습니다.

```java
public class UuidRenamePolicy implements FileRenamePolicy {
    @Override
    public File rename(File file) {
        String ext = "";
        String name = file.getName();
        int dot = name.lastIndexOf('.');
        if (dot > -1) {
            ext = name.substring(dot);
        }
        return new File(file.getParent(), UUID.randomUUID().toString() + ext);
    }
}
```

## 4. 업로드 구현 예

### 4.1 업로드 폼

```html
<form name="uploadForm" method="post" action="ProductServlet?command=product_write_action"
      enctype="multipart/form-data">
  <table>
    <tr>
      <th>상품명</th>
      <td><input type="text" name="name" size="50"></td>
    </tr>
    <tr>
      <th>가격</th>
      <td><input type="text" name="price" size="10"></td>
    </tr>
    <tr>
      <th>상품 이미지</th>
      <td><input type="file" name="pictureUrl"></td>
    </tr>
    <tr>
      <th>설명</th>
      <td><textarea name="description" rows="5" cols="50"></textarea></td>
    </tr>
  </table>
  <input type="submit" value="등록">
</form>
```

`enctype` 과 `method="post"` 를 모두 지정해야 합니다. `method` 를 생략하면 GET 이 되고, GET 방식에는 요청 본문이 없어 파일을 보낼 수 없습니다.

### 4.2 서블릿에서 처리

```java
package com.saeyan.controller.action;

import java.io.File;
import java.io.IOException;

import javax.servlet.ServletContext;
import javax.servlet.ServletException;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.oreilly.servlet.MultipartRequest;
import com.oreilly.servlet.multipart.DefaultFileRenamePolicy;
import com.saeyan.dao.ProductDAO;
import com.saeyan.dto.ProductVO;

public class ProductWriteAction implements Action {

    @Override
    public void execute(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        // 1. 저장 디렉터리의 실제 경로를 구합니다.
        ServletContext context = request.getSession().getServletContext();
        String uploadPath = context.getRealPath("/upload");

        File uploadDir = new File(uploadPath);
        if (!uploadDir.exists()) {
            uploadDir.mkdirs();          // 디렉터리가 없으면 만듭니다.
        }

        int maxSize = 10 * 1024 * 1024;  // 10MB

        // 2. 이 생성자 호출 시점에 파일이 저장됩니다.
        MultipartRequest multi = new MultipartRequest(
                request, uploadPath, maxSize, "utf-8", new DefaultFileRenamePolicy());

        // 3. 텍스트 필드는 multi 객체로 읽습니다. request 로 읽으면 null 입니다.
        String name = multi.getParameter("name");
        int price = Integer.parseInt(multi.getParameter("price"));
        String description = multi.getParameter("description");

        // 4. 실제 저장된 파일 이름을 DB 에 기록합니다.
        String pictureUrl = multi.getFilesystemName("pictureUrl");

        ProductVO vo = new ProductVO();
        vo.setName(name);
        vo.setPrice(price);
        vo.setDescription(description);
        vo.setPictureUrl(pictureUrl);

        ProductDAO.getInstance().insertProduct(vo);

        // 5. 등록 후에는 리다이렉트합니다 (PRG 패턴).
        response.sendRedirect("ProductServlet?command=product_list");
    }
}
```

각 단계에서 유의할 점은 다음과 같습니다.

1. **`getRealPath()`** 는 웹 경로를 파일 시스템의 실제 경로로 변환합니다. Eclipse 에서 Tomcat 을 실행하면 워크스페이스가 아니라 서버의 배포 디렉터리를 가리키므로, 재배포할 때 업로드한 파일이 사라질 수 있습니다. 실무에서는 웹 애플리케이션 바깥의 고정 경로를 설정 파일로 지정합니다.
2. **`maxSize`** 를 초과하는 파일을 올리면 생성자에서 `IOException` 이 발생합니다. 사용자에게 안내 메시지를 보여 주려면 `try-catch` 로 감싸야 합니다.
3. **텍스트 필드도 `multi.getParameter()` 로 읽어야 합니다.** `request.getParameter()` 는 `null` 을 반환합니다.
4. `getOriginalFileName()` 이 아니라 `getFilesystemName()` 을 저장해야 합니다. 이름이 바뀌어 저장된 경우 원래 이름으로는 파일을 찾을 수 없습니다. 원래 이름도 화면에 표시하려면 두 값을 모두 컬럼에 저장하십시오.
5. 등록 처리 뒤에는 리다이렉트해야 새로 고침에 의한 중복 등록을 막습니다([[07-Page-Navigation]] 문서 4 절 참조).

### 4.3 업로드한 이미지 표시

```jsp
<img src="${pageContext.request.contextPath}/upload/${product.pictureUrl}" width="200">
```

### 4.4 파일이 선택되지 않은 경우

사용자가 파일을 고르지 않고 폼을 전송하면 `getFilesystemName()` 이 `null` 을 반환합니다. 수정 화면에서는 이 경우 기존 파일 이름을 유지해야 합니다.

```java
String newFile = multi.getFilesystemName("pictureUrl");
if (newFile == null) {
    newFile = multi.getParameter("oldPictureUrl");   // hidden 필드로 전달받은 기존 이름
}
vo.setPictureUrl(newFile);
```

## 5. Servlet 3.0 표준 방식

Servlet 3.0 부터는 별도 라이브러리 없이 컨테이너가 multipart 를 처리합니다. Tomcat 9 는 Servlet 4.0 을 구현하므로 이 방식을 쓸 수 있습니다.

```java
@WebServlet("/upload.do")
@MultipartConfig(
    maxFileSize = 10 * 1024 * 1024,        // 파일 하나의 최대 크기
    maxRequestSize = 20 * 1024 * 1024,     // 요청 전체의 최대 크기
    fileSizeThreshold = 1024 * 1024        // 이 크기를 넘으면 디스크에 임시 저장
)
public class UploadServlet extends HttpServlet {

    protected void doPost(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {

        request.setCharacterEncoding("utf-8");

        // 텍스트 필드는 평소처럼 읽습니다.
        String name = request.getParameter("name");

        // 파일은 Part 로 읽습니다.
        Part filePart = request.getPart("attach");
        String submittedName = filePart.getSubmittedFileName();

        if (submittedName != null && !submittedName.isEmpty()) {
            String ext = submittedName.substring(submittedName.lastIndexOf('.'));
            String savedName = UUID.randomUUID().toString() + ext;

            String uploadPath = getServletContext().getRealPath("/upload");
            new File(uploadPath).mkdirs();

            filePart.write(uploadPath + File.separator + savedName);
        }

        response.sendRedirect("list.do");
    }
}
```

`@MultipartConfig` 가 붙은 서블릿에서는 `request.getParameter()` 가 정상 동작합니다. 컨테이너가 multipart 본문을 해석해 파라미터 맵을 채우기 때문입니다.

| 구분 | cos (`MultipartRequest`) | Servlet 3.0 (`Part`) |
|------|--------------------------|----------------------|
| 추가 라이브러리 | `cos.jar` 필요 | 불필요 |
| 마지막 갱신 | 2008 년 | 컨테이너와 함께 유지보수됨 |
| 텍스트 필드 읽기 | `multi.getParameter()` | `request.getParameter()` |
| 저장 시점 | 객체 생성 시 자동 | `part.write()` 호출 시 |
| 이름 충돌 처리 | `FileRenamePolicy` 로 자동 | 직접 구현 |

**새로 작성하는 코드에는 Servlet 3.0 표준 방식을 권장합니다.** `cos.jar` 는 2008 년 이후 갱신되지 않았습니다. 다만 교재와 기존 코드에서 자주 등장하므로 사용법을 알아 둘 필요가 있습니다.

## 6. 보안 점검 사항

파일 업로드는 외부에서 서버에 파일을 쓰는 기능이므로 다음을 반드시 확인하십시오.

### 6.1 확장자 검사

업로드한 `.jsp` 파일이 웹으로 접근 가능한 디렉터리에 저장되면, 공격자가 그 파일을 요청해 서버에서 임의의 코드를 실행할 수 있습니다.

허용할 확장자를 나열하는 방식(허용 목록)을 사용하십시오. 차단할 확장자를 나열하는 방식(차단 목록)은 우회 수단이 많아 권장되지 않습니다.

```java
private static final List<String> ALLOWED =
        Arrays.asList("jpg", "jpeg", "png", "gif");

private boolean isAllowed(String fileName) {
    int dot = fileName.lastIndexOf('.');
    if (dot < 0) return false;
    String ext = fileName.substring(dot + 1).toLowerCase();
    return ALLOWED.contains(ext);
}
```

### 6.2 파일 이름 검사

사용자가 보낸 파일 이름에 `../` 가 들어 있으면 의도한 디렉터리 밖에 파일이 저장될 수 있습니다. 저장할 이름을 서버가 새로 생성하면(예: UUID) 이 문제가 근본적으로 해결됩니다.

### 6.3 크기 제한

크기를 제한하지 않으면 대용량 파일 전송으로 디스크가 가득 차거나 메모리가 소진됩니다. `maxSize` 또는 `maxRequestSize` 를 반드시 지정하십시오.

### 6.4 저장 위치

업로드 파일을 웹 애플리케이션 디렉터리 밖에 저장하고, 내려받기는 별도 서블릿을 거치게 하면 저장된 파일이 직접 실행될 가능성이 사라집니다.

```java
// 웹으로 직접 접근할 수 없는 경로
String uploadPath = "C:/upload";
```

이 경우 이미지를 표시하려면 파일을 읽어 응답 스트림에 쓰는 서블릿이 필요합니다.

## 레포지토리에서 확인하기

| 확인할 내용 | 파일 경로 |
|-------------|-----------|
| `cos.jar` 위치 | `web-study-10/src/main/webapp/WEB-INF/lib/cos.jar` |
| `pictureUrl` 필드를 가진 DTO | `web-study-10/src/main/java/com/saeyan/dto/ProductVO.java` |
| 상품 등록 처리 | `web-study-10/src/main/java/com/saeyan/controller/ProductWriteServlet.java` |
| 상품 등록 폼 | `web-study-10/src/main/webapp/product/productWrite.jsp` |

> `ProductVO` 에 `pictureUrl` 필드가 있고 `cos.jar` 가 포함되어 있으나, 레포지토리의 현재 코드에서 `MultipartRequest` 를 사용하는 부분은 확인되지 않았습니다. 이 문서의 업로드 예제는 레포지토리 코드의 인용이 아니라 해당 구조에 맞추어 작성한 것입니다.

## 다음 문서

[[14-Filter-Listener-Error]] 에서 모든 요청에 공통으로 적용되는 처리를 다룹니다.
