# 백원태의 아침 브리핑

매일 아침 6시, 백원태 님을 위한 오늘의 일정·건강·날씨·뉴스 브리핑 팟캐스트입니다.

- 팟캐스트 페이지: https://raw.githubusercontent.com/kokbko/cgm-remote-monitor/podcast/
- RSS 피드: https://raw.githubusercontent.com/kokbko/cgm-remote-monitor/podcast/feed.xml
- 커버 아트: `cover.jpg` (1600×1600)
- 에피소드: `episodes/YYYY-MM-DD.mp3`

## 새 에피소드 올리기

1. `episodes/YYYY-MM-DD.mp3` 로 오디오 파일을 추가합니다.
2. `feed.xml` 의 `<item>` 을 복사해 맨 위에 새 회차를 추가합니다. `title`, `description`, `enclosure` 의 `url`·`length`(실제 바이트 수), `guid`, `pubDate`, `itunes:duration` 을 새 회차 값으로 바꿉니다.
3. `index.html` 의 제목·날짜·오디오 경로도 새 회차로 바꿉니다.
4. main 브랜치에 커밋·푸시하면 1분 안에 반영됩니다.
