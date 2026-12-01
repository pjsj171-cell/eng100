# 영어회화 100일의 기적 — 차량용 쉐도잉 앱

『영어회화 100일의 기적』(문성현·넥서스) 음원을 차에서 "듣고 → 따라 말하고 → 외우는" 개인용 PWA.

## 폴더
- `docs/` — 앱 본체 (GitHub Pages로 배포되는 껍데기. 음원·문장 없음)
- `raw/` — 넥서스에서 받은 원본 음원·PDF (git 제외)
- `tools/` — 음원 분석·팩 생성 스크립트 (Node)
- `dist/` — 생성된 `pack.zip`, `days.json` (git 제외)

## 자료 팩 다시 만들기
```
cd tools
node stt_all.mjs      # 음성인식 → out/stt/*.json (최초 1회, ~30분)
node lt_parse.mjs     # 리스닝 PDF → out/lt.json (복습 300문장, 한국어 뜻)
node tts_all.mjs      # 한국어 TTS → out/ko/*.mp3
node build_pack.mjs   # → ../dist/pack-core.zip (265MB), pack-lecture.zip (670MB)
```
`dist/pack-core.zip`(필수)과 `pack-lecture.zip`(선택)을 폰에 복사 → 앱 📦 → "팩 불러오기"로 각각 한 번씩.
문장 구성(days.json)만 바뀐 경우엔 `dist/days.json`(190KB)만 보내 같은 버튼으로 불러오면 됨 — 음원 재복사 불필요.

## 로컬 테스트
```
node tools/serve.mjs   # http://localhost:8080
```

## 앱 동작 원리
- 음원·문장은 IndexedDB에 저장 (오프라인). `navigator.storage.persist()`로 안드로이드 자동 삭제 방지 — 홈 화면 설치 상태여야 승인됨
- 팩이 둘로 나뉨: 핵심팩(대화·복습·한국어TTS)만 있어도 강의 빼고 전부 동작
- 각 Day 음원은 2부 구성: 앞 = 핵심 표현 나열(`k:'x'`, 평균 9문장, 제목 문장 포함) / 뒤 = 미니 대화(`k:'d'`, 평균 10문장). 설정 `shadowScope`로 쉐도잉 범위 선택(기본 `x`)
- 모드 선택 시 OfflineAudioContext로 "문장 → 쉼 → 문장…" 트랙을 WAV로 렌더링해 `<audio>`로 통째 재생 → 화면 꺼도 계속, 블루투스 ⏮⏭ = 문장 이동
- 진도·설정은 localStorage
