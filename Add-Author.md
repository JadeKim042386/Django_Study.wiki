# Question

## 1. Question 모델에 author 필드 추가 (pybo\models.py)

```
# ---------------------------------- [edit] ---------------------------------- #
from django.contrib.auth.models import User
# ---------------------------------------------------------------------------- #
(... 생략 ...)

class Question(models.Model):
# ---------------------------------- [edit] ---------------------------------- #
    author = models.ForeignKey(User, on_delete=models.CASCADE)
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
```
User 모델을 ForeignKey로 적용하여 선언했다. 'on_delete=models.CASCADE'는 계정이 삭제되면 계정과 연결된 Question 모델 데이터를 모두 삭제하라는 의미이다.

## 2. 모델 수정으로 인한 makemigrations 명령 실행

위에서 author를 추가하면서 모델을 수정했으므로 makemigrations과 migrate를 실행해야 한다. 그런데 makemigrations를 실행하면 다음과 같이 나타난다.

```
(mysite) c:\projects\mysite>python manage.py makemigrations
You are trying to add a non-nullable field 'author' to question without a default; we can't do that (the database needs something to populate existing rows).
Please select a fix:
 1) Provide a one-off default now (will be set on all existing rows with a null value for this column)
 2) Quit, and let me add a default in models.py
Select an option: 
```
위 메시지는 기존에 저장된 Question 모델 데이터에는 author 필드값으로 어떤 값을 저장해야 하는지 묻는 것이다.

1)는 author 필드를 null로 설정하는 방법, 2)는 기존 게시물에 추가될 author 필드의 값에 강제로 임의 계정 정보를 추가하는 방법이다.

지금은 두 번째 방법을 사용할 것이므로 '1'을 입력한다. 만약 첫 번째 방법을 사용하려면 모델 수정시 'null=True'를 추가해주어야 한다. (author = models.ForeignKey(User, on_delete=models.CASCADE, null=True))

```
Select an option: 1
Please enter the default value now, as valid Python
The datetime and django.utils.timezone modules are available, so you can do e.g. timezone.now
Type 'exit' to exit this prompt
>>>     
```

## 3. migrate 명령 실행

```
(mysite) c:\projects\mysite>python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, pybo, sessions
Running migrations:
  Applying pybo.0002_question_author... OK
```

# Answer

## 1. Answer 모델에 author 필드 추가 (pybo/models.py)

```
(... 생략 ...)

class Answer(models.Model):
# ---------------------------------- [edit] ---------------------------------- #
    author = models.ForeignKey(User, on_delete=models.CASCADE)
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
```

이후에 makemigrations와 migrate를 실행한다.

#autor 필드 적용

## 1. 답변 등록 함수 수정

```
def answer_create(request, question_id):
    (... 생략 ...)
        if form.is_valid():
            answer = form.save(commit=False)
# ---------------------------------- [edit] ---------------------------------- #
            answer.author = request.user  # 추가한 속성 author 적용
# ---------------------------------------------------------------------------- #
            (... 생략 ...)
    (... 생략 ...)
```
request.user는 현재 로그인한 계정을 말하는 것이므로 현재 답변의 글쓴이로 현재 로그인한 계정을 지정한 것이다.

## 2. 질문 등록 함수 수정

```
def question_create(request):
    (... 생략 ...)
        if form.is_valid():
            question = form.save(commit=False)
# ---------------------------------- [edit] ---------------------------------- #
            question.author = request.user  # 추가한 속성 author 적용
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
```
이전에 answer_create를 수정한 것처럼 수정해준다.

# @login_required annotation

## 1. @login_required annotation 적용 (pybo\views.py)

```
# ---------------------------------- [edit] ---------------------------------- #
from django.contrib.auth.decorators import login_required
# ---------------------------------------------------------------------------- #
(... 생략 ...)

# ---------------------------------- [edit] ---------------------------------- #
@login_required(login_url='common:login')
# ---------------------------------------------------------------------------- #
def answer_create(request, question_id):
    (... 생략 ...)

# ---------------------------------- [edit] ---------------------------------- #
@login_required(login_url='common:login')
# ---------------------------------------------------------------------------- #
def question_create(request):
    (... 생략 ...)
```
@login_required annotation이 로그인이 되었는지 검사하여 로그인 화면으로 이동할지 작성 화면으로 이동할지 결정한다. login_url은 이동해야 할 로그인 화면의 URL을 의미한다.

하지만 다음과 같이 next 파라미터 지정을 하지 않았기 때문에 이동하지 않을 것이다.

![next](https://wikidocs.net/images/page/71306/3-07_2.png)

## 2. next 파라미터 추가 (templates\common\login.html)

로그인 후 next 파라미터에 있는 URL로 페이지를 이동하려면 로그인 템플릿에 다음과 같이 hidden 항목 next를 추가해야 한다.
```
(... 생략 ...)
<form method="post" class="post-form" action="{% url 'common:login' %}">
    {% csrf_token %}
<!-- ------------------------------- [edit] -------------------------------- -->
    <input type="hidden" name="next" value="{{ next }}">  <!-- 로그인 성공후 이동되는 URL -->
<!-- ----------------------------------------------------------------------- -->
    {% include "form_errors.html" %}
(... 생략 ...)
```

## 3. textarea disabled (templates\pybo\question_detail.html)

로그아웃 상태에서 글 작성을 하지 못하게 textarea에 disabled 속성을 사용한다.

```
(... 생략 ...)
<div class="form-group">
<!-- ------------------------------- [edit] -------------------------------- -->
    <textarea {% if not user.is_authenticated %}disabled{% endif %}
              name="content" id="content" class="form-control" rows="10"></textarea>
<!-- ----------------------------------------------------------------------- -->
</div>
<input type="submit" value="답변등록" class="btn btn-primary">
(... 생략 ...)
```
