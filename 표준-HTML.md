&nbsp;
이전까지 작성한 템플릿 파일들은 표준 HTML 구조가 아니다. 어떤 OS나 웹 브라우저를 사용하더라도 웹 페이지가 동일하게 보이고 정상적으로 작동하게 하려면 반드시 웹 표준을 지키는 HTML 문서를 작성해야 한다.
&nbsp;
예를 들면 다음과 같은 구조로 작성해야 한다.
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

(... 생략 ...)

</body>
</html>
```
html, head, body 엘리먼트가 있어야 하며, CSS 파일은 head 엘리먼트 안에 있어야 한다. 그리고 head 엘리먼트 안에는 meta, title 엘리먼트 등이 포함되어야 한다.
&nbsp;
## 표준 HTML 구조로 변경
&nbsp;
모든 템플릿 파일을 변경하게되면 head 부분 같은 것들이 중복될 것이다. 그리고 CSS 파일이 추가가 된다면 하나 하나 찾아서 수정해야하는 불편함이 있다.  
그래서 장고는 템플릿 상속(extends) 기능을 제공한다. 말 그대로 연장시킨다는 것이다.
&nbsp;
### 1. 템플릿 파일의 기본 틀 작성 (templates/base.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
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
<!-- 기본 템플릿 안에 삽입될 내용 Start -->
{% block content %}
{% endblock %}
<!-- 기본 템플릿 안에 삽입될 내용 End -->
</body>
</html>
<!-- ----------------------------------------------------------------------- -->
```
현재 작성한 base.html 템플릿은 모든 템플릿에서 공통으로 입력할 내용을 작성한 것이라고 생각하면 된다.  
body엘리먼트에는 {% block content %}와 {% endblock %} 템플릿 태그를 작성하여 이후에 base.html을 상속한 파일과 연결시켜준다. {% block content %}와 {% endblock %} 템플릿 태그 사이에 상속한 파일의 내용이 들어간다고 생각하면 된다.
&nbsp;
### 2. question_list 수정 (templates/pybo/question_list.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% extends 'base.html' %}
{% block content %}
<!-- ----------------------------------------------------------------------- -->
<div class="container my-3">
    <table class="table">
        (... 생략 ...)
    </table>
</div>
<!-- ------------------------------- [edit] -------------------------------- -->
{% endblock %}
<!-- ----------------------------------------------------------------------- -->
```
{% extends 'base.html' %} 템플릿 태그를 사용하여 base.html을 상속받았다. 말 그대로 base.html을 연장시켜서 작성하겠다는 뜻이다.  
{% block content %}와 {% endblock %} 사이에는 question_list.html 파일에서만 사용할 내용을 작성했다. 그리고 base.html을 상속받았기 때문에 표준 HTML 구조를 갖추게 된다.  
간단하게 설명하면 공통적으로 사용하는 base.html부분과 해당 템플릿, 여기서는 question_list.html에서만 사용하는 부분이 있다고 해보자. 그리고 이후에 question_list.html을 사용하게되면 상속받은 base.html을 가져와서 HTML 구조를 완성시킨다.
&nbsp;
### 3. question_detail 수정 (templates/pybo/question_detail.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% extends 'base.html' %}
{% block content %}
<!-- ----------------------------------------------------------------------- -->
<div class="container my-3">
    <h2 class="border-bottom py-2">{{ question.subject }}</h2>
    (... 생략 ...)
    </form>
</div>
<!-- ------------------------------- [edit] -------------------------------- -->
{% endblock %}
<!-- ----------------------------------------------------------------------- -->
```
question_list를 수정했던 것처럼 question_detail도 똑같이 {% extends 'base.html' %}을 추가해주고 {% block content %}와 {% endblock %} 사이에 내용을 작성해준다.
&nbsp;
### 기존 CSS 파일 내용은 다 지워버리자
&nbsp;
base.html에서는 사용하겠다고 작성해놓긴했지만 현재는 부트스트랩을 사용하게 되었으니 style.css 파일 내용은 필요없다.