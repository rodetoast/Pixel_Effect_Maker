# (6) Pixel Effect Maker — 신규 제품 방향 및 연구 인계
2026-12-08 · 사용자와 GPT의 제품 방향 합의 기록. 구현 명세 초안이며 기술 스택, 최종 UI, 외부 코드 도입 및 배포 승인은 별도다.

## 사용자 결정
- 기존 v0.0.25 Early Preview는 실험 자산으로 보존한다. 신규 제품은 기존 화면이나 Python에 얽매이지 않고 설계한다. 기존 소스·미커밋 자료·프로젝트 파일을 폐기하지 않는다.
- 이펙트 지식이 없는 사람도 픽셀 이펙트 애니메이션을 쉽게 제작할 수 있어야 한다. 숙련되면 같은 도구에서 정교한 전문 작업도 가능해야 한다. 전문가 역시 간편 제작을 활용할 수 있어야 한다. 단순화를 이유로 표현력을 제한하지 않는다.
- React는 예시이지 지정 기술이 아니다. 객관적 비교 후 적합한 기술을 선택하며 Python을 버리는 것도 허용한다.
- GitHub의 기발한 아이디어와 적법하게 재사용 가능한 코드를 적극 활용한다. 판매 목적이 없더라도 라이선스·고지·의존성·리소스 권리는 확인한다.
- Southpaw 제품군의 공통 디자인을 계승한다. GPT와 Codex가 GitHub를 통해 정확한 설계 의견, 시각 자료, 결과와 결정 이력을 공유한다. 다른 대화에서 복구할 수 있도록 중요한 합의와 보류를 기록한다.

## 제품 비전과 편집 경험 (GPT 제안, 세부 확정 전)
**Easy to learn, deep to master.** 픽셀 게임 이펙트 제작의 반복 작화 시간을 줄이고 전문 제어를 제공한다.
- Quick Create: 폭발/참격/마법/화염/전기/파편 등 유형 선택, 형태·팔레트·세기·크기·지속 시간·방향 조절, 즉시 미리보기. 이미지 없이 시작하거나 사용자 소스를 선택.
- Edit: 생성 결과를 레이어/컴포넌트별로 편집, 움직임·색·파티클·타이밍 제어.
- Advanced: 키프레임/커브/보간, 마스크·블렌드, 이벤트/서브 이미터, 시뮬레이션, 추후 선택적 노드 편집.
- 세 수준은 독립 파일 형식이 아닌 동일 문서/명령/Undo의 다른 표현이다. 수준 전환은 데이터 손실이나 변환을 일으키지 않는다. 간편 파라미터가 수동 편집을 묵시적으로 덮어쓰지 않도록 override/재적용 범위를 설계한다. 모드 이름과 개수는 UX 검증 후 확정.
- 실제 캐릭터 동작과 합성하여 공격/타격/소멸 타이밍 검토, 이펙트만 출력 가능. (4) Ase Viewer 등과의 연계는 후속 협업 후보이지 승인된 변경은 아니다.
- 공통 디자인: [Southpaw Design System](https://github.com/rodetoast/southpaw-development-hub/blob/main/docs/design-system/README.md). 네이비 #151822, 패널 #202432, 경계 #393E51, 주 실행 #7146BD, 선택 #302743/#9F87E4, Pretendard Variable. 실제 아트 색상 보존. 조밀한 작업 공간, 일관된 얇은 경계, 과도한 카드/장식/팝업 지양. 캔버스 중심, 필요 시 라이브러리/레이어/Inspector/Timeline 펼침. 진단은 요청형.

## 차별화 및 기능 후보
- 이미지 없이 절차적 픽셀 이펙트 생성 + 사용자가 그린 Animated Source를 파티클로 활용.
- 파티클/절차적 작화/유체/이미지 변형 모듈을 하나의 작업 흐름으로 조합.
- 결과 중심 프리셋에서 정밀 편집으로 자연스럽게 전환; 전문가도 빠른 시작.
- 캐릭터 기준 실무 합성, Loop/Seam 검사, A/B Seed/Variation 비교, 공유 프리셋.
- 비파괴 생성 + 편집 가능한 프레임으로 Bake, 부분 수정. Aseprite 원본 유지 및 교환.
- 정확한 픽셀/시간 출력, PNG Sequence/Sprite Sheet/GIF 및 게임용 메타데이터 후보. 초기부터 모든 기능을 구현하지 않는다.
- 경쟁 참고: Aseprite의 Cel/태그/프레임, After Effects의 키 선택/이동/커브, Pixel Composer의 절차적 노드 합성, PixelOver의 픽셀 애니메이션 변형, Effekseer의 파티클 계층, Rive의 애니메이션 편집. 개별 기능의 독점성이나 세계 최초 주장이 아니다.

## 외부 기술 조사 후보 (미감사·미통합)
| 후보 | 조사 목적 |
|---|---|
| [pixelfx](https://github.com/patch-gg/pixelfx) | 절차적 이펙트 라이브러리, Seed/색상/출력 |
| [Pixel Ability FX Generator](https://github.com/GameDev-Toolkit/pixel-ability-fx-generator) | 형태·속성·색상 조합과 쉬운 생성 UX |
| [Effekseer](https://github.com/effekseer/Effekseer) | 파티클·계층·서브 이미터 |
| [Pixelbolt](https://skulitom.github.io/Pixelbolt/) | 유체 기반 화염/연기/폭발 |
| [Pixelorama](https://github.com/Orama-Interactive/Pixelorama) | Godot 픽셀 편집/팔레트/타임라인 |
| [Pixeldust](https://github.com/pjferri/pixeldust) | 이미지 기반 입자 |
| [ImGuizmo](https://github.com/CedricGuillemet/ImGuizmo) | 기즈모·타임라인 인터랙션 |
| [Sprite Fusion Pixel Snapper](https://github.com/Hugo-Dz/spritefusion-pixel-snapper) | 픽셀 격자 보정 |
| [Pixel Effect Generator](https://github.com/minerva-studio/pixel-effect-generator) | 결정론적 생성과 저장 후보 |
| [Arcadia Effects](https://github.com/xaidan777/Arcadia-Effects) | Preview/Seek/Export 및 그래프 후보 |
| [Chorono Editor](https://github.com/codie1982/chorono-editor) | 2D 애니메이션/프리셋 후보 |
| [LibreSprite](https://github.com/LibreSprite/LibreSprite) | 프레임/레이어 구조 참고; GPL 조건 검토 |
위 링크와 기능은 대화에서 발굴한 연구 후보이며 현재 전체 소스, 실제 라이선스 및 통합 가능성을 감사한 결과가 아니다. 존재/활성 상태·기준 커밋·LICENSE·파일별 고지·폰트/이미지/셰이더·전이 의존성·출력 사용권을 확인한다. MIT/BSD/Apache/CC0 등 우선 검토; LGPL/GPL/AGPL 등 결합·재배포 의무 별도 판단; 무라이선스 코드 복제 금지. 아이디어 참고/독립 재구현/코드 재사용을 구분한다. 승인된 도입 시 third-party notice 및 출처/커밋/수정 기록을 남긴다.

## 기술 선정 및 구조 (미확정)
React/Vue/Svelte/순수 TS + Electron/Tauri, Godot + C#/GDScript, Avalonia + C#/SkiaSharp, Qt Quick + C++/Python, Rust + egui/wgpu, C++ 기반 대안 등을 객관 비교한다. 이전 React 우선 추천은 확정 결정이 아니다. 유력 2~3개만 동일 작은 workload로 비교: 128x128 생성, 팔레트 변경, 60프레임 재생, 키 이동/자동 스크롤, PNG 출력, 실제 Windows 입력/DPI/IME, 메모리/지연/배포/오픈소스 재사용/유지보수. 가중 점수는 가설이지 벤치마크가 아니다.
- Source/Clip/Layer/Emitter/Property Track 분리. 시간·FPS·원본 duration·source speed·출력 sampling의 명시적 계약. 동일 Seed/시간에서 재현 가능한 평가. 미리보기와 Export의 픽셀/알파/시간 일치.
- 공통 생성 모듈 인터페이스: parameters, seed, time, capabilities, render; 알고리즘별 내부 편집 가능 범위를 명시. 외부 UI를 그대로 합치지 않는다. 레이어/타임라인 기본, 내부 그래프 가능, 고급 노드는 후속.
- 단일 문서 코어/명령/Undo, 화면 및 렌더러 분리. 원자 편집, 안전한 저장/복구, 기존 FORMAT22 읽기/변환 시 원본 보호, 구조화 진단. GPU 사용은 정확성 검증 후.
- 기존 실험판의 알고리즘/테스트/타임라인 경험을 선택적으로 재사용한다. 기존 기능별 회귀 결과는 새 제품 검증으로 자동 승계하지 않는다.

## 기존 타임라인 학습 및 미해결 상태
[작업 큐](../../tasks/WORK_QUEUE.md), [타임라인 감사](../../TIMELINE_CUSTOM_ARCHITECTURE_AUDIT.md), [Phase 1.5 보고서](../../TIMELINE_CUSTOM_POC_PHASE15_REPORT.md) 참고.
- 사용자 평가: 프레임 번호/위치, Shift/Ctrl 선택, Playhead 분리는 좋음. 스크롤/줌 개선 요청. 한글/색/키 가독성 완전 승인 아님.
- Phase1.5 독립 POC 214 관련 테스트 PASS 및 3 DPR 진단은 과거 자동 검증이며 Native 완전 승인/Production 이식 아님.
- 사용자 후속 요구: 노란 Playhead도 화면 밖 드래그 자동 수평 스크롤; FrameRange/CellRange의 분리가 적절한지 객관 비교; After Effects식 사각형 키 선택 및 다중 키 이동. 기본 제안은 눈금 scrub, 프레임 스트립 시간 선택, 빈 본체 Marquee, 키 드래그 그룹 이동. 동일 시간 delta, 값/보간/트랙 보존, 충돌/경계·취소·Undo 원자성. 실제 구현 및 승인 미확인.
- Resource→Effect 회전 재생 사용자 FAIL 및 CP2 의존 차단은 기존 작업 큐에 보존. 신규 설계가 이를 해결했다고 주장하지 않는다.

## 다음 단계 / 승인 경계
1. 기존 자산·기능·파일 계약 감사, 외부 후보 소스/라이선스 정밀 조사 및 생성 결과 샘플.
2. 초보자와 전문가 대표 제작 시나리오(참격, 폭발, Animated Source 등) 및 조작 흐름 설계.
3. 유력 기술 비교 실험 및 결과 기반 선정.
4. 공통 문서/모듈/시간 모델, Southpaw UX 시안 검토.
5. 하나의 완전한 제작 흐름(생성→편집→미리보기→PNG 출력), 이후 전문 기능 확장.
6. 실무 검증 및 별도 승인된 패키징/런처 편입. 최종 후보에는 공통 RELEASE_NOTES_GUIDE에 따른 사용자용 노트와 제품 아이콘 커밋 고정 경로 인계.
현재는 제품 방향·연구 계획 기록만 승인. 외부 코드 실제 도입, 기술 확정, 제품 구현, 기존 파일 폐기, 운영 공개는 미진행.

## GPT ↔ Codex 시각 자료 및 지식 공유
[공통 시작](https://github.com/rodetoast/southpaw-development-hub/blob/main/docs/AI_START_HERE.md) · [개발 규칙](https://github.com/rodetoast/southpaw-development-hub/blob/main/docs/DEVELOPMENT_RULES.md) · [연속성 관리](https://github.com/rodetoast/southpaw-development-hub/blob/main/docs/SUPERVISOR_CONTINUITY.md).
- 사용자 승인 시 GPT는 설계 시안 PNG/SVG/HTML/CSS/동작 계약을 docs/design-references/에 직접 등록하고 커밋 고정 링크로 Codex에 전달. 실제 구현은 docs/ui-reviews/에 대표 PNG/GIF/영상 및 상태/기준 소스 커밋/검증 범위를 등록.
- GPT는 실제 접근 가능한 픽셀을 보고 검토하며 보고서만 확인한 경우 구분한다. GitHub 접근 실패 시 통합 참조와 필요한 합본 PNG 사용. 계정 연결 강제 및 반복 캡처 금지.
- 중요한 합의/거절/보류/대안/검증과 다음 작업은 기존 상태·설계·중앙 요약에 작업 단위로 기록. 원본 대화·회사 비공개 아트·개인정보는 공개하지 않는다. 다른 세션 자동 호출/백그라운드 동기화를 가정하지 않는다.
- 이 문서는 대화 중 제안된 구조와 사용자 결정을 정리한 것이다. 이전 인라인 SVG/외부 참고 이미지는 확정 시안이 아니며 원본 이미지 권리/정확성 미검증으로 복제하지 않는다. 후속 승인 시 자체 시각 자료를 등록한다.
