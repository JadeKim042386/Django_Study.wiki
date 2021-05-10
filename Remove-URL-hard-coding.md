&nbsp;
# what is URL hard coding?
&nbsp;
```
<li><a href="/pybo/{{ question.id }}/">{{ question.subject }}</a></li>
```
위와 같은 href값에서 "/pybo/{{ question.id }}/"를 살펴보자.  
현재 구현된 코드에서는 "/pybo/2/"나 "/pybo/3/"과 같이 URL을 잘 집어넣으면 문제가 없다. 하지만 나중에 "/pybo/2/question/", "/pybo/question/2/"와 같이 URL이 수정된다면 해당 href값과 맞지 않기때문에 템플릿에 사용된 모든 값들을 수정해야한다.  
이러한 문제와 특성을 가지고 있는 것이 hard coding이라고 이해하면 되겠다.
&nbsp;
# URL alias
&nbsp;
### urls.py에서 별칭 사용 (pybo/urls.py)
&nbsp;
위에서 설명한 hard coding 문제를 해결하기위해서 다음과 같이 URL에 별칭을 지정하여 사용한다.  
```
from django.urls import path

from . import views

urlpatterns = [
# ---------------------------------- [edit] ---------------------------------- #
    path('', views.index, name='index'),
    path('<int:question_id>/', views.detail, name='detail'),
# ---------------------------------------------------------------------------- #    
]
```
'/pybo/'는 'index'라는 별칭, '/pybo/<int:question_id>/'는 'detail'이라는 별칭을 지정해주었다.
&nbsp;
### Template에서 별칭 사용 (pybo/question_list.html)
&nbsp;
```
(... 생략 ...)
    {% for question in question_list %}
<!-- ------------------------------- [edit] -------------------------------- -->
        <li><a href="{% url 'detail' question.id %}">{{ question.subject }}</a></li>
<!-- ----------------------------------------------------------------------- -->
    {% endfor %}
(... 생략 ...)
```
"{% url 'detail' question.id %}"에서 question.id는 urls.py에 정의된 <int: question_id>를 의미한다.
&nbsp;
# URL namespace
&nbsp;
현재는 pybo라는 앱 하나만 사용하기 때문에 "{% url 'detail' question.id %}"라고 작성해놓으면 pybo라는 앱의 detail이라는 url이라고 쉽게 알 수 있다. 하지만 앱이 여러 개가 추가되고 다른 앱에도 detail이라는 이름의 url이 있다면 어느 앱의 것인지 알 수가 없어진다. 이런 문제를 해결하기 위해서 네임스페이스(namespace)라는 개념을 도입해야한다. 간단히 말해 'detail'이라는 url 별칭을 지정해주었으면 여기다가 'pybo'와 같은 앱 이름이 적힌 태그를 부착시켜주는 것이다.
&nbsp;
1. 네임스페이스 추가 (pybo/urls.py)
```
from django.urls import path

from . import views

# ---------------------------------- [edit] ---------------------------------- #
app_name = 'pybo'
# ---------------------------------------------------------------------------- #

urlpatterns = [
    path('', views.index, name='index'),
    path('<int:question_id>/', views.detail, name='detail'),
]
```
&nbsp;
2. app_name 추가 (pybo/question_list.html)
&nbsp;
```
(... 생략 ...)
    {% for question in question_list %}
<!-- ------------------------------- [edit] -------------------------------- -->
        <li><a href="{% url 'pybo:detail' question.id %}">{{ question.subject }}</a></li>
<!-- ----------------------------------------------------------------------- -->        
    {% endfor %}
(... 생략 ...)
```
detail에 pybo라는 네임스페이스를 붙여주었다.
&nbsp;
* URL 별칭은 댜음과 같이 view에도 사용된다.
```
redirect('pybo:detail', question_id=question.id)
```