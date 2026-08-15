# Aegis Aladdin

Aegis Aladdin 소개 사이트(영문). 채팅에서 만든 Artifact를 그대로 옮겨온
단일 HTML 파일이며, 빌드 도구나 로컬 서버 없이 `index.html`을 열면 바로
동작합니다.

원본 Artifact: https://claude.ai/code/artifact/83420180-7e37-4712-90dd-29e3c3c4a7c5

## 구성

`index.html` 하나로 끝입니다. 상단 탭으로 4개 화면을 전환합니다.

| 탭 | 내용 |
| --- | --- |
| **Home** | 히어로(Steadfast guard. Wishes granted.) + Aegis / Lamp / Wish 3개 축 |
| **Team** | 헤드카운트(41명·3부문·9팀) + Founders' Office 아래 조직도 |
| **Investment Strategy** | ARR·NRR·고객사 지표, Why now, Why we win, Use of funds, 18개월 로드맵 |
| **On the Record** | 컨퍼런스·논문·IR 브리핑 연혁 (2024~2026) |

## 수정 방법

내용은 HTML 안에 직접 들어 있습니다. 자주 고칠 만한 곳:

- **지표 숫자** — `.stat-figure` (예: `41`, `$18M`, `132%`)
- **팀/인원** — `.team-name`, `.team-count`
- **자금 배분 막대** — `.fund-row` 안의 `style="width: 45%"`와 `.fund-value`를 함께 수정
- **연혁 항목** — `.entry` 블록을 복사해서 추가
- **색상** — 파일 상단 `:root`의 CSS 변수 (`--accent` 등)

라이트/다크 테마는 기기 설정을 따라가고, 배분 막대의 `width`는 표시값과
따로 관리되므로 숫자를 바꿀 때 둘 다 바꿔야 합니다.

## GitHub Pages 배포

`main` 브랜치에 푸시하면 `.github/workflows/pages.yml`이 자동 배포합니다.
최초 1회는 저장소 **Settings → Pages → Source**를 `GitHub Actions`로
바꿔야 시작됩니다.
