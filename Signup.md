# 회원가입 구현

## 1. 회원가입 링크 추가 (templates\common\login.html)

```
(... 생략 ...)
<div class="container my-3">
<!-- ------------------------------- [edit] -------------------------------- -->
    <div class="row">
        <div class="col-4">
            <h4>로그인</h4>
        </div>
        <div class="col-8 text-right">
            <span>또는 <a href="{% url 'common:signup' %}">계정을 만드세요.</a></span>
        </div>
    </div>
<!-- ----------------------------------------------------------------------- -->
    <form method="post" class="post-form" action="{% url 'common:login' %}">
(... 생략 ...)
```
위 코드를 추가하여 로그인 화면 위에 회원가입 링크를 추가해준다.

## 2. 회원가입 URL 매핑 추가

```
(... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
from . import views
# ---------------------------------------------------------------------------- #
(... 생략 ...)

urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('signup/', views.signup, name='signup'),
# ---------------------------------------------------------------------------- #
]
```

3. 회원가입에 사용할 폼 생성

```
# ---------------------------------- [edit] ---------------------------------- #
from django import forms
from django.contrib.auth.forms import UserCreationForm
from django.contrib.auth.models import User


class UserForm(UserCreationForm):
    email = forms.EmailField(label="이메일")

    class Meta:
        model = User
        fields = ("username", "email")
# ---------------------------------------------------------------------------- #
```
UserForm은 django.contrib.auth.forms 패키지의 UserCreationForm 클래스를 상속하고 email 속성을 추가한다.

UsetCreationForm은 다음 속성을 가진다.

| 속성명 | 설명 |
| --- | --- |
| username | 사용자이름 |
| password1 | 비밀번호1 |
| password2 | 비밀번호2(비밀번호1을 제대로 입력했는지 대조하기 위한 값) |

## 4. 회원가입을 위한 signup 함수 정의하기 (common\views.py)

```
from django.contrib.auth import authenticate, login
from django.shortcuts import render, redirect
from common.forms import UserForm


def signup(request):
    """
    계정생성
    """
    if request.method == "POST":
        form = UserForm(request.POST)
        if form.is_valid():
            form.save()
            username = form.cleaned_data.get('username')
            raw_password = form.cleaned_data.get('password1')
            user = authenticate(username=username, password=raw_password)
            login(request, user)
            return redirect('index')
    else:
        form = UserForm()
    return render(request, 'common/signup.html', {'form': form})
# ---------------------------------------------------------------------------- #
```
signup 함수는 POST 요청인 경우 화면에서 입력한 데이터로 새로운 사용자를 생성하고, GET 요청인 경우 common/signup.html 화면을 반환한다. POST 요청에서 form.cleaned_data.get 함수는 회원가입 화면에서 입력한 값을 얻기 위해 사용하는 함수이다.

is_valid 함수는 회원가입 화면의 필드값 3개가 모두 입력되었는지, 비밀번호1과 비밀번호2가 같은지, 비밀번호의 값이 비밀번호 생성 규칙에 맞는지 등을 검사한다.

"authenticate"과 "login"는 회원가입 완료 후 자동으로 로그인해주는 함수이다.

5. 회원가입 템플릿 생성 (templates\common\signup.html)

```
<!-- ------------------------------- [edit] -------------------------------- -->
{% extends "base.html" %}
{% block content %}
<div class="container my-3">
    <div class="row my-3">
        <div class="col-4">
            <h4>계정생성</h4>
        </div>
        <div class="col-8 text-right">
            <span>또는 <a href="{% url 'common:login' %}">로그인 하세요.</a></span>
        </div>
    </div>
    <form method="post" class="post-form">
        {% csrf_token %}
        {% include "form_errors.html" %}
        <div class="form-group">
            <label for="username">사용자 이름</label>
            <input type="text" class="form-control" name="username" id="username"
                   value="{{ form.username.value|default_if_none:'' }}">
        </div>
        <div class="form-group">
            <label for="password1">비밀번호</label>
            <input type="password" class="form-control" name="password1" id="password1"
                   value="{{ form.password1.value|default_if_none:'' }}">
        </div>
        <div class="form-group">
            <label for="password2">비밀번호 확인</label>
            <input type="password" class="form-control" name="password2" id="password2"
                   value="{{ form.password2.value|default_if_none:'' }}">
        </div>
        <div class="form-group">
            <label for="email">이메일</label>
            <input type="text" class="form-control" name="email" id="email"
                   value="{{ form.email.value|default_if_none:'' }}">
        </div>
        <button type="submit" class="btn btn-primary">생성하기</button>
    </form>
</div>
{% endblock %}
<!-- ----------------------------------------------------------------------- -->
```
맨 위에 로그인 페이지로 이동할 수 있는 링크를 추가하고, 오류 표시를 위해 form_errors.html 파일을 include로 포함했다.
