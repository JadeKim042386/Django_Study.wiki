&nbsp;
CSS 파일을 적용하려면 static directory 안에 있어야 한다. 왜냐하면 장고에서 CSS 파일을 정적(static) 파일로 분류하기 때문이다. 이외에도 이미지(.png, .jpg), 자바스크립트(.js) 등이 정적 파일로 분류된다.
&nbsp;
### 1. static directory 경로 추가 (pybo/settings.py)
&nbsp;
```
(... 생략 ...)
STATIC_URL = '/static/'
# ---------------------------------- [edit] ---------------------------------- #
STATICFILES_DIRS = [
    BASE_DIR / 'static',
]
# ---------------------------------------------------------------------------- #
```
&nbsp;
### 2. static directory 생성 후 css 작성 (C:/projects/mysite/static/style.css)
&nbsp;
static directory를 생성할 때는 프로젝트의 루트 디렉토리 (C:/projects/mysite)에 위치시킨다. 물론 해당 앱의 하위에 디렉토리를 생성해도 된다. 하지만 템플릿 디렉토리를 구성할 때처럼 하나의 사이트에 여러 앱이 있을 경우 하나의 static 디렉토리에 모아서 관리하는 것이 좋다.
```
/* ---------------------------------- [edit] --------------------------------- */
textarea {
    width:100%;
}

input[type=submit] {
    margin-top:10px;
}
/* --------------------------------------------------------------------------- */
```
textarea는 폭을 100%로 설정해주었고 답변등록 버튼 위에 margin을 10px 주었다.
&nbsp;
### 3. question_detail.html에 css 파일 적용 (pybo/question_detail.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% load static %}
<link rel="stylesheet" type="text/css" href="{% static 'style.css' %}">
<!-- ----------------------------------------------------------------------- -->
<h1>{{ question.subject }}</h1>
(... 생략 ...)
```
정적 파일을 사용하기위해서는 해당 템플릿 파일의 맨 위에 "{% load static %}"를 삽입해야한다. 그리고 link 엘리먼트 href 속성에 "{% static 'style.css' %}"를 작성해주어야 한다.
이는 static 디렉토리의 style.css 파일을 연결한다는 의미이다.
