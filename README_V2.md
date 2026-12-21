# Vertical Shooter (S/W engineering proj 1) — V2

화면 아래쪽 플레이어 비행기를 좌우로 움직이며 총알을 쏘아, 위에서 내려오는 적을 맞히는 종스크롤 슈팅 게임.

> README_V2 는 프로젝트 1 의 README.md 에, 프로젝트 2 에서 팀원 기여로 병합된 PR 2건(#2 자동 공격, #4 적 체력)의 변경 내용을 더한 문서입니다. 기존 README.md 는 그대로 두었습니다.

## 실행 방법

- Python 3.10–3.13, pygame 2.x
  - Python 3.14 에서는 pygame 2.6.1 이 설치되지 않으니, 3.10–3.13 중 하나를 사용할 것.

```bash
pip install pygame
python main.py
```

## 조작

| 키 | 동작 |
|---|---|
| ← / → | 좌우 이동 |
| (자동) | 게임 중 0.25초마다 총알이 자동으로 발사됨 — Space 발사 대신 (PR #2) |
| Space | 시작 화면에서 게임 시작 |
| R | 게임 오버 후 다시 시작 |
| Esc | 종료 (시작 화면에서도) |

## 파일 구성

| 파일 | 내용 |
|---|---|
| `main.py` | 게임 루프 — 입력 처리, 갱신, 그리기, 점수·생명·게임 오버 |
| `entities.py` | 그림 불러오기(`load_frame`), 배경(`Background`), 스프라이트 클래스 — `Player`, `Bullet`, `Enemy`(체력·체력바 포함) |
| `settings.py` | 화면 크기·속도·색 같은 상수 |
| `assets/` | 그림 — ansimuz CC0 픽셀 아트 (출처: `assets/CREDITS.md`) |
| `AI_USAGE.md` | 생성형 AI 사용 기록 |

## 구현한 기능 [학생 작성]

<!-- 구현한 기능을 확인할 것. 예: - [x] F1 플레이어 이동 — 방향키 좌우 이동, 화면 밖으로 나가지 않음 -->

- [x] F1 플레이어 이동 — 방향키로 좌우 이동, 화면 밖으로 나가지 않음
- [x] F2 총알 발사 — 자동으로 총알 발사, 화면 위로 나간 총알은 제거
- [x] F3 적 명중과 점수 — 적마다 체력 3, 총알 1발에 1씩 감소, 체력이 0이 되면 제거되고 10점, 왼쪽 위에 점수 표시 (PR #4로 변경)
- [x] F4 피격과 게임 오버 — 충돌·놓친 적마다 생명 1 감소, 0이면 GAME OVER
- [x] F5 재시작과 최고 점수 — R로 재시작, highscore.txt에 최고 점수 저장

## 프로젝트 2 — 병합한 PR로 달라진 점

| PR | 이슈 | 종류 | 기여자 | 내용 |
|---|---|---|---|---|
| [#2](https://github.com/Poopzoo/oss-proj1/pull/2) | [#1](https://github.com/Poopzoo/oss-proj1/issues/1) | [보완] | YSW-on | 자동 공격 |
| [#4](https://github.com/Poopzoo/oss-proj1/pull/4) | [#3](https://github.com/Poopzoo/oss-proj1/issues/3) | [기능] | YSW-on | 적 체력과 체력바 |

### PR #2 — 자동 공격 (Closes #1)

- **달라진 동작**: Space 를 누를 때마다 쏘던 총알이, 게임 중에는 0.25초마다 자동으로 발사된다. 게임 오버 상태에서는 발사되지 않는다.
- **조작 방법**: 발사 키가 없어졌다. 방향키로 이동만 하면 된다. 시작 화면의 조작 안내에서도 "SPACE : Shoot" 를 뺐다.
- **구현**
  - `settings.py`: 발사 간격 `AUTO_FIRE_MS = 250` (밀리초) 추가
  - `main.py`: 적 생성 타이머와 같은 방식으로 `AUTO_FIRE` 타이머 이벤트를 만들고, 이벤트가 올 때마다 `self.player.shoot()` 으로 총알 생성. Space 발사 코드는 삭제
- **리뷰 반영**: 상수 이름을 `ATTACK_SPEED` → `AUTO_FIRE_MS` 로 변경(값이 속도가 아니라 간격이므로), README 조작 표의 Space 발사 설명 수정

### PR #4 — 적 체력과 체력바 (Closes #3)

- **달라진 동작**: 적이 총알 한 발에 바로 사라지지 않는다. 적마다 체력이 3이고 총알 한 발에 1씩 깎이며, 3발째에 제거되고 10점을 얻는다. 맞은 적 위에는 남은 체력(초록)과 잃은 체력(빨강)을 보여 주는 체력바가 나타난다.
- **조작 방법**: 새 키는 없다. 같은 적을 여러 번 맞혀야 하므로 적 아래에 머물러 연속으로 맞히면 된다.
- **구현**
  - `settings.py`: `ENEMY_HP = 3`, `BULLET_ATK_DMG = 1`, 체력바 색 `GREEN` 추가
  - `entities.py`: `Enemy` 에 `hp` 속성과 `draw_hp_bar()` 추가 (체력이 최대도 0도 아닐 때만 그림)
  - `main.py`: `groupcollide(self.enemies, self.bullets, False, True)` 로 총알만 지우고, 맞은 수 × `BULLET_ATK_DMG` 만큼 체력을 깎아 0 이하가 되면 제거·점수 추가. `draw()` 에서 적마다 체력바를 그림
- **리뷰 반영**: 체력 100·피해 30처럼 나누어떨어지지 않던 값을 체력 3·피해 1로 바꿔 몇 발에 죽는지 분명하게 함, 먼저 병합된 PR #2 와의 충돌 해결
