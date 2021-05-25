## 1. 질문 목록 템플릿 수정 (templates\pybo\question_list.html)

```
(... 생략 ...)
<!-- ------------------------------- [edit] -------------------------------- -->
<tr class="text-center thead-dark">
<!-- ----------------------------------------------------------------------- -->
    <th>번호</th>
<!-- ------------------------------- [edit] -------------------------------- -->
    <th style="width:50%">제목</th>
    <th>글쓴이</th>
<!-- ----------------------------------------------------------------------- -->
    <th>작성일시</th>
</tr>
(... 생략 ...)
```
위와 같이 글쓴이 항목을 추가해준다.
&nbsp;

```
(... 생략 ...)
{% for question in question_list %}
<!-- ------------------------------- [edit] -------------------------------- -->
<tr class="text-center">
<!-- ----------------------------------------------------------------------- -->
    <td>
        <!-- 번호 = 전체건수 - 시작인덱스 - 현재인덱스 + 1 -->
        {{ question_list.paginator.count|sub:question_list.start_index|sub:forloop.counter0|add:1 }}
    </td>
<!-- ------------------------------- [edit] -------------------------------- -->
    <td class="text-left">
<!-- ----------------------------------------------------------------------- -->
        <a href="{% url 'pybo:detail' question.id %}">{{ question.subject }}</a>
        {% if question.answer_set.count > 0 %}
        <span class="text-danger small ml-2">{{ question.answer_set.count }}</span>
        {% endif %}
    </td>
<!-- ------------------------------- [edit] -------------------------------- -->
    <td>{{ question.author.username }}</td>  <!-- 글쓴이 추가 -->
<!-- ----------------------------------------------------------------------- -->
    <td>{{ question.create_date }}</td>
</tr>
{% endfor %}
(... 생략 ...)
```
'{{ question.author.username }}'를 삽입하여 질문의 글쓴이를 표시했다.
## 2. 질문 상세 화면에 글쓴이 표시(templates\pybo\question_detail.html)

```
(... 생략 ...)
<div class="card-body">
    <div class="card-text" style="white-space: pre-line;">{{ question.content }}</div>
    <div class="d-flex justify-content-end">
<!-- ------------------------------- [edit] -------------------------------- -->
        <div class="badge badge-light p-2 text-left">
            <div class="mb-2">{{ question.author.username }}</div>
            <div>{{ question.create_date }}</div>
        </div>
<!-- ----------------------------------------------------------------------- -->
    </div>
</div>
(... 생략 ...)
```
"card-body" 클래스 안에 부트스트랩을 이용하여 "badge badge-light p-2 text-left"라는 클래스를 하나 더 지정하여 글쓴이와 작성일시가 함께 보이도록 수정했다.
&nbsp;

![questiondetail](https://wikidocs.net/images/page/71307/3-08_2.png)

## 3. 답변에 글쓴이 표시 기능 추가(templates\pybo\question_detail.html)

```
(... 생략 ...)
<div class="card-body">
    <div class="card-text" style="white-space: pre-line;">{{ answer.content }}</div>
    <div class="d-flex justify-content-end">
<!--------------------------------- [edit] ---------------------------------->
        <div class="badge badge-light p-2 text-left">
            <div class="mb-2">{{ answer.author.username }}</div>
            <div>{{ answer.create_date }}</div>
        </div>
<!--------------------------------------------------------------------------->
    </div>
</div>
(... 생략 ...)
```
답변에도 똑같이 글쓴이와 작성일자를 추가해준다.