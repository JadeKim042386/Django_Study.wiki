&nbsp;
1. 슈퍼 유저 생성
&nbsp;
```
(mysite) c:\projects\mysite>python manage.py createsuperuser
사용자 이름 (leave blank to use 'pahke'): admin
이메일 주소: [e-mail adress]
Password:
Password (again):
비밀번호가 너무 짧습니다. 최소 8 문자를 포함해야 합니다.
비밀번호가 너무 일상적인 단어입니다.
비밀번호가 전부 숫자로 되어 있습니다.
Bypass password validation and create user anyway? [y/N]: y
Superuser created successfully.
```
&nbsp;
2. admin 접속
&nbsp;
```
localhost:8000/admin
```
&nbsp;
3. admin에 model 등록 (pybo/admin.py)
&nbsp;
```
from django.contrib import admin
# ---------------------------------- [edit] ---------------------------------- #
from .models import Question


admin.site.register(Question)
# ---------------------------------------------------------------------------- #
```
&nbsp;
4. admin에 데이터 검색 기능 추가 (pybo/admin.py)
&nbsp;
```
from django.contrib import admin
from .models import Question

# ---------------------------------- [edit] ---------------------------------- #
class QuestionAdmin(admin.ModelAdmin):
    search_fields = ['subject']


admin.site.register(Question, QuestionAdmin)
# ---------------------------------------------------------------------------- #
```
&nbsp;