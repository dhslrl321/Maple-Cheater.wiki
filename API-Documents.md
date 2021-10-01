# API 요약

### 회원

- [x] **POST** `/api/v1/users` : 회원을 추가한다.
- [x] **PATCH** `/api/v1/users/{id}/password` : 비밀번호를 수정한다.
- [x] **PATCH** `/api/v1/users/{id}/nickname` : 닉네임을 수정한다.
- [x] **DELETE** `/api/v1/users/{id}` : 회원을 탈퇴시킨다.
- [x] **GET** `/api/v1/users/exists/{email}` : 이메일이 존재하는지 검색한다.
- [x] **GET** `/api/v1/users/{id}/reports` : 내가 신고한 모든 신고 목록을 확인한다
- [x] **GET** `/api/v1/users/{id}/reports/{id}` :  내가 신고한 모든 신고 목록을 확인한다

### 로그인 & 회원가입

- [x] **POST** `/api/v1/authenticate` : 로그인을 수행한다.
- [x] **GET** `/api/v1/authenticate/email/{email}` : 인증 메일을 보낸다.
- [x] **GET** `/api/v1/authenticate/email/code/{email}/{code}` : 이메일 인증 번호를 비교한다.
- [x] **POST** `/api/v1/authenticate/password/{email}` : 임시 비밀번호를 생성해 메일로 보낸다.
- [x] **GET** `/api/v1/authenticate/validate` : 현재 연결된 세션이 유효한지 확인한다.

### 트래픽 요약

- **GET** `/api/v1/traffics/summaries` : 트래픽 요약에 대해서 보여준다.

### 치터

- [x] **GET** `/api/v1/cheaters/nicknames` : 캐릭터 이름으로 치터를 검색한다.
- [x] **POST** `/api/v1/cheaters` : 치터를 등록한다. **(관리자)**

### 리포트

- [x] **POST** `/api/v1/reports` : 피해 신고서 등록하기 
- [x] **GET** `/api/v1/reports` : 모든 피해 신고서를 확인한다 **(관리자)**
- [x] **GET** `/api/v1/reports/{id}` : 특정 피해신고서 확인 **(관리자)**
- [x] **PATCH** `/api/v1/reports/{id}` : 특정 피해신고서 확인 **(관리자)**
