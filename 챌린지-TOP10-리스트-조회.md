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
    {
    "status": 200,
    "success": true,
    "message": "top10 챌린지 리스트 조회 성공했습니다.",
    "data": [
        {
            "challengeIdx": 2,
            "name": "화장품",
            "explanation": "화장품",
            "image": "1",
            "count": 5,
            "category": "1",
            "creator": 2
        },
        {
            "challengeIdx": 3,
            "name": "Challenge Example1",
            "explanation": "Challenge Example1",
            "image": "1",
            "count": 5,
            "category": "2",
            "creator": 3
        },
        {
            "challengeIdx": 4,
            "name": "Challenge Example2",
            "explanation": "Challenge Example2",
            "image": "1",
            "count": 3,
            "category": "3",
            "creator": 4
        },
        {
            "challengeIdx": 1,
            "name": "텀블러 챌린지",
            "explanation": "텀블러",
            "image": "1",
            "count": 2,
            "category": "1",
            "creator": 1
        },
        {
            "challengeIdx": 5,
            "name": "Challenge Example3",
            "explanation": "Challenge Example3",
            "image": "1",
            "count": 1,
            "category": "4",
            "creator": 5
        },
        {
            "challengeIdx": 6,
            "name": "Challenge Example4",
            "explanation": "Challenge Example4",
            "image": "1",
            "count": 1,
            "category": "5",
            "creator": 6
        },
        {
            "challengeIdx": 7,
            "name": "Challenge Example5",
            "explanation": "Challenge Example5",
            "image": "1",
            "count": 1,
            "category": "3",
            "creator": 7
        },
        {
            "challengeIdx": 8,
            "name": "빨대",
            "explanation": "빨대",
            "image": "1",
            "count": 0,
            "category": "4",
            "creator": 8
        }
    ]
}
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