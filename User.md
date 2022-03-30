### UserController
### 회원가입
#### /user/join
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| user_id | string | true | email 형식 | 사용자 아이디 |
| user_pw | string | true | bcrypt | 사용자 패스워드 |
| user_chkPw | string | true | | 사용자 패스워드확인 |
| user_nm | string | true | | 사용자 이름 |
| user_phone | string | true | - 없이 작성 | 사용자 전화번호 |
#### Request HTTP Example:
```css
POST /user/join HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"user_id" : "admin@naver.com",
	"user_pw" : "admin1",
	"user_chkPw" : "admin1",
	"user_nm" : "어드민",
	"user_phone" : "01011111111"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| resultCode | string | true | | 결과 코드 |
| message | string | true | | 결과 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 201 Created
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 201,
	"stateMessage" : "Created",
	"resultCode" : "result",
	"message" : "회원가입이 성공하였습니다."
}
```
<br></br>
### 로그인
#### /user/login
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| user_id | string | true | email 형식 | 사용자 아이디 |
| user_pw | string | true | bcrypt | 사용자 패스워드 |
#### Request HTTP Example:
```css
POST /user/login HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"user_id" : "admin@naver.com",
	"user_pw" : "admin1"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| resultCode | string | true | | 결과 코드 |
| message | string | true | | 결과 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 200,
	"stateMessage" : "OK",
	"resultCode" : "result",
	"message" : "로그인이 성공하였습니다."
}
```
<br></br>
### 아이디 찾기
#### /user/findId
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| user_nm | string | true |  | 사용자 이름 |
| user_ph | string | true | - 없이 작성 | 사용자 전화번호 |
#### Request HTTP Example:
```css
POST /user/fineId HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"user_nm" : "어드민",
	"user_ph" : "01012345678"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| resultCode | string | true | | 결과 코드 |
| message | string | true | | 결과 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 200,
	"stateMessage" : "OK",
	"resultCode" : "result",
	"message" : "data.result.user_nm 님의 아이디는 data.result.user_id 입니다."
}
```
<br></br>
### 비밀번호 찾기
#### /user/findPw
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| user_nm | string | true |  | 사용자 이름 |
| user_ph | string | true | - 없이 작성 | 사용자 전화번호 |
| user_id | string | true | 이메일 형식 | 사용자 아이디 |
#### Request HTTP Example:
```css
POST /user/findPw HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"user_nm" : "어드민",
	"user_ph" : "01012345678"
	"user_id" : "admin@naver.com"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| resultCode | string | true | | 결과 코드 |
| message | string | true | | 결과 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 200,
	"stateMessage" : "OK",
	"resultCode" : "result",
	"message" : "이메일의 보안 코드를 확인해주세요."
}
```
<br></br>
### 비밀번호 변경
#### /user/changePw
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true |  | 사용자 고유 번호 |
| newPw | string | true |  | 사용자 새 비밀번호 |
| newChkPw | string | true |  | 사용자 새 비밀번호 확인 |
#### Request HTTP Example:
```css
PATCH /user/changePw HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1,
	"newPw" : "admin2"
	"newChkPw" : "admin2"
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| resultCode | string | true | | 결과 코드 |
| message | string | true | | 결과 메세지 |
#### Response HTTP Example:
```css
HTTP/1.1 201 Created
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 201,
	"stateMessage" : "Created",
	"resultCode" : "result",
	"message" : "비밀번호가 변경되었습니다."
}
```
<br></br>
### 회원 정보 페이지
#### /user/myProfile
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true |  | 사용자 고유 번호 |
#### Request HTTP Example:
```css
GET /user/myProfile HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true | | 사용자 고유 번호 |
| user_nm | string | true | | 사용자 이름 |
| user_id | string | true | email 형식 | 사용자 아이디 |
| user_pw | string | true | | 사용자 비밀번호 |
| user_phone | string | true | - 없이 작성 | 사용자 전화번호 |
| user_img | string | true | | 사용자 이미지 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"i_user" : 1,
	"user_nm" : "어드민",
	"user_id" : "admin@naver.com",
	"user_pw" : "admin1"
	"user_phone" : "01012345678",
	"user_img" : "img.jpg"
}
```
<br></br>
### 내 글 목록
#### jsp mapping /user/myList
#### /user/myPosts
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true |  | 사용자 고유 번호 |
#### Request HTTP Example:
```css
GET /user/myPosts HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true | | 사용자 고유 번호 |
| i_board | Number | true | | 게시글 고유 번호 |
| i_board_list | Number | true |  | 게시판 종류 고유 번호 |
| board_list_nm | string | true | | 게시판 제목 |
| board_title | string | true | | 게시글 제목 |
| board_hit | string | true | | 게시글 조회수 |
| m_dt | Date | true | current_timestamp() | 수정 시간 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"i_user" : 1,
	"i_board" : 1,
	"i_board_list" : 1,
	"board_list_nm" : "공지사항",
	"board_title" : "테스트 공지사항입니다."
	"board_hit" : 4,
	"m_dt" : "2021-11-16 16:37:36"
}
```
<br></br>
### 실전 기록
#### jsp mapping /user/myList
#### /user/records
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true |  | 사용자 고유 번호 |
#### Request HTTP Example:
```css
GET /user/records HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true | | 사용자 고유 번호 |
| i_score | Number | true | | 점수 고유 번호 |
| music_score | Number | true |  | 점수 기록 |
| r_dt | string | true | current_timestamp() | 작성 시간 |
| i_music | Number | true | | 음악 고유 번호 |
| music_title | string | true | | 음악 제목 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"i_user" : 1,
	"i_score" : 1,
	"music_score" : 1,
	"r_dt" : "2021-11-16 16:37:36",
	"i_music" : 1,
	"music_title" : "TOMBOY"
}
```
<br></br>
### 스크랩
#### jsp mapping /user/myList
#### /user/storage
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true |  | 사용자 고유 번호 |
#### Request HTTP Example:
```css
GET /user/storage HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
	"i_user" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_user | Number | true | | 사용자 고유 번호 |
| board.i_user | Number | true | | 게시글 작성자 고유 번호 |
| board.user_nm | string | true | | 게시글 작성자 이름 |
| i_board | Number | true | | 게시글 고유 번호 |
| board_title | Number | true |  | 게시글 제목|
| m_dt | string | true | current_timestamp() | 수정 시간 |
| board_hit | string | true | | 게시글 조회수 |
| count(i_favorite_board) | Number | true | | 게시글 좋아요 수 |
| count(i_board_cmt) | Number | true | | 게시글 댓글 수 |
#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"i_user" : 1,
	"board.i_user" : 1,
	"board.user_nm" : "어드민",
	"i_board" : 1,
	"board_title" : "공지사항입니다.",
	"m_dt" : "2021-11-16 16:37:36"
	"board_hit" : 1,
	"count(i_favorite_board)" : 1,
	"count(i_board_cmt)" : 1
}
```