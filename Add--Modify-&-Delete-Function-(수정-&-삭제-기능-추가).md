# 모델 수정

## 1. Question, Answer 모델에 modify_date 필드 추가 (pybo/models.py)

```
(... 생략 ...)

class Question(models.Model):
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    modify_date = models.DateTimeField(null=True, blank=True)
# ---------------------------------------------------------------------------- #
    (... 생략 ...)

class Answer(models.Model):
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    modify_date = models.DateTimeField(null=True, blank=True)
# ---------------------------------------------------------------------------- #

```
1. null = True는 데이터베이스에서 modify_date갈럼에 null을 허용한다는 의미
2. blank = True는 form.is_valid()를 통한 입력 폼 데이터 검사 시 값이 없어도 된다는 의미
즉, 위 두 파라미터 값 설정의 의미는 간단히 말해 해당 값을 비워도 된다는 말이다.

## 2. makemigrations, migrate 명령 수행

```
(mysite) c:\projects\mysite>python manage.py makemigrations
Migrations for 'pybo':
  pybo\migrations\0004_auto_20200331_0945.py
    - Add field modify_date to answer
    - Add field modify_date to question

(mysite) c:\projects\mysite>python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, pybo, sessions
Running migrations:
  Applying pybo.0004_auto_20200331_0945(... 생략 ...) OK

(mysite) c:\projects\mysite>  
```

# 질문 수정 기능 추가

## 1. 질문 수정 버튼 추가 (pybo/question_detail.html)

```
(... 생략 ...)
<div class="card my-3">
    <div class="card-body">
        <div class="card-text" style="white-space: pre-line;">{{ question.content }}</div>
        <div class="d-flex justify-content-end">
            <div class="badge badge-light p-2 text-left">
                <div class="mb-2">{{ question.author.username }}</div>
                <div>{{ question.create_date }}</div>
            </div>
        </div>
<!-- ------------------------------- [edit] -------------------------------- -->
        {% if request.user == question.author %}
        <div class="my-3">
            <a href="{% url 'pybo:question_modify' question.id  %}" 
               class="btn btn-sm btn-outline-secondary">수정</a>
        </div>
        {% endif %}
<!-- ----------------------------------------------------------------------- -->
    </div>
</div>
(... 생략 ...)
```
로그인한 사용자와 글쓴이가 같은 경우에만 수정이 가능해야하므로 "{% if request.user == question.author %}"를 추가했다.

## 2. URL 매핑 추가 (pybo/urls.py)

```
urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('question/modify/<int:question_id>/', views.question_modify, name='question_modify'),
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
]
```

## 3. question_modify 함수 추가 (pybo/views.py)

```
# ---------------------------------- [edit] ---------------------------------- #
from django.contrib import messages
# ---------------------------------------------------------------------------- #
(... 생략 ...)

# ---------------------------------- [edit] ---------------------------------- #
@login_required(login_url='common:login')
def question_modify(request, question_id):
    """
    pybo 질문수정
    """
    question = get_object_or_404(Question, pk=question_id)
    if request.user != question.author:
        messages.error(request, '수정권한이 없습니다')
        return redirect('pybo:detail', question_id=question.id)

    if request.method == "POST":
        form = QuestionForm(request.POST, instance=question)
        if form.is_valid():
            question = form.save(commit=False)
            question.author = request.user
            question.modify_date = timezone.now()  # 수정일시를 현재일시로 저장
            question.save()
            return redirect('pybo:detail', question_id=question.id)
    else:
        form = QuestionForm(instance=question)
    context = {'form': form}
    return render(request, 'pybo/question_form.html', context)
# ---------------------------------------------------------------------------- #
```
1. "if request.user != question.author:"와 같은 조건문을 작성하여 로그인한 사용자와 수정하려는 글쓴이가 다르면 오류가 발생하도록 하였다.
2. 수정 버튼을 누르면 GET 방식으로 호출되어 질문 수정 화면이 나타난다.
3. 질문 수정 화면에서 '저장하기'를 누르면 POST 방식으로 호출되어 데이터 수정이 이뤄진다.
4. GET 요청으로 질문 수정 화면이 나타날 때 기존에 저장되어 있던 제목, 내용이 반영된 상태에서 시작할 수 있도록 "form = QuestionForm(instance=question)"과 같이 폼을 생성하였다. POST 요청으로 수정 내용을 반영하는 경우에는 "form = QuestionForm(request.POST, instance=question)"과 같이 폼을 생성한다.

## 4. 상세화면에 오류 표시 기능 추가(templates\pybo\question_detail.html)

```
{% extends 'pybo/base.html' %}
{% block content %}
<div class="container my-3">
<!-- ------------------------------- [edit] -------------------------------- -->
    <!-- 사용자오류 표시 -->
    {% if messages %}
    <div class="alert alert-danger my-3" role="alert">
    {% for message in messages %}
        <strong>{{ message.tags }}</strong>
        <ul><li>{{ message.message }}</li></ul>
    {% endfor %}
    </div>
    {% endif %}
<!-- ----------------------------------------------------------------------- -->
    <h2 class="border-bottom py-2">{{ question.subject }}</h2>
    (... 생략 ...)
(... 생략 ...)
```
비정상적인 방법으로 질문을 수정하거나 성세화면에서 모든 로그인 사용자에게 오류를 보여주어야한다.

# 질문 삭제 기능 추가

## 1. 질문 삭제 버튼 추가 (templates\pybo\question_detail.html)

```
(... 생략 ...)
{% if request.user == question.author %}
<div class="my-3">
    <a href="{% url 'pybo:question_modify' question.id  %}"
       class="btn btn-sm btn-outline-secondary">수정</a>
<!-- ------------------------------- [edit] -------------------------------- -->
    <a href="#" class="delete btn btn-sm btn-outline-secondary"
       data-uri="{% url 'pybo:question_delete' question.id  %}">삭제</a>
<!-- ----------------------------------------------------------------------- -->
</div>
{% endif %}
(... 생략 ...)
```
1. '삭제' 버튼은 '수정' 버튼과는 달리 href 속성값을 '#'로 설정했다.
2. 삭제를 실행할 URL을 얻기 위해 data_uri 속성을 추가
3. '삭제' 버튼이 눌리는 이벤트를 확인할 수 있도록 class 속성에 'delete' 항목을 추가하였다.

## 2. 질문 삭제 버튼에 jQuery 사용 (templates\pybo\question_detail.html)

```
<script type='text/javascript'>
$(document).ready(function(){
    $(".delete").on('click', function() {
        if(confirm("정말로 삭제하시겠습니까?")) {
            location.href = $(this).data('uri');
        }
    });
});
</script>
```
'삭제' 버튼을 누를 때 '정말로 삭제하시겠습니까?'와 같은 확인 창을 보여주어야 한다. 이를 구현하기위해 위와 같이 제이쿼리 코드를 적용해야한다.

## 3. jQuery 실행을 위해 pybo/base.html 파일 수정 (mysite\templates\base.html)

```
(... 생략 ...)
<!-- jQuery JS -->
<script src="{% static 'jquery-3.4.1.min.js' %}"></script>
<!-- Bootstrap JS -->
<script src="{% static 'bootstrap.min.js' %}"></script>
<!-- ------------------------------- [edit] -------------------------------- -->
<!-- 자바스크립트 Start -->
{% block script %}
{% endblock %}
<!-- 자바스크립트 End -->
<!-- ----------------------------------------------------------------------- -->
</body>
</html>
```
"{% block script %}{% endblock %}"를 추가하여 base.html 파일을 상속받는 템플릿이 이 블록을 구현하여 제이쿼리를 사용한 코드를 작성할 수 있다.

## 5. 질문 삭제 URL 매핑 추가 (pybo/urls.py)

```
urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('question/delete/<int:question_id>/', views.question_delete, name='question_delete'),
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
]
```

## 6. 질문 삭제 함수 추가 (pybo/views.py)

```
(... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
@login_required(login_url='common:login')
def question_delete(request, question_id):
    """
    pybo 질문삭제
    """
    question = get_object_or_404(Question, pk=question_id)
    if request.user != question.author:
        messages.error(request, '삭제권한이 없습니다')
        return redirect('pybo:detail', question_id=question.id)
    question.delete()
    return redirect('pybo:index')
# ---------------------------------------------------------------------------- #
```
@login_required 애너테이션을 적용하여 로그인한 사용자와 글쓴이가 동일한 경우에만 삭제할 수 있도록 한다.

# 답변 수정 & 삭제 기능 추가

## 1. 답변 수정 버튼 추가 (templates\pybo\question_detail.html)

```
(... 생략 ...)
{% for answer in question.answer_set.all %}
<div class="card my-3">
    <div class="card-body">
        (... 생략 ...)
<!-- ------------------------------- [edit] -------------------------------- -->
        {% if request.user == answer.author %}
        <div class="my-3">
            <a href="{% url 'pybo:answer_modify' answer.id  %}" 
               class="btn btn-sm btn-outline-secondary">수정</a>
        </div>
        {% endif %}
<!-- ----------------------------------------------------------------------- -->
    </div>
</div>
{% endfor %}
(... 생략 ...)
```

## 2. 답변 수정 URL 매핑 추가 (pybo/urls.py)

```
urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('answer/modify/<int:answer_id>/', views.answer_modify, name='answer_modify'),
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
]
```

## 3. 답변 수정 함수 추가 (pybo/views.py)

```
(... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
from .models import Question, Answer
# ---------------------------------------------------------------------------- #
(... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
@login_required(login_url='common:login')
def answer_modify(request, answer_id):
    """
    pybo 답변수정
    """
    answer = get_object_or_404(Answer, pk=answer_id)
    if request.user != answer.author:
        messages.error(request, '수정권한이 없습니다')
        return redirect('pybo:detail', question_id=answer.question.id)

    if request.method == "POST":
        form = AnswerForm(request.POST, instance=answer)
        if form.is_valid():
            answer = form.save(commit=False)
            answer.author = request.user
            answer.modify_date = timezone.now()
            answer.save()
            return redirect('pybo:detail', question_id=answer.question.id)
    else:
        form = AnswerForm(instance=answer)
    context = {'answer': answer, 'form': form}
    return render(request, 'pybo/answer_form.html', context)
# ---------------------------------------------------------------------------- #
```

## 4. 답변 수정 폼 작성 (templates\pybo\answer_form.html)

```
<!-- ------------------------------- [edit] -------------------------------- -->
{% extends 'base.html' %}

{% block content %}
<div class="container my-3">
    <form method="post" class="post-form">
        {% csrf_token %}
        {% include "form_errors.html" %}
        <div class="form-group">
            <label for="content">답변내용</label>
            <textarea class="form-control" name="content" id="content" 
                      rows="10">{{ form.content.value|default_if_none:'' }}</textarea>
        </div>
        <button type="submit" class="btn btn-primary">저장하기</button>
    </form>
</div>
{% endblock %}
<!-- ----------------------------------------------------------------------- -->
```

## 5. 답변 삭제 버튼 추가 (templates\pybo\question_detail.html)

```
(... 생략 ...)
{% for answer in question.answer_set.all %}
<div class="card my-3">
    <div class="card-body">
        (... 생략 ...)
        {% if request.user == answer.author %}
        <div class="my-3">
            <a href="{% url 'pybo:answer_modify' answer.id  %}" 
               class="btn btn-sm btn-outline-secondary">수정</a>
<!-- ------------------------------- [edit] -------------------------------- -->
            <a href="#" class="delete btn btn-sm btn-outline-secondary " 
               data-uri="{% url 'pybo:answer_delete' answer.id  %}">삭제</a>
<!-- ----------------------------------------------------------------------- -->
        </div>
        {% endif %}
    </div>
</div>
{% endfor %}
(... 생략 ...)
```

## 6. 답변 삭제 URL 매핑 추가 (pybo/urls.py)

```
urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('answer/delete/<int:answer_id>/', views.answer_delete, name='answer_delete'),
# ---------------------------------------------------------------------------- #
    (... 생략 ...)
]
```

## 7. 답변 삭제 함수 추가 (pybo/views.py)

```
(... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
@login_required(login_url='common:login')
def answer_delete(request, answer_id):
    """
    pybo 답변삭제
    """
    answer = get_object_or_404(Answer, pk=answer_id)
    if request.user != answer.author:
        messages.error(request, '삭제권한이 없습니다')
    else:
        answer.delete()
    return redirect('pybo:detail', question_id=answer.question.id)
# ---------------------------------------------------------------------------- #
```

# 수정일시 표시

## 1. 작성일시 왼쪽에 수정일시 추가 (templates/pybo/question_detail.html)

```
(... 생략 ...)
<div class="card-body">
    <div class="card-text" style="white-space: pre-line;">{{ question.content }}</div>
    <div class="d-flex justify-content-end">
<!-- ------------------------------- [edit] -------------------------------- -->
        {% if question.modify_date %}
        <div class="badge badge-light p-2 text-left mx-3">
            <div class="mb-2">modified at</div>
            <div>{{ question.modify_date }}</div>
        </div>
        {% endif %}
<!-- ----------------------------------------------------------------------- -->
        <div class="badge badge-light p-2 text-left">
            <div class="mb-2">{{ question.author.username }}</div>
            <div>{{ question.create_date }}</div>
        </div>
    </div>
    (... 생략 ...)
</div>
(... 생략 ...)
{% for answer in question.answer_set.all %}
<div class="card my-3">
    <div class="card-body">
        <div class="card-text" style="white-space: pre-line;">{{ answer.content }}</div>
        <div class="d-flex justify-content-end">
<!-- ------------------------------- [edit] -------------------------------- -->
            {% if answer.modify_date %}
            <div class="badge badge-light p-2 text-left mx-3">
                <div class="mb-2">modified at</div>
                <div>{{ answer.modify_date }}</div>
            </div>
            {% endif %}
<!-- ----------------------------------------------------------------------- -->
            <div class="badge badge-light p-2 text-left">
                <div class="mb-2">{{ answer.author.username }}</div>
                <div>{{ answer.create_date }}</div>
            </div>
        </div>
        (... 생략 ...)
    </div>
</div>
{% endfor %}
(... 생략 ...)
```

