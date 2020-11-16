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

### 본인을 확인함
`POST /me`

```js
// Response Body
{
  // User Object
}
```