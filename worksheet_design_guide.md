# 학습지 디자인 가이드

이 문서는 다른 수업 학습지를 만들 때 같은 톤으로 재현하기 위한 공통 디자인 규칙이다. 문제 수, 단원명, 문항 내용은 수업에 맞게 바꾸고, 아래의 규격과 구조만 유지한다.

## 기본 방향

- A4 한 장 인쇄를 기본으로 한다.
- 전체 인상은 미니멀하고 깔끔하게 만든다.
- 색은 흑백과 연한 회색 중심으로 사용한다.
- 장식 요소, 파스텔 배경, 아이콘, 과한 테두리는 쓰지 않는다.
- 학생용과 교사용 정답지를 같은 레이아웃으로 만든다.
- 학생용은 답안 칸을 비워 두고, 정답용은 같은 위치에 정답을 넣는다.

## 파일 구성

- 학생용 HTML: `*_student.html`
- 교사용 정답 HTML: `*_answer.html`
- 두 파일은 같은 CSS와 같은 문항 구조를 사용한다.
- 정답용은 제목 끝에 `정답`을 붙이고, 답안 텍스트만 굵게 처리한다.
- 사용자가 PDF 생성을 요청하면 학생용과 교사용 정답용을 모두 PDF로 만든다.
- PDF 파일명은 HTML 파일명과 대응되게 `*_student.pdf`, `*_answer.pdf` 형식으로 만든다.

## 문서 규격

HTML 화면용 레이아웃과 PDF 출력용 레이아웃은 다르게 잡는다. 화면에서는 학습지가 보기 좋게 중앙에 떠 보이도록 내부 여백을 주고, PDF에서는 A4 인쇄 영역을 기준으로 상단 간격과 페이지 수를 따로 맞춘다.

화면용 기본 규격:

```css
@page {
  size: A4;
  margin: 8mm;
}

.page {
  width: 210mm;
  min-height: 297mm;
  margin: 0 auto;
  padding: 10mm;
  background: #ffffff;
  border-top: 6px solid #111827;
}
```

- 브라우저에서 바로 열고 인쇄할 수 있어야 한다.
- PDF가 필요하면 브라우저 인쇄에서 PDF로 저장한다.
- 학습지는 최종 PDF 기준으로 A4 1페이지 안에 들어가야 한다.
- HTML 화면에서 한 장처럼 보여도 PDF에서 2페이지가 될 수 있으므로, PDF 생성 후 반드시 페이지 수를 확인한다.
- 화면용 `.page` 여백과 PDF용 `@media print .page` 여백은 다르게 적용될 수 있다.
- PDF에서 상단 굵은 선과 제목 사이가 좁으면 `@media print .page`의 위쪽 padding을 조정한다.
- 화면 배경은 연한 회색, 실제 학습지 영역은 흰색으로 둔다.
- 인쇄 시에는 배경 회색이 사라지도록 한다.

PDF 출력용 규격:

```css
@media print {
  body {
    background: #fff;
  }

  .page {
    width: auto;
    min-height: auto;
    margin: 0;
    padding: 6mm 0 0;
  }
}
```

PDF 출력 규칙:

- `@page margin`은 `8mm`를 기본으로 한다.
- 화면용 `.page` padding은 `10mm`를 기본으로 한다.
- PDF용 `@media print .page` padding은 `6mm 0 0`을 기본으로 한다.
- PDF에서 상단 굵은 선과 제목 사이가 너무 좁으면 `6mm` 값을 키운다.
- PDF가 2페이지로 넘어가면 상단 padding을 무작정 줄이기보다 표 padding, 섹션 간격, 글자 크기, 하단 여백을 함께 조정한다.
- PDF 생성 후 학생용과 정답용 모두 페이지 수가 1인지 확인한다.

## 폰트

기본 본문 폰트는 `NanumSquareRoundB`를 사용하고, 제목/문제/보기/표 머리글/정답처럼 강조가 필요한 곳에는 `NanumSquareRoundEB`를 사용한다. 폰트 파일은 학습지 HTML 기준 상대 경로에 두고 `@font-face`로 직접 로드한다.

```css
@font-face {
  font-family: "NanumSquareRoundB";
  src: url("./NanumFontSetup_TTF_SQUARE_ROUND/NanumSquareRoundB.ttf") format("truetype");
  font-weight: 700;
  font-style: normal;
}

@font-face {
  font-family: "NanumSquareRoundEB";
  src: url("./NanumFontSetup_TTF_SQUARE_ROUND/NanumSquareRoundEB.ttf") format("truetype");
  font-weight: 800;
  font-style: normal;
}

body {
  font-family: "NanumSquareRoundB", "Hancom Gothic Bold", "NanumSquare Regular", "Noto Sans KR", "Malgun Gothic", "Apple SD Gothic Neo", Arial, sans-serif;
}
```

- 문서 본문은 `NanumSquareRoundB`를 사용한다.
- 제목, 문제 지시문, 보기, 표 머리글은 `NanumSquareRoundEB`를 사용한다.
- 표 본문 내용은 `NanumSquareRoundB`를 사용한다.
- 정답지에서는 정답 텍스트만 `NanumSquareRoundEB`로 강조한다.

## 상단 구조

상단은 제목 영역과 학생 정보 영역으로 나눈다.

```html
<div class="title-row">
  <div>
    <h1>학습지 제목</h1>
  </div>
  <div class="meta" aria-label="학생 정보">
    <span>( &nbsp;&nbsp;&nbsp; )학년 ( &nbsp;&nbsp;&nbsp; )반</span>
    <span>이름 ( &nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; )</span>
  </div>
</div>
```

제목 규칙:

- 제목은 왼쪽에 둔다.
- 제목이 길면 의미 단위로 직접 줄바꿈한다.
- 글자가 음절 단위로 어색하게 끊기지 않도록 `word-break: keep-all`을 적용한다.

학생 정보 규칙:

- 오른쪽 위에 둔다.
- 학년반 형식은 `(   )학년 (   )반`으로 쓴다.
- 이름은 `이름 (          )` 형식으로 쓴다.

## 학습 목표

학습 목표는 제목 아래 한 줄 박스로 둔다.

```html
<p class="goal">학습 목표: 수업 목표 문장</p>
```

규칙:

- 가능한 한 한 줄로 작성한다.
- 너무 길면 문장을 짧게 다듬는다.
- 강제 줄바꿈이 필요할 때만 의미 단위로 `<br>`을 사용한다.
- `white-space: nowrap`을 사용해 한 줄 목표가 깨지지 않게 할 수 있다.

## 섹션 구조

각 문제는 하나의 `section`으로 묶는다.

```html
<section>
  <h2>1. 문제 지시문</h2>
  <!-- 보기, 표, 답안 칸 -->
</section>
```

섹션 규칙:

- 섹션 자체는 테두리와 배경을 투명하게 둔다.
- 문제 지시문은 `1. ...` 형태로 한 줄에 쓴다.
- 큰 제목과 별도 안내 문장을 나누지 않는다.
- 문제 지시문은 굵게 표시한다.
- 문제 내용은 표 중심으로 배치한다.

## 보기 상자

보기는 문제 지시문 아래에 둔다.

```html
<div class="word-bank">보기: 항목1, 항목2, 항목3</div>
```

규칙:

- 보기 상자는 흰 배경, 얇은 회색 테두리로 만든다.
- 보기 텍스트는 굵게 처리한다.
- 중앙 정렬한다.
- 보기 항목은 쉼표로 구분한다.
- 보기 항목은 정답 순서와 다르게 섞어 배치한다.
- 여러 문항의 정답이 보기에서 왼쪽부터 순서대로 나오지 않게 한다.
- 같은 문항에 들어가는 여러 정답도 보기 안에서 한곳에 몰아두지 않는다.

## 표 규칙

가능하면 문항은 표로 정리한다.

```html
<table>
  <colgroup>
    <col style="width: 70%;">
    <col style="width: 30%;">
  </colgroup>
  <thead>
    <tr>
      <th>질문</th>
      <th>답</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>문항 내용</td>
      <td class="answer-cell"></td>
    </tr>
  </tbody>
</table>
```

표 디자인:

- 표는 `border-collapse: collapse`를 사용한다.
- 표 테두리는 `#d1d5db` 계열의 얇은 회색선을 사용한다.
- 표 머리글만 연한 회색 배경과 굵은 글씨를 사용한다.
- 표 본문은 흰 배경과 보통 굵기를 사용한다.
- 문장형 내용은 왼쪽 정렬한다.
- 답안 칸은 비워 두고 테두리로만 칸을 만든다.
- 문장이 음절 단위로 잘리지 않게 `word-break: keep-all`을 적용한다.

## 답안 칸

표 안 답안 칸은 밑줄을 따로 넣지 않는다.

```html
<td class="answer-cell"></td>
```

규칙:

- 표 셀 자체가 답안 칸 역할을 하게 한다.
- 밑줄형 답안 칸은 표 밖 짧은 답안에만 사용한다.
- 표 안에 밑줄을 넣으면 높이가 어긋나 보일 수 있으므로 피한다.

## 정답지 규칙

정답지는 학생용과 같은 표 구조를 유지한다.

```html
<td><span class="answer">정답</span></td>
```

정답 표시:

- 정답 텍스트만 굵게 처리한다.
- 정답 색은 검정 또는 진한 회색을 사용한다.
- 정답 외의 표 본문 내용은 굵게 처리하지 않는다.

## 줄바꿈 규칙

- 제목, 학습 목표, 표 안 문장에는 `word-break: keep-all`을 적용한다.
- 한글 문장이 `관찰합 / 니다`처럼 음절 단위로 끊기지 않게 한다.
- 긴 제목은 자동 줄바꿈에 맡기지 말고 의미 단위로 직접 `<br>`을 넣는다.
- 표 문장이 좁은 칸에서 어색하게 끊기면 열 비율을 조정한다.

## 권장 CSS 요약

```css
body {
  margin: 0;
  color: #000;
  background: #f3f4f6;
  font-family: "NanumSquareRoundB", "Hancom Gothic Bold", "NanumSquare Regular", "Noto Sans KR", "Malgun Gothic", "Apple SD Gothic Neo", Arial, sans-serif;
  line-height: 1.45;
}

.title-row {
  display: flex;
  align-items: flex-end;
  justify-content: space-between;
  gap: 16px;
  border-bottom: 1.5px solid #111827;
  padding-bottom: 11px;
  margin-bottom: 10px;
}

h1 {
  margin: 0;
  color: #000;
  font-size: 26px;
  line-height: 1.25;
  letter-spacing: 0;
  word-break: keep-all;
  font-family: "NanumSquareRoundEB", "NanumSquareRoundB", "Hancom Gothic Bold", sans-serif;
}

.goal {
  margin: 0 0 11px;
  padding: 7px 10px;
  border: 1px solid #d1d5db;
  background: #ffffff;
  font-size: 17px;
  font-weight: 700;
  font-family: "NanumSquareRoundEB", "NanumSquareRoundB", "Hancom Gothic Bold", sans-serif;
  line-height: 1.35;
  word-break: keep-all;
  white-space: nowrap;
  text-align: center;
}

section {
  margin-top: 10px;
  padding: 0;
  border: 1px solid transparent;
  background: transparent;
}

h2 {
  display: flex;
  align-items: center;
  gap: 8px;
  margin: 0;
  padding: 7px 10px;
  border-bottom: 1px solid transparent;
  color: #000;
  background: transparent;
  font-size: 19px;
  font-family: "NanumSquareRoundEB", "NanumSquareRoundB", "Hancom Gothic Bold", sans-serif;
}

table {
  width: 100%;
  border-collapse: collapse;
  table-layout: fixed;
  font-size: 16px;
}

th,
td {
  border: 1px solid #d1d5db;
  padding: 7px 8px;
  vertical-align: middle;
  word-break: keep-all;
}

th {
  background: #f3f4f6;
  color: #000;
  font-weight: 800;
  font-family: "NanumSquareRoundEB", "NanumSquareRoundB", "Hancom Gothic Bold", sans-serif;
  text-align: center;
}

td {
  font-weight: 400;
}

.word-bank {
  margin: 8px 10px;
  min-height: 30px;
  padding: 5px 9px;
  border: 1px solid #d1d5db;
  background: #ffffff;
  font-size: 17px;
  font-weight: 800;
  font-family: "NanumSquareRoundEB", "NanumSquareRoundB", "Hancom Gothic Bold", sans-serif;
  text-align: center;
  word-break: keep-all;
}

.answer-cell {
  height: 34px;
  background: #ffffff;
}

.feature-text {
  text-align: left !important;
  font-weight: 400;
}

.answer {
  color: #000;
  font-weight: 800;
  font-family: "NanumSquareRoundEB", "NanumSquareRoundB", "Hancom Gothic Bold", sans-serif;
}
```
