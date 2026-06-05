# Neon Dodge Arena

Firebase Firestore 온라인 랭킹을 지원하는 2D 장애물 피하기 웹 게임입니다. GitHub에 그대로 올리고 Vercel에서 정적 사이트로 배포할 수 있는 구조로 만들었습니다.

## 실행 방법

별도 빌드 과정은 필요 없습니다. ES 모듈을 사용하므로 로컬에서는 간단한 정적 서버로 확인하는 것을 권장합니다.

```bash
npx serve .
```

Node.js 없이 확인하려면 Python이 설치된 환경에서 아래 명령도 사용할 수 있습니다.

```bash
python -m http.server 4173
```

## Firebase 연결 방법

1. [Firebase Console](https://console.firebase.google.com/)에서 프로젝트를 생성합니다.
2. 웹 앱을 추가하고 `firebaseConfig` 값을 복사합니다.
3. `src/firebase-config.js`의 빈 문자열을 실제 값으로 채웁니다.
4. Firestore Database를 생성합니다.
5. `scores` 컬렉션에 점수가 저장됩니다.

초기 테스트용 Firestore 규칙 예시는 아래와 같습니다. 실제 서비스에서는 악성 점수 저장을 막기 위해 인증, 점수 검증, Cloud Functions 등을 추가하는 것이 좋습니다.

```txt
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /scores/{scoreId} {
      allow read: if true;
      allow create: if
        request.resource.data.nickname is string &&
        request.resource.data.nickname.size() <= 16 &&
        request.resource.data.score is number &&
        request.resource.data.score >= 0 &&
        request.resource.data.survivalSeconds is number;
    }
  }
}
```

## Vercel 배포

1. GitHub에 이 폴더를 업로드합니다.
2. Vercel에서 새 프로젝트를 만들고 GitHub 저장소를 연결합니다.
3. Framework Preset은 `Other`로 두고 배포합니다.
4. Output Directory는 비워둡니다.

## 파일 구조

```txt
.
├── index.html
├── vercel.json
├── README.md
└── src
    ├── audio.js
    ├── firebase-config.js
    ├── firebase-service.js
    ├── game.js
    └── styles.css
```

## 수정 포인트

- 장애물 속도: `src/game.js`의 `spawnObstacle`
- 아이템 등장 간격: `src/game.js`의 `updateItems`
- 난이도 상승 주기: `src/game.js`의 `updateGame`
- 색상/디자인: `src/styles.css`의 `:root`
