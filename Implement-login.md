로그인ㆍ로그아웃 기능은 다른 앱들에게도 사용할 수 있기 때문에 공통 기능이라고 할 수 있다. 따라서 common 앱을 따로 생성하여 구현할 것 이다.
&nbsp;
# 공통 기능 common 앱
&nbsp;
## 1. common 앱 생성

```
(mysite) c:\projects\mysite>django-admin startapp common
```
&nbsp;
## 2. common 앱 등록 (config\settings.py, config\urls.py)

```
(... 생략 ...)
INSTALLED_APPS = [
# ---------------------------------- [edit] ---------------------------------- #
    'common.apps.CommonConfig',
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
]
(... 생략 ...)
```
&nbsp;
settings.py에는 common앱을 추가하여 등록해준다.
&nbsp;
```
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('common/', include('common.urls')),
# ---------------------------------------------------------------------------- #
]
```
&nbsp;
urls.py에는 common앱의 url을 사용하기 위해 추가하였다. 즉, '/common/'으로 시작하는 url을 사용하기 위해 추가한 것이다.

&nbsp;
## 3. common/urls.py 생성하기

```
# ---------------------------------- [edit] ---------------------------------- #
app_name = 'common'

urlpatterns = [
]
# ---------------------------------------------------------------------------- #
```
&nbsp;
pybo앱의 urls.py에 common의 urls.py를 사용하겠다고 추가는 했지만 아직 정작 만들지 않았으니 어서 새로 만들자.

&nbsp;

# 로그인 구현
&nbsp;
## 1. 내비게이션바 수정하고 URL 매핑 추가 (templates\navbar.html)

내비게이션바 기능을 추가할때 로그인까지 작성을 해주었었다. 그러니 이제 그 로그인에 링크를 걸어주자.
&nbsp;
```
(... 생략 ...)
<!-- ------------------------------- [edit] -------------------------------- -->
<a class="nav-link" href="{% url 'common:login' %}">로그인</a>
<!-- ----------------------------------------------------------------------- -->
(... 생략 ...)
```
&nbsp;
아직 만들지 않았지만 'common:login'이라는 url을 추가해준다.
&nbsp;
이후에 urls.py에 'common:login' url 매핑을 추가해준다.
&nbsp;
```
# ---------------------------------- [edit] ---------------------------------- #
from django.urls import path
from django.contrib.auth import views as auth_views
# ---------------------------------------------------------------------------- #

app_name = 'common'

urlpatterns = [
# ---------------------------------- [edit] ---------------------------------- #
    path('login/', auth_views.LoginView.as_view(), name='login'),
# ---------------------------------------------------------------------------- #
]
```
&nbsp;
장고는 로그인 · 로그아웃을 쉽게 구현할 수 있도록 django.contrib.auth 앱을 제공한다. 그리고 이 앱은 settings.py에 자동으로 추가된다.
&nbsp;
위에서도 보면 django.contrib.auth 앱을 import하여 views의 LoginView 클래스를 사용하였다. 그러므로 views.py를 수정할 필요가 없다.

&nbsp;

## 2. 로그인 템플릿 추가 (common\urls.py)

로그인을 클릭했을 때 로그인 페이지로 이동하기 위해서 템플릿을 만들어주어야 한다. 그 전에 urls.py에 login.html url 매핑을 추가해준다.
&nbsp;
```
(... 생략 ...)
urlpatterns = [
# ---------------------------------- [edit] ---------------------------------- #
    path('login/', auth_views.LoginView.as_view(template_name='common/login.html'), name='login'),
# ---------------------------------------------------------------------------- #
]
```
&nbsp;
## 3. login.html 생성 (templates\common\login.html)

```
<!-- ------------------------------- [edit] -------------------------------- -->
{% extends "base.html" %}
{% block content %}
<div class="container my-3">
    <form method="post" class="post-form" action="{% url 'common:login' %}">
        {% csrf_token %}
        {% include "form_errors.html" %}
        <div class="form-group">
            <label for="username">사용자ID</label>
            <input type="text" class="form-control" name="username" id="username"
                   value="{{ form.username.value|default_if_none:'' }}">
        </div>
        <div class="form-group">
            <label for="password">비밀번호</label>
            <input type="password" class="form-control" name="password" id="password"
                   value="{{ form.password.value|default_if_none:'' }}">
        </div>
        <button type="submit" class="btn btn-primary">로그인</button>
    </form>
</div>
{% endblock %}
<!-- ----------------------------------------------------------------------- -->
```
&nbsp;
input 태그에서 username과 password를 입력받는다. username과 password는 모두 django.contrib.auth 앱에서 요구하는 필수 항목이다.

&nbsp;

## 4. form_errors.html 만들어 작성 (templates\form_errors.html)

```
<!-- ------------------------------- [edit] -------------------------------- -->
{% if form.errors %}
    {% for field in form %}
        {% for error in field.errors %}  <!-- 필드 오류를 출력한다. -->
            <div class="alert alert-danger">
                <strong>{{ field.label }}</strong>
                {{ error }}
            </div>
        {% endfor %}
    {% endfor %}
    {% for error in form.non_field_errors %}   <!-- 넌필드 오류를 출력한다. -->
        <div class="alert alert-danger">
            <strong>{{ error }}</strong>
        </div>
    {% endfor %}
{% endif %}
<!-- ----------------------------------------------------------------------- -->
```
&nbsp;
login.html에서 작성한 '{% include "form_errors.html" %}'의 form_errors.html를 생성하였다. form_errors.html 파일은 로그인 실패 시 로그인 실패한 원인을 알려주는데 다음과 같은 두 가지 오류가 있다.
&nbsp;
- 필드 오류(입력값이 누락되었거나 형식에 맞지 않음)
- 넌필드 오류(입력값과 관계없이 발생한 오류)

&nbsp;

## 5. 로그인 성공 시 이동할 페이지 등록 (config\settings.py)

로그인 성공 시 index 페이지로 이동할 수 있도록 settings.py 파일을 수정할 것이다.
&nbsp;
```
(... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
# 로그인 성공후 이동하는 URL
LOGIN_REDIRECT_URL = '/'
# ---------------------------------------------------------------------------- #
```
&nbsp;
## 6. urls.py에 index 페이지 url 매핑 추가 (config\urls.py)

```
(... 생략 ...)
from pybo import views


urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('', views.index, name='index'),  # '/' 에 해당되는 path
# ---------------------------------------------------------------------------- #
]
```
&nbsp;
# 로그아웃 구현
&nbsp;
## 1. 내비게이션바 수정 (templates\navbar.html)

로그인시 로그인 링크가 로그아웃 링크로 바뀌도록 수정한다.
&nbsp;
```
(... 생략 ...)
<li class="nav-item">
<!-- ------------------------------- [edit] -------------------------------- -->
    {% if user.is_authenticated %}
    <a class="nav-link" href="{% url 'common:logout' %}">{{ user.username }} (로그아웃)</a>
    {% else %}
<!-- ----------------------------------------------------------------------- -->    
    <a class="nav-link" href="{% url 'common:login' %}">로그인</a>
<!-- ------------------------------- [edit] -------------------------------- -->    
    {% endif %}
<!-- ----------------------------------------------------------------------- -->    
</li>
(... 생략 ...)
```
&nbsp;
"{% if user.is_authenticated %}"은 현재 로그인 상태를 판별하여 로그인 상태라면 로그아웃 링크를, 로그아웃 상태라면 로그인 링크를 보여 준다.

&nbsp;

## 2. 로그아웃 url 매핑 (common\urls.py)

```
(... 생략 ...)
urlpatterns = [
    path('login/', auth_views.LoginView.as_view(template_name='common/login.html'), name='login'),
# ---------------------------------- [edit] ---------------------------------- #
    path('logout/', auth_views.LogoutView.as_view(), name='logout'),
# ---------------------------------------------------------------------------- #
]
```
&nbsp;
## 3. 로그아웃 성공 시 이동할 페이지 등록 (config\settings.py)

이번에도 로그아웃 성공 시 index 페이지로 이동할 수 있도록 추가해준다.
&nbsp;
```
...
# 로그인/로그아웃 성공후 이동하는 URL
LOGIN_REDIRECT_URL = '/'
# ---------------------------------- [edit] ---------------------------------- #
LOGOUT_REDIRECT_URL = '/'
# ---------------------------------------------------------------------------- #
```
