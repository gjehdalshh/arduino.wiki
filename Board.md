### BoardController
### 게시판
#### /main/menu/notice and /main/menu/community etc..
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | string | true |  | 게시글 고유 번호 |

#### Request HTTP Example:
```css
GET /main/menu/{board_list_nm} HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true | | 게시판 종류 |
| board_list_nm | string | true | | 게시판 이름 |
| board_title | string | true | | 게시글 제목 |
| board.i_user | Number | true | | 게시글 작성자 고유 번호 |
| board.user_nm | string | true | | 게시글 작성자 이름 |
| m_dt | Date | true | current_timestamp() | 수정 시간 |
| count(i_favorite_board) | Number | true |  | 게시글 좋아요 수 |
| board_hit | Number | true | | 조회수 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "i_board_list" : 2,
   "board_list_nm" : "공지사항",
   "board_title" : "긴급점검 공지",
   "board.i_user" : 1,
   "board.user_nm" : "어드민"
   "m_dt" : "2022-02-16 16:49:06"
   "count(i_favorite_board)" : 35,
   "board_hit" : 216
}
```
<br></br>
### 게시글 작성화면
#### /main/menu/{board_list_nm}/newpost
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true |  | 게시판 고유 번호 |

#### Request HTTP Example:
```css
GET /main/menu/{board_list_nm}/newpost HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board_list" : 2
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| board_list_nm | string | true | | 게시판 이름 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "board_list_nm" : "공지사항",
}
```
<br></br>
### 게시글 등록
#### /main/menu/{board_list_nm}
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true |  | 게시판 고유 번호 |
| board_title | string | true |  | 게시글 제목 |
| board_ctnt | string | true |  | 게시글 내용 |
| session.i_user | Number | true |  | 사용자 고유 번호 |

#### Request HTTP Example:
```css
POST /main/menu/{board_list_nm} HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board_list" : 2 ,
   "board_title" : "긴급점검 공지" ,
   "board_ctnt" : "서버 문제로 인해 긴급점검 예정입니다." ,
   "session.i_user" : 1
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
   "message" : "등록완료"
}
```
<br></br>
### 게시글 수정 불러오기
#### /main/menu/{board_list_nm}/{i_board}
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | Number | true |  | 게시글 고유 번호 |
| session.i_user | Number | true |  | 사용자 고유 번호 |

#### Request HTTP Example:
```css
GET /main/menu/{board_list_nm}/{i_board} HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : 1,
   "session.i_user" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board| Number | true |  | 게시글 고유 번호 |
| i_board_list | Number | true |  | 게시판 고유 번호 |
| board_list_nm | Number | true |  | 게시판 이름 |
| board_title | string | true |  | 게시글 제목 |
| board_ctnt | string | true |  | 게시글 내용 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "i_board" : 1,
   "i_board_list" : 2,
   "board_list_nm" : "공지사항",
   "board_title" : "긴급점검 공지",
   "board_ctnt" : "서버 문제로 인해 긴금점검 예정입니다."
}
```
<br></br>
### 게시글 수정 등록하기
#### /main/menu/{board_list_nm}/{i_board}
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | Number | true |  | 게시판 종류 |
| board_title | string | true |  | 게시글 제목 |
| board_ctnt | string | true |  | 게시글 내용 |
| session.i_user | Number | true |  | 사용자 고유 번호 |

#### Request HTTP Example:
```css
PUT /main/menu/{board_list_nm}/{i_board} HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
  "i_board_list" : 2,
   "board_title" : "긴급점검 공지",
   "board_ctnt" : "서버 문제 긴급점검 완료했습니다.",
   "session.i_user" : 1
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
   "stateCode" : 200,
   "stateMessage" : "OK",
   "resultCode" : "result",
   "message" : "게시글이 수정되었습니다."
}
```
<br></br>
### 게시글 삭제
#### /main/menu/{board_list_nm}/{i_board}
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | Number | true |  | 게시글 고유 번호 |

#### Request HTTP Example:
```css
DELETE /main/menu/{board_list_nm}/{i_board} HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| stateCode | Number | true | | 상태 코드 |
| stateMessage | string | true | | 상태 메세지 |
| message | string | true | | 결과 메세지 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "stateCode" : 200,
   "stateMessage" : "OK",
   "message" : "게시글이 삭제되었습니다."
}
```
<br></br>
### 게시글 상세페이지
#### /main/menu/{board_list_nm}/{i_board}
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | Number | true |  | 게시글 고유 번호 |

#### Request HTTP Example:
```css
GET /main/menu/{board_list_nm}/{i_board} HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost
{
   "i_board" : 1
}
```
### Response
#### Response Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| board_title | string | true | | 게시글 제목 |
| board_ctnt | string | true | | 게시글 내용 |
| i_board_list | Number | true | | 게시판 고유 번호 |
| board_list_nm | string | true | | 게시판 이름 |
| board_hit| Number | true | | 조회수 |
| m_dt | string | true | current_timestamp() | 수정 시간 |
| board.i_user | Number | true | | 게시글 작성자 고유 번호 |
| board.user_nm | string | true | | 게시글 작성자 이름 |
| count(i_favorite_board) | Number | true | | 게시글 좋아요 수 |
| count(i_board_storage) | Number | true | | 게시글 스크랩 수 |
| i_cmt | Number | true | | 댓글 고유 번호 |
| cmt.i_user | Number | true | | 댓글 작성자 고유 번호 |
| cmt.user_nm | string | true | | 댓글 작성자 이름 |
| cmt_ctnt | string | true | | 댓글 내용 |
| cmt_id | Number | true | | 메인 댓글 고유 번호 |
| cmt_order | Number | true | | 메인, 서브 댓글 구분 |
| cmt_secret_state | Number | true | | 공개, 비밀 댓글 구분 |
| count(i_favorite_cmt) | Number | true | | 댓글 좋아요 수 |
| session.i_user | Number | true | | 사용자 고유 번호 |


#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "board_title" : "긴급점검 공지",
   "board_ctnt" : "서버문제 긴급점검 완료했습니다",
   "i_board_list" : "2",
   "board_list_nm" : "공지사항",
   "board_hit" : "852",
   "m_dt" : "2022-02-16 18:24:52",
   "board.i_user" : "1",
   "board.user_nm" : "어드민",
   "count(i_favorite_board)" : "20",
   "count(i_board_scrap)" : "100",
   "i_cmt" : "1",
   "cmt.i_user" : "4",
   "cmt.user_nm" : "어드민",
   "cmt_ctnt" : "감사합니다",
   "cmt_id" : "1",
   "cmt_order" : "0",
   "cmt_secret_state" : "0"
   "count(i_favorite_cmt)" : "12"
   "session.i_user" : "1"
}
```