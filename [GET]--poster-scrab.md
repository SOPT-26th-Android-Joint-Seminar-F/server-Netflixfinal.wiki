### ㅤ

| 메소드 | 경로                                        | 설명      |
| ------ | ------------------------------------------- | --------- |
| GET    | /poster/scrab| 내가 찜한 콘텐츠 |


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
| poster_image    | 포스트 이미지 |String|


#### ㅤ
## Response

### < Success >
```json
{
    "status": 200,
    "success": true,
    "message": "내가 찜한 포스트 불러오기 성공",
    "data": [
        {
            "scrab_image": "https://github.com/SOPT-26th-Android-Joint-Seminar-F/JointSeminar/blob/master/app/src/main/res/drawable-hdpi/mainview_img_poster.png"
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