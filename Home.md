var param = {
		user_id: id.value,
		user_pw: pw.value,
		user_chkPw: chkPw.value,
		user_nm: name.value,
		user_nick: nick.value,
		user_phone: phone.value
	}



# Arduino Project V.1 API Document
## 소개
##### 아두이노 프로젝트 API 문서입니다.
##### 본 프로젝트는 청각 장애인들의 위한 재활을 목적으로 하여 아두이노와 연동하여 진행하는 프로젝트입니다.  
<br></br>
## 공통사항
### Domain
| 환경 | 도메인 |
|:---:|:---:|
| Tomcat 개발서버 | `http://localhost:8090` |
| WAS 배포 서버 | `http://3.35.247.152:8080` |

<br></br>
### Base header
| 이름 | 입력 | 필수값 | 설명 |
|:---|:---|:---|:---|
| Accept | `appication/json;charset=UTF-8` | true | |
| Content-Type | `appication/json;charset=UTF-8` | true | |
| Url | `appication/json;charset=UTF-8` | true | |
<br></br>
### UserController
### 회원가입
#### /user/join
<br></br>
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
POST /user/login HTTP/1.1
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
HTTP/1.1 200 OK
Content-Type: application/json;charset-UTF-8
{
	"stateCode" : 200,
	"stateMessage" : "OK",
	"resultCode" : "result",
	"message" : "회원가입이 성공하였습니다."
}
```