# Record
Record는 개인화된 블로그 플랫폼 서비스를 제공해주는 프로젝트이며, **코드 스타일링과 SSR기반의 검색엔진에 자주 노출 될 수 있도록하는 특징**을 가진 서비스를 목표로 하고 있습니다.

## 기획서
[기획서](https://github.com/bboriji/record/wiki/기획서)

## Frontend

1. 포스트 목록 ([Post List](https://github.com/bboriji/record/wiki/Post-List))
  * 전체 포스트 목록을 불러오는 로직 작성
  * 포스트 카드 형태로 글 목록 제공
  * 포스트 카드들을 리스트 형태로 전체 뷰에 그려지도록 구현

2. 포스트 내용 ([Post Contents](https://github.com/bboriji/record/wiki/Post-Contents))
  * 단일 포스트를 서버에서 불러오는 로직 작성
  * 특정 포스트를 보여주기위한 컨텐츠 뷰어 작성
  * 포스트 페이지를 스타일링
  * 코드를 보여주기 위한 세부적인 CSS 작성

3. 유저 프로필 ([User Profile](https://github.com/bboriji/record/wiki/User-Profile))
  * 유저 프로필 정보를 서버에서 불러오는 로직 작성
    - 유저 사진, 유저 소개, 유저의 깃허브 링크, 이름 등등

4. 포스트 작성 및 수정 기능 ([Post Edit](https://github.com/bboriji/record/wiki/Post-Edit))
  * 포스트를 작성했을 시 포스트 데이터가 DB에 저장되는 로직 작성
  * 포스트와 유저를 One To many 형태로 DB 모델링

5. 유저 프로필 작성 및 수정([User Edit](https://github.com/bboriji/record/wiki/User-Edit))
  * 유저의 데이터를 받아 그 정보를 DB에 저장하는 로직 작성

6. 회원가입 / 로그인 ([Sign up & Sign in](https://github.com/bboriji/record/wiki/Sign-up&Sign-in))
  * 회원 가입 시 정보를 DB에 저장
  * 로그인 시 일치하는 유저를 찾아 해당 유저의 정보를 DB에서 불러오는 로직 작성 

## Backend

[API 명세](https://github.com/bboriji/record/wiki/API-%EB%AA%85%EC%84%B8)

1. 유저가 작성한 포스트들을 관계를 맺어 저장

2. 포스트 수정 시 DB에 있는 포스트에 대한 정보도 수정

3. 회원 정보 수정 시 DB에 있는 회원 정보도 수정
