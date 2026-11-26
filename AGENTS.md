# AGENTS.md — MLB Scorecard (Codex 인수인계)

> 대상: OpenAI Codex (이 파일은 Codex가 자동으로 읽는 `AGENTS.md` 규약 파일). 상세 이력은 `HANDOFF_MLB_Scorecard.md` 참고.
> 작성: 2026-11-26 · 사이트: https://www.mlb-scorecard.com · 계정: @MLB_Scorecard (Instagram/X)
> 사용자 소통 언어: **한국어**. SNS 콘텐츠(캡션 등)는 영어.

## 시작 전 체크 (Codex 필독)

1. **정본은 GitHub 레포**: `michaelkim618/mlb-scorecard`(백엔드), `michaelkim618/mlb-scorecard-web`(프론트+배포 데이터). 이 폴더의 `mlb-scorecard-python`, `mlb-scorecard-web`, `mlb-predictor`는 **오래된 로컬 사본**이므로 작업 전 최신 clone/pull.
2. **현재 상태(2026-11-26)**: 2026 시즌·월드시리즈 종료 후 **오프시즌**. 워크플로(`daily_post.yml`)는 계속 스케줄 실행되며 success이나, 경기가 없어 `predictions.json`은 갱신되지 않고 **2026-09-25 데이터가 그대로 남아 있음**(정상 동작이며 프론트가 날짜로 걸러 "No games scheduled today" 표시). 이 점을 버그로 오인하지 말 것.
3. **환경 차이**: 이전에는 Claude Code가 `gh` CLI·git으로 작업했다. Codex도 `gh auth status`로 인증 확인. 푸시는 `git -c credential.helper= -c credential.helper='!gh auth git-credential' push https://github.com/michaelkim618/<repo>.git HEAD:main`. 토큰/키는 절대 파일·커밋에 남기지 말 것.
4. **Instagram 자동 포스팅은 일시중지 상태**(커밋 `3e4e81d`, 2026-11-07): `daily_post.yml`의 `INSTAGRAM_POSTING_PAUSED="true"` 킬스위치(`check_and_post.py`가 확인), Zernio 시크릿은 전달 안 됨. 홈페이지 예측 갱신은 그대로 동작. 재개하려면 사용자 확인 후 이 env 해제 + 시크릿 복원.
5. 외부 노출 행동(SNS 포스팅, 정규시즌 중 `mode=prediction` 수동 실행)은 **사용자 확인 후**.

---

## 0. 한 줄 요약

MLB 경기를 "스코어카드(선발·불펜·타선·상황 4요소 가중합 → sigmoid)"로 예측해 승률을 계산하고, GitHub Actions가 매일 자동으로 예측 → 웹사이트 갱신 → SNS 포스팅 → 결과 집계까지 수행하는 시스템. 현재(2026-10-28) **월드시리즈(Rays @ Brewers 시리즈)** 진행 중이며 시즌 종료가 임박했다.

---

## 1. 시스템 구성 (2개 레포 + 자동화)

| 구분 | 레포 | 역할 |
|---|---|---|
| 백엔드(파이프라인) | `michaelkim618/mlb-scorecard` | 예측 계산, 결과 갱신, SNS 포스팅, 블로그 생성, GitHub Actions 워크플로 |
| 프론트 + 배포 데이터 | `michaelkim618/mlb-scorecard-web` | React(Vite) 사이트 + **`public/predictions.json` 등 실제 서비스되는 데이터**. Vercel이 main 푸시 시 자동 배포 |

- 백엔드 Actions가 `mlb-scorecard-web`을 체크아웃해 `public/` 아래 데이터를 커밋/푸시한다 (`📊 Auto-update: YYYY-MM-DD (prediction|daily_init|results)` 커밋이 다수).
- 로컬 작업 폴더(Google Drive `Claude Code/MLB Simulation`)에는 `mlb-scorecard-python`, `mlb-scorecard-web`, `mlb-predictor`, `MLB_Scorecard_Instagram`, `패널티 투수 리스트.xlsx` 등 **과거 로컬 사본**이 있다. 정본은 GitHub 레포이며, 로컬 사본은 오래됐을 수 있다. 작업 시 레포를 새로 clone/pull 할 것.

### 1.1 백엔드 주요 파일 (`mlb-scorecard`)
| 파일 | 설명 |
|---|---|
| `src/scorecard_pipeline.py` | 핵심. 경기별 스코어카드 계산 → `predictions.json`/`predictions_YYYY-MM-DD.js` 생성. `--preview`면 내일 미리보기(`predictions.json` 보호) |
| `src/scorecard.py` | `build_scorecard()` — 4요소 가중합, 홈보너스, sigmoid → 승률 |
| `src/mlb_schedule.py` | MLB Stats API 일정/선발. 허용 gameType = `R,F,D,L,W`. `PITCHER_OVERRIDES`(API가 틀린 선발 수동 지정) |
| `src/check_and_post.py` | 30분마다 실행되는 오케스트레이터: 라인업/선발 감지 → 재예측 → 포스팅 타이밍 판단 → SNS |
| `src/update_results.py`, `update_season_results.py` | 결과 반영, `season_results.json` 집계 |
| `src/generate_blog_post.py` | 전날 블로그 글 생성 (ANTHROPIC_API_KEY 필요) |
| `src/kalshi_client.py`, `value_bet.py` | Kalshi 시장확률 vs 모델 → edge / Value Bet |
| `src/*_score.py`, `batter_stats.py`, `lineup_fetcher.py` | 선발/불펜/타선/상황 점수, 라인업 |
| `src/post_to_twitter.py`, `instagram/*` | X(트위터)·인스타 포스팅, 슬라이드 이미지 생성 |
| `config/weights.json`, `config/pitcher_penalties.json` | 가중치, 패널티 투수 목록(영구 유지) |
| `docs/PROCESS_RULES.md` | 일일 파이프라인 규칙서 (필독) |
| `docs/model_changelog.md` | 모델 버전별 변경 기록 |
| `IMPROVEMENT_IDEAS.md` | 모델 개선 아이디어 백로그 |

### 1.2 프론트 주요 파일 (`mlb-scorecard-web`)
| 파일 | 설명 |
|---|---|
| `public/predictions.json` | **오늘 경기 예측(리스트)**. 사이트가 직접 fetch |
| `public/season_results.json` | 시즌 누적 결과 (`games[]`: date/away/home/pick/pick_prob/actual_winner/correct…) |
| `public/output/predictions_YYYY-MM-DD.js`, `predictions_preview_*.js` | 날짜별 상세/History, 내일 미리보기(Tomorrow 탭) |
| `public/post_state_*.json` | 포스팅 상태(중복 방지) |
| `src/components/Hero.jsx` | 홈 상단 "TODAY'S HIGH CONFIDENCE PICK" 배너 |
| `src/components/TodaysGames.jsx`, `GameCard.jsx` | Today's Slate / 경기 카드 |
| `src/hooks/usePredictions.js` | predictions.json 로드·날짜 필터 |
| `vercel.json`, `.github/workflows/ci.yml` | 라우팅, CI(테스트/린트/빌드). 커밋 시 pre-commit `npm test` 실행됨 |

---

## 2. 예측 모델 개요

- **4요소 스코어카드**: SP(선발) / BP(불펜) / BAT(타선) / SIT(상황). 기본 가중치 SP 0.30·BP 0.20·BAT 0.35·SIT 0.15이나, 선발 Cold·불펜보정 등에 따라 **유효 가중치(`eff_weights`)가 경기마다 조정**된다 (예: 0.35/0.22/0.28/0.15).
- `net = (home_total + HOME_BONUS) − away_total` → sigmoid(`k=0.055`) → 승률. `HOME_BONUS` 기본 3.0.
- **박빙 보정(9.5절)**: 원정 승률이 50~58%이고 원정이 우세할 때 3%p 감산(`CLOSE_GAME_ADJ`, 바닥 50.0). → 승률이 정확히 **50.0/50.0**이 되는 경우가 생김 (아래 §5 버그 참고).
- **선발 TBD**: 점수 45점 기본값 등으로 처리되며 `sp_tbd{away,home,both,any}` 플래그 기록. 선발 발표 후 재계산 필요.
- **패널티 투수**: `config/pitcher_penalties.json`에 등록된 투수가 선발이면 해당 팀 승률 차감(영구 유지). 목록은 `docs/PROCESS_RULES.md`.
- **Value Bet / 시장**: Kalshi 확률과 비교해 `edge`, `value_bet`, `extreme_edge`, `consensus` 등 산출. Hot 선발 등은 edge 임계값 상향 필터.
- 모델 버전·변경 내역: `docs/model_changelog.md`, 개선 후보: `IMPROVEMENT_IDEAS.md` (1순위: 양팀 SP Cold 경기 패스 로직 강화).

### `predictions.json` 주요 필드
`date, status(Preview/Live/Final), game_time, game_pk, away, home, away_pitcher(+id,stats,gamelog), home_pitcher, win_prob{away,home}, expected_score, scorecard{away,home{sp_score,bp_score,bat_score,sit_score,total,*_detail}}, model_winner, model_correct, actual_winner, actual_score, lineup_confirmed, sp_tbd, kalshi_prob, edge, value_bet, consensus, low_confidence, notes, model_version`

---

## 3. 자동화 일정 (GitHub Actions, 시간은 LA 기준)

워크플로: `.github/workflows/daily_post.yml` (MLB Scorecard Daily Auto Post), `api_health_check.yml` (매일 08:00 헬스체크)

| 시각 | 모드 | 동작 |
|---|---|---|
| 00:01 | `daily_init` | 당일 예측 초기화(선발 TBD일 수 있음) + 내일 preview. **SNS 포스팅 없음**, 홈페이지만 갱신 |
| 06:00~ 약 30분 간격(~자정) | `prediction` / `results` | `check_and_post.py`: 라인업 확정·선발 발표 감지 → 재예측, 포스팅 타이밍(경기 60~70분 전) 도달 시 인스타/트위터 포스팅(하루 `MAX_PREDICTION_POSTS=1`) |
| 06:00 | `results` | 전날 결과 SNS 포스팅, season_results 갱신, 블로그 생성 |

수동 실행:
```bash
gh workflow run daily_post.yml -R michaelkim618/mlb-scorecard -f date=YYYY-MM-DD -f mode=daily_init   # 홈페이지 예측만 재계산 (SNS 없음, 안전)
gh workflow run daily_post.yml -R michaelkim618/mlb-scorecard -f date=YYYY-MM-DD -f mode=prediction   # 오케스트레이터 1회 실행
gh run list -R michaelkim618/mlb-scorecard --workflow daily_post.yml --limit 5
```
> 정규시즌 경기가 있는 날 `prediction` 모드를 수동으로 돌리면 **SNS 포스팅이 실제로 나갈 수 있다.** 포스팅 의도가 없으면 `daily_init`을 쓸 것.

필요한 GitHub Secrets(값은 문서에 없음, 레포 Settings에서 관리): `SPORTS_DATA_API_KEY, WEB_REPO_PAT, GMAIL_USER, GMAIL_APP_PASS, NOTIFY_TO, TWITTER_API_KEY/SECRET, TWITTER_ACCESS_TOKEN/SECRET, ZERNIO_API_KEY, INSTAGRAM_ACCOUNT_ID, ANTHROPIC_API_KEY`

---

## 4. 이번 세션(2026-10 초~10-28)에서 한 일 — 변경 이력

| 날짜 | 내용 | 위치 |
|---|---|---|
| 10/7 | MIL @ SD: 발표된 선발(Gasser)이 TBD로 남은 문제 수정(데이터 패치) | predictions.json |
| 10/8 | CLE @ CWS 분석(홈어드밴티지 제외 재계산) 제공 | 대화 |
| 10/8 | **tie-break 버그 수정(백엔드)**: 50/50 동률 시 무조건 홈팀을 `model_winner`로 선택 → raw 스코어카드 총점 비교로 변경 | `scorecard_pipeline.py` 커밋 `9cb4a01` |
| 10/8 | 라이브 데이터 CLE@CWS `model_winner`를 Cleveland로 패치 | predictions.json |
| 10/8 | **Hero 배너 버그(프론트)**: `win_prob`만으로 픽 재계산해 동률 시 홈팀 표시 → `model_winner` 신뢰하도록 수정 | `Hero.jsx` 커밋 `66e9a6d` |
| 10/14 | 인스타 카드뉴스 3장(TopView GPT Image 2) + 영문 캡션/해시태그 제작 | 대화(이미지는 TopView 보드) |
| 10/21 | **Today's Slate가 오프데이에 9/25 경기 노출**: 첫 경기 날짜를 "오늘"로 간주하던 로직 → LA 기준 실제 오늘 날짜로 필터 | `TodaysGames.jsx` 커밋 `2d90e50d` |
| 10/27 | **WS 경기 갱신 안 됨**: `check_and_post.py`가 gameType `R`만 허용 → 월드시리즈 선발 발표(Dustin May) 미반영. A안 적용: R/F/D/L/W 허용 + 포스트시즌은 SNS 포스팅 생략 + TBD 선발 발표 감지 시 재예측 | `check_and_post.py` 커밋 `22eec49` |

사용자 결정사항(준수):
- **과거 54개 동률 경기 기록은 소급 수정/표시하지 않는다** ("그냥 넘어가자"). 근거: `season_results.json`에 전체 스코어카드 값이 없어 재계산 불가.
- 포스트시즌 SNS 포스팅은 **하지 않는다**(A안). 홈페이지 갱신만 자동.

---

## 5. 알려진 함정 / 반드시 알아야 할 사항

1. **홈 기본값 버그 패턴**: 확률이 50/50 동률이면 `>=` 비교는 항상 홈팀을 고른다. 백엔드(`model_winner`)·프론트(`Hero.jsx`) 둘 다 고쳤지만, 새 UI/통계 코드에서 `home >= away` 패턴을 쓰면 재발한다. **픽은 항상 `model_winner`를 기준으로.**
2. **CDN/캐시 지연**: predictions.json 수정 후 라이브 반영까지 수 초~수십 초. 확인 시 `?_=$(date +%s)` 캐시 버스터 사용.
3. **날짜 기준은 LA 시간**(워크플로·파이프라인). 프론트 일부는 브라우저 로컬 날짜를 쓰므로 한국 등 다른 시간대에서 하루 어긋날 수 있다(`Hero.jsx`의 `TODAY_DATE`는 로컬 날짜 — 개선 후보).
4. **경기 없는 날**: 파이프라인은 `경기 없음`이면 `predictions.json`을 덮어쓰지 않는다 → 이전 날 데이터가 남는다. 프론트가 날짜로 걸러야 한다(현재 TodaysGames는 처리됨, Hero는 기존에도 처리).
5. **선발 TBD → 발표 후 갱신**: 라인업 확정 전에는 갱신이 안 되던 문제를 `22eec49`에서 보완. 새 로직의 "선발 발표 감지"는 아직 **실전 발동 사례를 못 봤다** — 다음 TBD 경기에서 로그로 확인할 것.
6. **API가 선발을 잘못 주는 경우**: `mlb_schedule.py`의 `PITCHER_OVERRIDES`에 날짜·팀ID→(이름, ID) 수동 지정.
7. **푸시 인증**: 예전 `~/.zshrc`의 `ghp_` 토큰은 현재 없음/무효. 로컬 푸시는 `gh auth` 자격증명을 사용:
   `git -c credential.helper= -c credential.helper='!gh auth git-credential' push https://github.com/michaelkim618/<repo>.git HEAD:main`
8. **mlb-scorecard-web 커밋 시 pre-commit(`npm test`)·CI 있음**. 빌드: `npm install && npm run build`.
9. **데이터 직접 패치 방식**(긴급 시): GitHub Contents API로 `public/predictions.json` GET → 수정 → PUT(sha 필요). 단, 다음 자동 실행이 덮어쓸 수 있으니 근본 원인이 파이프라인이면 코드를 고칠 것.
10. 일부 문서(`PROCESS_RULES.md`)의 "12:30 AM launchd 로컬 실행(main.py)"은 현재도 켜져 있는지 **미확인**. 맥 launchd 상태 확인 필요.

---

## 6. 현재 상태 스냅샷 (2026-10-28 작성 시점)

- 월드시리즈: Tampa Bay Rays vs Milwaukee Brewers (10/23~, 한 경기씩 `gameType=W`). 10/27 경기 예측: MIL 40.2% : TB 59.8%(Rays 픽), 선발 MIL Dustin May vs TB Griffin Jax — 라인업 확정 후 예측 고정.
- 최근 워크플로 실행은 모두 success. 포스트시즌 자동 갱신은 정상.
- 남은 일정: 월드시리즈 종료 후 오프시즌 → 파이프라인은 "경기 없음"으로 계속 돌지만 데이터는 갱신 안 됨(정상).

---

## 7. 다음 할 일 (우선순위 제안)

### 즉시/단기 (월드시리즈 기간)
- [ ] 매 경기일: 홈페이지가 오늘 경기·올바른 선발·모델 픽을 보여주는지 점검 (`predictions.json` 라이브 + Hero 배너)
- [ ] 선발 TBD 경기에서 신규 "선발 발표 감지" 로그(`🧢 선발 발표 감지`) 실제 발동 확인
- [ ] 경기 종료 후 `results`(06:00 PST) 정상 동작 및 `season_results.json` 반영 확인
- [ ] 월드시리즈 결과 정리 콘텐츠(인스타 카드뉴스/요약) 필요 시 제작

### 중기 (시즌 종료 후)
- [ ] **시즌 총결산**: `season_results.json` 기준 정확도(전체/고신뢰/Value Bet/홈·원정/동률), 보정(calibration) 리포트
- [ ] **모델 개선 백로그**(`IMPROVEMENT_IDEAS.md`): both-cold 경기 패스, ERA<3.0 Cold 패널티 완화 등 — 샘플 30경기+ 확보 후 백테스트
- [ ] 동률(50/50) 케이스 재설계: 박빙 보정이 확률을 뭉개지 않도록 개선 + 동률 시 판단 기준 문서화
- [ ] `season_results.json`에 `bat/sit/total` 스코어카드 값 저장하도록 확장(향후 재분석 가능하게)
- [ ] `Hero.jsx` 등 프론트 날짜 기준을 LA 시간으로 통일
- [ ] 2027 시즌 개막 대비: 워크플로/토큰/시크릿 점검, DST 크론 확인, 패널티 투수 목록 리셋 검토
- [ ] 의존성 취약점(`npm audit` high 2건), 번들 크기(>500kB) 정리

---

## 8. 작업 규칙 (Hermes / Claude Code 공통)

1. **사용자 언어**: 한국어로 소통. SNS 콘텐츠(캡션·카드뉴스)는 영어.
2. **밝은 배경**: 카드뉴스/이미지는 너무 어둡지 않게(밝은 팔레트) — 사용자 선호.
3. **SNS 포스팅·퍼블리시 등 외부 노출 행동은 사용자 확인 후** 실행. 포스트시즌 SNS 포스팅 OFF가 현재 정책.
4. **수정 전 라이브 확인**: 문제 보고 시 먼저 라이브 `predictions.json`, 워크플로 로그(`gh run view <id> --log`), 번들 코드를 확인해 원인을 특정한 뒤 고친다 (이번 세션에서 "프론트 vs 백엔드" 오진 사례가 있었음).
5. **선택 변경 시 사용자에게 선택지 제시**(예: A/B/C안). 사용자는 비용·위험이 낮은 최소 변경을 선호.
6. **토큰·키를 문서/대화/커밋에 남기지 않는다.**
7. 커밋 메시지는 변경 이유(Why)를 포함. 푸시 후 Vercel 번들 해시 변경으로 배포 확인.

---

## 9. 자주 쓰는 명령 모음

```bash
# 라이브 예측 확인
curl -s "https://www.mlb-scorecard.com/predictions.json?_=$(date +%s)" | python3 -c "import json,sys;[print(g['date'],g['away'],'@',g['home'],g.get('away_pitcher'),g.get('home_pitcher'),g.get('win_prob'),g.get('model_winner')) for g in json.load(sys.stdin)]"

# MLB 공식 일정/선발 (정답 확인용)
curl -s "https://statsapi.mlb.com/api/v1/schedule?sportId=1&date=YYYY-MM-DD&hydrate=probablePitcher" | python3 -m json.tool | head -80

# 최근 워크플로 실행/로그
gh run list -R michaelkim618/mlb-scorecard --workflow daily_post.yml --limit 5
gh run view <run_id> -R michaelkim618/mlb-scorecard --log | grep -E "경기|선발|포스팅|오류"

# 레포 clone (임시 작업)
git clone https://github.com/michaelkim618/mlb-scorecard.git
git clone https://github.com/michaelkim618/mlb-scorecard-web.git

# 프론트 빌드/테스트
cd mlb-scorecard-web && npm install && npm run build && npm test
```

기존 스킬: Claude Code 환경에는 `/result` 스킬(예측 결과 분석)이 있다 — predictions.json을 읽어 정답/오답과 오답 원인을 분석하는 절차이며, Hermes에서도 같은 절차(위 curl + 비교)로 재현 가능.

---

---

## 10. Codex용 작업 지침

- 코드 수정 → 레포 clone → 수정 → (web 레포는 `npm test`) → `git pull --rebase` → 푸시 → Vercel 번들 해시 변경으로 배포 확인.
- 같은 `main`에 자동화 봇도 푸시하므로 항상 `git pull --rebase` 후 푸시.
- 변경 후 `HANDOFF_MLB_Scorecard.md` §4 변경 이력 표에 한 줄 추가(날짜·내용·커밋)하여 다음 에이전트가 맥락을 이어받게 한다.
- 문제 보고 시 먼저 라이브 `predictions.json`, 워크플로 로그, 실제 번들을 확인해 원인을 특정한 뒤 최소 변경으로 고친다. 선택지가 있으면 A/B안으로 사용자에게 제시.
- 우선 할 일 후보(오프시즌): §7 중기 항목 — 시즌 총결산 리포트, 동률(50/50) 보정 재설계, `season_results.json`에 스코어카드 값 저장 확장, 프론트 날짜 LA 기준 통일, 2027 개막 전 시크릿/크론(DST) 점검.
