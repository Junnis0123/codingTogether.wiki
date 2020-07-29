## API 스펙 요약

- [Auth](#auth)
> 1. [POST] /auth/login
> 2. [GET] /auth/me

- [User control](#user)
> 1. [POST] /users
> 2. [GET] /users
> 3. [GET] /users/{user_id}

- [CodingTogether control](#codingtogether)
> 1. [GET] /codingtogethers
> 2. [POST] /codingtogethers/
> 3. [GET] /codingtogethers/me
> 4. [GET] /codingtogethers/{codingtogether_idx} - 미구현 ^^

## API 스펙 상세 설명
### Auth
1. 로그인
>- method : POST
>- endpoint : /auth/login
>- Description : ID 와 PW 를 이용하여 로그인
>- Example :
> > URL : [POST] /auth/login
> > Request Body :  
> > ```
> > { 'user_id' : 'sool' ,
> >   'user_pw' : base64('1234')
> > }
> > ```
> > Response Body : 
> > ```
> > {
> >     "success": {true} or {false} //로그인 여부
> >     "message": "",
> >     "errors": "",
> >     "AccessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE"
> >     "RefreshToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE1OTgzNDI4NjgsInJlYWxfaXAiOiI6OjEiLCJ1c2VyX2lkeCI6IjMifQ.YQvmXfT1hLwGre-2MUaaH2XzLPJOICMxy63_grPoLGs"
> > }
> > ```

2. 아이디 중복 체크
>- method : GET
>- endpoint : /auth/duplication/{user_id}
>- Description : ID를 이용하여 중복 체크
>- Example :
> > URL : [POST] /auth/duplication/sool
> > Response Body : 
> > HTTP Response : 200(중복 없음) or 409(중복 존재)
> > ```
> > {
> >     "success": {true} or {false} //true = 중복 X, false = 중복
> >     "message": "",
> >     "errors": "",
> >     "data": 
> > }
> > ```

### User
1. 회원가입
>- method : POST
>- endpoint : /users/
>- Description : ID, PW, Nickname으로 회원가입을 합니다.
>- Example :
> > URL : [POST] /users/
> > Request Body :  
> > ```
> > { 'user_id' : 'junnis0123' ,
> >   'user_pw' : base64('0123'),
> >   'user_nickname' : '킹선진'
> > }
> > ```
> > Response Body :  
> > HTTP Response : 200(성공) or 500(실패)
> > ```
> > {
> >     "success": {true} or {false} //성공 여부
> >     "message": "",
> >     "errors": "",
> >     "data": ""
> > }
> > ```

2. 회원 id로 조회 - 테스트용임, 실제로는 불가능해야 함.
>- method : GET
>- endpoint : /users/test/{user_id}
>- Description : user_id
>- Example :
> > URL : [GET] /users/{user_id}  
> > Request Header : "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE0NjE5NTcxMzZ9.RB3arc4-OyzASAaUhC2W3ReWaXAt_z2Fd3BN4aWTgEY"  
> > Request Body :  
> > ```
> > /users/sool
> > ```
> > Response Body :
> > ```
> > {
> >     "success": {true} or {false} //성공 여부
> >     "message": "",
> >     "errors": "",
> >     "data": "기무서무지니"
> > }
> > ```

3. 전체 회원 조회
>- method : GET
>- endpoint : /users/
>- Description : 회원 전체를 조회하여 user_id : user_nickname 으로 반환합니다.
>- Example :
> > URL : [GET] /users/
> > Request Header : "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE0NjE5NTcxMzZ9.RB3arc4-OyzASAaUhC2W3ReWaXAt_z2Fd3BN4aWTgEY"  
> > Request Body :  
> > ```
> > /users/
> > ```
> > Response Body : 
> > ```
> > {
> >     "success": {true}
> >     "message": "",
> >     "errors": "",
> >     "data": "[{\"user_id\":\"sool\",\"user_nickname\":\"기무서무지니\"},{\"user_id\":\"duck\",\"user_nickname\":\"덕\"}]"
> > }
> > ```

4. 자기정보 조회
>- method : GET
>- endpoint : /users/me
>- Description : 자기 자신 닉네임 확인.
>- Example :
> > URL : [GET] /users/{user_id}  
> > Request Header : "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE0NjE5NTcxMzZ9.RB3arc4-OyzASAaUhC2W3ReWaXAt_z2Fd3BN4aWTgEY"  
> > Request Body :  
> > ```
> > ```
> > Response Body :  
> > HTTP Response : 200(성공) or 204(존재 없음) or 401(토큰 인증 문제)
> > ```
> > {
> >     "success": {true} or {false} //성공 여부
> >     "message": "",
> >     "errors": "",
> >     "data": "기무서무지니"
> > }
> > ```

### CodingTogether
1. 전체 모임 조회
>- method : GET
>- endpoint : /codingtogethers/
>- Description : 모임 전체 목록을 반환합니다.
>- Example :
> > URL : [GET] /codingtogethers/
> > Request Header : "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE0NjE5NTcxMzZ9.RB3arc4-OyzASAaUhC2W3ReWaXAt_z2Fd3BN4aWTgEY"  
> > Request Body :  
> > ```
> > /codingtogethers/
> > ```
> > Response Body : 
> > HTTP Response : 200(성공) or 401(토큰 인증 문제)
> > ```
> > {
> >     "success": {true}
> >     "message": "Lookup Success", or "Lookup Failure"
> >     "errors": "Lookup Failure",
> >     "data": "[{\"codingTogether_Orgnizer_name\":\"기무서무지니\",\"codingTogether_create_time\":\"2020-07-27 17:05:50\",\"codingTogether_idx\":1,\"codingTogether_img_url\":{\"String\":\"\",\"Valid\":false},\"codingTogether_member_count\":4,\"codingTogether_name\":\"테스트1\"},{\"codingTogether_Orgnizer_name\":\"덕\",\"codingTogether_create_time\":\"2020-07-27 17:06:55\",\"codingTogether_idx\":2,\"codingTogether_img_url\":{\"String\":\"\",\"Valid\":false},\"codingTogether_member_count\":3,\"codingTogether_name\":\"테스트2\"}]"
> > }
> > ```

2. 모임 만들기
>- method : POST
>- endpoint : /codingtogethers/
>- Description : 모임을 생성한다. //좀 더 보안이 필요해보이지만 일단 넘어간다.
>- Example :
> > URL : [POST] /codingtogethers/
> > Request Header : "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE0NjE5NTcxMzZ9.RB3arc4-OyzASAaUhC2W3ReWaXAt_z2Fd3BN4aWTgEY"  
> > Request Body :  
> > ```
> > { 'codingtogether_name' : '모각코모임테스트1' ,
> >   'codingtogether_contents' : '테스트입니다. 확인 !!!!!'
> > }
> > ```
> > Response Body : 
> > HTTP Response : 200(성공) or 401(토큰 인증 문제) or 500(알 수 없는 에러)
> > ```
> > {
> >     "success": {true} or {false}
> >     "message": "Create Success", or "Create Failure"
> >     "errors": "Create Failure",
> >     "data": ""
> > ```

3. 자기 가입 모임 조회
>- method : GET
>- endpoint : /codingtogethers/me
>- Description : 본인이 가입한 모임을 조회한다.
>- Example :
> > URL : [POST] /codingtogethers/me
> > Request Header : "Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJleHAiOjE0NjE5NTcxMzZ9.RB3arc4-OyzASAaUhC2W3ReWaXAt_z2Fd3BN4aWTgEY"  
> > Request Body :  
> > ```
> > ```
> > Response Body : 
> > HTTP Response : 200(성공) or 401(토큰 인증 문제) or 500(알 수 없는 에러)
> > ```
> > {
> >     "success": {true} or {false}
> >     "message": "Lookup Success", or "Lookup Failure"
> >     "errors": "Lookup Failure",
> >     "data": "[{\"codingTogether_Orgnizer_name\":\"기무서무지니\",\"codingTogether_create_time\":\"2020-07-27 17:05:50\",\"codingTogether_idx\":1,\"codingTogether_img_url\":{\"String\":\"\",\"Valid\":false},\"codingTogether_member_count\":4,\"codingTogether_name\":\"테스트1\"},{\"codingTogether_Orgnizer_name\":\"덕\",\"codingTogether_create_time\":\"2020-07-27 17:06:55\",\"codingTogether_idx\":2,\"codingTogether_img_url\":{\"String\":\"\",\"Valid\":false},\"codingTogether_member_count\":3,\"codingTogether_name\":\"테스트2\"}]"
> > }
> > ```