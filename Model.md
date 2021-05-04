&nbsp;
### 설치된 앱 확인(config/settings.py)
&nbsp;
```
(... 생략 ...)
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
]
(... 생략 ...)
```
&nbsp;
### 데이터베이스 정보 확인(config/settings.py)
&nbsp;
```
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.sqlite3',
        'NAME': BASE_DIR / 'db.sqlite3',
    }
}
```
&nbsp;
### 테이블 생성(migrate)
&nbsp;
```
(mysite) C:\projects\mysite>python manage.py migrate

Operations to perform:
  Apply all migrations: admin, auth, contenttypes, sessions
Running migrations:
  Applying contenttypes.0001_initial... OK
  Applying auth.0001_initial... OK
  Applying admin.0001_initial... OK
  Applying admin.0002_logentry_remove_auto_add... OK
  Applying admin.0003_logentry_add_action_flag_choices... OK
  Applying contenttypes.0002_remove_content_type_name... OK
  Applying auth.0002_alter_permission_name_max_length... OK
  Applying auth.0003_alter_user_email_max_length... OK
  Applying auth.0004_alter_user_username_opts... OK
  Applying auth.0005_alter_user_last_login_null... OK
  Applying auth.0006_require_contenttypes_0002... OK
  Applying auth.0007_alter_validators_add_error_messages... OK
  Applying auth.0008_alter_user_username_max_length... OK
  Applying auth.0009_alter_user_last_name_max_length... OK
  Applying auth.0010_alter_group_name_max_length... OK
  Applying auth.0011_update_proxy_permissions... OK
  Applying sessions.0001_initial... OK
```
migrate를 통해 admin, auth, contenttypes, sessions 앱이 사용하는 테이블이 생성되었음을 알려준다.
&nbsp;
* 장고의 ORM은 쿼리문을 몰라도 데이터 작업을 할 수 있다  
&nbsp;
쿼리문이란 데이터베이스의 테이블을 생성, 수정, 삭제 또는 테이블 데이터의 내용을 생성, 수정, 삭제 시 사용하는 데이터베이스 질의(문법)이다. 쉽게 말해 데이터 작업을 위한 문법이다. 데이터를 다루고 싶다면 데이터베이스 종류에 맞는 쿼리문을 공부해야 한다. 하지만 다행스럽게도 여러분은 쿼리문을 전혀 몰라도 된다. 왜냐하면 장고에는 ORM(object relational mapping)이라는 기능이 있기 때문이다. ORM은 파이썬으로 데이터 작업을 할 수 있게 해주는 기능이라고 생각하면 된다. 즉, 장고에서는 쿼리문을 몰라도 파이썬을 안다면 데이터를 다룰 수 있다.  
&nbsp;
* ORM은 데이터베이스 사용 방식의 단점 3가지를 제거한다  
&nbsp;
전통적으로 데이터베이스를 사용하는 프로그램들은 데이터베이스의 데이터를 조회하거나 저장하기 위해 쿼리문을 사용해야 했다. 이 방식은 여전히 많이 사용되고 있는 방식이다. 하지만 이 전통적인 방식에는 몇 가지 단점이 있다.  
1. 쿼리문은 같은 목적으로 작성해도 개발자마다 다양한 쿼리문이 만들어지므로 통일성이 깨진다.  
2. 개발자가 쿼리문을 잘못 작성하게 되면 시스템의 성능이 저하될 수도 있다.  
3. 데이터베이스를 변경하면(MySQL → 오라클) 특정 데이터베이스에 의존하는 쿼리문을 모두 수정해야 하므로 유지 보수의 어려움이 생긴다.  
하지만 장고의 ORM은 데이터베이스의 테이블을 모델화하여 사용하기 때문에 위에서 열거한 단점이 모두 사라진다. ORM이 쿼리문을 자동으로 생성하므로 통일성이 보장된다. 그리고 쿼리문 자체를 잘못 작성할 가능성도 사라진다. 또한 데이터베이스에 맞게 자동으로 쿼리문을 생성해 주므로 쿼리문 수정 작업이 사라진다. 바로 이것이 ORM을 사용하는 이유이다.  
&nbsp;
# 모델 작성
&nbsp;
* question model 작성
&nbsp;
```
from django.db import models

# ---------------------------------- [edit] ---------------------------------- #
class Question(models.Model):
    subject = models.CharField(max_length=200)
    content = models.TextField()
    create_date = models.DateTimeField()
# ---------------------------------------------------------------------------- #
```
CharField : 글자 수를 제한하고 싶은 데이터
TextField : 글자 수 제한 없음
DateTimeField : 날짜, 시간 관련 속성
&nbsp;
* answer model 작성
&nbsp;
```
from django.db import models


class Question(models.Model):
    subject = models.CharField(max_length=200)
    content = models.TextField()
    create_date = models.DateTimeField()

# ---------------------------------- [edit] ---------------------------------- #
class Answer(models.Model):
    question = models.ForeignKey(Question, on_delete=models.CASCADE)
    content = models.TextField()
    create_date = models.DateTimeField()
# ---------------------------------------------------------------------------- #
```
ForeignKey : 외래키, 다른 모델과의 연결을 의미
on_delete=models.CASCADE : 답변에 연결된 질문이 삭제되면 답변도 함께 삭제
&nbsp;
# 앱 등록
&nbsp;
* pybo/apps.py 확인
```
from django.apps import AppConfig


class PyboConfig(AppConfig):
    name = 'pybo'
```
&nbsp;
* config/settings.py에 앱 추가
```
(... 생략 ...)
INSTALLED_APPS = [
# ---------------------------------- [edit] ---------------------------------- #
    'pybo.apps.PyboConfig',
# ---------------------------------------------------------------------------- #
    'django.contrib.admin',
    'django.contrib.auth',
    (... 생략 ...)
]
(... 생략 ...)
```
&nbsp;
* 테이블 생성 전 테이블을 생성하기위한 작업 파일 생성(makemigrations)
```
(mysite) c:\projects\mysite>python manage.py makemigrations
Migrations for 'pybo':
  pybo\migrations\0001_initial.py
    - Create model Question
    - Create model Answer
```
&nbsp;
* 테이블 생성
```
(mysite) C:\projects\mysite>python manage.py migrate
Operations to perform:
  Apply all migrations: admin, auth, contenttypes, pybo, sessions
Running migrations:
  Applying pybo.0001_initial... OK
```
등록된 앱에 있는 모델을 참조하여 실제 테이블을 생성