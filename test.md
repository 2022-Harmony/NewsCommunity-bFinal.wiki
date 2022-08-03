- Table of Content

[Auth](##Auth)

## **요청 헤더**
|헤더명|설명|
|------|---|
|Authorization|인증 시 발급받은 token<br/>`Bearer {token}`|
|Content-Type|Request body content type 지정<br/>ex) `application/json`|

## **오류 코드**
|변수명|설명|
|------|---|
|statusCode|http 상태 코드|
|requestUrl|요청한 api의 url|
|resultCode|요청한 api의 결과|
|errorList|오류 상세 정보|

ex) 
```
{
  "statusCode": "400 BAD_REQUEST",
  "requestUrl": "/api/news/views/1",
  "resultCode": "FAIL",
  "errorList": [
    {
      "field": "invalid Error",
      "code": "N402",
      "message": "존재하지 않는 newsId에 대해 요청했습니다.",
      "invalidValue": "newsId: 1"
    }
  ]
}
```
## Auth