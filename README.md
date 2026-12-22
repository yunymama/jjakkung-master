# 🐱 짝꿍 마스터

> 오늘의 짝꿍, 내일의 자랑

선생님을 위한 교실 자리뽑기 웹앱이에요. 남녀 짝꿍, 시야 배려(앞자리 우선), 지난 짝 피하기를 고려해 애니메이션과 함께 공정하게 자리를 뽑아요.

## 주요 기능

- **여러 반 관리**: 반마다 학생 명단, 교실 모양, 기록이 따로 저장돼요.
- **자리 뽑기**: 공정 점수(100점 만점)를 매기고, 결과 화면에서 두 자리를 눌러 직접 바꿀 수 있어요.
- **자리 저장**: 이름을 붙여 저장하고 언제든 다시 불러와요.
- **선생님 도구함**: 할 일 체크리스트, 뽀모도로 타이머, 행운의 룰렛
- **도토리 나무와 뱃지**: 다람쥐가 도토리를 모아 나무를 키워요.
- **테마 19가지, 배경색, 랜덤 배경**
- **클라우드 저장 (Firebase)**: Google 로그인으로 여러 컴퓨터에서 같은 데이터를 써요.

## 파일 구성

| 파일 | 하는 일 |
| --- | --- |
| `index.html` | 앱 전체 (화면, 디자인, 기능) |
| `firebase-config.js` | 내 Firebase 설정 값을 넣는 파일 |
| `firestore.rules` | Firestore 보안 규칙 (Firebase 콘솔에 붙여 넣기) |

## 1. GitHub Pages로 배포하기

1. 저장소의 **Settings → Pages**로 가요.
2. **Source**를 `Deploy from a branch`, **Branch**를 `main` / `/ (root)`로 고르고 **Save**를 눌러요.
3. 1~2분 뒤 `https://yunymama.github.io/jjakkung-master/` 주소로 열려요.

## 2. Firebase 클라우드 저장

이 저장소는 Firebase 프로젝트 **jjakkung-master**에 이미 연결되어 있어요. (`firebase-config.js`)

- 로그인: Google 로그인 (승인된 도메인 `yunymama.github.io`)
- 데이터베이스: Cloud Firestore, 서울(`asia-northeast3`)
- 보안 규칙: `firestore.rules`와 같은 내용이 게시되어 있어요.

다른 Firebase 프로젝트로 바꾸고 싶다면 `firebase-config.js`의 값을 그 프로젝트의 웹 앱 설정으로 바꾸고, Google 로그인 사용 설정·승인된 도메인 추가·Firestore 생성·`firestore.rules` 게시를 해 주세요.

## 데이터는 어떻게 저장되나요?

- 로그인한 선생님마다 Firestore의 `jjakkung/{내 계정 uid}` 문서 하나에 저장돼요.
- 보안 규칙 덕분에 **본인 계정으로 로그인해야만** 읽고 쓸 수 있어요. 학생 이름이 들어 있으니 규칙을 꼭 게시해 주세요.
- 브라우저(localStorage)에도 함께 저장되어 인터넷이 잠깐 끊겨도 계속 쓸 수 있어요.
- 다른 컴퓨터에서 바꾼 내용은 자동으로 불러와요.
- 여러 사람이 쓰는 교실 컴퓨터에서는 **로그아웃 → 이 컴퓨터 데이터도 지우기**를 눌러 주세요.
