## ❗ ****네이밍 규칙****

- 변수는 CamelCase를 기본으로 한다.
    - 예) userEmail, userCellPhone ...

- 컴포넌트파일은 PascalCase를 기본으로 한다.
    - 예) LandingCarousel, PostCard...

- 페이지파일은 PascalCase를 기본으로 한다.
    - 예) LandingPage, LoginPage...

- 패키지명(폴더명)은 소문자를 사용한다.
    - 에) frontend, useremail

- ENUM이나 상수는 대문자로 네이밍하고 ( - )을 사용하지 않는다
    - 예) NORMAL_STATUS ...

- 함수명은 소문자로 시작하고 동사로 네이밍한다.
    - 예) getUserId(), isNormar() ...

- 클래스명은 명사로 작성하고 UpperCamelCase를 사용한다.
    - 예) UserEmail, Address ...

- API 변수나 메서드, 함수에서는 findXXX형식의 네이밍 쿼리메소드를 사용하므로 개발자 정의 메소드는 getXXX를 정의해서 사용한다

## 커밋 메시지 7가지 규칙
```
1. 제목과 본문을 빈 행으로 구분한다
2. 제목을 50글자 내로 제한
3. 타입은 [Feat], [Fix] 형식으로 대문자 및 대괄호를 사용해서 쓴다.
4. 제목 첫 글자는 대문자로 작성
5. 제목 끝에 마침표 넣지 않기
6. 제목은 명령문으로 사용하며 과거형을 사용하지 않는다
7. 본문의 각 행은 72글자 내로 제한
8. 어떻게 보다는 무엇과 왜를 설명한다
```
- 헤더는 필수이며, 범위(scope), 본문(body), 바닥글(footer)은 선택사항
```
[Type] <subject>          -- 헤더
<BLANK LINE>
<body>                              -- 본문
<BLANK LINE>
<footer>                            -- 바닥글
```

```
[Feat] 새로운 기능에 대한 커밋
[Fix] 버그 수정에 대한 커밋
[Build] 빌드 관련 파일 수정에 대한 커밋
[Chore] 그 외 자잘한 수정에 대한 커밋
[Ci] CI관련 설정 수정에 대한 커밋
[Docs] 문서 수정에 대한 커밋
[Style] 코드 스타일 혹은 포맷 등에 관한 커밋
[Refactor] 코드 리팩토링에 대한 커밋
[Test] 테스트 코드 수정에 대한 커밋
[Beauty] CSS 및 디자인에 대한 커밋
[Publish] 퍼블리싱 관련 커밋
[Setup] 폴더 구조나 세팅 관련 커밋
```
```
ex) 
[Beauty] 로그인 Style 작성

- Input tag Css 작성 

issue #144
```
`<body>`는 필수는 아니지만 상세한 내용을 적을 때 사용 헤더에서 한칸 띄고 적기

`<footer>`는 이슈 참조용 `ex) fix #3, close #4` - 사용안해도 됨.
