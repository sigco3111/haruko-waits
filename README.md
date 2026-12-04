<div align="center">

# 하루코는 기다려 (Haruko Waits)

**브라우저에서 바로 즐기는 3D 1인칭 심리 애니메이션 어드벤처 — 비공식 한국어판**
*Three.js · WebGL 2 · Rapier3D · Web Audio · 한국어 / English / Русский*

[![플레이](https://img.shields.io/badge/▶_바로_플레이-sigco3111.github.io/haruko--waits-ff8fb3?style=for-the-badge)](https://sigco3111.github.io/haruko-waits/)

</div>

> [!IMPORTANT]
> **비공식 한글화 포크입니다.** 원작은 [deqwreew-oss/haruko-waits](https://github.com/deqwreew-oss/haruko-waits)이며, 이 저장소는 원작에 한국어 UI·자막·게임 속 글자를 추가한 개인 학습/감상용 번역판입니다.
> 원작 저장소에는 별도의 LICENSE 파일이 없어 모든 권리는 원작자에게 있다고 보고, 비상업·비영리로만 공개합니다. **원작자나 모델 제작자가 요청하면 즉시 내리겠습니다.**

## 한국어판에서 달라진 점

- 설정 → 언어에서 **한국어 / English / Русский**를 고를 수 있고, 처음 접속하면 한국어로 시작해요.
- 메뉴, 설정, 챕터 이름, 아이템 설명, 메모, 선택지, 자막, 3D 방 안의 포스터·메모·화면 글자 등 약 1,100개 문장을 한국어로 번역했어요. (러시아어 원문 기준 사전에 한국어를 추가하는 방식이라 영어판과 같은 위치가 모두 번역돼요.)
- 한글이 깨지지 않도록 **Gowun Dodum**(SIL OFL 1.1) 한글 부분집합 글꼴을 추가했어요. 기존 글꼴 이름의 한글 영역만 대체해서 영문 글자 모양은 그대로예요.
- **음성은 원작 그대로**(러시아어 224줄 / 영어 224줄)예요. 한국어 음성은 없고 한국어 자막이 나와요. 설정 → 오디오에서 음성 언어를 바꿀 수 있어요.
- 게임 로직, 3D 모델, 스토리, 음성은 수정하지 않았어요.

## 스크린샷 (한국어판 실행 화면)

<table>
  <tr>
    <td width="50%" align="center"><img src="docs/screenshots/ko-menu.jpg" alt="한국어 메인 메뉴" width="100%"><br><sub><b>메인 메뉴</b> — 언어 선택 버튼(RU / EN / KO)과 한국어 메뉴</sub></td>
    <td width="50%" align="center"><img src="docs/screenshots/ko-prologue.jpg" alt="프롤로그 한국어 자막" width="100%"><br><sub><b>프롤로그</b> — 새 게임 시작 직후 한국어 자막</sub></td>
  </tr>
</table>

> 위 화면은 클라우드 브라우저(소프트웨어 렌더링)에서 캡처했어요. 이 환경에서는 프레임이 매우 느려 메뉴와 프롤로그 첫 자막까지만 직접 확인했고, 이후 장면의 번역 표시는 사전 방식 특성상 같은 위치에 적용되지만 실제 플레이로 전부 검증하지는 못했어요. 어색하거나 번역이 빠진 곳은 이슈로 알려 주세요. 원작 장면 스크린샷은 [README.en.md](README.en.md)에 있어요.

## 플레이 방법

- **온라인**: https://sigco3111.github.io/haruko-waits/ (WebGL 2 지원 브라우저, 데스크톱 권장, 첫 로딩이 조금 길어요)
- **로컬 실행**: 브라우저가 `file://`에서 fetch를 막으므로 저장소 루트에서 간단한 서버를 켜세요.

```bash
python -m http.server 8000
# http://localhost:8000
```

조작: `WASD` 이동 · `Shift` 달리기 · `E`/클릭 상호작용 · `C` 웅크리기 · `Q`/`R` 엿보기 · `Tab` 소지품 · `Esc` 일시정지

## 번역 구조 (기술 메모)

| 파일 | 내용 |
| :--- | :--- |
| `src/bootstrap.js` | 러시아어 원문 → 영어(`EN`) / 한국어(`KO`) 사전과 `__hkTr()` 변환 함수. `ko` 모드에서는 한국어 사전을 먼저 보고, 없으면 영어로 대체해요. 숫자가 들어가는 문장(챕터, 조각, 점수 등)은 정규식 규칙으로 처리해요. |
| `src/main.js` | Vite 번들. 언어 선택 버튼에 `KO`를 추가하고 기본 언어를 `ko`로 바꾼 것 외에는 원본 그대로예요. |
| `src/style.css` | 한글 글꼴(`@font-face`, 한글 유니코드 범위 한정) 추가. |
| `assets/fonts/GowunDodum-ko-subset.woff2` | Gowun Dodum 한글 부분집합(KS X 1001 + 번역에 쓰인 글자). |
| `README.en.md`, `README.ru.md` | 원작 README (원문 보존). |

## 크레딧 (원작 README 기준)

- **아이디어와 프롬프트**: Just a dragon ([@Waguri_Kaoruko8](https://x.com/Waguri_Kaoruko8))
- **프롬프트로 게임 생성**: [@uiduqwer](https://t.me/uiduqwer) (Telegram)
- **4K WebGL 2 최적화 (`v1.0.1`, PR #1)**: [@doldol22312](https://github.com/doldol22312) with Gemini 4 Neon
- **FPS 최적화, 버그 수정, 영어 현지화**: Gemini 4 Neon
- **음성 합성**: Fish Audio (`s2.1-pro-free`)
- **기술**: Three.js, Rapier3D, Web Audio API, SIL OFL 글꼴
- **한국어 번역·글꼴 추가**: sigco3111 (비공식)

> [!IMPORTANT]
> **3D 캐릭터 모델 — Kley ([@Kleymir_Art](https://x.com/Kleymir_Art) / [@Kleymir_](https://x.com/Kleymir_))**
> 3D 캐릭터 모델에 대한 모든 권리는 원 아티스트에게 있습니다. 비상업 프로젝트이며, 아티스트가 모델 삭제를 요청하면 즉시 내립니다.
> [Patreon](https://patreon.com/kleymirabal) · [Fanbox](https://kleymir.fanbox.cc)

원작 소개와 스크린샷은 [README.en.md](README.en.md) / [README.ru.md](README.ru.md)를 참고하세요.
