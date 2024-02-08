# Swagger 보는 방법
## 실행
0. 백엔드 실행을 위한 [가상환경 업데이트](https://github.com/GunGonGamLee/ft_transcendence/wiki/%EB%B0%B1%EC%97%94%EB%93%9C#%EB%B0%B1%EC%97%94%EB%93%9C-%EC%8B%A4%ED%96%89-%EB%B0%A9%EB%B2%95)
1. 터미널에서 ft_trascendence 폴더에서 아래 명령어 실행

```
python manage.py runserver
```

2. `http://127.0.0.1:8000/swagger` 접속  
(접속 예시 화면)
<img width="735" alt="스크린샷 2024-01-11 오후 2 50 19" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/a4864bfd-f53a-440b-a265-7f87512b7921">

## Execute
- [로그인](https://github.com/GunGonGamLee/ft_transcendence/wiki/Swagger#jwt-%ED%86%A0%ED%81%B0%EC%9D%B4-%ED%95%84%EC%9A%94%ED%95%9C-%EA%B2%BD%EC%9A%B0)

## Request
(추후 업데이트 예정)

## Response
<img width="694" alt="스크린샷 2024-01-11 오후 2 52 02" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/c07763c4-7eb2-4fb2-b75b-087568a5aa5e">

1. Response의 content type

2. HTTP status code와 그에 대한 설명

3. 응답 값의 예시. Example Value의 경우 실제 데이터 형식(application/json)에 맞는 예시로 보여주고, Model의 경우 schema를 보여줌(각 어트리뷰트별 자료형이나 예시 등등)

4. HTTP header의 내용

# Swagger 작성법
## 앱 폴더에 `schema` 디렉토리 추가
앱 폴더에 `schema` 디렉토리를 추가한다.

## `[app]/schema/requests.py`, `[app]/schema/responses.py` 작성
위에서 추가한 디렉토리인 `schema` 밑에 각각 HTTP Request와 HTTP Response를 정의할 `requests.py` 파일과 `responses.py`를 작성한다.

### `[app]/schema/requests.py` 작성 방법
(추후 업데이트 예정)

### `[app]/schema/response.py` 작성 방법
```python
common_login_response_schema = {
    302: openapi.Response(
        description="Change description",
        headers={
            ...
        },
        schema=openapi.Schema(
            ...
        ),
        examples={
            ...
        }
    )
}
```

- 스키마는 딕셔너리 형태로 정의한다.
- 가장 바깥에는 HTTP 상태 코드(`302`)와 그에 맞는 Response 스키마(`openapi.Response()`)를 정의한다.
- `openapi.Response()`
  - `description`: 응답에 대한 설명.
  - `headers`: HTTP Response header.
  - `schema`: 응답의 구조. 응답이 어떤 `type`을 갖고 어떤 값으로 반환되는지를 정의한다. 기본값(`default`) 또한 정의할 수 있다.
  - `examples`: `schema`에 대한 구체적인 예시로, 실제 값이 `schema`에 정의된 형식에 맞게 어떤 식으로 표현될 지를 적는다.

## `[app]/views.py` 작성
```python
# login/views.py
from rest_framework.views import APIView
from drf_yasg.utils import swagger_auto_schema


class GoogleLoginView(APIView):
    @swagger_auto_schema(
        tags=...,
        operation_summary=...,
        operation_description=...,
        responses=...,
    )
    def get(self, request):
        ...
```

- `APIView`를 상속받는 뷰 클래스를 생성한다.
- HTTP 메서드(GET, POST, DELETE, ...)에 해당하는 함수를 정의한다. (`def get(self, request)`)
- 그 함수 바로 위에 `@swagger_auto_schema()` 데코레이터를 이용하여 API에 대해 자세한 내용을 작성한다.
  - `tags`: API의 태그
  - `operation_summary`: API에 대한 요약
  - `operation_description`: API에 대한 자세한 설명
  - `responses`: Response 스키마([app]/schema/responses.py에 정의한 것)
  - `requests`: Request 스키마([app]/schema/requests.py에 정의한 것)

## 앱 폴더에 `urls.py` 작성
Swagger를 작성하고자 하는 앱 폴더에 `urls.py`를 만들고 아래와 같이 작성한다.

```python
from django.urls import path
from .views import GoogleLoginView

urlpatterns = [
    path('google/', GoogleLoginView.as_view(), name="google_login")
]
```
- `path()`에 `google/`이라는 경로로 리소스 요청이 들어오면, `GoogleLoginView`로 라우팅하도록 설정한다.

## 프로젝트 폴더(`src`)의 `urlpatterns`에 `[app]/urls.py` 매핑
```python
urlpatterns = [
    path('login/', include('login.urls')),
]
```
`urlpatterns`에 `path()`를 지정해준다. 이때 `path`의 경로는 앱의 리소스 경로가 아닌, 앱 자체의 경로를 입력한다. 예시로 `login` 앱의 `google` 리소스의 경로가 `login/google`이라면 `login/`을 입력한다.

# Swagger를 이용한 테스트
## jwt 토큰이 필요한 경우
### 1. 주소창에 백엔드 로그인 API 호출
<img width="1125" alt="스크린샷 2024-02-08 오후 4 04 26" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/309a58d4-639c-4f74-97b8-eaf2e0c32748">

### 2. 로그인 수행
<img width="451" alt="스크린샷 2024-02-08 오후 4 05 28" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/c87ccc47-8597-4a37-8868-0f0f74231988">

<img width="1512" alt="스크린샷 2024-02-08 오후 4 07 39" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/ffa1fb1c-a2a2-4e00-96bd-cf8ffac8acda">

로그인 후 해당화면이 보이고 url에 `token` 쿼리 스트링과 쿠키에 저장된 `jwt` 토큰이 보인다면 성공

### 3.
 `/verificate-code` API 테스트

<img width="1512" alt="스크린샷 2024-02-08 오후 4 11 27" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/33cf1d3b-1265-44aa-bfc5-b619c791c1af">

swagger에서 해당 API execute

<img width="752" alt="스크린샷 2024-02-08 오후 4 12 01" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/d9b29fdb-9ff4-486d-952e-099b7b265336">

200이 반환되었다면 성공