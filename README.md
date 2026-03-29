# X-WARE Web

YouTube 음악 플레이어 — GitHub Pages 웹 버전

## GitHub Pages 배포 방법

1. 이 폴더의 파일 3개를 GitHub 저장소에 올리세요
   - `index.html`
   - `style.css`
   - `app.js`

2. 저장소 Settings → Pages → Source: `main` 브랜치 루트(`/`) 선택 → Save

3. `https://[username].github.io/[repo-name]` 으로 접속

---

## 기능 안내

### API 키 없이 바로 사용 가능
- **URL 재생**: 상단 "URL로 재생" 버튼 → YouTube URL 또는 Video ID 붙여넣기
- **가사**: lrclib.net에서 자동으로 가져옵니다 (API 키 불필요)
- **즐겨찾기 / 플레이리스트**: 브라우저 localStorage에 저장

### YouTube API 키 설정 (검색 기능 활성화)
1. [Google Cloud Console](https://console.cloud.google.com) → 프로젝트 생성
2. API 및 서비스 → 라이브러리 → `YouTube Data API v3` 활성화
3. 사용자 인증 정보 → API 키 생성
4. 키 제한: HTTP 리퍼러 → `https://[username].github.io/*` 입력 (보안)
5. 앱 상단 "검색 설정" 버튼 → 키 입력 → 저장

> API 키는 브라우저 localStorage에만 저장되며 외부로 전송되지 않습니다.

---

## 데스크탑 앱과의 차이

| 기능 | 웹 버전 | 데스크탑 앱 |
|---|---|---|
| 음악 재생 | ✅ | ✅ |
| 가사 표시 | ✅ | ✅ |
| 전체화면 NP | ✅ (F11) | ✅ |
| YouTube 검색 | ✅ (API 키 필요) | ✅ |
| URL 재생 | ✅ | — |
| 오버레이 모드 | ❌ | ✅ |
| 자동완성 | ❌ | ✅ |
