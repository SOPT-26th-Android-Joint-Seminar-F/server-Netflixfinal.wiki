### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /poster/playlist| 나의 플레이리스트 정보|


### ㅤ
## Request Header

```json
{
    "token": "dflmbldvkfvmlkdzmfc;zls,dc;l,x;l"
}
```


### ㅤ
## Request Body
| 변수명 | 설명                                        | 타입      |
| ------ | ------------------------------------------- | --------- |
| user_name    | 유저 이름 |String|
| folder_name | 폴더 이름|String|
| count | 플레이리스트 개수 |INT|
| date | 날짜|String|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "success",
     "data": { 
         "user_name" : "김땡땡",
         "folder_arr": [
           {
               "folder_name": "차에서",
               "count" : 3,
               "date" : "2020.05.30"
            },
           {
               "folder_name": "집에서",
               "count" : 5,
               "date" : "2020.05.31"
           }
         ]

}
```

#### ㅤ
### < Fail >


-잘못된 요청

```json
{
    "status": 500,
    "message": "false"
}
```


### ㅤ
### ㅤ