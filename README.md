# 2025–2026 대학 등록금 대시보드

학교 종류와 지역을 선택해 2025년과 2026년 등록금을 비교하는 정적 웹사이트입니다. 학교·캠퍼스 검색, 통계 그래프, 웹 분석 보고서, 한국어 내레이션이 포함된 피아노 버전 영상을 제공합니다.

## GitHub Pages 배포

1. GitHub에서 사용할 저장소를 엽니다.
2. 이 폴더 **안의 파일과 하위 폴더**를 저장소의 `main` 브랜치 최상위에 올립니다. 저장소 첫 화면에 `index.html`과 `assets/`가 바로 보이면 됩니다.
3. 저장소의 **Settings → Pages**를 엽니다.
4. **Build and deployment**에서 **Deploy from a branch**를 고른 뒤, 브랜치 **main**, 폴더 **/(root)**를 선택하고 **Save**를 누릅니다.
5. 배포가 끝나면 **Settings → Pages**에 표시되는 주소를 엽니다. 일반 프로젝트 사이트 주소는 `https://<계정명>.github.io/<저장소명>/` 형식입니다.

[GitHub Pages 공식 설정 문서](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)

## 파일 구성

| 경로 | 내용 |
| --- | --- |
| `index.html` | 대시보드 진입점. 화면 전환과 필터에 사용하는 자료를 포함합니다. |
| `assets/data/tuition-2025.xlsx` | 2025년 등록금 원자료 |
| `assets/data/tuition-2026.xlsx` | 2026년 등록금 원자료 |
| `assets/docs/tuition-report.pdf` | 내려받을 수 있는 분석 보고서 PDF |
| `assets/video/tuition-motion-piano.mp4` | 피아노 배경음악과 한국어 내레이션이 포함된 영상 |
| `DESIGN.md` | 대시보드 디자인 참고 문서 |
| `.nojekyll` | GitHub Pages가 정적 파일을 그대로 게시하도록 하는 빈 파일 |

별도 설치나 빌드 과정 없이 브라우저에서 `index.html`을 열어 확인할 수 있습니다. 배포 뒤에는 **비교 범위 → 학교 검색 → 통계 그래프 → 분석 보고서 → 영상**을 눌러 보세요. 원자료와 PDF 다운로드, 영상 재생도 확인할 수 있습니다.

등록금 검색과 그래프는 `index.html`에 포함된 데이터로 동작합니다. 새 연도의 자료를 추가할 경우에는 화면에 포함된 데이터와 보고서 수치도 함께 갱신해야 합니다.
