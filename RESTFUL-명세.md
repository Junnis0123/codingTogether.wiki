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
>- method: POST
>- endpoint: /auth/login
>- Description: ID 와 PW 를 이용하여 로그인
>- Example:
>> URL: [POST] /auth/login
>> Body:  
`{'user_id' : 'sool',  
 'user_pw' : '1234'}`
