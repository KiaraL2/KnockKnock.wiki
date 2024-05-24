# Backend
## 코드컨벤션
### DTO
- 필드: snake_small_case
### 로그인 
- 로그인 페이지(logintest.jsp)
```jsp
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

- DAO
```java
package com.smhrd.model;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.PreparedStatement;
import java.sql.ResultSet;

public class UserDAO {
    private String jdbcURL = "jdbc:mysql://localhost:3306/yourdatabase";
    private String jdbcUsername = "yourusername";
    private String jdbcPassword = "yourpassword";

    private static final String LOGIN_QUERY = "SELECT * FROM users WHERE userId = ? AND password = ?";
    private static final String USER_EXISTS_QUERY = "SELECT * FROM users WHERE userId = ?";

    public boolean authenticate(String userId, String password) {
        boolean status = false;

        try {
            Class.forName("com.mysql.jdbc.Driver");
            Connection connection = DriverManager.getConnection(jdbcURL, jdbcUsername, jdbcPassword);
            PreparedStatement preparedStatement = connection.prepareStatement(LOGIN_QUERY);
            preparedStatement.setString(1, userId);
            preparedStatement.setString(2, password);

            ResultSet resultSet = preparedStatement.executeQuery();
            status = resultSet.next();

            connection.close();
        } catch (Exception e) {
            e.printStackTrace();
        }

        return status;
    }

    public boolean exists(String userId) {
        boolean status = false;

        try {
            Class.forName("com.mysql.jdbc.Driver");
            Connection connection = DriverManager.getConnection(jdbcURL, jdbcUsername, jdbcPassword);
            PreparedStatement preparedStatement = connection.prepareStatement(USER_EXISTS_QUERY);
            preparedStatement.setString(1, userId);

            ResultSet resultSet = preparedStatement.executeQuery();
            status = resultSet.next();

            connection.close();
        } catch (Exception e) {
            e.printStackTrace();
        }

        return status;
    }
}

```
- 로그인 컨트롤러
```java
package com.smhrd.controller;

import java.io.IOException;
import javax.servlet.ServletException;
import javax.servlet.annotation.WebServlet;
import javax.servlet.http.HttpServlet;
import javax.servlet.http.HttpServletRequest;
import javax.servlet.http.HttpServletResponse;

import com.smhrd.model.UserDAO;


public class LoginController extends HttpServlet {

    protected void service(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String userId = request.getParameter("userId");
        String password = request.getParameter("password");

        if (userId == null || userId.isEmpty() || password == null || password.isEmpty()) {
            request.setAttribute("loginError", "아이디와 비밀번호를 모두 입력하세요.");
            request.getRequestDispatcher("logintest.jsp").forward(request, response);
            return;
        }

        UserDAO userDAO = new UserDAO();

        if (userDAO.authenticate(userId, password)) {
            request.setAttribute("message", "로그인 성공!");
            request.getRequestDispatcher("/WEB-INF/views/result.jsp").forward(request, response);
        } else {
            if (!userDAO.exists(userId)) {
                request.setAttribute("loginError", "존재하지 않는 아이디입니다.");
            } else {
                request.setAttribute("loginError", "비밀번호가 잘못되었습니다.");
            }
            request.getRequestDispatcher("logintest.jsp").forward(request, response);
        }
    }
}

```

### Controller
- name: MemberContoller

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