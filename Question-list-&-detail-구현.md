&nbsp;
# Question list
&nbsp;
1. Index 함수 구현 (pybo/views.py)
&nbsp;
```
from django.shortcuts import render
from .models import Question

def index(request):
    """
    pybo 목록 출력
    """
    question_list = Question.objects.order_by('-create_date')
    context = {'question_list': question_list}

    return render(request, 'pybo/question_list.html', context)
```
* order_by : 정렬
* render : context에 있는 Question 모델 데이터 question_list를 템플릿 파일 'pybo/question_list.html'에 적용하여 html 코드로 변환
&nbsp;
2. Template directory 위치 등록 (pybo/settings.py)
&nbsp;
```
(... 생략 ...)
TEMPLATES = [
    {
        (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
        'DIRS': [BASE_DIR / 'templates'],
# ---------------------------------------------------------------------------- #
        (... 생략 ...)
    },
]
(... 생략 ...)
```
&nbsp;
3. Question List Template 작성 (templates/pybo/question_list.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% if question_list %}
    <ul>
    {% for question in question_list %}
        <li><a href="/pybo/{{ question.id }}/">{{ question.subject }}</a></li>
    {% endfor %}
    </ul>
{% else %}
    <p>질문이 없습니다.</p>
{% endif %}
<!-- ----------------------------------------------------------------------- -->
```
&nbsp;
4. Question List 출력 확인
&nbsp;
```
localhost:8000/pybo/
```
&nbsp;
# Question detail
&nbsp;
1. URL Mapping 추가 (pybo/urls.py)
&nbsp;
```
from django.urls import path

from . import views

urlpatterns = [
    path('', views.index),
# ---------------------------------- [edit] ---------------------------------- #
    path('<int:question_id>/', views.detail),
# ---------------------------------------------------------------------------- #
]
```
&nbsp;
2. detail 함수 추가 (pybo/views.py)
&nbsp;
```
def detail(request, question_id):
    """
    pybo 내용 출력
    """
    question = Question.objects.get(id=question_id)
    context = {'question': question}
    return render(request, 'pybo/question_detail.html', context)
```
&nbsp;
3. Question detail Template 작성 (templates/pybo/question_detail.html)
&nbsp;
```
<h1>{{ question.subject }}</h1>

<div>
    {{ question.content }}
</div>
```
&nbsp;
4. Question Detail 출력 확인
&nbsp;
```
localhost:8000/pybo/2/
```
&nbsp;
# 오류 화면 구현
&nbsp;
```
# ---------------------------------- [edit] ---------------------------------- #
from django.shortcuts import render, get_object_or_404
# ---------------------------------------------------------------------------- #

(... 생략 ...)

def detail(request, question_id):
    """
    pybo 내용 출력
    """
# ---------------------------------- [edit] ---------------------------------- #    
    question = get_object_or_404(Question, pk=question_id)
# ---------------------------------------------------------------------------- #    
    context = {'question': question}
    return render(request, 'pybo/question_detail.html', context)
```
get_object_or_404 함수는 존재하지 않는 페이지에 접속하면 오류 대신 404 페이지를 출력한다.