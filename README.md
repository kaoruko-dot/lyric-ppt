# 가사 PPT · lyric-ppt

악보 사진이나 PDF를 올리면 **가사만 골라 읽어** 바로 쓸 수 있는 **`.pptx` 슬라이드**로 만들어 주는 웹앱입니다.
서버 없이 브라우저에서만 동작하고, GitHub Pages에 그대로 올려 쓸 수 있어요.

**사이트: https://kaoruko-dot.github.io/lyric-ppt/**

## 쓰는 법

1. **Gemini API 키** — [aistudio.google.com/apikey](https://aistudio.google.com/apikey)에서 무료 키를 만들고 사이트에 한 번 넣어 두세요. `키 테스트`를 누르면 그 키로 실제 쓸 수 있는 Gemini 모델 목록으로 선택지가 자동 갱신됩니다. 키는 이 브라우저(`localStorage`)에만 저장되고, 인식 요청은 구글 API로 바로 갑니다.
2. **악보 올리기** — 사진(JPG·PNG·WEBP) 여러 장 또는 여러 쪽 PDF를 끌어다 놓거나, `Ctrl`+`V`로 붙여넣으세요. PDF는 각 쪽을 고해상도 이미지로 바꿔 순서대로 읽습니다.
3. **가사 다듬기** — AI가 뽑은 제목·가사를 고치고, `2줄씩 / 3줄씩 / 4줄씩 나누기`로 슬라이드를 나눕니다. 빈 줄이 슬라이드 구분이에요.
4. **디자인 & 내려받기** — 비율(16:9·4:3), 테마, 색, 글꼴, 크기, 정렬, 그림자, 배경 이미지를 고르고 **PPTX 다운로드**.

## 가사 추출 규칙

Gemini Vision에 아래를 지시합니다.

- 곡 제목과, 노래하는 순서대로의 가사 줄만 남깁니다.
- 오선지·음표·쉼표, 코드(`C`, `Am7`, `G/B`, `F#m7`), 박자·조성, 템포·셈여림(`Allegro`, `mf`, `rit.`), 마디 번호, 작곡·작사·저작권 문구, 파트 표기는 버립니다.
- 음절이 띄어 쓰였거나 하이픈으로 끊긴 가사는 붙입니다. (`하 늘 을` → `하늘을`)
- 페이지가 이어지면 순서대로 잇고, 경계에서 겹치는 줄은 지웁니다.
- 없는 가사를 만들어내지 않습니다.

## 파일

```
index.html          앱 전체 (HTML + CSS + JS, 외부 라이브러리는 CDN)
manifest.json       PWA 매니페스트
icon-192.png        아이콘
icon-512.png
icon-512-maskable.png
apple-touch-icon.png
favicon-32.png
```

- **PDF.js** 3.11.174 — PDF 쪽을 캔버스 이미지로 렌더
- **PptxGenJS** 3.12.0 — `.pptx` 생성

## 로컬에서 열기

```bash
python3 -m http.server 8000
# http://localhost:8000
```

`index.html`을 파일로 바로 열어도 대부분 동작하지만, PDF 변환과 저장은 로컬 서버로 열 때 가장 안정적입니다.

## 개인정보

- API 키와 스타일 설정은 브라우저 `localStorage`에만 저장됩니다.
- 업로드한 악보 이미지는 저장되지 않고, 가사 추출 요청 때만 구글 Gemini API로 전송됩니다.
- 이 사이트에는 서버가 없습니다. (정적 파일만 호스팅)
