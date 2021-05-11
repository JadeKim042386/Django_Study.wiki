# 답변 저장 및 표시
&nbsp;
1. 답변 등록 버튼 추가 (pybo/question_detail.html)
&nbsp;
```
<h1>{{ question.subject }}</h1>

<div>
    {{ question.content }}
</div>

<!-- ------------------------------- [edit] -------------------------------- -->
<form action="{% url 'pybo:answer_create' question.id %}" method="post">
{% csrf_token %}
<textarea name="content" id="content" rows="15"></textarea>
<input type="submit" value="답변등록">
</form>
<!-- ----------------------------------------------------------------------- -->
```
&nbsp;
[답변등록] 버튼을 누를 때 호출되는 URL은 action="{% url 'pybo:answer_create' question.id %}" 이다. pybo라는 앱에서 answer_create라는 이름의 path를 urls.py에서 찾아온다는 의미이다.  
그리고 form 엘리먼트 바로 아래에 있는 "{% csrf_token %}"는 form 엘리먼트를 통해 전송된 데이터(답변)가 실제로 웹 브라우저에서 작성된 데이터인지 판단하는 검사기 역할을 한다. 해킹처럼 올바르지 않은 방법으로 데이터가 전송되면 서버에서 발행한 csrf_token값과 해커가 보낸 csrf_token값이 일치하지 않으므로 오류를 발생시켜 보안을 유지할 수 있다.
&nbsp;
2. URL 매핑 등록 (pybo/urls.py)
&nbsp;
```
(... 생략 ...)
urlpatterns = [
    path('', views.index, name='index'),
    path('<int:question_id>/', views.detail, name='detail'),
# ---------------------------------- [edit] ---------------------------------- #
    path('answer/create/<int:question_id>/', views.answer_create, name='answer_create'),
# ---------------------------------------------------------------------------- #    
]
(... 생략 ...)
```
&nbsp;
'question_detail.html'에서 작성한 'answer_create'라는 이름의 url 매핑을 추가한다.
&nbsp;
3. answer_create 함수 추가 (pybo/views.py)
&nbsp;
url 매핑을 추가했다면 이제 "path('answer/create/<int:question_id>/', views.answer_create, name='answer_create')"에서 "views.answer_create"를 구현해주어야한다.
```
from django.shortcuts import render, get_object_or_404
from .models import Question
# ---------------------------------- [edit] ---------------------------------- #
from django.utils import timezone

(... 생략 ...)

def answer_create(request, question_id):
    """
    pybo 답변등록
    """
    question = get_object_or_404(Question, pk=question_id)
    question.answer_set.create(content=request.POST.get('content'), create_date=timezone.now())
# ---------------------------------------------------------------------------- #
```
answer_create 함수의 question_id 매개변수에는 URL 매핑 정보값이 넘어온다. 예를 들어 "/pybo/answer/create/2"가 요청되면 question_id에는 2가 넘어오게 된다.  
request 매개변수에는 "pybo/question_detail.html"에서 textarea에 입력된 데이터가 담겨온다. 이 값을 추출하기 위한 코드가 "request.POST.get('content')"이다. 여기서 'content'는 question_detail.html에서 작성한 "<textarea name="content" id="content" rows="15"></textarea>"의 'content'이다.
&nbsp;
4. redirect 함수 사용
&nbsp;
```
# ---------------------------------- [edit] ---------------------------------- #
from django.shortcuts import render, get_object_or_404, redirect
# ---------------------------------------------------------------------------- #
from .models import Question
from django.utils import timezone

(... 생략 ...)

def answer_create(request, question_id):
    """
    pybo 답변등록
    """
    question = get_object_or_404(Question, pk=question_id)
    question.answer_set.create(content=request.POST.get('content'), create_date=timezone.now())
# ---------------------------------- [edit] ---------------------------------- #    
    return redirect('pybo:detail', question_id=question.id)
# ---------------------------------------------------------------------------- #
```
redirect 함수는 함수에 전달된 값을 참고하여 페이지 이동을 수행한다. redirect 함수의 첫 번째 인수에는 이동할 페이지의 별칭, 두 번째 인수에는 해당 URL에 전달해야 하는 값을 입력한다.  
"redirect('pybo:detail', question_id=question.id)"는 'pybo:detail'의 페이지 이름에 question_id라는 값을 전달한다는 의미이다.
&nbsp;
5. 등록된 답변 표시 (pybo/question_detail.html)
&nbsp;
버튼을 생성하고 버튼을 누르면 answer이 create되고 redirect로 지정한 페이지로 이동되는 것까지 구현하였다. 하지만 답변등록 페이지에는 아직 생성된 답변이 표시가 되지 않는다. 그래서 이제 생성된 답변들을 표시해 줄 것이다.
```
<h1>{{ question.subject }}</h1>

<div>
    {{ question.content }}
</div>

<!-- ------------------------------- [edit] -------------------------------- -->
<h5>{{ question.answer_set.count }}개의 답변이 있습니다.</h5>
<div>
    <ul>
    {% for answer in question.answer_set.all %}
        <li>{{ answer.content }}</li>
    {% endfor %}
    </ul>
</div>
<!-- ----------------------------------------------------------------------- -->

<form action="{% url 'pybo:answer_create' question.id %}" method="post">
{% csrf_token %}
<textarea name="content" id="content" rows="15"></textarea>
<input type="submit" value="답변등록">
</form>
```
"question.answer_set.count"는 답변 개수를 의미하므로 현재 생성된 답변의 개수만큼 답변이 표시된다.