### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /poster/current|시청 중인 콘텐츠 조회 |

## Request Header

```json
{
    "token": "aljhfalfgegjhajzsgagvzfbdstdmndgzfbvsDJGneskjnfqr"
}
```


### ㅤ
## Request Body
| 변수명 | 설명                                        | 타입      |
| ------ | ------------------------------------------- | --------- |
| current_contents    | 시청 중인 콘텐츠 정보(배열이름)|String|
| current_image    | 시청 중인 콘텐츠 이미지|String|
| current_season    | 시청 중인 콘텐츠 시즌|String|
| current_contents_per    | 시청 중인 콘텐츠 시청률|int|
| user_name    | 사용자 이름 |String|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "success",
     "data": { 
         "user_name" : "park",
         "current_contents": [
           {
               "current_image" : "https://github.com/SOPT-26th-Android-Joint-Seminar-F/JointSeminar/blob/master/app/src/main/res/drawable-hdpi/mainview_img_poster.png"
            },
           {
               "current_season": "시즌1:10회"
           },
           {
                "current_contents_per": "80"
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