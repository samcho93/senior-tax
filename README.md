# 시니어 세무·건보·연금 절세 플래너 (PWA)

## 포함 파일
- `index.html`: 절세 진단 계산기, Gemini API 대화형 상담(로컬 저장소 키 관리 및 규칙엔진 폴백), 주요 법령 기준표, 세무·공공 API 안내가 포함된 메인 웹앱
- `manifest.json`: PWA 설치 메타데이터(`standalone`, 한국어 설정, 아이콘 정의)
- `sw.js`: 정적 리소스 캐싱을 지원하는 서비스 워커
- `icon-192.svg`, `icon-512.svg`: 앱 아이콘

## 실행 및 배포 방법
서비스 워커(`sw.js`)와 PWA 설치 기능은 `http://localhost` 또는 `https://` 환경에서 동작합니다.
1. 압축을 푼 폴더에서 로컬 정적 서버를 실행합니다.
   - 예: `python -m http.server 8080`
2. 브라우저에서 `http://localhost:8080`으로 접속한 뒤 주소창 또는 상단 **앱 설치** 버튼으로 PWA를 설치할 수 있습니다.
