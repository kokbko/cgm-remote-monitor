# 백원태의 아침 브리핑

매일 아침 6시, 백원태 님을 위한 오늘의 일정·건강·날씨·뉴스 브리핑 팟캐스트입니다.

## 주소

- RSS 피드(정본): https://kokbko.github.io/cgm-remote-monitor/feed.xml
- 웹 페이지: https://kokbko.github.io/cgm-remote-monitor/
- 보조(즉시 반영, Content-Type text/plain): https://raw.githubusercontent.com/kokbko/cgm-remote-monitor/podcast/feed.xml

## 아이폰에서 구독

애플 팟캐스트 앱 → Library → ··· → **Follow a Show by URL** → 위 RSS 주소 붙여넣기 → Follow.
애플 팟캐스트 디렉터리에는 공개 게시되지 않습니다.

## 회차

| 날짜 | 제목 | 길이 | 크기 |
| --- | --- | --- | --- |
| 2026-12-20 | 2026년 12월 20일 일요일 아침 브리핑 | 5:39 (338.8초) | 2,711,084바이트 |
| 2026-12-19 | 2026년 12월 19일 토요일 아침 브리핑 | 4:59 (299초) | 2,394,860바이트 |
| 2026-12-18 | 2026년 12월 18일 금요일 아침 브리핑 | 4:43 (282.8초) | 2,262,764바이트 |
| 2026-12-17 | 2026년 12월 17일 목요일 아침 브리핑 | 4:44 (284.5초) | 6,828,660바이트 |
| 2026-12-16 | 2026년 12월 16일 수요일 아침 브리핑 | 4:06 (245.7초) | 9,830,443바이트 |
| 2026-12-15 | 2026년 12월 15일 화요일 아침 브리핑 | 3:52 (231.8초) | 9,272,462바이트 |
| 2026-12-14 | 2026년 12월 14일 월요일 아침 브리핑 | 3:48 (228.3초) | 9,134,539바이트 |
| 2026-12-13 | 2026년 12월 13일 일요일 아침 브리핑 | 3:00 | 4,335,951바이트 |

## 새 에피소드 올리기

1. `episodes/YYYY-MM-DD.mp3` 로 오디오 파일을 추가합니다.
2. `feed.xml` 의 `<item>` 을 통째로 복사해 채널 안 맨 위에 붙이고, `title`, `description`, `enclosure` 의 `url`·`length`(실제 바이트 수), `guid`, `pubDate`, `itunes:duration` 을 새 회차 값으로 바꿉니다.
3. `index.html` 의 제목·날짜·오디오 경로도 새 회차로 바꿉니다.
4. `podcast` 브랜치에 커밋·푸시하면 1분 안에 Pages가 다시 빌드됩니다.

## 왜 오디오만 raw 주소인가

GitHub Pages는 mp3를 `audio/mp3` 로 내려주는데, 애플 팟캐스트 검증에서 문제가 될 수 있어
`enclosure` 만 raw 주소(`audio/mpeg`, Range 지원)를 씁니다. 피드·커버·페이지는 Pages가 정본입니다.

## 구성

- 이 브랜치는 팟캐스트 전용입니다. `master`(나이트스카우트 코드)는 건드리지 않습니다.
- GitHub Pages 설정: Settings → Pages → Deploy from a branch → `podcast` / (root).
- `.nojekyll` 로 Jekyll 처리를 건너뜁니다.
