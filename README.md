# 드럼 클립 연습장

인스타그램 드럼 연습 영상 링크를 모아 두고, 매일 "오늘의 연습" 3개를 뽑아 주는 웹앱.

- 구글 로그인(Firebase Auth) + Firestore 저장 → 모든 기기에서 동기화
- 로그인 전에는 이 기기(localStorage)에만 저장, 로그인하면 자동으로 계정으로 옮김

## 설정
1. `firebase-config.js`에 Firebase 웹 앱 설정을 넣는다.
2. Firestore 보안 규칙에 `firestore.rules` 내용을 붙여 넣는다.
3. Authentication > 승인된 도메인에 `klimbim12.github.io` 추가.
4. GitHub Settings > Pages > Branch: `main` / root.
