# 개요
프론트엔드와 백엔드 간 API 통신 규격을 정의한 문서입니다. 각 API에 대한 상세한 설명을 적어놓았습니다.

# 쓰레기통 문의 API
## API 요청 주소

| HTTPS (**POST**) |
|:----------------:|
| https://findbin.uiharu.dev/app/api/inquiry/api.php |

## 요청 헤더
| 헤더명 | 설명 |
|:-----:|:----:|
| `Content-Type` | 바이너리 전송 형식<br>`Content-Type: application/json` |

## 필요 키 값
| 키 이름        | 필수 여부 | 설명 | 비고 |
|:-----------------:|:----:|:----:|:----:|
|  `Affiliation1`   |  필수 | 시/도 | 문자로 전송|
|  `Affiliation2`   |  필수 | 시/군/구 | 문자로 전송 |
|  `Latitude`       |  필수 | 위도값 | 소수점 8자리 이내로 전송 |
|  `Longitude`      |  필수 | 경도값 | 소수점 8자리 이내로 전송 |
|  `Category`       |  필수 | 분류 | 문자로 전송 |
|  `Contents`       |  필수 | 문의 내용 | 문자로 전송 |
|  `File1`          |  선택 | 이미지1 | `jpg`, `jpeg`, `png`만 허용 |
|  `File2`          |  선택 | 이미지2 | `jpg`, `jpeg`, `png`만 허용 |
|  `File3`          |  선택 | 이미지3 | `jpg`, `jpeg`, `png`만 허용 |
|  `Email`          |  필수 | 이메일 | 이메일 형식에 맞게 전송. 서버에서 검증 안함 |

# 앱 문의 API
## API 요청 주소

| HTTPS (**POST**) |
|:----------------:|
| https://findbin.uiharu.dev/app/api/AppInquiry/api.php |

## 요청 헤더
| 헤더명 | 설명 |
|:-----:|:----:|
| `Content-Type` | 바이너리 전송 형식<br>`Content-Type: application/json` |

## 필요 키 값
| 키 이름        | 필수 여부 | 설명 | 비고 |
|:-----------------:|:----:|:----:|:----:|
|  `Category`       |  필수 | 분류 | 문자로 전송 |
|  `Contents`       |  필수 | 문의 내용 | 문자로 전송 |
|  `File1`          |  선택 | 이미지1 | `jpg`, `jpeg`, `png`만 허용 |
|  `File2`          |  선택 | 이미지2 | `jpg`, `jpeg`, `png`만 허용 |
|  `File3`          |  선택 | 이미지3 | `jpg`, `jpeg`, `png`만 허용 |
|  `Email`          |  필수 | 이메일 | 이메일 형식에 맞게 전송. 서버에서 검증 안함 |

# 로그인 요청 API
## API 요청 주소

| HTTPS (**POST**) |
|:----------------:|
| https://findbin.uiharu.dev/app/api/user/login.php |

## 요청 헤더
| 헤더명 | 설명 |
|:-----:|:----:|
| `Content-Type` | 바이너리 전송 형식<br>`Content-Type: application/json` |

## 필요 키 값
| 키 이름        | 필수 여부 | 설명 | 비고 |
|:-----------------:|:----:|:----:|:----:|
|  `Affiliation1`   |  필수 | 시/도 | 문자로 전송 |
|  `Affiliation2`   |  필수 | 시/군/구 | 문자로 전송 |
|  `AccountID`      |  필수 | 아이디 | 문자로 전송 |
|  `Passwords`      |  필수 | 비밀번호 | 문자로 전송 |
