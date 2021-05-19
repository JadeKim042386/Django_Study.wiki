답변의 개수를 question list에서 제목 옆에 표시할 것이다. 이로서 리스트에 있는 항목만 봐도 해당 게시물에 몇 개의 답변이 있는지 알 수 있다.
&nbsp;
[templates\pybo\question_list.html]
&nbsp;
```
(... 생략 ...)
<td>
    <a href="{% url 'pybo:detail' question.id %}">{{ question.subject }}</a>
<!-- ------------------------------- [edit] -------------------------------- -->
    {% if question.answer_set.count > 0 %}
    <span class="text-danger small ml-2">{{ question.answer_set.count }}</span>
    {% endif %}
<!-- ----------------------------------------------------------------------- -->
</td>
<...>
```
question을 통해 answer의 개수를 보고 1개 이상이 있다면 표시해주는 것으로 작성하였다.
&nbsp;

![answercountmarking](https://wikidocs.net/images/page/71241/3-04_1.png)