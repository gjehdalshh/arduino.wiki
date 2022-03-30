### MainController
### 커뮤니티, 공지사항, 주간베스트
#### /main/home
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board | string | true |  | 게시글 고유 번호 |

#### Request HTTP Example:
```css
GET /user/join HTTP/1.1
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
| i_board_list | Number | true | | 게시판 종류 고유 번호 |
| board_list_nm | string | true | | 게시판 이름 |
| board_title | string | true | | 게시글 제목 |
| i_user | Number | true | | 사용자 고유 번호 |
| m_dt | Date | true | current_timestamp() | 수정 시간 |
| favoriteBoard | Number | true |  | 좋아요 수 |


#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "i_board_list" : 2,
   "board_list_nm" : "공지사항",
   "board_title" : "긴급점검 공지",
   "i_user" : 1,
   "m_dt" : "2022-02-16 16:49:06",
   "favoriteBoard" : 35
}
```
<br></br>
### 네비게이션
#### /main/home
### Request
#### Request Field:
| 필드명 | 타입 | 필수값 | 양식 | 설명 |
|:---|:---|:---|:---| :--- |
| i_board_list | string | true |  | 게시판 종류 고유 번호 |

#### Request HTTP Example:
```css
GET /main/home HTTP/1.1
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
| i_board_list | Number | true | | 게시판 종류 고유 번호 |
| board_list_nm | string | true | | 게시판 이름 |
| board_id | string | true | | 게시판 종류 |
| board_order | Number | true | | 메인, 서브 게시판 분류 |

#### Response HTTP Example:
```css
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
   "i_board_list" : 2,
   "board_list_nm" : "공지사항",
   "board_id" : 1,
   "board_order" : 0
}
```