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
> >```
> > { 'user_id' : 'sool' ,
> >   'user_pw' : '1234'
> > }
> >```
> > Response Body : 
> > ```
> > {
> >     "success": {true} or {false} //로그인 여부
> >     "message": null,
> >     "errors": null,
> >     "data": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJfaWQiOiI1OThkZGI2MzIyYWMxMDExZTA3MDJjYjAiLCJ1c2VybmFtZSI6InRlc3QxIiwibmFtZSI6InRlc3QxIiwiZW1haWwiOiIiLCJpYXQiOjE1MDQ3MzI2NzcsImV4cCI6MTUwNDgxOTA3N30.4eG2zGpSeY2XezKB4Djf6usy7DdygIybR1VKUBj-ScE"
> > }
> > ```





