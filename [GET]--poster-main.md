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

 # 아직 수정 중!!!!!!!!!!!잠시만요!!!!!!!!
#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "success",
     "data": { 
         "poster_image" : "https://github.com/SOPT-26th-Android-Joint-Seminar-F/JointSeminar/blob/master/app/src/main/res/drawable-hdpi/mainview_img_poster.png",
         "keyword_arr": [
           {
               "keyword1": "스릴러"
            },
           {
               "keyword2": "스릴러"
           },
           {
                "keyword3": "스릴러"
            },
            {
                "keyword4": "스릴러"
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