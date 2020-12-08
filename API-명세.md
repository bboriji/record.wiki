## API 명세

### 전체 포스트를 불러옴 
`GET /posts`

```js
[
  {
    "id" : Number,
    "contents" : String,
    "title" : String,
    "userid" : Number,
    "createdAt" : Date | Null,
    "updatedAt" : Date | Null,
    "deletedAt" : Date | Null
  }
]
```

### 특정 포스트를 불러옴
`GET /post/:id`


```js
{
  "id" : Number,
  "contents" : String,
  "title" : String,
  "userid" : Number,
  "createdAt" : Date | Null,
  "updatedAt" : Date | Null,
  "deletedAt" : Date | Null
}
```


### 특정 포스트를 삭제함
`DELETE /post/:id`

```js
204
```

### 포스트를 작성, 수정함
`POST /post/write`


```js
// Request Body
{
  "postid" : Number | Null, 
  "title" : String, 
  "contents" : String
}
// Response Body
{
  "id" : Number,
  "contents" : String,
  "title" : String,
  "userid" : Number,
  "createdAt" : Date | Null,
  "updatedAt" : Date | Null,
  "deletedAt" : Date | Null
}
```


### 특정 유저의 정보를 불러옴
`GET /user/:id`

```js
{
  "id" : Number,
  "email" : String,
  "profile" : String | Null,
  "githubLink" : String | Null,
  "name" : String | Null,
  "createdAt" : Date,
  "updatedAt" : Date | Null,
  "deletedAt" : Date | Null
}
```

### 특정 유저의 포스트를 불러옴
`GET /user/:userid/posts`

```js
[
  {
    "id" : Number,
    "contents" : String,
    "title" : String,
    "userid" : Number,
    "createdAt" : Date | Null,
    "updatedAt" : Date | Null,
    "deletedAt" : Date | Null
  }
]
```

### 특정 유저의 프로필을 수정함
`POST /user/edit`

```js
// Request Body
{
  "profile" : String, 
  "githubLink" : String, 
  "name" : String 
}
// Response Body
{
  // User Object
}
```

### 로그인을 시도함
`POST /login`

```js
// Request Body
{
  "email": String,
  "passwd": String,
}

// Response Body
{
  // User Object
  // Auth Token
}
```

### 로그아웃
`POST /logout`

```js
204
```

### 회원가입
`POST /register`

```js
// Request Body
{
  "email": String,
  "passwd": String,
  "name": String
}

// Response Body
{
  // User Object
}
```

### 로그인된 사용자의 정보를 가져올 수 있음
`POST /me`

```js
// Response Body
{
  // User Object
}
```