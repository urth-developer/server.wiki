## 챌린지 TOP10 리스트 정보 조회

> 선필

| 메소드 | 경로                 | 설명                           |
| ------ | -------------------- | ------------------------------ |
| GET    | urth/challenge/top10 | 챌린지 top 10 리스트 정보 조회 |

#### 요청 헤더

```
Content-Type: application/json

```

#### 응답 바디

**챌린지 top10 리스트 조회 성공**

```json
   {
    "status": 200,
    "success": true,
    "message": "top10 챌린지 리스트 조회 성공했습니다.",
    "data": [
        {
            "challengeIdx": 3,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "Challenge Example1",
            "count": 7,
            "creator": "id3"
        },
        {
            "challengeIdx": 1,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "텀블러 챌린지",
            "count": 5,
            "creator": "id1"
        },
        {
            "challengeIdx": 2,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "화장품",
            "count": 5,
            "creator": "id2"
        },
        {
            "challengeIdx": 4,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "Challenge Example2",
            "count": 3,
            "creator": "id4"
        },
        {
            "challengeIdx": 5,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "Challenge Example3",
            "count": 1,
            "creator": "id5"
        },
        {
            "challengeIdx": 6,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "Challenge Example4",
            "count": 1,
            "creator": "id15@example.com"
        },
        {
            "challengeIdx": 7,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "Challenge Example5",
            "count": 1,
            "creator": "id6@example.com"
        },
        {
            "challengeIdx": 8,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1559915168292.jpeg",
            "name": "빨대",
            "count": 0,
            "creator": "id8@example.com"
        },
        {
            "challengeIdx": 9,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1562855779792.png",
            "name": "123",
            "count": 0,
            "creator": null
        },
        {
            "challengeIdx": 10,
            "image": "https://sopt24.s3.ap-northeast-2.amazonaws.com/1562864365044.jpg",
            "name": "제목입니다",
            "count": 0,
            "creator": null
        }
    ]
}
```


**DB 에러**

```json
{
    "status" : 600,
    "message" : "데이터베이스 에러",
    "data" : null
}
```

**INTERNAL SERVER ERROR**

```json
{
    "status" : 500,
    "message" : "서버 내부 에러",
    "data" : null
}
```