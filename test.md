## 상세 API 명세
- [Auth](#auth)
- [Users](#users)
- [News](#news)
- [Bookmarks](#bookmarks)
- [Comments](#comments)
- [Supports](#supports)

## **요청 헤더**
|헤더명|설명|
|------|---|
|Authorization|인증 시 발급받은 token<br/>`Bearer {token}`|
|Content-Type|Request body content type 지정<br/>ex) `application/json`|

## **오류 코드**
|필드명|설명|
|------|---|
|statusCode|http 상태 코드|
|requestUrl|요청한 api의 url|
|resultCode|요청한 api의 결과|
|errorList|오류 상세 정보|

## API 오류
| HttpStatusCode | ErrorMessage | Description |
|----------------|----------------|--------------------------------------|
| 400 | Bad Request | 잘못된 요청 |
| 500 | Internal server error | 서버 내부 오류 발생 |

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

<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>ErrorCode</th>
<th>ErrorMessage</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>E001</td>
<td>Unsupported empty or blank text</td>
<td>빈 문자열 or blank 문자</td>
</tr>
<tr>
<td>400</td>
<td>E002</td>
<td>Utf-8 encoding error</td>
<td>UTF-8 인코딩 에러</td>
</tr>
<tr>
<td>400</td>
<td>E003</td>
<td>Text quota Exceeded</td>
<td>문장이 기준치보다 초과 했을 경우</td>
</tr>
<tr>
<td>400</td>
<td>E100</td>
<td>Insufficient valid sentence</td>
<td>유효한 문장이 부족한 경우</td>
</tr>
<tr>
<td>400</td>
<td>E101</td>
<td>Unsupported language</td>
<td>ko,ja 가 아닌 경우</td>
</tr>
<tr>
<td>400</td>
<td>E102</td>
<td>Unsupported model</td>
<td>general, context, news 가 아닌 경우</td>
</tr>
<tr>
<td>400</td>
<td>E900</td>
<td>Unexpected error</td>
<td>예외처리가 안된 경우(Bad Request)</td>
</tr>
<tr>
<td>500</td>
<td>E501</td>
<td>Endpoint connection failed</td>
<td>엔드포인트 연결 실패</td>
</tr>
<tr>
<td>500</td>
<td>E900</td>
<td>Unexpected error</td>
<td>예외처리가 안된 오류(Server Error)</td>
</tr>
</tbody>
</table>

## Users

## News

## Bookmarks

## Comments

## Supports