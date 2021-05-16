# navbar 추가
## 1. 로고, 로그인 링크 추가 (templates\base.html)
&nbsp;
내비게이션바는 모든 페이지에서 보여야 하므로 base.html 파일에 추가해야한다.
```
{% load static %}
<!doctype html>
<html lang="ko">
<head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <!-- Bootstrap CSS -->
    <link rel="stylesheet" type="text/css" href="{% static 'bootstrap.css' %}">
    <!-- pybo CSS -->
    <link rel="stylesheet" type="text/css" href="{% static 'pybo/style.css' %}">
    <title>Hello, pybo!</title>
</head>
<body>
<!-- ------------------------------- [edit] -------------------------------- -->
<!-- 네비게이션바 -->
<nav class="navbar navbar-expand-lg navbar-light bg-light border-bottom">
    <a class="navbar-brand" href="{% url 'pybo:index' %}">Pybo</a>
    <button class="navbar-toggler ml-auto" type="button" data-toggle="collapse" data-target="#navbarNav"
        aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse flex-grow-0" id="navbarNav">
        <ul class="navbar-nav">
            <li class="nav-item ">
                <a class="nav-link" href="#">로그인</a>
            </li>
        </ul>
    </div>
</nav>
<!-- ----------------------------------------------------------------------- -->
<!-- 기본 템플릿 안에 삽입될 내용 Start -->
{% block content %}
{% endblock %}
<!-- 기본 템플릿 안에 삽입될 내용 End -->
</body>
</html>
```
'navbar-brand' 클래스를 사용하여 'pybo'로고를 만들었고 위치는 가장 왼쪽에 배치시켰다. href 속성에는 index url을 지정해주어 메인 페이지로 이동해주게 하였따. 로고 오른쪽에는 이후에 만들 '로그인'링크를 추가했다.
&nbsp;

![navbar](https://wikidocs.net/images/page/71108/3-01_1.png)

&nbsp;

내비게이션바에는 다음과 같이 웹 브라우저의 너비를 줄였을때 로그인 글씨가 사라지고 우상단에 줄이 세 개가 그어져있는 메뉴 버튼이 나타나는 것과 같은 기능이 있다.
&nbsp;

![navbar2](https://wikidocs.net/images/page/71108/3-01_2.png)

&nbsp;
이렇게 부트스트랩은 작은 기기를 고려한 '반응형 웹'까지 적용되어 있다. 그리고 이 메뉴 버튼은 부트스트랩 자바스크립트 파일과 제이쿼리 파일을 사용해야 기능을 정상적으로 작동 시킬 수 있다. 지금은 base.html에 자바스크립트 파일이 없기 때문에 메뉴 버튼을 클릭해도 아무런 변화가 없을 것이다.
&nbsp;
## 2. 부트스트랩 자바스크립트 파일 추가
&nbsp;
이전에 부트스트랩 압축 파일 "bootstrap-4.5.3-dist.zip"에 "bootstrap.min.js"파일이 있을 것이다. 이 파일을 "mysite\static\bootstrap.min.js"에 위치시킨다.
&nbsp;
## 3. jQuery
&nbsp;
부트스트랩 자바스크립트 파일은 제이쿼리를 기반으로 만들어졌기 때문에 제이쿼리 파일도 static 디렉토리에 추가해주어야한다.
&nbsp;
[jquery](https://jquery.com/download)
&nbsp;
위 jquery 다운로드 페이지에서 'Download the compressed, production jQuery 3.4.1' 링크를 마우스 오른쪽 버튼으로 누른 다음 '다른 이름으로 링크 저장'을 하면 'jquery-3.4.1.min.js' 파일이 다운로드된다.
&nbsp;
다운로드받은 파일은 부트스트랩 자바스크립트 파일과 같은 static 디렉토리에 위치시킨다.
&nbsp;
부트스트랩 자바스크립트 파일과 제이쿼리 파일이 제대로 추가가 되었다면 다음과 같이 파일이 위치해있어야 한다.
&nbsp;

![filetree](https://wikidocs.net/images/page/71108/3-01_5.png)

&nbsp;
## 4. base.html 수정 (templates\base.html)
&nbsp;
파일이 준비되었으니 이제 base.html에 이 파일들을 사용할 수 있도록 추가해주어야 한다.
```
(... 생략 ...)
<!-- 기본 템플릿 안에 삽입될 내용 Start -->
{% block content %}
{% endblock %}
<!-- 기본 템플릿 안에 삽입될 내용 End -->
<!-- ------------------------------- [edit] -------------------------------- -->
<!-- jQuery JS -->
<script src="{% static 'jquery-3.4.1.min.js' %}"></script>
<!-- Bootstrap JS -->
<script src="{% static 'bootstrap.min.js' %}"></script>
<!-- ----------------------------------------------------------------------- -->
</body>
</html>
```
&nbsp;
# include
위에서는 base.html에 내비게이션바를 추가했지만 내비게이션바를 따로 html 파일을 생성하여 base.html에 추가할 수 있는 방법이 있다. 그것이 include 기능이다.
## 1. navbar.html 작성 (templates\navbar.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
<!-- 네비게이션바 -->
<nav class="navbar navbar-expand-lg navbar-light bg-light border-bottom">
    <a class="navbar-brand" href="{% url 'pybo:index' %}">Pybo</a>
    <button class="navbar-toggler ml-auto" type="button" data-toggle="collapse" data-target="#navbarNav"
        aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
        <span class="navbar-toggler-icon"></span>
    </button>
    <div class="collapse navbar-collapse flex-grow-0" id="navbarNav">
        <ul class="navbar-nav">
            <li class="nav-item ">
                <a class="nav-link" href="#">로그인</a>
            </li>
        </ul>
    </div>
</nav>
<!-- ----------------------------------------------------------------------- -->
```
base.html에 작성했던 내용을 빼와서 분리했다고 생각하면 된다.
&nbsp;
## 2. include 적용
&nbsp;
```
{% load static %}
<!doctype html>
<html lang="ko">
<head>
    <!-- Required meta tags -->
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1, shrink-to-fit=no">
    <!-- Bootstrap CSS -->
    <link rel="stylesheet" type="text/css" href="{% static 'bootstrap.min.css' %}">
    <!-- pybo CSS -->
    <link rel="stylesheet" type="text/css" href="{% static 'style.css' %}">
    <title>Hello, pybo!</title>
</head>
<body>
<!-- ------------------------------- [edit] -------------------------------- -->
{% include "navbar.html" %}
<!-- ----------------------------------------------------------------------- -->
<!-- 기본 템플릿 안에 삽입될 내용 Start -->
{% block content %}
{% endblock %}
<!-- 기본 템플릿 안에 삽입될 내용 End -->
<!-- jQuery JS -->
<script src="{% static 'jquery-3.4.1.min.js' %}"></script>
<!-- Bootstrap JS -->
<script src="{% static 'bootstrap.min.js' %}"></script>
</body>
</html>
```
작성해놓았던 내비게이션바 내용을 "{% include "navbar.html" %}"으로 대체시킨다. 즉, include 기능을 사용하여 navbar.html을 가져오는 것이다.
&nbsp;
include 기능은 템플릿의 특정 영역을 중복, 반복해서 사용할 경우에 유용하다. 또한 따로 파일로 관리해서 유지, 보수하는데 유리하다.