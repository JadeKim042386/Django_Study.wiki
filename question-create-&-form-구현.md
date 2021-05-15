이전까지는 question list와 question detail(question 내용, answer 내용 & 등록)까지 구현해보았다. 그런데 아직 question 등록 기능은 아직 구현을 안했다. 그래서 이제 question 등록 기능을 만들어보겠다.
&nbsp;
# question create
&nbsp;
## 1. create button (templates/pybo/question_list.html)
&nbsp;
```
    (... 생략 ...)
    </table>
<!-- ------------------------------- [edit] -------------------------------- -->
    <a href="{% url 'pybo:question_create' %}" class="btn btn-primary">질문 등록하기</a>
<!-- ----------------------------------------------------------------------- -->    
</div>
{% endblock %}
```
class 속성에는 부트스트랩 클래스 "btn btn-primary"를 지정해놓고 href 속성에는 "{% url 'pybo:question_create' %}"을 추가하여 준다.
&nbsp;
## 2. URL 매핑 추가 (pybo/urls.py)
&nbsp;
question_list에서 pybo:question_create을 지정해주었으니 하나씩 다른 곳에도 추가해주자. 우선 url 매핑을 추가해준다.
```
(... 생략 ...)
urlpatterns = [
    (... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
    path('question/create/', views.question_create, name='question_create'),
# ---------------------------------------------------------------------------- #
]
```
&nbsp;
## 3. views.question_create 함수 작성 (pybo/views.py)
&nbsp;
url 매핑에 views.question_create을 지정해주었으니 이제 views에 함수를 추가해주어야한다.
```
# ---------------------------------- [edit] ---------------------------------- #
from .forms import QuestionForm
# ---------------------------------------------------------------------------- #

(... 생략 ...)

# ---------------------------------- [edit] ---------------------------------- #
def question_create(request):
    """
    pybo 질문등록
    """
    form = QuestionForm()
    return render(request, 'pybo/question_form.html', {'form': form})
# ---------------------------------------------------------------------------- #
```
여기서는 form 객체를 사용하여 render 함수에 전달하였다. form에 대한 것은 form과 template을 작성하면서 설명하겠다.
&nbsp;
## 4. form 작성 (pybo/forms.py)
&nbsp;
```
# ---------------------------------- [edit] ---------------------------------- #
from django import forms
from pybo.models import Question


class QuestionForm(forms.ModelForm):
    class Meta:
        model = Question
        fields = ['subject', 'content']
# ---------------------------------------------------------------------------- #
```
forms의 ModelForm을 상속받은 QuestionForm 클래스를 작성하였다. 이 같은 클래스를 장고 폼이라 한다.
&nbsp;
장고 폼은 forms.Form을 상속받으면 폼, forms.ModelForm을 상속받으면 모델 폼으로 구분된다. 그렇다면 여기서는 모델 폼으로 만들었다고 할 수 있겠다.
&nbsp;
모델 폼은 말 그대로 모델과 연결된 폼이며, 모델 폼 객체를 저장하면 연결된 모델의 데이터를 저장 할 수 있다. 모델 폼은 내부 클래스로 Meta 클래스를 반드시 가져야 하며, Meta 클래스에는 모델 폼이 사용할 모델과 모델의 필드들을 적어야 한다.
&nbsp;
위에서 작성한 코드를 보면 QuestionForm 클래스는 Question 모델과 연결되어있고 모델의 필드로 subject, content를 적은 것을 확인할 수 있다.
&nbsp;
## 5. Template에 장고 폼 사용 (templates\pybo\question_form.html)
&nbsp;
```
<!-- ------------------------------- [edit] -------------------------------- -->
{% extends 'base.html' %}

{% block content %}
<div class="container">
    <h5 class="my-3 border-bottom pb-2">질문등록</h5>
    <form method="post" class="post-form my-3">
        {% csrf_token %}
        {{ form.as_p }}
        <button type="submit" class="btn btn-primary">저장하기</button>
    </form>
</div>
{% endblock %}
<!-- ----------------------------------------------------------------------- -->
```
여기의 "{{ form.as_p }}"에서 form이 바로 question_create 함수에서 전달한 QuestionForm 객체이다. 또한 "{{ form.as_p }}"는 모델 폼과 연결된 입력 항목 subject, content에 값을 입력할 수 있는 HTML 코드를 자동으로 만들어 준다.
&nbsp;

![check](https://wikidocs.net/images/page/70855/2-10_2.png)

&nbsp;
# question save
&nbsp;
## 1. 입력 데이터 저장 (pybo\views.py)
&nbsp;
```
def question_create(request):
    """
    pybo 질문등록
    """
# ---------------------------------- [edit] ---------------------------------- #
    if request.method == 'POST':
        form = QuestionForm(request.POST)
        if form.is_valid():
            question = form.save(commit=False)
            question.create_date = timezone.now()
            question.save()
            return redirect('pybo:index')
    else:
        form = QuestionForm()
    context = {'form': form}
    return render(request, 'pybo/question_form.html', context)
# ---------------------------------------------------------------------------- #
```
여기서 request의 메소드가 POST인지 GET인지에 따라 다르게 처리하도록 구현하였다. 당연히 GET 메소드는 <질문 등록하기> 버튼을 누르면 질문 등록 화면이 나타나는 것이고 POST 메소드는 subject, content를 작성하고 <저장하기> 버튼을 누르면 데이터가 저장되는 것을 나타낸 것이다.
&nbsp;
우선 GET 메소드일 때를 보면 그냥 QuestionForm()을 생성하여 form을 넘겨주었다. 그리고 POST 메소드는 QuestionForm()에 request.POST를 인자로 받아서 작성한 데이터로 폼의 값이 채워지도록 하였다. 이후에 나오는 form.is_valid() 함수는 POST 요청으로 받은 form이 유효한지 검사한다. 유효하지 않다면 당연히 오류가 화면에 전달되어 표시될 것이다.
&nbsp;
"question = form.save(commit=False)"는 from으로 Question 모델 데이터를 저장하겠다는 말인데 여기서 "commit=False"는 임시 저장을 의미한다. 왜냐하면 폼으로 질문 데이터를 저장할 경우에 create_date의 값이 아직 설정되지 않았기 때문이다. create_date의 값이 설정되어있지 않는데 저장하게 되면 오류가 발생할 것이다.
&nbsp;
이렇게 임시 저장을 한 이후에 create_date 값을 설정한 후 저장한다. 그리고 redirect 함수를 통하여 저장하기 버튼을 누르면 index 페이지로 넘어가게 하였다.
&nbsp;
### 폼에 부트스트랩 적용 (pybo\forms.py)
&nbsp;
```
from django import forms
from pybo.models import Question


class QuestionForm(forms.ModelForm):
    class Meta:
        model = Question
        fields = ['subject', 'content']
# ---------------------------------- [edit] ---------------------------------- #
        widgets = {
            'subject': forms.TextInput(attrs={'class': 'form-control'}),
            'content': forms.Textarea(attrs={'class': 'form-control', 'rows': 10}),
        }
# ---------------------------------------------------------------------------- #
```
question_form.html에서 사용한 {{ form.as_p }} 태그는 form 엘리먼트와 각 필드의 입력 항목을 자동으로 생성해줘서 편리하지만 부트스트랩을 적용할 수 없었다. 하지만 위에서처럼 해당 form의 Meta 클래스 내에 widgets 속성을 추가하면 이 문제를 해결 할 수 있다.
&nbsp;
### 각 필드 이름을 한글로 변경
&nbsp;
```
from django import forms
from pybo.models import Question


class QuestionForm(forms.ModelForm):
    class Meta:
        model = Question
        fields = ['subject', 'content']
        widgets = {
            'subject': forms.TextInput(attrs={'class': 'form-control'}),
            'content': forms.Textarea(attrs={'class': 'form-control', 'rows': 10}),
        }
# ---------------------------------- [edit] ---------------------------------- #
        labels = {
            'subject': '제목',
            'content': '내용',
        }
# ---------------------------------------------------------------------------- #
```
간단하게 Meta 클래스에 labels 속성을 추가하여 각 필드 별로 한글 이름을 지정해주면된다.
&nbsp;
### 직접 폼 작성
&nbsp;
{{ form.as_p }}를 사용하면 빠르게 템플릿을 만들 수 있지만 제한이 생기게 되는 부분이 발생하게 된다. 예를 들어 디자인 측면과 같은 것들이 있겠다.
```
from django import forms
from pybo.models import Question


class QuestionForm(forms.ModelForm):
    class Meta:
        model = Question
        fields = ['subject', 'content']
        labels = {
            'subject': '제목',
            'content': '내용',
        }
# ---------------------------------- [edit] ---------------------------------- #
        # widget 항목 삭제
# ---------------------------------------------------------------------------- #
```
일단 직접 question_form.html을 작성할 것이니 widget 속성 부분은 필요가 없어서 삭제하겠다.
&nbsp;
그리고 이제 question_form.html을 다시 직접 작성해보겠다.
```
{% extends 'base.html' %}

{% block content %}
<div class="container">
    <h5 class="my-3 border-bottom pb-2">질문등록</h5>
    <form method="post" class="post-form my-3">
        {% csrf_token %}
<!-- ------------------------------- [edit] -------------------------------- -->
        <!-- 오류표시 Start -->
        {% if form.errors %}
            <div class="alert alert-danger" role="alert">
            {% for field in form %}
                {% if field.errors %}
                <strong>{{ field.label }}</strong>
                {{ field.errors }}
                {% endif %}
            {% endfor %}
            </div>
        {% endif %}
        <!-- 오류표시 End -->
        <div class="form-group">
            <label for="subject">제목</label>
            <input type="text" class="form-control" name="subject" id="subject"
                   value="{{ form.subject.value|default_if_none:'' }}">
        </div>
        <div class="form-group">
            <label for="content">내용</label>
            <textarea class="form-control" name="content"
                      id="content" rows="10">{{ form.content.value|default_if_none:'' }}</textarea>
        </div>
<!-- ----------------------------------------------------------------------- -->
        <button type="submit" class="btn btn-primary">저장하기</button>
    </form>
</div>
{% endblock %}
```
맨 위에는 question_create 함수에서 유효하지 않은 form이라고 전달받았을때 해당 오류를 표시하기위한 영역을 추가해주었다.
&nbsp;
제목의 value 값에는 "{{ form.subject.value|default_if_none:'' }}"을 넣어놓았는데 이는 오류 발생시 기존 입력값을 유지하기 위함이다. 또한 "default_if_none:''"는 내용에 아무 것도 없을 때 공백으로 표시하게 한다. 만약에 "default_if_none:''"이 없다면 내용에 아무 것도 없을 떄 None이라는 값이 표시된다.
&nbsp;
# Answer에 장고 폼 적용
&nbsp;
## 1. AnswerForm 클래스 추가 (pybo\forms.py)
&nbsp;
```
from django import forms
# ---------------------------------- [edit] ---------------------------------- #
from pybo.models import Question, Answer
# ---------------------------------------------------------------------------- #

(... 생략 ...)

# ---------------------------------- [edit] ---------------------------------- #
class AnswerForm(forms.ModelForm):
    class Meta:
        model = Answer
        fields = ['content']
        labels = {
            'content': '답변내용',
        }
# ---------------------------------------------------------------------------- #
```
&nbsp;
## 2. answer_create 함수 수정 (pybo\views.py)
&nbsp;
```
(... 생략 ...)
# ---------------------------------- [edit] ---------------------------------- #
from .forms import QuestionForm, AnswerForm
# ---------------------------------------------------------------------------- #
(... 생략 ...)

def answer_create(request, question_id):
    """
    pybo 답변등록
    """
    question = get_object_or_404(Question, pk=question_id)
# ---------------------------------- [edit] ---------------------------------- #
    if request.method == "POST":
        form = AnswerForm(request.POST)
        if form.is_valid():
            answer = form.save(commit=False)
            answer.create_date = timezone.now()
            answer.question = question
            answer.save()
            return redirect('pybo:detail', question_id=question.id)
    else:
        form = AnswerForm()
    context = {'question': question, 'form': form}
    return render(request, 'pybo/question_detail.html', context)
# ---------------------------------------------------------------------------- #
```
question_create와 같은 내용이니 설명은 생략한다.
&nbsp;
## 3. question_detail에 오류 표시 영역 추가
&nbsp;
```
(... 생략 ...)
<form action="{% url 'pybo:answer_create' question.id %}" method="post" class="my-3">
    {% csrf_token %}
<!-- ------------------------------- [edit] -------------------------------- -->
    {% if form.errors %}
    <div class="alert alert-danger" role="alert">
    {% for field in form %}
        {% if field.errors %}
        <strong>{{ field.label }}</strong>
        {{ field.errors }}
        {% endif %}
    {% endfor %}
    </div>
    {% endif %}
<!-- ----------------------------------------------------------------------- -->
    (... 생략 ...)
</form>
(... 생략 ...)
```
answer 폼도 유효하지 않는다고 전달받았을시에 오류를 표시하게 오류 표시 영역을 추가해준다.