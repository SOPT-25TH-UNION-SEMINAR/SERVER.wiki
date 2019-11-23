# Request

## URL
[GET] ~/home/library

## Header

## Body

# Response

## Body

**SUCCESS**

| 변수 | 타입 | 설명 |
|:-------:|:-------:|:-------:|
|status |Int   |상태 코드     |
|success |Boolean |성공 여부     |
|message |String   |실행 결과    |
|data    |JSON Array |응답 데이터     |]

songs

| 변수 | 타입 | 설명 |
|:-------:|:-------:|:-------:|
|thumbnail |String   |앨범 커버     |
|title |String   |곡 제목     |
|singer |String   |가수    |
|isLiked |Boolean   |좋아요 여부     |]

```
{
    "status": 200,
    "success": true,
    "message": "만화 전체 조회 성공",
    "data" : {
          {
             "comics_idx" : 1,
             "title" : "만화 제목",
             "writer" : "작가 이름",
             "likes" : 123,
             "thumbnail" : "https://imageUrl.com/image.png",
             "datetime" : "2018.09.12 19:00:23",
             "isfinished" : false
          },
          {
             "comics_idx" : 2,
             "title" : "조의 영역",
             "writer" : "조석",
             "likes" : 19200,
             "thumbnail" : "https://imageUrl.com/image.png",
             "datetime" : "2018.09.12 19:00:23",
             "isfinished" : false
          }
          ]
}
```

**FAIL : 파라미터 값이 잘못된 경우**
```
{
    "status": 400,
    "success": false,
    "message": "파라미터 값이 잘못 되었습니다."
}
```
**FAIL : 서버 내부 에러**
```
{
    "status": 500,
    "success": false,
    "message": "서버 내부 에러로 인해 조회를 실패했습니다."
}
```