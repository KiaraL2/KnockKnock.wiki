# Backend
## 코드컨벤션
### DTO
- 필드: snake_small_case

### Controller
- name: MemberContoller

### Mapper
- MemberMapper : Customer, Seller 관련 QUERY

# Frontend
## HTML
### <Header>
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
            <span id="headerTitle">메뉴</span>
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