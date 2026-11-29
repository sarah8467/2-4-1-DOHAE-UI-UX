# DOHAE — Art Travel UI/UX Prototype

> 그림 속 풍경이 당신의 다음 여행이 됩니다.

명화와 개인의 예술 취향을 여행지에 연결하는 모바일 큐레이션 서비스 시안이다. Artistic · Editorial · Immersive · Timeless를 디자인 키워드로 삼아 미술관과 아트 매거진의 감성을 구현했다.

## 프로젝트 체험

- **[실제 웹앱 실행 (GitHub Pages)](https://sarah8467.github.io/2-4-1-DOHAE-UI-UX/bonus/)**
- [Figma 디자인 및 프로토타입](https://www.figma.com/design/rq0MvgWytRuQBj48VWeAMF/DOHAE-%E2%80%94-Art-Travel-UI-UX-Prototype?node-id=1-17&t=r5RhgJSWkuEXPhju-1)
- [Hotspot 연결 증빙](figma/hotspot-flow.png) · [HTML 소스](bonus/index.html) · [작업 로그](work-log.md) · [코랩 세션 리포트](https://github.com/sarah8467/2-4-1-DOHAE-UI-UX/blob/main/%E1%84%8F%E1%85%A9%E1%84%85%E1%85%A2%E1%86%B8%E1%84%89%E1%85%A6%E1%84%89%E1%85%A7%E1%86%AB%E1%84%85%E1%85%B5%E1%84%91%E1%85%A9%E1%84%90%E1%85%B3.md)

## 최종 디자인

| 메인 | 추천 목록 | 여행 상세 |
|:---:|:---:|:---:|
| ![메인](ui/01_HOME.png) | ![목록](ui/02_DISCOVER.png) | ![상세](ui/03_DETAIL.png) |

[저장 완료 팝업](ui/04_SAVE_POPUP.png)

## 사용자 경험 및 구현 범위

메인 → 추천 목록 → 상세 → 저장 완료 팝업 → 상세 복귀. 홈·발견 및 뒤로 가기 연결을 구성했다. Figma의 저장은 인터랙션 시연이며, 보너스 웹앱에서는 취향에 따른 예시 추천 순서 변경, 세 여행지 상세, 저장 목록 및 삭제를 JavaScript로 구현했다. Local Storage를 활용하여 브라우저 내부에 여행지 ID를 기록한다.

## AI 협업 과정

기획 → 공통 디자인 기준 → 이미지 생성 → 프롬프트 수정 → 최종 선별 → Figma 직접 후가공 → Hotspot 연결 → HTML/CSS/JavaScript 변환 → GitHub Pages 배포.

| 시행착오 | 개선 |
|---|---|
| 단일 화면 요청에 복수 화면 생성 | 개별 생성 및 시안 선별 |
| 화면 간 일관성 | 공통 색상·로고 및 이미지 레퍼런스 활용 |
| 불필요한 슬라이드 번호 | 단색 덮기 실패 후 연못 이미지 복제 및 AI 활용 문구 추가 |
| 팝업 디자인의 장식과 큰 제목 | 미니멀 디자인 및 제목 축소 |
| GitHub 동시 업로드 실패 | 문서·폴더 단위 분할 업로드 |
| 한글 파일 경로 404 및 PNG 손상 | 영문 경로 적용, 원본 이미지 재업로드, 공식 리포트 주소 반영 |

## 사용 도구 및 기술

ChatGPT(기획·프롬프트·코드), ChatGPT 이미지 생성(DALL-E), Figma(후가공·프로토타입), Chrome(실행 검증), GitHub 및 GitHub Pages(버전 관리·배포). HTML/CSS/JavaScript, Local Storage.

## 저장소 구조

```text
README.md
work-log.md
코랩세션리포트.md
ui/01_HOME.png
ui/02_DISCOVER.png
ui/03_DETAIL.png
ui/04_SAVE_POPUP.png
figma/hotspot-flow.png
bonus/index.html
process/ (추가 제작 증빙, 등록 예정)
```

## 검증 및 한계

- 2026-11-29 GitHub Pages 주소에서 메인 화면 실행을 사용자 캡처로 확인했다. 로컬 Chrome에서 추천 목록, 상세, 저장 팝업 및 저장 목록 표시도 확인했다.
- 삭제 후 결과, 새로고침 후 저장 유지, 온라인 환경의 전체 버튼 동작, 모바일 실기기 동작은 별도 검증이 남아 있다.
- Figma 외부 보기 권한과 코랩 실제 토론 내용은 최종 확인 및 반영이 필요하다.
- 실제 AI 추천 API, 예약, 서버 DB, 기기 간 동기화는 구현하지 않았다. 여행 코스와 풍경은 시연용이며 실제 현장 사진이나 명화 원본이 아니다.
- 자체 생성 이미지를 레퍼런스로 활용했으며 외부 UI 디자인을 복제하지 않았다. [AI 도구 이용 조건](https://openai.com/policies/terms-of-use/)은 확인 대상이다.
- UI 파일명은 실제 저장소 캡처에 맞췄다. 이미지 원본 자체의 해상도 및 품질은 별도 확인 대상이다.
