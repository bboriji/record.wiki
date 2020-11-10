## API 명세

### 전체 포스트를 불러옴 
`GET /posts`

```json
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


```json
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

```json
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
`GET /user/:id/posts`

```json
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