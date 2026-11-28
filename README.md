# playx-tts

PLAY X 앱들이 같이 쓰는 음성 합성(TTS) 모델 파일 보관소입니다. 앱은 필요할 때 한 번 내려받아 폰 안에서 씁니다.
이 저장소에는 앱 코드가 없습니다. 파일은 **Releases** 에 있습니다.

## 어느 릴리스를 쓰나요

| 릴리스 | 크기 | 상태 |
|---|---|---|
| **supertonic-3-v2** | 약 181MB | **정상본. 앱은 이것만 받습니다.** |
| supertonic-3 | 약 105MB | **쓰지 마세요.** 소리를 만드는 부분(보코더)까지 압축해서 목소리가 깨져 들립니다. (삭제 예정) |
| **ravi-ko-v2** | 약 19MB | 라비(레이븐볼트) 한국어 작은 목소리 — PLAY X 가 직접 학습. 아래 설명 참고. |
| v1 | 작음 | 처음 올린 목소리 파일. 이미 나간 앱이 쓸 수 있어 남겨 둡니다. |
| **ravi-tiny-ko-v2** | 약 19MB | **라비 작은 목소리(한국어).** PLAY X 가 직접 학습한 모델. 아래 설명 참고. |

## supertonic-3-v2

- 모델: **Supertonic 3** — 만든 곳 Supertone Inc. · https://huggingface.co/supertone-oss-archive/supertonic-3
- 이것은 PLAY X 가 만든 모델이 아닙니다. 위 모델에서 소리를 만드는 부분(보코더)은 **원본(fp32) 그대로** 두고, 나머지 신경망만 8비트로 압축(onnxruntime `quantize_dynamic`, QUInt8)한 뒤 45MB 이하 조각으로 나눈 것입니다.
- 목소리 10개: 여성 F1~F5, 남성 M1~M5. 모델 본체는 모두 같이 쓰고, 목소리 파일은 각각 약 290KB 입니다.
- 받는 주소: `https://github.com/PLAYX1/playx-tts/releases/download/supertonic-3-v2/<파일 이름>`
- `manifest.json` 에 파일 목록·크기·SHA256 이 있습니다. 파일 이름의 `__` 는 폴더 구분입니다(`onnx__vocoder.onnx.part000` → `onnx/vocoder.onnx`). 큰 파일은 `.part000`, `.part001` 순서로 이어 붙입니다.
- 이어받기(Range)가 됩니다.

## ravi-ko-v2 (라비 한국어 작은 목소리)

- PLAY X 가 직접 학습한 **Piper(VITS)** 모델, 8비트(int8) 18.8MB. 「라비」가 「나비」로 들리던 발음을 고친 판(2026-11-27).
- 받는 주소: `https://github.com/PLAYX1/playx-tts/releases/download/ravi-ko-v2/ravi-ko-v2.int8.onnx` (+ `ravi-ko-v2.onnx.json` · `ravi-ko-v2.phonemes.json` · `SHA256SUMS`)
- 레이븐볼트 데스크탑 0.9.56 부터 앱 안에 들어 있는 파일과 같습니다(SHA256 `6fc3c307…5fda`).
- 출력 22,050Hz. 앱이 쓰는 값 `scales = [0.5, 1.0, 0.333]`. 입력은 한글 자모 번호표(84개) — 바꾸는 규칙은 playx-raven `src/ravi-ko-g2p.ts`.
- 출처: 기반 체크포인트 데이터 LibriTTS-R (CC BY 4.0), 학습용 음성 Qwen3-TTS (Alibaba Qwen, Apache-2.0). 「AI 음성」 표시와 함께 적습니다.
  (위 `LICENSE`(OpenRAIL-M)는 Supertonic 3 파일에 대한 것입니다.)

## ravi-tiny-ko-v2 — 라비 작은 목소리 (한국어)

Supertonic 과 **다른 모델**입니다. PLAY X 가 직접 학습한 초소형 기기 안 TTS(Piper/VITS 구조, int8 18.8MB)로, 라비 한 목소리만 냅니다.
레이븐볼트 데스크탑 0.9.56+, 웹앱(11-28), 안드로이드(다음 판)가 이미 씁니다. PLAY X 앱도 이 릴리스를 받아 쓰면 됩니다.

| 파일 | 내용 |
|---|---|
| `ravi-ko-v2.int8.onnx` | 모델 (sha256 `6fc3c307…`) |
| `ravi-ko-v2.onnx.json` | 표본율·음소 id 등 설정 |
| `ravi-ko-v2.phonemes.json` | 음소 표 |
| `ravi-ko-g2p.ts` | 한글 → 음소 id 변환기 (TypeScript, 의존성 없음 · espeak 안 씀) |
| `ravi-ko-g2p-fixture.json` | 변환기 정답 시험 자료 — 옮겨 쓸 때 이걸로 0차이 확인 |
| `SHA256SUMS` | 지문 |

- 받는 주소: `https://github.com/PLAYX1/playx-tts/releases/download/ravi-tiny-ko-v2/<파일 이름>`
- 실행: onnxruntime(웹은 onnxruntime-web WASM, 안드로이드는 onnxruntime-android). 입력 = 음소 id, 출력 = PCM. 문장당 0.5~0.8초(크롬 1스레드).
- 학습: 선생 **Qwen3-TTS 12Hz VoiceDesign/Base (Apache-2.0)** 로 글 설명만으로 만든 라비 목소리 → 합성 6,651문장 → 기반 체크포인트 `rhasspy/piper-checkpoints/_base_model`(**LibriTTS-R, CC BY 4.0**)에서 이어 학습(Kaggle, step 97000).
  ElevenLabs·Higgsfield 음성은 학습에 쓰지 않았습니다(약관상 금지).
- 출처 표시: 앱에 「AI 음성 · 라비 목소리 PLAY X 학습 · LibriTTS-R (CC BY 4.0)」.
- 이 모델의 재배포·다른 용도 사용 조건은 PLAY X 가 따로 정할 때까지 **PLAY X·레이븐볼트 앱 전용**입니다. (아래 OpenRAIL-M `LICENSE` 는 Supertonic 파일에만 해당)
- 모델을 바꿀 때는 새 릴리스(`ravi-tiny-ko-v3`)로 올리고 옛 것은 지우지 않습니다 — 이미 나간 앱이 지문으로 받습니다.

## 라이선스

Supertonic 릴리스: OpenRAIL-M — `LICENSE` 파일을 그대로 두었습니다. 사용 제한과 출처 표시를 이어받습니다.
이 모델로 만든 소리를 앱에서 보여 줄 때는 「AI 음성」 표시와 출처(Supertonic 3 · Supertone)를 함께 적습니다.

## 캐릭터 목소리 설정 (presets/)

PLAY X 앱의 캐릭터 목소리는 새 음성 파일이 아니라 위 모델의 목소리(F1~F5, M1~M5)에 속도·쉼 같은 설정을 붙인 것입니다.
설정 파일은 Releases 가 아니라 이 저장소의 `presets/` 폴더에 있습니다.

- `presets/ravi.json` — 레이븐볼트 라비(F1 · 합성 속도 0.908 · 재생 속도 ×1.1553)
- `presets/commulearn.json` — 커뮤런 캐릭터 26명(목소리·속도·쉼)

앱은 이 설정과 `supertonic-3-v2` 모델(또는 이후 릴리스)을 함께 받아 씁니다. 사람이 말하는 것처럼 들리더라도 AI 음성이므로 앱 화면에 「AI 음성」 표시를 붙입니다.
