# 작업 명세서

이 문서는 프로젝트 내의 다양한 기능에 대한 작업 명세를 API 엔드포인트와 함께 모든 목록을 작성한 문서입니다.

## 🛠️ Contents
- [회원가입 (Registration)](#회원가입-registration)
- [로그인 (Login)](#로그인-login)
- [유저 (User)](#유저-user)
- [게시글 (Post)](#게시글-post)
- [관리자 (Admin)](#관리자-admin)
- [페이지 (Page)](#페이지-page)

---

## 회원가입 (Registration)

| Summary          | Method | URL                   | 담당자 | Request Body | Response Body | Notes | Parameters |
|------------------|--------|-----------------------|-------|--------------|---------------|-------|------------|
| 회원가입         | POST   | /member               | 문순려 | -            | -             | -     | -          |
| 회원 탈퇴        | DELETE | /member               | 문순려 | -            | -             | -     | -          |
| 이메일 중복확인  | GET    | /email-duplication    | 문순려 | -            | -             | -     | email      |
| 닉네임 중복확인  | GET    | /nickname-duplication | 문순려 | -            | -             | -     | userName   |

---

## 로그인 (Login)

| Summary          | Method | URL                       | 담당자 | Request Body | Response Body | Notes | Parameters |
|------------------|--------|---------------------------|-------|--------------|---------------|-------|------------|
| 비밀번호 찾기 질문 | GET    | /password-question        | 문순려 | -            | -             | -     | -          |
| 비밀번호 찾기    | POST   | /auth/password-certification | 문순려 | -            | -             | -     | -          |
| 비밀번호 재설정  | PUT    | /auth/password            | 문순려 | -            | -             | -     | -          |
| 로그인           | POST   | /auth/login               | 문순려 | -            | -             | -     | -          |
| 로그아웃         | GET    | /auth/logout              | 문순려 | -            | -             | -     | -          |

---

## 유저 (User)

| Summary                | Method | URL             | 담당자 | Request Body | Response Body | Notes | Parameters |
|------------------------|--------|-----------------|-------|--------------|---------------|-------|------------|
| 본인 로그인 정보 요청  | GET    | /auth/this      | 박철안 | -            | -             | -     | -          |
| 마이페이지 진입       | GET    | /this/info      | 성창용 | -            | -             | -     | -          |
| 회원정보 수정         | PUT    | /this/{id}      | 성창용 | -            | -             | -     | -          |
| 작성한 글 페이지 진입 | GET    | /this/post      | 성창용 | -            | -             | -     | -          |

---

## 게시글 (Post)

| Summary               | Method | URL              | 담당자 | Request Body | Response Body | Notes | Parameters |
|-----------------------|--------|------------------|-------|--------------|---------------|-------|------------|
| 홈 화면               | GET    | /post            | 윤준호 | -            | -             | -     | -          |
| 게시글 작성           | POST   | /post            | 윤준호 | -            | -             | -     | -          |
| 공고 상태별 필터링    | GET    | /post            | 윤준호 | -            | -             | -     | adoptionStatus, city, page, pageSize |
| 게시글 상세 조회      | GET    | /post/{id}       | 윤준호 | -            | -             | -     | -          |
| 게시글 수정           | PUT    | /post/{id}       | 윤준호 | -            | -             | -     | -          |
| 게시글 삭제           | DELETE | /post/{id}       | 윤준호 | -            | -             | -     | -          |
| 공지 목록 조회        | GET    | /notice          | 안정민 | -            | -             | -     | page, pageSize |
| 공지 상세 조회        | GET    | /notice/{id}     | 안정민 | -            | -             | -     | -          |

---

## 관리자 (Admin)

| Summary                          | Method | URL                 | 담당자 | Request Body | Response Body | Notes | Parameters |
|----------------------------------|--------|---------------------|-------|--------------|---------------|-------|------------|
| 관리자 - 게시물 목록 조회        | GET    | /admin/post        | 박철안 | -            | -             | -     | approveStatus, adoptionStatus |
| 게시물 승인 여부 설정            | PUT    | /admin/post/{id}    | 박철안 | -            | -             | -     | approveStatus |
| 관리자 - 사용자 목록 조회 및 이메일 검색 | GET    | /admin/member      | 박철안 | -            | -             | -     | email      |
| 회원 등급 변경                  | PUT    | /admin/member/{id}  | 박철안 | -            | -             | -     | role       |
| 공지 작성                       | POST   | /admin/notice       | 안정민 | -            | -             | -     | -          |
| 관리자 - 공지 목록 조회          | GET    | /admin/notice      | 안정민 | -            | -             | -     | page, pageSize |
| 공지 수정                       | PUT    | /admin/notice/{id}  | 안정민 | -            | -             | -     | -          |
| 공지 삭제                       | DELETE | /admin/notice/{id}  | 안정민 | -            | -             | -     | -          |

---

## 페이지 (Page)

| Summary                   | Method | URL                  | 담당자 | Request Body | Response Body | Notes | Parameters |
|---------------------------|--------|----------------------|-------|--------------|---------------|-------|------------|
| 로그인 화면(메인화면)     | GET    | /                    | 문순려 | -            | -             | -     | -          |
| 회원가입 화면            | GET    | /register            | 문순려 | -            | -             | -     | -          |
| 회원가입 축하 화면       | GET    | /register-success    | 문순려 | -            | -             | -     | -          |
| 비밀번호 찾기 화면       | GET    | /find-password       | 문순려 | -            | -             | -     | -          |
| 비밀번호 변경 화면       | GET    | /change-password     | 문순려 | -            | -             | -     | -          |
| 비밀번호 완료 화면       | GET    | /change-password-success | 문순려 | -        | -             | -     | -          |
| 게시글 조회 화면(Home)   | GET    | /home                | 윤준호 | -            | -             | -     | -          |
| 상세 게시글 조회 화면    | GET    | /read-post/{id}      | 윤준호 | -            | -             | -     | -          |
| 글 작성                 | GET    | /write               | 윤준호 | -            | -             | -     | -          |
| 글 수정 화면            | GET    | /write/{id}          | 윤준호 | -            | -             | -     | -          |
| 작성 성공 화면           | GET    | /write-success       | 윤준호 | -            | -             | -     | -          |
| 오류 처리 화면           | GET    | /error               | 윤준호 | -            | -             | -     | -          |
| 마이페이지 화면          | GET    | /mypage              | 박철안 | -            | -             | -     | -          |
| 내가 작성한 글 화면      | GET    | /mypost              | 박철안 | -            | -             | -     | -          |
| 공지 리스트 조회 화면    | GET    | /notice-list         | 안정민 | -            | -             | -     | -          |
| 공지 상세 조회 화면      | GET    | /read-notice/{id}    | 안정민 | -            | -             | -     | -          |
| 관리자 - 게시물 관리 화면 | GET    | /manage/post         | 박철안 | -            | -             | -     | -          |
| 관리자 - 회원 관리 화면  | GET    | /manage/member       | 박철안 | -            | -             | -     | -          |
| 관리자 - 공지 관리 화면  | GET    | /manage/notice       | 안정민 | -            | -             | -     | -          |
| 공지 글 작성 화면        | GET    | /write-notice        | 안정민 | -            | -             | -     | -          |

---