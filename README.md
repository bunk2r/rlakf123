# 배를 찾아 떠나는 여정 — Virtual Production 기말 프로젝트

Unreal Engine 5.9 · 레벨 `Content/Maps/Harbor_Main` · 시퀀스 `Content/Cinematics/SEQ_Harbor_Main` (78초, 30fps)

항구에 도착한 '나'가 출항 안내판을 확인하고, 부두를 걸으며 배를 찾고, 조선통신사선을 발견해 기뻐한 뒤 배에 올라 출항하는 이야기입니다.

## 필수 항목 구현 위치

| # | 항목 | 구현 |
|---|---|---|
| 1 | Media Plate | `MediaPlate_DepartureBoard` — 터미널 벽의 출항 안내판 영상 (SH02) |
| 2 | 크로마키 합성 | `Chroma_*` 플레인 + `Content/Media/Chroma/M_ChromaPacked` (컬러/알파 패킹 영상) |
| 3 | 크로마키 소스 정면 그림자 | `Chroma_Front_Walk` (Cast Shadow, 역광 디렉셔널 라이트) — SH03 |
| 4 | 더미 측면 그림자 | `Dummy_SideShadow`(Hidden Shadow) + `Spot_SideShadow` → 컨테이너 벽, 측면캠 영상 위치에 맞춰 이동 — SH04 |
| 5 | Virtual Camera | iPhone Live Link VCam(Pixel Streaming 2)으로 `VCam_SH05` 촬영 → Take Recorder 테이크 `Cinematics/Takes/Takes_20261217/Scene_1_01` → SH05 |
| 6 | Cine Camera 렌즈 3종 이상 | 15mm(VCam), 18mm, 35mm, 50mm, 85mm |
| 7 | 구도 + 무빙 | 고정 구도(SH02, SH06)와 크레인·트래킹·핸드헬드 무빙 혼합 |
| 8 | 모션캡처 백댄서 | 촬영 영상(정면캠_07)에서 마커리스 모션캡처로 동작 추출 → `Content/Mocap/Mocap_Front07` → 백댄서 4명(`BackDancer_1~4`)이 '나'(`Chroma_Leader_Front07`)의 동작을 따라 함 — SH07 |
| 9 | 파티클 | Niagara `FX_Celebrate_*`(축하 파티클), `FX_Firework_*`, 바다 `FX_Ocean` |
| 10 | 배경음악 | 최종 편집본에 삽입 |
| 11 | GitHub | `feature/final` 브랜치 작업 → `main` 병합 (브랜치 유지) |

## 샷 구성

SH01 항구 전경(18mm) → SH02 출항 안내판(50mm) → SH03 부두를 걷는 나·정면 그림자(35mm) → SH04 측면 그림자(50mm) → SH05 Virtual Camera로 배 찾기(15mm) → SH06 조선통신사선 발견(85mm) → SH07 부두 끝 백댄서(35mm) → SH09 배로 향함(35mm) → SH08 출항(18mm)

## 제작 도구

Claude(Anthropic)와 함께 언리얼 파이썬 스크립트·에디터 조작으로 제작했습니다.

## 에셋 출처

- Trawler — Romain Ferre (CC-BY) / Fab
- Fishing Boat — Charlie catling (CC-BY) / Fab
- KHS - JoseonTongsinsaseon — 국가유산청 KOREA HERITAGE SERVICE (CC-BY) / Fab
- Harbor Props Pack vol.1 — heavycross / Fab
- Shipping Container Pack — andersonfo / Fab
- Historic Medieval Harbour Boat — Quixel Megascans / Fab
- Mannequin, Niagara 템플릿 — Epic Games

> 용량 문제로 레벨에서 사용하지 않는 `Content/Smugglers_cove`(13GB)는 저장소에서 제외했습니다.
