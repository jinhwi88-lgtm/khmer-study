# 캄보디아어 공부 앱

원본 쇼츠 13편에서 추출한 **원어민 음성 119개**로 만든 웹뷰 학습 앱.

## 구성
- `index.html` — 앱 전체 (단일 파일, 외부 의존성 없음)
- `data.js` — 13강 · 63개 항목 데이터 (한국어 / 발음 / 단어 풀이 / 정답)
- `audio/` — 원본 영상에서 잘라낸 음성 클립 (`{강}_{항목}_{ko|km}.mp3`)

## 기능
| 탭 | 내용 |
|---|---|
| 📚 강의 | 13강 단어장. 항목마다 캄보디아어/한국어 원음 재생, ★ 즐겨찾기, 학습 진도 |
| 🎴 플래시카드 | 영상과 같은 **한국어 → 3·2·1(틱) → 캄보디아어** 훈련. 자동 진행 ON/OFF, 범위 선택(전체/강별/즐겨찾기) |
| 🎧 듣기 퀴즈 | ① 단어·문장: 음성 듣고 한국어 뜻 4지선다 ② 숫자 테스트: 숫자 듣고 값 고르기. 10문제, 최고 기록 저장 |
| ⭐ 즐겨찾기 | 모아둔 항목만 복습 |

진도·즐겨찾기·최고기록은 localStorage에 저장됨.

## 로컬 실행
```bash
python -m http.server 8931 --directory app
```
→ http://localhost:8931

## 안드로이드 APK (웹뷰)
가장 간단한 방법 — Capacitor:
```bash
npm init -y
npm i @capacitor/core @capacitor/cli @capacitor/android
npx cap init "캄보디아어 공부" com.hdi.khmer --web-dir app
npx cap add android
npx cap open android   # Android Studio에서 빌드
```
`app/` 폴더가 그대로 assets로 들어가므로 오디오 포함 오프라인 동작.

iOS는 `@capacitor/ios` 추가 후 동일.
