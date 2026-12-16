# AGENTS.md — 〈Korea〉(1987) 소개 페이지 작업 지침서 (전역 + 특화 규칙)

이 문서는 로컬 PC에서 `git clone` 후 LLM 코딩 에이전트가 즉시 연속 작업을 수행할 수 있도록 정리한 정본 지침서입니다.

---

## 0. 전역규칙 최우선 항목 (절대 준수)

1. **GitHub 원격 저장소 소유자 전용 메뉴 절대 접근 금지**: GitHub 원격 저장소의 `Settings`, `Environments`, `Secrets`, `Pages` 설정, `Collaborators`, `Branches` 보호 규칙 등 **소유자(Owner) 사용 메뉴는 절대 접근하지 않는다.** 배포·업로드는 `main` 브랜치 파일 업로드(`/upload/main`)와 공개 URL·raw 파일 확인만 수행하며, 저장소 설정 변경이 필요할 때는 직접 접근하지 않고 사용자에게 요청한다.

---

## 1. 프로젝트 개요 & 현재 상태

- **프로젝트명**: 〈Korea〉(1987) 소개 페이지 (`[PKL:PRJ:pop-song-korea-1986]`)
- **라이브 URL**: https://githubjoshuapark.github.io/popSongKorea1986/
- **GitHub 저장소**: `GithubJoshuaPark/popSongKorea1986` (`main` 브랜치 · GitHub Pages 루트 배포)
- **연동 대시보드**: `GithubJoshuaPark/pickle-prjs-dash-board` (`data/dashboard.json`)
- **목적**: 레슬리 만도키(Leslie Mandoki)와 에바 선(Eva Sun)의 1987년 곡 〈Korea〉의 비하인드 스토리, 전체 영문 가사·한글 해석, 2026년 대한민국의 위상을 지인에게 보기 좋게 소개하는 한 장짜리 웹페이지

---

## 2. 전역규칙 (Global Rules)

1. **단계적 원자적 개발**: 수정 전 원인 분석과 단계 표를 먼저 제시하고, 단계별 변경 후 390×844 모바일·콘솔 에러 0건을 확인합니다.
2. **모바일 & iOS Safari PWA**: OG 메타태그(`og-image.png`), 홈 화면 아이콘(`180/192/512/32`), 더블 탭 확대 방지(`touch-action: manipulation`), `prefers-reduced-motion` 배려를 유지합니다.
3. **대시보드 동기화 & 이중 검증**: 수정·배포 후 라이브 HTTP 200·원격 MD5 일치 확인 및 `pickle-prjs-dash-board/data/dashboard.json`을 갱신합니다.

---

## 3. 〈Korea〉 페이지 특화 규칙

- **단일 파일 구조**: `index.html`에 한/영(`한`/`En`) 전환, 순차 등장 모션, 코러스 가사 하이라이트가 모두 포함되어 있습니다.
- **다국어 & 가독성**: 한국어·영어 전환 시 줄바꿈이 어색하지 않게 유지하며, 지인 공유용 깔끔한 여백과 톤을 지킵니다.
- **공개 저장소 유지**: GitHub 무료 플랜 Pages 게재를 위해 저장소는 반드시 `Public` 상태를 유지합니다.

---

## 4. 빠른 시작

```bash
git clone https://github.com/GithubJoshuaPark/popSongKorea1986.git
cd popSongKorea1986
python3 -m http.server 8080
```
