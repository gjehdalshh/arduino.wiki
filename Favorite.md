### FavoriteController
### 게시글 좋아요
#### /favoriteBoard
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true | | 사용자 고유 번호 |
| i_board | Number | true | | 게시글 고유 번호 |
#### Request HTTP Example:
```css
POST /favoriteBoard HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1,
	"i_board" : 1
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
### 댓글 좋아요
#### /favoriteCmt
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true | | 사용자 고유 번호 |
| i_cmt | Number | true | | 댓글 고유 번호 |
#### Request HTTP Example:
```css
POST /favoriteBoard HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1,
	"i_board" : 1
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