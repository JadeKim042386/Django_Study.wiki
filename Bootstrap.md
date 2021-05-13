# 부트스트랩(Bootstrap)
&nbsp;
부트스트랩은 개발자 혼자서도 화면을 괜찮은 수준으로 만들 수 있게 도와주는 도구이다.
&nbsp;
### 1. 부트스트랩 설치
&nbsp;
![install](https://wikidocs.net/images/page/70838/2-08_1.png)
&nbsp;
bootstrap.min.css 파일만 복사해서 "mysite/static" 디렉터리에 저장한다
&nbsp;
### 2. question_list에 부트스트랩 적용 (pybo/question_list.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% load static %}
<link rel="stylesheet" type="text/css" href="{% static 'bootstrap.min.css' %}">
<!-- ----------------------------------------------------------------------- -->
{% if question_list %}
(... 생략 ...)
```
static 파일을 사용하기위해서 "{% load static %}"를 추가하였다. 그리고 link 엘리먼트를 추가하여 href 속성을 static directory 내에 있는 'bootstrap.min.css'으로 지정해준다.
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% load static %}
<link rel="stylesheet" type="text/css" href="{% static 'bootstrap.min.css' %}">
<div class="container my-3">
    <table class="table">
        <thead>
        <tr class="thead-dark">
            <th>번호</th>
            <th>제목</th>
            <th>작성일시</th>
        </tr>
        </thead>
        <tbody>
        {% if question_list %}
        {% for question in question_list %}
        <tr>
            <td>{{ forloop.counter }}</td>
            <td>
                <a href="{% url 'pybo:detail' question.id %}">{{ question.subject }}</a>
            </td>
            <td>{{ question.create_date }}</td>
        </tr>
        {% endfor %}
        {% else %}
        <tr>
            <td colspan="3">질문이 없습니다.</td>
        </tr>
        {% endif %}
        </tbody>
    </table>
</div>
<!-- ----------------------------------------------------------------------- -->
```
위에서는 container, my-3, thead-dark 등이 바로 부트스트랩이 제공하는 클래스이다. 그리고 기존에 ul 엘리먼트로 작성했던 것을 table 엘리먼트로 바꾸고 번호, 제목, 작성일시 순으로 구성하였다.
&nbsp;
### 3. question_detail에 부트스트랩 적용 (pybo/question_detail.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% load static %}
<link rel="stylesheet" type="text/css" href="{% static 'bootstrap.min.css' %}">
<div class="container my-3">
    <h2 class="border-bottom py-2">{{ question.subject }}</h2>
    <div class="card my-3">
        <div class="card-body">
            <div class="card-text" style="white-space: pre-line;">{{ question.content }}</div>
            <div class="d-flex justify-content-end">
                <div class="badge badge-light p-2">
                    {{ question.create_date }}
                </div>
            </div>
        </div>
    </div>
    <h5 class="border-bottom my-3 py-2">{{question.answer_set.count}}개의 답변이 있습니다.</h5>
    {% for answer in question.answer_set.all %}
    <div class="card my-3">
        <div class="card-body">
            <div class="card-text" style="white-space: pre-line;">{{ answer.content }}</div>
            <div class="d-flex justify-content-end">
                <div class="badge badge-light p-2">
                    {{ answer.create_date }}
                </div>
            </div>
        </div>
    </div>
    {% endfor %}
    <form action="{% url 'pybo:answer_create' question.id %}" method="post" class="my-3">
        {% csrf_token %}
        <div class="form-group">
            <textarea name="content" id="content" class="form-control" rows="10"></textarea>
        </div>
        <input type="submit" value="답변등록" class="btn btn-primary">
    </form>
</div>
<!-- ----------------------------------------------------------------------- -->
```
질문과 답변 각각은 하나의 뭉치, 하나의 객체라고 할 수 있으므로 부트스트랩의 card 컴포넌트를 사용했고, content의 style을 "white-space: pre-line"으로 적용하여 자동 줄바꿈이 되게 하였다.  

&nbsp;
[부트스트랩 공식 문서](getbootstrap.com/docs/4.5/components/card)  
&nbsp;

![check](https://wikidocs.net/images/page/70838/2-08_3.png)