# Backend
## 코드컨벤션
### DTO
- 필드: snake_small_case

### Controller
- name: MemberContoller
```java
<%@page pageEncoding="utf-8" %>
<%@taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%@page isELIgnored="false" %>
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>녹녹 - 로그인</title>
</head>
<body>
    <h1>로그인</h1>
    <form action="LoginController" method="post">
        <label for="userId">아이디:</label>
        <input type="text" id="userId" name="userId" ><br>
        <label for="password">비밀번호:</label>
        <input type="password" id="password" name="password" ><br>
        <button type="submit">로그인</button>
    </form>
    <% String loginError = (String) request.getAttribute("loginError");
       if (loginError != null) { %>
       <p style="color: red;"><%= loginError %></p>
    <% } %>
</body>
</html>
```

### Mapper
- MemberMapper : Customer, Seller 관련 QUERY

# Frontend
## HTML
### <Header>
header.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Header</title>
</head>
<body>
    <!-- 헤더 -->
    <header>
        <div>
            <div>
                <a href="main.jsp">
                    <img src="./녹녹 브랜드로고-001.png" alt="녹녹" >
                </a>
            </div>
            <span class="client">
                <a href="logoutCon.do">로그아웃</a>
                <a href="mypage.jsp">마이페이지</a>
            </span>
        </div>
        <hr>
    </header>
</body>
</html>
```
### header.html 적용법
각 페이지 바디태그 안에 아래 코드 쓰면 됩니다
```html
<body>
	<div id="header-container"></div>

	<script>
        document.addEventListener("DOMContentLoaded", function () {
            fetch("header.html")
                .then(response => response.text())
                .then(data => {
                    document.getElementById("header-container").innerHTML = data;
                });
        });
    </script>

<body>
```
### <button>
- input:button type:submit, reset
- button type:button
```html
<%@page pageEncoding="utf-8" %>
<%@taglib uri="http://java.sun.com/jsp/jstl/core" prefix="c"%>
<%@page isELIgnored="false" %>
<!DOCTYPE html>
<html lang="ko">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>녹녹-플랜테리어 플랫폼</title>
</head>
<body>
    
</body>
</html>
```

## CSS
- 인라인 스타일 금지

## JS
- 외부파일로 연결