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
    "status" : 200,
    "message" : "top10 챌린지 리스트 조회 성공했습니다.",
    "data" : [
      {
        "challengeIdx": "챌린지 IDX",
        "name":"챌린지 이름",
        "category":"챌린지 카테고리",
        "explanation" :"챌린지 설명",
        "image":"챌린지 이미지",
        "count":"해당 챌린지 유저 인증 횟수"
      },
      {
         "challengeIdx": "챌린지 IDX",
        "name":"챌린지 이름",
        "category":"챌린지 카테고리",
        "explanation" :"챌린지 설명",
        "image":"챌린지 이미지",
        "count":"해당 챌린지 유저 인증 횟수"
      },
      {
         "challengeIdx": "챌린지 IDX",
        "name":"챌린지 이름",
        "category":"챌린지 카테고리",
        "explanation" :"챌린지 설명",
        "image":"챌린지 이미지",
        "count":"해당 챌린지 유저 인증 횟수"
        
      }
      ...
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