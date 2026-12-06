# 피카츄 아침 모험 보드 — 공용 배포본

- 배포 주소: https://yojeum-eottae.github.io/pikachu/
- 저장소: https://github.com/yojeum-eottae/pikachu (공개, GitHub Pages: main 브랜치 / 루트)
- 2026-12-05 생성. 계정 아이디(a01093331484-sudo)와 전화번호가 주소에 드러나지 않도록 새 무료 조직 `yojeum-eottae`로 옮긴 배포본.
- 2026-12-07 최신화: 우리 집 보드의 기능을 공용판에 맞춰 넣었습니다.

## 원본과의 관계
- 원본: `work/heeseon-office-repo/pikachu/share/index.html` (`<base href="../">`, 에셋은 `img/`, `share/img/` 상위 참조)
- 이 폴더는 그 파일을 루트 배포용으로 바꾼 사본: `<base href="./">`, OG/twitter URL을 새 주소로 교체.
- 미래에 보드를 고칠 때는 이 폴더에서 고치고 푸시한다(원본만 고치면 이 주소에는 반영되지 않음).

## 구성
- `index.html` — 보드 본체 (설정·카드·배틀·뉴스·퀴즈 모두 포함, localStorage 키 `share_pika_*`)
- `img/` 54장(우리 집 보드와 같은 공식 아트워크), `share/img/` 24장(기존 공용판 전용 카드), `bgm.mp3`, `bgm_battle.mp3`, `news.mp3`, `icon-180.png`, `.nojekyll`
- 저장은 localStorage에만. Supabase·우리 집 DB 연결 없음(배지: 📱 내 기기 자동 저장).

## 2026-12-07 기능
- 카드 도감 71종 = 우리 집 보드 54종 + 기존 공용판에만 있던 17종(모은 카드가 사라지지 않게 유지)
- 랜덤 진화(이브이 8종·피카츄 2종·리자몽 2종 등), 도감 필터(전체/보유/진화가능)
- 기본 미션은 7세 기준 7개: 아침 먹기·세수양치·옷 입기·책가방·로션선크림·🎧 오늘 뉴스 듣기·정리정돈
- `🏛️ 한국사 퀴즈`는 기본 OFF. 부모 설정에서 켜면 보너스 미션으로 하나 더 생김(8개)
- 잠금: 뉴스는 끝까지 들어야 체크, 한국사 퀴즈는 3문제를 모두 맞혀야 체크
- 아이별 패드 잠금: `?kid=0` / `?kid=1` / `?kid=2` 로 열면 그 아이 화면에 잠기고, 다른 아이 화면 전환·형제 대결은 부모 비밀번호(기본 9999, 설정에서 변경) 필요
- 아이 수 1~3명, 이름·목적지·출발 시간·미션 수정, 27개 지역/현재 위치 날씨

## 갱신 방법
```bash
cd work/pikachu-share-public
git add -A && git commit -m "..." && git push
```
푸시에는 Pickle GitHub 앱이 `yojeum-eottae/pikachu` 저장소에만 설치되어 있어야 한다(2026-12-05 설치).
Pages 설정은 앱 토큰으로는 API가 막혀 있어 브라우저에서 바꿔야 한다.
