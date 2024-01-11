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
(추후 업데이트 예정)

## Request
(추후 업데이트 예정)

## Response
<img width="694" alt="스크린샷 2024-01-11 오후 2 52 02" src="https://github.com/GunGonGamLee/ft_transcendence/assets/50291995/c07763c4-7eb2-4fb2-b75b-087568a5aa5e">

1. Response의 content type

2. HTTP status code와 그에 대한 설명

3. 응답 값의 예시. Example Value의 경우 실제 데이터 형식(application/json)에 맞는 예시로 보여주고, Model의 경우 schema를 보여줌(각 어트리뷰트별 자료형이나 예시 등등)

4. HTTP header의 내용

# Swagger 작성법
## 앱 폴더에 `urls.py` 작성
## 앱 폴더에 `schema` 디렉토리 추가
## `[app]/schema/responses.py`, `[app]/schema/requests.py` 작성
## `[app]/views.py` 작성