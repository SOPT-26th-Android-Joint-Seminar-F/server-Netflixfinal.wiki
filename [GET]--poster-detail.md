### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /poster/detail|시청 중인 콘텐츠 상세정보 |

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
| detail_image    |시청중인 콘텐츠 포스터|String|
| detail_keyword1    | 시청 중인 콘텐츠 키워드1|String|
| detail_keyword2    | 시청 중인 콘텐츠 키워드2|String|
| detail_keyword3    | 시청 중인 콘텐츠 키워드3|String|
| detail_keyword4    | 시청 중인 콘텐츠 키워드4|String|
| detail_season    | 시청 중인 콘텐츠 시즌|String|
| detail_contents_per    | 시청 중인 콘텐츠 시청률|int|
| date    | 최근 시청날짜 |String|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "message": "success",
     "data": { 
         "detail_contents": [
           {
               "detail_image" : "https://github.com/SOPT-26th-Android-Joint-Seminar-F/JointSeminar/blob/master/app/src/main/res/drawable-hdpi/contentsview_img_heartsignal.png
"
            },
           {
               "detail_keyword1": "예능"
           },
           {
               "detail_keyword2": "예능"
           },
           {
               "detail_keyword3": "예능"
           },
           {
               "detail_keyword4": "예능"
           },
           {
               "detail_season": "시즌1:10회"
           },
           {
                "detail_contents_per": "80"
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