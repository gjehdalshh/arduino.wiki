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

```css
POST /user/login HTTP/1.1
Content-Type: application/json;charset-UTF-8
Accept: application/json;charset-UTF-8
Host: localhost

{
	"id" : "gjehdalshh@naver.com",
	__"user_nm"__ : "gjehdals"
}
```
<span style="color:yellow">노란 글씨입니다.</span>