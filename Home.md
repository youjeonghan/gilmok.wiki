<div align="center">

<img src="https://raw.githubusercontent.com/youjeonghan/gilmok/master/build/icon.png" width="80" alt="길목 로고" />

**길목** — 서비스 흐름을 분기 라인 위 Scene 프리뷰로 조망·편집하는 데스크톱 앱

[저장소](https://github.com/youjeonghan/gilmok) · [Releases (설치 파일)](https://github.com/youjeonghan/gilmok/releases) · [버전 이력](https://github.com/youjeonghan/gilmok/blob/master/CHANGELOG.md)

<img src="https://raw.githubusercontent.com/youjeonghan/gilmok/master/docs/shot-main.png" width="880" alt="길목 메인 캔버스 — 분기 라인 위 Scene 프리뷰" />

</div>

기획 중인 서비스의 화면(Scene) HTML들을 **플로우 다이어그램 위에 실물 썸네일로** 늘어놓고, 분기(Branch)·구간(Bracket)·노트를 붙여 전체 흐름을 한눈에 본다. 모든 편집은 `flow.json` 하나에 자동 저장되므로 **AI에게는 이 파일 하나만 읽히면** 전체 플로우를 이해시킬 수 있다.

## 문서

| 문서 | 내용 |
|---|---|
| [[시작하기]] | 설치 · 첫 프로젝트 열기 · 데이터 폴더 규약 |
| [[사용법]] | 보기 · 드래그 편집 · 자유 배치 · Scene 갤러리 · 설정 |
| [[flow.json 스펙]] | 스키마 전체 · id 규칙 · 외부 편집 |
| [[Claude Code 연동]] | 내장 터미널 · flow-sync 스킬 · claude.ai/design |
| [[FAQ]] | 설치 경고 · 업데이트 · 데이터 복구 · 문제 해결 |

## 처음이라면

1. [Releases](https://github.com/youjeonghan/gilmok/releases)에서 설치 파일을 받는다 — [[시작하기]]
2. 앱 실행 → **📂 프로젝트**로 `flow.json`이 있는 폴더를 열거나 **＋ 새 프로젝트**를 만든다
3. 조작법은 [[사용법]], AI로 플로우를 편집하려면 [[Claude Code 연동]]
