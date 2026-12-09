# THE NEXT PAGE. | 김은교 (KIM EUN KYO)

정적 개인 포트폴리오. DB, 백엔드, 빌드 및 패키지 설치 없이 실행됩니다.

## GitHub Pages 배포
1. GitHub에서 Public 저장소 `portfolio`를 생성합니다.
2. 이 ZIP을 압축 해제하고 `index.html`, `.nojekyll`, `README.md`를 저장소 최상위에 업로드하고 커밋합니다.
3. Settings → Pages → Source: Deploy from a branch → main → /(root) → Save.
4. Settings → Pages에 표시되는 실제 URL을 확인합니다. 예시: `https://YOUR-USERNAME.github.io/portfolio/`.
5. 시크릿 창 및 모바일에서 열고 이력서에 실제 URL을 첨부합니다.

## 블랭크앤오토 링크 변경
`index.html`에서 `const PROFILE`을 검색하고 `blankAutoUrl: ''` 안에 실제 공개 홈페이지 HTTPS 주소를 입력합니다. 공개 가능한 GitHub 저장소가 있는 경우에만 `blankAutoRepository: ''`에 입력합니다. 빈 값일 경우 홈페이지 링크는 준비 중으로 표시되며 가짜 주소를 사용하지 않습니다. `email`도 선택적으로 설정할 수 있습니다. 변경 내용을 커밋하면 Pages에 반영됩니다.

## 공개 전 확인
프로필 사진은 HTML에 내장되어 있습니다. 공개 저장소와 웹사이트에서 누구나 사진 및 콘텐츠를 열람할 수 있습니다. noindex는 접근 차단 기능이 아닙니다. 실제 고객 DB, 내부 CRM, 연락처, 비공개 자료는 업로드하지 마세요. 모든 프로젝트 설명은 본인의 실제 역할과 일치하는지 검토하세요.
