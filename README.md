# 피카츄 아침 모험 보드 — 공용 배포본

- 배포 주소: https://yojeum-eottae.github.io/pikachu/
- 저장소: https://github.com/yojeum-eottae/pikachu (공개, GitHub Pages: main 브랜치 / 루트)
- 2026-12-05 생성. 계정 아이디(a01093331484-sudo)와 전화번호가 주소에 드러나지 않도록 새 무료 조직 `yojeum-eottae`로 옮긴 배포본.

## 원본과의 관계
- 원본: `work/heeseon-office-repo/pikachu/share/index.html` (`<base href="../">`, 에셋은 `img/`, `share/img/` 상위 참조)
- 이 폴더는 그 파일을 루트 배포용으로 바꾼 사본: `<base href="./">`, OG/twitter URL을 새 주소로 교체.
- 미래에 보드를 고칠 때는 이 폴더에서 고치고 푸시한다(원본만 고치면 이 주소에는 반영되지 않음).

## 구성
- `index.html` — 보드 본체 (설정·카드·배틀 모두 포함, localStorage 키 `share_pika_*`)
- `img/` 18장, `share/img/` 24장, `bgm.mp3`, `bgm_battle.mp3`, `icon-180.png`, `.nojekyll`

## 갱신 방법
```bash
cd work/pikachu-share-public
git add -A && git commit -m "..." && git push
```
푸시에는 Pickle GitHub 앱이 `yojeum-eottae/pikachu` 저장소에만 설치되어 있어야 한다(2026-12-05 설치).
Pages 설정은 앱 토큰으로는 API가 막혀 있어 브라우저에서 바꿔야 한다.
