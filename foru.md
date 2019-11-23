# Request

## URL
[GET] ~/home/foru

## Header
```
```
## Body
```
```
# Response

## Body

**SUCCESS**


| 변수 | 타입 | 설명 |
|:-------:|:-------:|:-------:|
|status |Int   |상태 코드     |
|success |Boolean |성공 여부     |
|message |String   |실행 결과    |
|data    |JSON Array |응답 데이터     |]

foru

| 변수 | 타입 | 설명 |
|:-------:|:-------:|:-------:|
|thumbnail |String   |앨범 커버     |
|title |String   |곡 제목     |
|singer |String   |가수    |
|likeNum |Int   |좋아요 숫자     |
|isLike |Boolean   |좋아요 여부     |]

```
{
    "status": 200,
    "success": true,
    "message": "포유 곡 리스트 조회 성공",
    "data" : {
    		{
    			"thumbnail" : "https://images.genius.com/5c4ee5e3fee546bf18dbd74170fa5699.1000x1000x1.jpg",
    			"title" : "Sims",
    			"singer" : "Lauv",
    			"likeNum" : 123,
    			"isLike" : true
    		},
    		{
    			"thumbnail" : "https://images.genius.com/b0f1f0fb4503946b147cf94fd591adc5.1000x1000x1.jpg",
    			"title" : "New Hope Club, Danna Paola",
    			"singer" : "Know Me Too Well",
    			"likeNum" : 1203,
    			"isLike" : false
    		}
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
    "message": "서버 내부 에러"
}
```

