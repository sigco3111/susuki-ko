<p align="center"><img src="docs/logo.svg" alt="Susuki" width="520"></p>

# 스스키 (Susuki) 한글판

스스키는 납작한 픽셀 아트 단면을 여러 층으로 쌓아 3D처럼 보이는 장면을 만드는 Rust/WebGPU 엔진입니다. 게임과 레벨, 에셋 제작 도구를 코드에서 다룰 수 있습니다. 이 저장소는 [Baylel Games 원작](https://github.com/Baylel-Games/susuki)의 비공식 한국어 포크입니다. [원본 README](README.en.md)는 수정하지 않고 보존했습니다.

## 데모 3종

| 데모 | 즐기는 방법 | 기본 조작 |
|---|---|---|
| **황혼의 들판** | 바람 부는 들판을 지나 신사로 향하고 산적을 상대합니다. 공격으로 기력을 모아 능력을 사용합니다. | `WASD` 이동, 왼쪽 클릭 공격, 오른쪽 클릭 방어, `Q` 회전 베기, `E` 돌풍, `R`/`Space` 회피, `Esc` 메뉴 |
| **레인스트라이크** | 비 내리는 항구의 역, 야시장, 나루터 등 여섯 구역에서 격투를 이어 갑니다. | `WASD` 이동, `J` 공격, `K` 발차기, `L` 받아치기·방어, `Space` 회피, `Esc` 메뉴 |
| **에게해 랠리** | 차고에서 차와 구간을 고릅니다. 차량 26종, 구간 10개에 걸쳐 경쟁 또는 기록 주행을 할 수 있습니다. | `W` 가속, `S` 제동·후진, `A`/`D` 조향, `Space` 핸드브레이크, `Esc` 메뉴 |

브라우저에서 WebGPU와 하드웨어 가속이 켜져 있어야 합니다. 렌더러 실험실에서는 날씨, 카메라, 스프라이트, UI 등 여러 기능을 작은 장면 단위로 볼 수 있습니다. 실험실의 기술 항목과 원작 에셋에 새긴 문구, 랠리의 원본 음성은 영어 등 원래 언어가 남아 있습니다.

## 원작 실행 화면

![한국어 데모 선택 화면](docs/susuki-ko-launcher.png)

위는 로컬 브라우저에서 캡처한 한국어 데모 선택 화면입니다.

아래는 레이아웃과 게임 내용을 보여 주는 **원작 제공 이미지**입니다.

| 황혼의 들판 | 레인스트라이크 | 에게해 랠리 |
|---|---|---|
| ![신사 앞 전투](docs/field-3.png) | ![빗속 격투](docs/rainstrike.png) | ![해안 구간을 달리는 랠리 차량](docs/viraj.png) |

## 구현된 시스템 상세

- **스프라이트 스택:** 물체를 담은 단면 묶음을 높이순으로 배치합니다. 카메라가 회전하거나 기울어질 때 별도 3D 모델 없이 다른 방향의 실루엣을 볼 수 있습니다.
- **시간·날씨:** 바람과 비, 안개, 시간대와 야간 조명이 렌더링과 배경음에 반영됩니다. 장면마다 재질과 날씨를 고르는 구성은 원작과 같습니다.
- **입력 및 저장:** 입력과 앱 상태를 엔진이 관리하고, 각 예제 게임이 조작·메뉴·HUD를 구현합니다. 키 바인딩, 내부 게임 ID, 에셋 경로와 저장 데이터 형식은 한글화에서 변경하지 않았습니다.
- **랠리:** 브라우저는 차고 자료를 먼저 읽고, 시작 시 선택된 구간·차량·엔진음의 패키지를 별도로 가져옵니다. 타이어, 서스펜션, 손상, 코스 음성은 원본 로직과 데이터를 사용합니다.

## 기술 상세와 구조

| 경로 | 역할 |
|---|---|
| `src/render.rs`, `src/shaders/` | wgpu 렌더 패스, 스프라이트·조명과 UI 셰이더 |
| `src/ui.rs`, `src/ko-glyphs.bin` | 기존 ASCII 점 글꼴과 11,172개 완성형 한글 음절 비트맵. ASCII의 폭과 좌표는 유지하고, 한글만 9×9 픽셀과 10픽셀 전진 폭을 적용합니다. |
| `examples/field/`, `examples/rainstrike/`, `examples/viraj/` | 데모별 입력·게임 상태·메뉴·화면 구성 |
| `web/`, `tools/build-web.js`, `tools/build-lab.js` | HTML 진입점과 Rust/WASM·데이터팩 빌드 |
| `docs/` | 엔진 기술 문서, 예제 화면, 라이선스 |

## 로컬에서 실행

Rust 안정 버전, Node.js와 WebGPU 지원 브라우저가 필요합니다. Linux에서는 ALSA 및 libudev 개발 패키지를 먼저 설치하세요. `wasm-bindgen-cli`는 `Cargo.lock`의 `wasm-bindgen`과 정확히 같은 버전을 사용합니다.

```bash
rustup target add wasm32-unknown-unknown
cargo install wasm-bindgen-cli --version 0.2.130 --locked
node tools/build-web.js
node tools/build-lab.js
node tools/serve-web.js
```

`http://localhost:8080`에서 데모 3종을 열 수 있습니다. `cargo test --locked --release --lib`는 엔진 라이브러리 테스트를 실행합니다.

## 원작 및 라이선스

- Baylel Games의 Susuki: [MIT](LICENSE).
- Lee Minseo의 [Galmuri9](https://github.com/quiple/galmuri)에서 만든 한글 비트맵: [SIL OFL 1.1](docs/licenses/Galmuri-OFL.txt).
- 에게해 랠리의 엔진 녹음, 음악과 보조 운전자 음성: [별도 크레디트](examples/viraj/art/engine-credits.txt).
