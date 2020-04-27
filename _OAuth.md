> *출처: 생활코딩 WEB2 - OAuth 2.0 강의 필기*

# OAuth2
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/acf97a4f-2db6-420b-b62d-4e9cccf82a93/Untitled.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200427%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200427T033711Z&X-Amz-Expires=86400&X-Amz-Signature=5123449e4aba811d0a2f807dc8a1dca0d9fd7588ed5aa1e5ede6b2100ff49d78&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Untitled.png%22)
## 3명의 사용자가 존재

- Mine: 나의 서비스 ex. opentutorials.org
- User: 서비스의 사용자
- Their: 나의 서비스가 연동하려는 그들의 서비스 ex. github, google, facebook, twitter

### *ex. 생활코딩에서 페이스북 계정으로 로그인하려면?*

- User의 허가를 받아야 함
- mine이 User의 아이디와 비밀번호를 가지고 Their의 서비스를 접속
    - 간단하고 모든 기능을 사용할 수 있기 때문에 강력
    - But 위험
        - User: 다른 서비스와 동일한 id, pw 사용할 수도 있어서
        - Mine: 유실 위험
        - Their: 신뢰할 수 없는 제 3자가 정보를 가지고 있다니

## OAuth

- Their: id, pw 대신에 accessToken을 발급
    - id, pw가 아니기 때문에 안전
    - Their의 모든 기능이 아닌 Mine이 필요한 기능만을 부분적으로 허용
- OAuth를 통해서 Mine은 accessToken을 발급받고, 데이터를 활용

# 역할

- Their ⇒ Resource Server: 제어하고자 하는 자원(데이터)을 가지고 있는 서버
    - Authorization Server: 인증과 관련된 처리를 전담하는 서버
- User ⇒ Resource Owner: 자원의 소유자
- Mine ⇒ Client

# 등록

- Client가 Resource Server를 이용하기 위해서는 Resource Server의 승인을 사전에 받아야 함 ⇒ register
- Client ID
    - 우리가 만들고 있는 어플리케이션 식별자
    - 노출 O
- Client Secret
    - 비밀번호
    - 노출 X
- Authorized redirect URIs
    - Authorized 코드를 전달 받을 주소
    - Resource Server는 이 주소를 확인하고 다른 곳에서 요청하면 거절

# Resource Owner의 승인

- 등록 과정 후
    - Client & Resource Server가 알게 되는 정보:
    - Client id
    - Client secret
    - redirect URL → 우리가 구현한 페이지

- Resource Server가 갖고 있는 기능: A, B, C, D
- 그 중 우리(Client)가 필요한 기능: B, C
    - 최소한의 기능에 대해서만 인증을 받기

- *ex. 만약 사용자(Resource Owner)가 페북 글쓰기 기능을 쓴다면?*
    - C → RO에게 페북으로 로그인하기 버튼을 보여줌
    - 버튼을 클릭하면

    ```
    https://resource.server/
    ?client_id=1
    &scope=B,C
    &redirect_uri=https://client/callback
    ```

    이 링크로 이동

    - RO → RS로 접속
- scope에 해당하는 권한을 부여할 것인지 확인하는 메세지를 RO → RS에게 보냄
- Allow
- RS → RO에게 허용했다는 메세지를 보냄

- RS가 저장하는 정보
    - Client id
    - Client secret
    - redirect URL
    - **user id: RO의 아이디**
    - **scope: 권한 부여한 범위**

# Resource Server의 승인

- 이전 과정
    - C → RO: github으로 로그인하기 버튼 보여주기
    - RO → RS: 접속 후 권한 부여할 것인지 확인 후 승인 메세지 보내기
    - RS → RO: 허용했다는 메세지 보냄

- 임시 비밀번호 = authorization code
    - RS → RO 전달

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/6c49d7b3-5947-4731-bd0e-de809ab7177b/Screenshot_from_2020-04-27_00-15-17.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200427%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200427T034015Z&X-Amz-Expires=86400&X-Amz-Signature=e8a95126484cf2cb2b6974999f393aa853a83630963c74d2ec6a7bc4841488ec&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Screenshot_from_2020-04-27_00-15-17.png%22)

- 응답할 때 헤더에 Location 값을 주면 해당 주소로 redirect
- RS가 저 주소로 리다이렉트 하도록 RO의 웹 브라우저에게 명령
![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/e810509e-06f5-434e-a170-581c5b51de70/Screenshot_from_2020-04-27_00-18-07.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200427%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200427T034051Z&X-Amz-Expires=86400&X-Amz-Signature=efe4593e8619ab201a2efe2f39a83266a75fd2cbfc6fb0893b6415e2d867f053&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Screenshot_from_2020-04-27_00-18-07.png%22)

- redirect하면서 Client는 authorization code를 얻게 됨
    ![https://s3-us-west-2.amazonaws.com/secure.notion-static.com/527a7bf6-c231-4dbf-8b38-b3907cb84e87/Screenshot_from_2020-04-27_00-19-43.png](https://s3-us-west-2.amazonaws.com/secure.notion-static.com/527a7bf6-c231-4dbf-8b38-b3907cb84e87/Screenshot_from_2020-04-27_00-19-43.png)

    - Client는 authorization code와 client id, secret 값을 RS에 전송

# Access Token 발급

- 인증 완료 후 RS, Client는 authorization code 지우기
- RS는 accessToken → Client에게 발급

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/8d0b3ecb-a3e5-488a-81ef-c916c4a6f9da/Screenshot_from_2020-04-27_06-42-26.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200427%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200427T053848Z&X-Amz-Expires=86400&X-Amz-Signature=96b663c38b0bde9319253368c6593213ec9e241f775fe26ee7a48a5807b1b7d7&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Screenshot_from_2020-04-27_06-42-26.png%22)

- Client가 accesToken을 보고 접근하려 할 때
- RS는
    - userId: 1의 사용자의
    - 유효한 기능:b, c  정보를
    - accessToken 4를 가진 사람에게 허용

# API 호출

- Application Programming Interface
- HTTP GET
    - Authorization: Bearer <access_token>
- curl  활용

# Refresh Token

oauth 2.0 rfc

![](https://s3.us-west-2.amazonaws.com/secure.notion-static.com/580e7693-fb17-4798-8a2c-e8ea8ab72e88/Screenshot_from_2020-04-27_09-58-30.png?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=AKIAT73L2G45O3KS52Y5%2F20200427%2Fus-west-2%2Fs3%2Faws4_request&X-Amz-Date=20200427T053908Z&X-Amz-Expires=86400&X-Amz-Signature=c461cb11ada9733358a0dc31352193d86c8795833eceea579352740d3742cae0&X-Amz-SignedHeaders=host&response-content-disposition=filename%20%3D%22Screenshot_from_2020-04-27_09-58-30.png%22)

- refresh token도 계속 갱신되거나 access token만 계속 갱신되는 경우 둘 다 존재