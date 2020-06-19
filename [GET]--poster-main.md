### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /poster/main| 메인 상단 이미지 조회|



### ㅤ
## Request Body
| 변수명 | 설명                                        | 타입      |
| ------ | ------------------------------------------- | --------- |
| poster_image    | 메인 상단 이미지 조회|String|
| keyword1    | 키워드1 |String|
| keyword2    | 키워드2 |String|
| keyword3    | 키워드3 |String|
| keyword4    | 키워드4 |String|

#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "메인 포스트 불러오기 성공",
    "data" : [
        {
             "poster_image" : "https://github.com/SOPT-26th-Android-Joint-Seminar-F/JointSeminar/blob/master/app/src/main/res/drawable-hdpi/mainview_img_poster.png\n",
             "keyword1": "긴장감 넘치는",
             "keyword2": "흥미진진",
             "keyword3": "스릴러",
             "keyword4": "멀티캐스팅"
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