# urban_hoh portfolio

이호선(HoSeon Lee)의 포트폴리오 정적 사이트. Notion 포트폴리오(https://little-sky-ec3.notion.site/urban-hoh)의 형식을 재현·확장했다.

- `index.html` — 단일 페이지 (인라인 CSS/JS, 빌드 없음)
  - Home: 그라데이션 히어로, 소개/프로젝트/문의 버튼 카드, 통계 카운트업
  - Introduce: 프로필, 관심분야·사용툴 칩, RESUME 카드, 수상·활동 타임라인, urban_hoh map 피처드 섹션
  - Projects: Action & Design / Seminar / Publication & Insight 필터 탭 + 카드 갤러리 (CSS/SVG 썸네일, 외부 이미지 없음)
  - Contacts: Instagram / Email / LinkedIn 그라데이션 버튼 카드
  - Site Map 푸터, 스티키 네비 + 스크롤스파이, 반응형
- 색상: #4FC3F7→#1565C0 대각선 그라데이션 + 지도 그라데이션 #1644D6→#B5C7F9

배포: GitHub Pages 저장소 루트에 index.html을 올리면 된다 (아직 푸시 안 함).

## 프로젝트 이미지 규칙 (2026-12-29 확정)

사용자가 직접 요구하거나 채팅으로 직접 첨부한 이미지는 별도 동의를 구하지 않고 사이트에 넣어도 된다.
기존 프로젝트와 앞으로 추가될 모든 자료에 아래 방식을 기본값으로 적용한다.

- **index.html에 이미지를 base64로 내장하지 않는다.** 프로젝트 이미지(상세 갤러리·포스터·썸네일)는
  장마다 별도 파일 `img/pNN-이름.txt`(JPEG를 base64 텍스트로 저장, 예: `img/p01-slide1.txt`,
  썸네일은 `img/thumbNN.txt`)로 repo에 올리고, index.html에는
  `"img:img/p01-slide1.txt@1920x1080"` 형식의 참조 문자열만 넣는다 (`@가로x세로`는 실제 픽셀 크기).
- **해상도**: 문서·발표자료·포스터 등 글씨가 있는 이미지는 원본 PDF에서 다시 렌더링해
  가로 1500~1920px, JPEG 품질 85 안팎으로 글씨를 읽을 수 있게 한다.
  사진은 긴 변 1600~1800px, 품질 85. 썸네일은 가로 최대 1200px.
  원본을 못 찾으면 현재 이미지를 그대로 외부 파일로 옮긴다 (화질을 더 낮추지 않는다).
- **로딩**: 카드 썸네일은 화면에 보일 때, 상세 이미지는 상세 페이지를 열 때
  `https://urban-hoh.github.io/portfolio/img/...txt?v=1` 절대 URL로 fetch해 표시한다
  (`imgTag`/`fetchImg`/`watchImgs` 헬퍼 사용, 상대경로 동적 로딩 금지).
  이미지 파일을 먼저 푸시하고 라이브 200을 확인한 뒤에야 index.html이 참조하게 한다.
  기존 파일 내용을 교체하면 `IMG_VER` 버전을 올린다.
- **클릭 확대**: 상세 페이지 이미지를 클릭하면 라이트박스로 고해상도본이 뜨고,
  다시 클릭하면 220%로 확대된다. 새 섹션 이미지도 `imgTag()`로 렌더링하면 자동 적용된다.
- 편집 모드에서 사용자가 교체한 썸네일(data URI 오버라이드)은 그대로 우선 적용된다.
