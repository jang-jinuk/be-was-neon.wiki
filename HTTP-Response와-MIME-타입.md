# HTTP Response
- HTTP Response(HTTP 응답)는 클라이언트(예: 웹 브라우저)가 서버에 요청(Request)을 보낸 후, 서버가 클라이언트에게 보내는 메시지입니다. 
- 이 메시지는 요청에 대한 처리 결과와 함께 필요한 데이터, 상태 정보 등을 포함하여 클라이언트가 요청이 성공했는지, 실패했는지, 어떤 데이터를 받아야 하는지 등을 알 수 있게 해줍니다
## HTTP Response의 구조
- 상태 라인(Status Line)
- 헤더(Header)
- 본문(Body)

## 상태라인(Status Line)
```text
HTTP/1.1 200 OK
```
- HTTP Response의 첫 째줄로 세가지 정보를 포함하고있습니다.
  - HTTP 버전: (예: HTTP/1.1, HTTP/2.0)
  - 상태코드: 요청 결과 나태는 세자리 숫자(예: 200, 404)
  - 상태메세지: 상태 코드에 대한 간단한 설명(예: OK, Not Found)

## 헤더(Header)
- 헤더는 상태라인 밑에 존재하며, 서버 정보, Content-Type, Content-Length등 다양한 메타데이터를 포함합니다.
## 본문(Body)
- 본문에는 실제로 클라이언트가 요청한 데이터가 들어갑니다. 
- 예를 들어, HTML 문서, JSON 데이터, 이미지 등 다양한 형태의 데이터가 올 수 있습니다.


# MIME 타입
- 다양한 종류의 데이터 타입을 식별해주기 위해 MIME(Multipurpose Internet Mail Extensions, 다목적 인터넷 메일 확장)을 사용해 데이터 포맷 라벳을 붙여 데이터를 식별합니다.
- 웹 서버는 모든 HTTP 객체 데이터에 MIME 타입을 붙입니다.
- MIME 타입은 Content-Type과 Content-Legth로 구성되어있습니다.

## 자주쓰이는 MIME 타입의 종류
- text/html
- text/css
- text/javascript
- application/json
- application/xml
- text/plain
- image/png
- image/jpeg
- application/pdf
