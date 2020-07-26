## API 스펙 요약

- Auth
> 1. [POST] /auth/login
> 2. [GET] /auth/me

- User control
> 1. [POST] /users
> 2. [GET] /users
> 3. [GET] /users/{user_id}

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
> >     "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE"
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
> > Response Body : // 생각해보면 id 중복 체크가 필요하지만 일단은 패쓰하겠습니다.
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