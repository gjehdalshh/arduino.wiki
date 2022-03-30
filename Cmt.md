### CmtController
### 댓글 작성
#### /main/menu/{1}
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true | | 사용자 고유 번호 |
| i_board | Number | true | | 게시글 고유 번호 |
| bundle_ctnt | string | true | | 댓글 내용 |
| bundle_id | Number | true | | 메인 댓글 고유 번호 |
| bundle_order | Number | true | | 메인, 서브 댓글 구분 |
| bundle_secret_state | Number | true | | 공개, 비밀 댓글 구분 |
#### Request HTTP Example:
```css
POST /favoriteBoard HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1,
	"i_board" : 1,
	"bundle_ctnt" : "첫번째 댓글",
	"bundle_id" : 1,
	"bundle_order" : 1,
	"bundle_secret_state" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 201 Created
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 201,
	"stateMessage" : "Created"
}
```
<br></br>
### 댓글 삭제
#### /main/menu/{1}
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_cmt | Number | true | | 사용자 고유 번호 |
#### Request HTTP Example:
```css
DELETE /favoriteBoard HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_cmt" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 204 No Content
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 204,
	"stateMessage" : "No Content"
}
```