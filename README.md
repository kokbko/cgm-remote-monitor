# 백원태의 아침 브리핑

매일 아침 6시, 백원태 님을 위한 오늘의 일정·건강·날씨·뉴스 브리핑 팟캐스트입니다.

## 주소

- RSS 피드 (지금 쓰는 주소): https://raw.githubusercontent.com/kokbko/cgm-remote-monitor/podcast/feed.xml
- 웹 페이지 (GitHub Pages, 저장소 설정에서 Pages를 켜면 열림): https://kokbko.github.io/cgm-remote-monitor/
- 커버 아트: `cover.jpg` (1600×1600)
- 에피소드: `episodes/YYYY-MM-DD.mp3`

## 아이폰에서 구독

애플 팟캐스트 앱 → Library → ··· → **Follow a Show by URL** → RSS 주소 붙여넣기 → Follow.
애플 팟캐스트 디렉터리에는 공개 게시되지 않습니다.

## 새 에피소드 올리기

1. `episodes/YYYY-MM-DD.mp3` 로 오디오 파일을 추가합니다.
2. `feed.xml` 의 `<item>` 을 통째로 복사해 채널 안 맨 위에 붙이고, `title`, `description`, `enclosure` 의 `url`·`length`(실제 바이트 수), `guid`, `pubDate`, `itunes:duration` 을 새 회차 값으로 바꿉니다.
3. `index.html` 의 제목·날짜·오디오 경로도 새 회차로 바꿉니다.
4. `podcast` 브랜치에 커밋·푸시합니다. GitHub raw 주소는 5분 안에 새 내용으로 바뀝니다.

## 구성

- 이 브랜치는 팟캐스트 전용입니다. `master`(나이트스카우트 코드)는 건드리지 않습니다.
- 미디어(enclosure, 커버)는 raw 주소를, 웹 페이지는 같은 폴더의 `index.html` 을 씁니다.
