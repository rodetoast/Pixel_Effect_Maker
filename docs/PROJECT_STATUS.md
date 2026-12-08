# Pixel Effect Maker 개발 현황

확인일 2026-11-24 · 기본 브랜치 `main` · [개발 브랜치](https://github.com/rodetoast/Pixel_Effect_Maker/tree/codex/migration-checkpoint-20261117) · [조사 기준 소스 커밋](https://github.com/rodetoast/Pixel_Effect_Maker/commit/ca7155277cd5c9c6651e2a4d1634584072633885)

아티스트가 레이어와 키프레임으로 픽셀 이펙트를 만들고 미리 봅니다.

- 제품 표시명 **Pixel Effect Maker** · 런처 app_id 미확정
- 기술 구성 Python, PySide6, PyInstaller
- 구현 기능 레이어, 이펙트 편집, 키프레임, 미리보기 및 내보내기

## 배포 상태

Rod 운영 카탈로그에 등록되지 않았습니다.

소스 저장소의 독립 Latest Release는 확인되지 않았습니다.

## 개발과 검증

소스 0.0.25 Early Preview입니다. 운영 카탈로그 및 독립 Latest Release는 확인되지 않았습니다.

**알려진 제약과 미검증** 새 Windows 바이너리 및 직원 배포 상태는 미확인입니다.

이번 확인에서는 원격 Git과 공개 서명 카탈로그를 대조했습니다. 기능 시험과 패키징은 기존 보고서의 범위를 따릅니다.

## 패키징과 다음 단계

README, build_preview.bat, Pixel_Effect_Maker.spec의 폴더형 Preview 절차를 따릅니다. [공통 배포 절차](https://github.com/rodetoast/southpaw-development-hub/blob/main/docs/RELEASE_GUIDE.md)

**다음 단계** 런처 편입은 승인된 제품 식별자와 후보가 확정된 뒤 검토합니다.

[README.md](https://github.com/rodetoast/Pixel_Effect_Maker/blob/ca7155277cd5c9c6651e2a4d1634584072633885/README.md) · [app/version.py](https://github.com/rodetoast/Pixel_Effect_Maker/blob/ca7155277cd5c9c6651e2a4d1634584072633885/app/version.py) · [build_preview.bat](https://github.com/rodetoast/Pixel_Effect_Maker/blob/ca7155277cd5c9c6651e2a4d1634584072633885/build_preview.bat) · [Pixel_Effect_Maker.spec](https://github.com/rodetoast/Pixel_Effect_Maker/blob/ca7155277cd5c9c6651e2a4d1634584072633885/Pixel_Effect_Maker.spec) · [개발 허브 요약](https://github.com/rodetoast/southpaw-development-hub/blob/main/projects/pixel-effect-maker.md)

## 2026-12-08 신규 제품 방향 (설계 기록)

사용자 결정: 기존 실험판을 보존하고 초보자도 쉽게 제작하며 전문가도 정밀하게 편집할 수 있는 신규 제품을 설계한다. Python 유지나 React 채택을 강제하지 않는다. 적법한 오픈소스 기술을 적극 조사·활용한다. Southpaw Design System을 계승한다.

[제품 방향·연구 후보·기존 타임라인 요구·GPT/Codex 시각 자료 인계](https://github.com/rodetoast/Pixel_Effect_Maker/blob/079098a8d7001d8944b29edeca5989f179549cf1/docs/design-references/rebuild-20261208/README.md). 다음 작업은 외부 소스/라이선스 및 기존 자산 정밀 감사, 대표 제작 시나리오, 유력 기술 비교다. 기술 스택/최종 UI/코드 도입은 미확정. 이번 기록은 문서만 변경하며 기존 구현·검증·운영 상태를 변경하지 않는다.
