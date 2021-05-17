질문 데이터가 몇 백개가 생기게 되면 index 페이지에 한없이 이어지는 것을 보게 될 것이다. 따라서 이제 페이징 기능을 추가하여 이러한 문제를 해결할 것이다.
&nbsp;
먼저 index 함수를 수정하여 페이징 기능을 추가해본다.
&nbsp;
```
# ---------------------------------- [edit] ---------------------------------- #
from django.core.paginator import Paginator
# ---------------------------------------------------------------------------- #
(... 생략 ...)

def index(request):
    """
    pybo 목록출력
    """
# ---------------------------------- [edit] ---------------------------------- #
    # 입력 파라미터
    page = request.GET.get('page', '1')  # 페이지
# ---------------------------------------------------------------------------- #    

    # 조회
    question_list = Question.objects.order_by('-create_date')

# ---------------------------------- [edit] ---------------------------------- #
    # 페이징처리
    paginator = Paginator(question_list, 10)  # 페이지당 10개씩 보여주기
    page_obj = paginator.get_page(page)

    context = {'question_list': page_obj}
# ---------------------------------------------------------------------------- #
    return render(request, 'pybo/question_list.html', context)
```
"age = request.GET.get('page', '1')"는 GET 메소드를 사용하여 "localhost:8000/pybo/?page=1" URL에서 page 값을 가져올 수 있게 하였다. 여기서 '1'은 page 파라미터가 없는 URL을 위해 기본값으로 1을 지정한 것이다.
&nbsp;
페이징 구현은 Paginator 클래스를 사용하여 구현하였으며 "Paginator(question_list, 10)"는 question_list를 페이징 객체 Paginator로 변환하고 페이지당 10개의 게시물을 보여준다는 의미이다.
&nbsp;
"page_obj = paginator.get_page(page)"에서 page_obj는 페이지 객체를 말하는데 이 페이지 객체에는 다음과 같은 속성들을 사용할 수 있다.
&nbsp;

| 항목 | 설명 |
| --- | --- |
| paginator.count | 전체 게시물 개수 |
| paginator.per_page | 페이지당 보여줄 게시물 개수 |
| paginator.page_range | 페이지 범위 |
| number | 현재 페이지 번호 |
| previous_page_number | 이전 페이지 번호 |
| next_page_number | 다음 페이지 번호 |
| has_previous | 이전 페이지 유무 |
| has_next | 다음 페이지 유무 |
| start_index | 현재 페이지 시작 인덱스(1부터 시작) |
| end_index | 현재 페이지의 끝 인덱스(1부터 시작) |

## 1. question_list.html에 페이징 기능 적용 (templates\pybo\question_list.html)
&nbsp;
```
(... 생략 ...)
    </table>
<!-- ------------------------------- [edit] -------------------------------- -->
    <!-- 페이징처리 시작 -->
    <ul class="pagination justify-content-center">
        <!-- 이전페이지 -->
        {% if question_list.has_previous %}
        <li class="page-item">
            <a class="page-link" href="?page={{ question_list.previous_page_number }}">이전</a>
        </li>
        {% else %}
        <li class="page-item disabled">
            <a class="page-link" tabindex="-1" aria-disabled="true" href="#">이전</a>
        </li>
        {% endif %}
        <!-- 페이지리스트 -->
        {% for page_number in question_list.paginator.page_range %}
            {% if page_number == question_list.number %}
            <li class="page-item active" aria-current="page">
                <a class="page-link" href="?page={{ page_number }}">{{ page_number }}</a>
            </li>
            {% else %}
            <li class="page-item">
                <a class="page-link" href="?page={{ page_number }}">{{ page_number }}</a>
            </li>
            {% endif %}
        {% endfor %}
        <!-- 다음페이지 -->
        {% if question_list.has_next %}
        <li class="page-item">
            <a class="page-link" href="?page={{ question_list.next_page_number }}">다음</a>
        </li>
        {% else %}
        <li class="page-item disabled">
            <a class="page-link" tabindex="-1" aria-disabled="true" href="#">다음</a>
        </li>
        {% endif %}
    </ul>
    <!-- 페이징처리 끝 -->
<!-- ----------------------------------------------------------------------- -->    
    <a href="{% url 'pybo:question_create' %}" class="btn btn-primary">질문 등록하기</a>
</div>
{% endblock %}
```
index 함수에서는 "context = {'question_list': page_obj}"를 전달하였으니 qeustion_list가 페이지 객체라고 보면 된다. 각각 이전 페이지, 페이지 리스트, 다음 페이지를 구현하였다.
&nbsp;
하지만 다음과 같이 페이지가 너무 많아진다.
&nbsp;
![paging1](https://wikidocs.net/images/page/71240/3-02_3.png)
&nbsp;
## 2. 페이지 표시 제한 (templates\pybo\question_list.html)
&nbsp;
```
(... 생략 ...)
<!-- 페이지리스트 -->
{% for page_number in question_list.paginator.page_range %}
<!-- ------------------------------- [edit] -------------------------------- -->
{% if page_number >= question_list.number|add:-5 and page_number <= question_list.number|add:5 %}
<!-- ----------------------------------------------------------------------- -->
    {% if page_number == question_list.number %}
    <li class="page-item active" aria-current="page">
        <a class="page-link" href="?page={{ page_number }}">{{ page_number }}</a>
    </li>
    {% else %}
    <li class="page-item">
        <a class="page-link" href="?page={{ page_number }}">{{ page_number }}</a>
    </li>
    {% endif %}
<!-- ------------------------------- [edit] -------------------------------- -->
{% endif %}
<!-- ----------------------------------------------------------------------- -->
{% endfor %}
(... 생략 ...)
```
"{% if page_number >= question_list.number|add:-5 and page_number <= question_list.number|add:5 %}"에서 "|add"는 더하라는 의미이므로 page_number가 현재 페이지 숫자에 -5를 더한 것보다 크거나 5를 더한 것보다 작거나 같으면 페이지를 표시해주었다. 예를 들어 현재 페이지 숫자가 15라면 15 - 5 = 10보다 크거나 같고 15 + 5 = 20 보다 작거나 같은 페이지들만 표시한다. (10 ~ 20)
&nbsp;
![paging2](https://wikidocs.net/images/page/71240/3-02_4.png)