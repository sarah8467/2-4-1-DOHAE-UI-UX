# DOHAE — AI 기반 UI/UX 디자인 시안 제작 작업 로그

> 2026-11-29 배포 및 제출 정리본. 실제 확인과 미검증 항목을 구분함.

## 1. 프로젝트 기획
- 서비스명: 도해(DOHAE)
- 목적: 예술 취향과 명화를 여행지에 연결하는 큐레이션 경험 설계
- 대상: 예술·문화·자연·여행에 관심 있는 성인
- 화면: 모바일 9:16, 메인 / 추천 목록 / 상세
- 디자인 방향: 프리미엄 아트 매거진과 미술관의 감성
- 사용자 흐름: 메인 → 추천 목록 → 상세 → 목록 복귀, 저장 상태 시연
- 구현 범위: UI 시안 및 클릭형 프로토타입. 실제 추천 엔진과 서버는 제외.
- 기획 도구: ChatGPT
- 결정 상태: 사용자가 다음 단계 진행을 선택하여 기존 도해 기획과 추천 도구를 채택함.

## 2. 디자인 시스템 및 화면 설계
- 콘셉트: Quiet Luxury, 프리미엄 미술관·아트 매거진. 슬로건: Art Beyond the Frame.
- 화면: 모바일 9:16, 목표 1080×1920px (실제 생성 크기는 추후 확인).
- 색상: 아이보리 #F6F3EC, 포레스트 #233D35, 골드 #B5A078, 차콜 #262824, 세이지 #A8B5A2, 웜그레이 #817F77.
- 글꼴 계획: Cormorant Garamond, Playfair Display, Noto Serif KR, Pretendard.
- HOME: 로고, 수련 콘셉트 이미지, 그림 속 풍경이 당신의 다음 여행이 됩니다, 취향 선택, 나의 예술 여행 찾기.
- DISCOVER: 당신을 위한 예술 여행, 모네의 정원(지베르니), 고흐의 밤(생레미드프로방스), 클림트의 풍경(아터제).
- JOURNEY: 모네가 사랑한 정원, Giverny, France, 수련 연못 이미지, 예시 산책 코스, 저장 버튼.
- 도구 계획: ChatGPT 이미지 생성, Figma 후가공 및 Hotspot.
- 일관성 전략: 공통 프롬프트와 첫 화면 이미지 레퍼런스 사용 예정. 시드 고정은 사용하지 않는 방향.
- AI 이미지와 실제 여행지 사진을 구별하며 여행 코스는 시연용 예시로 표시한다.
- 홈·발견·저장·나 메뉴 중 홈·발견 및 상세 복귀를 중심으로 연결하며 나머지 기능은 시연 범위 외로 명시한다.

## 3. 초안 프롬프트 (대화에 명시된 V1 전문)

Create a high-fidelity mobile UI design for DOHAE, a premium AI-powered art-inspired travel discovery platform.

The service connects users' artistic preferences with travel destinations inspired by famous paintings.

**Design direction**
- Artistic, Editorial, Immersive, Timeless
- Quiet luxury and contemporary art gallery aesthetics
- Premium art magazine-inspired layout

**Color palette**
- Gallery ivory: #F6F3EC
- Deep forest green: #233D35
- Muted gold: #B5A078
- Charcoal black: #262824
- Sage green: #A8B5A2

**Home screen layout**
- Elegant DOHAE wordmark at the top
- Large immersive hero image inspired by Monet's water lily garden
- Main headline: "그림 속 풍경이 당신의 다음 여행이 됩니다."
- Subtitle: "당신의 예술적 취향으로 발견하는 특별한 여행"
- Three preference categories: "자연과 쉼", "빛과 색채", "예술과 도시"
- Primary CTA button: "나의 예술 여행 찾기"
- Bottom navigation: "홈", "발견", "저장", "나"

Use sophisticated serif typography, generous white space, refined visual hierarchy, and intuitive navigation.

Create a single full-screen mobile interface in a 9:16 aspect ratio.

No smartphone mockup, no device frame, no external background, no presentation board, no excessive decoration.

## 4. 수정 및 최종 생성 기록
아래는 실제 대화에서 전달한 지시의 요약이다. 이미지 생성기의 내부 최종 프롬프트 전문은 확인할 수 없어 임의로 복원하지 않았다. 최초 성공 이후 성공한 추가 생성은 9회이며, 별도로 자동 차단 1회가 있었다.

| 버전 | 지시 및 변경 이유 | 실제 결과 | 파일 |
|---|---|---|---|
| V1 | 메인 단일 화면, 9:16 | 세 화면을 한 이미지에 생성 | 01 |
| 차단 | 사용자의 더 세련된 디자인 요청 반영 | 자동 차단, 정확한 사유 미확인 | 없음 |
| V2 | 독창적 수련 정원, 정제된 타이포그래피와 여백, 메인 1장 | 메인 단일 화면 생성 | 02 |
| V3 | 메인 레퍼런스로 목록 페이지 제작 | 메인 재생성, 골드와 곡선 구성이 추가됨 | 03 |
| V4 | 목록 페이지에만 집중, 세 여행지 선택 | 목록 화면 생성, 검색 및 저장 아이콘 추가 | 04 |
| V5 | 지베르니 상세, 예술가 소개, 추천 코스, 저장 | 상세 화면 생성, 1/5 슬라이드 표시 추가 | 05 |
| V6 | 슬라이드 번호 제거, 모네와 수련 정보 정리 | 1/6으로 변경, 공유 추가 | 06 |
| V7 | 다른 요소 유지, 번호와 공유만 제거 | 둘 다 유지, 탭 등 추가 | 07 |
| V8 | 상세 구성 유지, 불필요 요소 제외 | 번호 및 공유 유지, CTA 변경 | 08 |
| V9 | 단일 정원 이미지, 이야기, 코스, 저장만 | 여행 계획 화면 생성 | 09 |
| V10 | 목록과 연결되는 상세 화면만 | 여행 일정 화면 생성 | 10 |

## 5. 최종 선별 및 후가공
메인 03, 목록 04, 상세 05를 선정했다. 공통 로고·아이보리·딥그린·회화풍 이미지와 9:16 비율을 유지했다. 시드 고정 대신 이전 생성 이미지를 레퍼런스로 사용했다. 09~10은 범위 밖의 추가 시안으로 보관했다.

상세의 1/5 표시는 구현하지 않은 슬라이드 기능이었다. AI 재생성으로 제거되지 않아 Figma에서 단색 사각형으로 덮었으나 질감이 어색했다. 연못 이미지 일부를 복제하고 ‘AI 활용 이미지’ 텍스트를 추가해 해결했다. 전후 증빙은 process/evidence/08_단색수정실패.jpg 및 09_후가공.jpg에 있다. 다른 한글 문구의 완전한 교정 여부는 별도 검수 필요.

## 6. 팝업 프롬프트 개선
| 버전 | 실제 대화 지시 요약 | 이유 및 결과 |
|---|---|---|
| V11 | 아이보리, 체크, 저장 완료 제목과 설명, 확인 버튼 | Figma 직접 제작이 어려워 AI 이미지로 전환. 수련 장식이 과도함 |
| V12 | 안예쁘잖아. 세련미! | 자연 장식 제거, 미니멀한 여백과 체크 아이콘 |
| V13 | 여행이 저장되었습니다. 글씨 사이즈를 줄여줘 | 제목 크기 축소, 최종 팝업 채택 |

## 7. Figma 구현
01_HOME, 02_DISCOVER, 03_DETAIL 프레임과 04_SAVE_POPUP을 구성했다. 투명 사각형으로 탭 영역을 만들고 기능별 레이어명을 부여했다. 메인→목록→상세, 뒤로 가기, 홈·발견 연결, 저장 오버레이 열기 및 확인 버튼 닫기를 설정했다. 첫 연결에서 300ms 디졸브 확인. 미리보기 기기 비율 불일치로 검은 여백과 로고 가림이 발생하여 Device 없음 설정을 안내했다. 변경 적용 여부는 별도 검증하지 않았다.

Figma 실행 캡처에서 홈·목록·상세 후가공·저장 팝업 표시를 확인했다. 전체 연결선 캡처 확보. 모든 클릭의 독립적인 성공 여부는 미검증. Figma 저장·나 메뉴는 구현 범위 밖이다. PNG 내보내기 파일 목록 및 미리보기 캡처 확인. 초기 제출 패키지에는 캡처를 자른 임시본을 넣었다. 이후 GitHub ui 폴더에 Figma 내보내기 파일명 4개가 등록된 것을 확인했다. 원본 파일 자체는 별도 검증 대상이다.

## 8. 보너스 코드 변환
ChatGPT로 Figma 시안을 HTML/CSS/JavaScript 단일 파일로 변환했다. 이미지, 텍스트, 버튼을 분리하고 이미지 데이터를 내장했다. 세 취향에 따라 미리 정의한 여행지 순서를 바꾸며 실제 AI API는 사용하지 않았다. 고유 ID garden/night/lake와 localStorage 키 dohae.saved를 사용한다. saveTrip은 중복을 방지하고 persist로 저장한 뒤 팝업을 표시한다. removeTrip은 filter로 ID를 제거한 뒤 저장하고 render로 화면을 갱신한다. 저장소 사용 불가 시 현재 창에서만 저장된다는 안내를 표시한다.

| 검증 항목 | 결과 |
|---|---|
| Chrome 로컬 HTML 실행 | 사용자 캡처 확인 |
| 홈 및 추천 목록 | 표시 확인 |
| 고흐 상세 화면 | 표시 확인 |
| 저장 완료 팝업 | 표시 확인 |
| 저장 목록 | 고흐 여행 표시 확인 |
| 삭제 | 버튼 및 코드 확인, 삭제 후 화면 증빙 없음 |
| 중복 방지 | 코드 확인 |
| 새로고침 후 유지 | 미검증 |

사용자는 전체적으로 잘 작동한다고 보고했으며, 저장 목록과 삭제 버튼이 생성된 원리에 관심을 보였다. Local Storage의 역할을 학습했다. 실제 추천·예약 및 기기 간 동기화는 구현하지 않았다.

## 9. 출처·한계 및 제출
외부 UI 디자인 캡처 미사용. 자체 AI 생성 시안을 레퍼런스로 사용. AI 풍경 및 예시 여행 코스를 구분한다. 이용 약관 확인 링크: https://openai.com/policies/terms-of-use/ (확인 여부는 별도 기록 필요). 코랩 사전 작성은 완료 가능한 사실만 반영하고 토론 항목은 비워 두었다. Figma 외부 접근 권한과 PNG 원본 품질, 코랩 실제 토론은 최종 확인이 남았다. GitHub 등록 및 배포는 아래에 추가 기록했다.


## 10. GitHub 업로드 및 배포 (2026-11-29)

- 저장소: https://github.com/sarah8467/2-4-1-DOHAE-UI-UX (공개 설정 캡처 확인)
- 전체 제출 준비 폴더를 업로드하려던 중 Commit failed / The file is too large 오류가 발생했다. 정확히 어느 파일 또는 요청 크기가 원인이었는지는 확인하지 못했다.
- Markdown 문서 3개 → ui → figma → bonus 순서로 분할 업로드하여 성공했다. 저장소 캡처에서 4개 커밋과 폴더 구성을 확인했다.
- UI 파일은 실제 등록 명칭인 `ui/01_HOME.png`, `ui/02_DISCOVER.png`, `ui/03_DETAIL.png`, `ui/04_SAVE_POPUP.png`에 맞춰 문서 기록을 정정했다.
- Settings → Pages → Deploy from a branch → main → / (root) 설정을 적용했다.
- 배포 주소: https://sarah8467.github.io/2-4-1-DOHAE-UI-UX/bonus/
- 사용자 브라우저 캡처에서 위 사이트의 메인 화면 실행을 확인했다. 온라인 전체 인터랙션 테스트까지 완료했다고 주장하지 않는다.
- 로컬 파일과 웹 호스팅의 차이 및 Local Storage의 출처별 저장 범위를 학습했다.
- 추가 증빙은 중복 선정 원본을 제외하고 JPEG로 경량화했다. 필수 UI PNG와 Hotspot PNG는 변경하지 않는다. 경량화 증빙의 GitHub 등록은 아직 확인되지 않았다.

## 11. 증빙 인덱스

- `process/01_생성.jpg` ~ `13_생성.jpg`: 위 생성 버전별 결과 (차단은 별도 이미지 없음).
- `process/evidence/01_프레임.jpg` ~ `18_HTML저장목록.jpg`: Figma 작업, 후가공 및 로컬 HTML 실행.
- `process/evidence/19_업로드실패.jpg`: GitHub 용량 오류.
- `process/evidence/20_분할업로드완료.jpg`: 4개 커밋 및 폴더 등록.
- `process/evidence/21_Pages설정.jpg`: main/root 배포 설정.
- `process/evidence/22_온라인실행.jpg`: 웹앱 메인 실행.

## 12. 남은 확인

Figma 링크의 외부 보기 권한, UI 원본 해상도 및 전체 문구, 모든 개별 버튼, 삭제 후 결과와 새로고침 후 저장 유지, 모바일 실제 기기, 도구 이용 조건, 코랩 세션 실제 토론 기록. 제출 URL은 저장소 주소이며 웹앱 주소는 추가 체험 링크이다.

## 13. 최종 링크 오류 및 복구 (2026-11-29)

README에서 Hotspot, 작업 로그, 코랩 리포트 링크가 404를 반환했다. 화면상 동일한 한글 파일명이라도 유니코드 정규화(NFC/NFD)가 다르면 경로가 일치하지 않는다. 코랩 리포트의 실제 복사 URL에서 NFD 경로를 확인했다. 작업 로그를 `work-log.md`로 변경했다. Hotspot 파일명 변경 후 2 Bytes의 비정상 파일이 확인되어 원래 Figma 연결 캡처를 `figma/hotspot-flow.png`로 다시 업로드했다. 사용자 캡처에서 2.63 MB 및 이미지 미리보기 정상 표시를 확인했다. 이미지 손상 발생 시점은 확정하지 못했다. 코랩 리포트는 지정 한글 파일명을 유지하고 [실제 복사 주소](https://github.com/sarah8467/2-4-1-DOHAE-UI-UX/blob/main/%E1%84%8F%E1%85%A9%E1%84%85%E1%85%A2%E1%86%B8%E1%84%89%E1%85%A6%E1%84%89%E1%85%A7%E1%86%AB%E1%84%85%E1%85%B5%E1%84%91%E1%85%A9%E1%84%90%E1%85%B3.md)를 README에 반영했다. 수정 README의 GitHub 등록과 전체 링크 클릭 검증은 아직 남아 있다.
