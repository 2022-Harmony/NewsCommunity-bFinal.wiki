## API 목록
- [🔐 Auth](#-auth)
- [👥 Users](#-users)
- [📰 News](#-news)
- [🔖 Bookmarks](#-bookmarks)
- [💬 Comments](#-comments)
- [🙌 Supports](#-supports)

## **요청 헤더**
|헤더명|설명|
|------|---|
|Authorization|인증 시 발급받은 token<br/>`Bearer {token}`|
|Content-Type|Request body content type 지정<br/>ex) `application/json`|

## API 오류
| HttpStatusCode | Description |
|----------------|---------------|
| 400 | 잘못된 요청 |
| 500 | 서버 내부 오류 발생 |

## **오류 코드**
|필드명|설명|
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
## 🔐 Auth
<details>
<summary>로그인</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182859068-689f62ff-171f-47a2-ba6e-985a33b43803.png)

</div>
</details>
<details>
<summary>토큰 갱신</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182647241-a94b6ba9-47d9-4832-8ca9-1913df7a43aa.png)

</div>
</details>
<details>
<summary>로그아웃</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182647307-2b5b5742-8b45-4c94-8b52-8d8b4a8630e3.png)

</div>
</details>

<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>code</th>
<th>message</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>A401</td>
<td>올바른 아이디 혹은 비밀번호가 아닙니다.</td>
<td>아이디 혹은 비밀번호가 정규식을 만족하지 못했을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A402</td>
<td>올바른 토큰이 아닙니다.</td>
<td>토큰을 확인하는 과정에서 오류가 있을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A403</td>
<td>허용 토큰 정보를 찾을 수 없습니다.</td>
<td>해당 사용자에게 지정된 토큰이 없을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A404</td>
<td>허용된 접근 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 접근 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A405</td>
<td>허용된 갱신 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 갱신 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A406</td>
<td>접근 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 접근 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A407</td>
<td>갱신 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 갱신 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A408</td>
<td>갱신 토큰을 찾을 수 없습니다.</td>
<td>갱신 토큰이 저장된 쿠키가 전달되지 않은 경우</td>
</tr>
<tr>
<td>400</td>
<td>A409</td>
<td>토큰 정보에 해당하는 사용자를 찾을 수 없습니다.</td>
<td>토큰으로 확인한 ID에 해당하는 사용자가 없을 경우</td>
</tr>
<td>500</td>
<td>-</td>
<td>-</td>
<td>서버 오류 혹은 예외 처리가 안된 경우</td>
</tr>
</tbody>
</table>

[▲ 위로 가기](#)
## 👥 Users

<details>
<summary>사용자에 권한 부여</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183059821-0a763ca6-ee2a-490d-92fd-e88bee41369b.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183071035-9b2a8c96-21c9-4c8c-af69-42981c8e297a.png)


</div>
</details>


<details>
<summary>권한 추가</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183060080-bce17073-0b16-41ef-913c-2b0835a250e3.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183070933-f2637a10-626b-4581-b385-fa3ba8abab83.png)


</div>
</details>
<details>
<summary>전체 회원 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183060205-a208479b-dca3-4e75-b45b-6163307d539a.png)

</div>
</details>
</div>
</details>
<details>
<summary>회원 가입</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183060251-c3b6b720-8515-437b-bb0f-118555809bd8.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183070747-ad0eb252-7ec4-4107-8e26-db397441a525.png)

</div>
</details>
</div>
</details>
<details>
<summary>ID 중복 확인</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183062449-c9746489-945e-47de-af4c-73c5ffde888e.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183069807-d7e8b2b8-4dbf-48a3-832b-6f01a815eafc.png)
<br/><br/>＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183062542-6ad7e009-e55e-41db-a3f1-269c72238c12.png)

</div>
</details>
</div>
</details>
<details>
<summary>인증된 사용자 ID 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183060345-96f112f1-4da5-43d3-800a-43258f234c1d.png)

</div>
</details>
<details>
<summary>프로필 정보 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183060400-b4434235-a866-4a8c-bd33-3385c58b494a.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183060888-c22c0734-957e-481a-890d-d92cf56d3f6c.png)


</div>
</details>
<details>
<summary>프로필 사진 URL 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183060459-ef2e0a41-435e-462d-b701-9328edb2050f.png)

</div>
</details>
<details>
<summary>프로필 변경</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183060674-21178071-2582-4faf-bd38-b057092433e3.png)

</div>
</details>


<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>code</th>
<th>message</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>A401</td>
<td>올바른 아이디 혹은 비밀번호가 아닙니다.</td>
<td>아이디 혹은 비밀번호가 정규식을 만족하지 못했을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A402</td>
<td>올바른 토큰이 아닙니다.</td>
<td>토큰을 확인하는 과정에서 오류가 있을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A403</td>
<td>허용 토큰 정보를 찾을 수 없습니다.</td>
<td>해당 사용자에게 지정된 토큰이 없을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A404</td>
<td>허용된 접근 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 접근 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A405</td>
<td>허용된 갱신 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 갱신 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A406</td>
<td>접근 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 접근 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A407</td>
<td>갱신 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 갱신 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A408</td>
<td>갱신 토큰을 찾을 수 없습니다.</td>
<td>갱신 토큰이 저장된 쿠키가 전달되지 않은 경우</td>
</tr>
<tr>
<td>400</td>
<td>A409</td>
<td>토큰 정보에 해당하는 사용자를 찾을 수 없습니다.</td>
<td>토큰으로 확인한 ID에 해당하는 사용자가 없을 경우</td>
</tr>
<td>500</td>
<td>-</td>
<td>-</td>
<td>서버 오류 혹은 예외 처리가 안된 경우</td>
</tr>
</tbody>
</table>

[▲ 위로 가기](#)
## 📰 News

<details>
<summary>전체 뉴스 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182859468-9e0b1528-5cb7-4191-a058-bd2b89e07a3c.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/182862560-2ddd2441-1513-4d88-a566-e2f869d38f5c.png)

</div>
</details>
<details>
<summary>뉴스 상세 정보 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182859538-e0903e49-6f68-48fc-a89b-8fccd9d63bc1.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183013423-78343f74-2d19-4005-8499-2eaaf44239e8.png)

</div>
</details>
</div>
</details>
<details>
<summary>뉴스 접근 기록</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182859585-33bf53c7-0ce7-43dd-92a7-d0e7ffa31b4f.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183071188-bc6767e7-94e2-484b-8484-944a65e8629e.png)


</div>
</details>
</div>
</details>
<details>
<summary>조회수 업데이트</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182859637-c7cfaf28-fd59-465d-bfed-3fc928caef0b.png)

</div>
</details>

<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>code</th>
<th>message</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>A401</td>
<td>올바른 아이디 혹은 비밀번호가 아닙니다.</td>
<td>아이디 혹은 비밀번호가 정규식을 만족하지 못했을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A402</td>
<td>올바른 토큰이 아닙니다.</td>
<td>토큰을 확인하는 과정에서 오류가 있을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A403</td>
<td>허용 토큰 정보를 찾을 수 없습니다.</td>
<td>해당 사용자에게 지정된 토큰이 없을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A404</td>
<td>허용된 접근 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 접근 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A405</td>
<td>허용된 갱신 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 갱신 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A406</td>
<td>접근 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 접근 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A407</td>
<td>갱신 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 갱신 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A408</td>
<td>갱신 토큰을 찾을 수 없습니다.</td>
<td>갱신 토큰이 저장된 쿠키가 전달되지 않은 경우</td>
</tr>
<tr>
<td>400</td>
<td>A409</td>
<td>토큰 정보에 해당하는 사용자를 찾을 수 없습니다.</td>
<td>토큰으로 확인한 ID에 해당하는 사용자가 없을 경우</td>
</tr>
<td>500</td>
<td>-</td>
<td>-</td>
<td>서버 오류 혹은 예외 처리가 안된 경우</td>
</tr>
</tbody>
</table>

[▲ 위로 가기](#)
## 🔖 Bookmarks
<details>
<summary>북마크 여부 확인</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182858255-104feffa-290b-4cef-b16c-880c3b3c262e.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183013981-6d34aa65-ea50-4b3b-aa31-605aa3fa5341.png)

</div>
</details>
<details>
<summary>북마크 생성</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182858378-bcfbd873-034e-4ab1-a04b-6cc8486e72a6.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183071306-d87e433a-9253-408c-b2f4-47fa9f4da145.png)


</div>
</details>
<details>
<summary>북마크 삭제</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182858442-c1ed8919-3758-440d-a231-e1b4264cf038.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183071532-e4b66eaf-345f-4a24-8967-b32cee750db1.png)

</div>
</details>
<details>
<summary>특정 회원의 북마크 일괄 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182858473-ee1f7c0a-e31f-4304-aefb-75639fe6b30f.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183014047-28ddc7f7-d321-4ed8-9cf3-b74f4d4b11f2.png)

</div>
</details>


<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>code</th>
<th>message</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>A401</td>
<td>올바른 아이디 혹은 비밀번호가 아닙니다.</td>
<td>아이디 혹은 비밀번호가 정규식을 만족하지 못했을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A402</td>
<td>올바른 토큰이 아닙니다.</td>
<td>토큰을 확인하는 과정에서 오류가 있을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A403</td>
<td>허용 토큰 정보를 찾을 수 없습니다.</td>
<td>해당 사용자에게 지정된 토큰이 없을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A404</td>
<td>허용된 접근 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 접근 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A405</td>
<td>허용된 갱신 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 갱신 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A406</td>
<td>접근 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 접근 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A407</td>
<td>갱신 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 갱신 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A408</td>
<td>갱신 토큰을 찾을 수 없습니다.</td>
<td>갱신 토큰이 저장된 쿠키가 전달되지 않은 경우</td>
</tr>
<tr>
<td>400</td>
<td>A409</td>
<td>토큰 정보에 해당하는 사용자를 찾을 수 없습니다.</td>
<td>토큰으로 확인한 ID에 해당하는 사용자가 없을 경우</td>
</tr>
<td>500</td>
<td>-</td>
<td>-</td>
<td>서버 오류 혹은 예외 처리가 안된 경우</td>
</tr>
</tbody>
</table>

[▲ 위로 가기](#)
## 💬 Comments

<details>
<summary>댓글 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183058135-086f2bd9-eac0-4c98-af0f-32c49f880f4a.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183015205-49cf12d6-9ce5-489a-9b57-c28711f8baf9.png)

</div>
</details>
<details>
<summary>프로필 페이지에서 유저가 작성한 댓글 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183043012-a852bbd2-8f2d-48b5-9765-406ef57ff017.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183015205-49cf12d6-9ce5-489a-9b57-c28711f8baf9.png)

</div>
</details>
<details>
<summary>댓글 저장</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182860306-0932e40c-4a3d-495a-9658-5b03cb076439.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183071532-e4b66eaf-345f-4a24-8967-b32cee750db1.png)

</div>
</details>
<details>
<summary>댓글 수정</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182860221-66986292-f6b6-40a5-8965-b7a812bd05e5.png)

</div>
</details>
<details>
<summary>댓글 삭제</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182860178-f9cf2001-85a9-428a-8774-d1678f080567.png)

</div>
</details>
<details>
<summary>댓글 개수 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/182860119-7a0005f9-c7af-4d52-bc05-1c009b25ba0a.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183014746-350196ad-1c02-48b3-bd4a-c81ce8acc9e9.png)

</div>
</details>

<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>code</th>
<th>message</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>A401</td>
<td>올바른 아이디 혹은 비밀번호가 아닙니다.</td>
<td>아이디 혹은 비밀번호가 정규식을 만족하지 못했을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A402</td>
<td>올바른 토큰이 아닙니다.</td>
<td>토큰을 확인하는 과정에서 오류가 있을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A403</td>
<td>허용 토큰 정보를 찾을 수 없습니다.</td>
<td>해당 사용자에게 지정된 토큰이 없을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A404</td>
<td>허용된 접근 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 접근 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A405</td>
<td>허용된 갱신 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 갱신 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A406</td>
<td>접근 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 접근 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A407</td>
<td>갱신 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 갱신 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A408</td>
<td>갱신 토큰을 찾을 수 없습니다.</td>
<td>갱신 토큰이 저장된 쿠키가 전달되지 않은 경우</td>
</tr>
<tr>
<td>400</td>
<td>A409</td>
<td>토큰 정보에 해당하는 사용자를 찾을 수 없습니다.</td>
<td>토큰으로 확인한 ID에 해당하는 사용자가 없을 경우</td>
</tr>
<td>500</td>
<td>-</td>
<td>-</td>
<td>서버 오류 혹은 예외 처리가 안된 경우</td>
</tr>
</tbody>
</table>

[▲ 위로 가기](#)
## 🙌 Supports

<details>
<summary>전체 게시글 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183077383-6b44293a-db85-4806-acca-9749daa66928.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183077451-329f46de-8cee-4184-9492-35c5b8c11f33.png)

</div>
</details>
<details>
<summary>게시글 생성</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183079064-c54894dd-9e17-4984-b7fe-53b1241146d5.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183079260-c665847d-9672-496a-9375-d12b0fae4789.png)


</div>
</details>
<details>
<summary>게시글 수정</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183078489-0f3a8cd3-a879-4b5f-9961-2a6f9fd5b085.png)

＋ Request body Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183079402-ec435aaa-57e6-4098-af07-2e06adb8d821.png)

＋ Responses Schema<br/>
게시글 식별 id<br/>![image](https://user-images.githubusercontent.com/101458083/183078643-e8570687-af8b-40f3-a7f0-052e47af7256.png)

</div>
</details>
<details>
<summary>게시글 삭제</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183078090-24cf23d3-9318-4843-8931-06b93312592a.png)

＋ Responses Schema<br/>
게시글 식별 id<br/>![image](https://user-images.githubusercontent.com/101458083/183078806-b9598e86-c1cf-4f6d-86eb-846a71d57978.png)

</div>
</details>
<details>
<summary>사용자의 게시글 조회</summary>
<div markdown="1">

![image](https://user-images.githubusercontent.com/101458083/183077834-94b160d7-2ebc-404a-bab2-d00df849fbfd.png)

＋ Responses Schema<br/>
![image](https://user-images.githubusercontent.com/101458083/183077451-329f46de-8cee-4184-9492-35c5b8c11f33.png)

</div>
</details>


<table>
<thead>
<tr>
<th>HttpStatusCode</th>
<th>code</th>
<th>message</th>
<th>Description</th>
</tr>
</thead>
<tbody>
<tr>
<td>400</td>
<td>A401</td>
<td>올바른 아이디 혹은 비밀번호가 아닙니다.</td>
<td>아이디 혹은 비밀번호가 정규식을 만족하지 못했을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A402</td>
<td>올바른 토큰이 아닙니다.</td>
<td>토큰을 확인하는 과정에서 오류가 있을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A403</td>
<td>허용 토큰 정보를 찾을 수 없습니다.</td>
<td>해당 사용자에게 지정된 토큰이 없을 경우</td>
</tr>
<tr>
<td>400</td>
<td>A404</td>
<td>허용된 접근 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 접근 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A405</td>
<td>허용된 갱신 토큰이 아닙니다.</td>
<td>해당 사용자에게 지정된 갱신 토큰과 다를 경우</td>
</tr>
<tr>
<td>400</td>
<td>A406</td>
<td>접근 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 접근 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A407</td>
<td>갱신 토큰이 만료되었습니다.</td>
<td>유효 기간이 지난 갱신 토큰이 전달된 경우</td>
</tr>
<tr>
<td>400</td>
<td>A408</td>
<td>갱신 토큰을 찾을 수 없습니다.</td>
<td>갱신 토큰이 저장된 쿠키가 전달되지 않은 경우</td>
</tr>
<tr>
<td>400</td>
<td>A409</td>
<td>토큰 정보에 해당하는 사용자를 찾을 수 없습니다.</td>
<td>토큰으로 확인한 ID에 해당하는 사용자가 없을 경우</td>
</tr>
<td>500</td>
<td>-</td>
<td>-</td>
<td>서버 오류 혹은 예외 처리가 안된 경우</td>
</tr>
</tbody>
</table>

[▲ 위로 가기](#)