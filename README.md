# AquaLign 시뮬레이터

물방울의 표면장력으로 칩을 정렬하는 D2W 하이브리드 본더 **AquaLign**의 인터랙티브 시뮬레이터입니다.
첨단패키징기술 기말 프로젝트 (UNIST 신소재공학과, 2026. 12.)

## 할 수 있는 것

- 시나리오 4가지: 성공, 물 과다(브리징), 물 부족(고착), AI 재작업
- 물막 두께, 다이 크기·두께, 초기 오차를 바꾸고 실행
- 위에서 본 칩의 움직임, 정렬 오차 그래프, 장비 상태(토출·배치 → 자가정렬 → 판정 → 건조 → 완료), 이벤트 로그
- 공정 창 지도: 지도를 누르면 그 다이 크기와 물 양으로 조건이 바뀜

## 실행

`index.html` 파일 하나로 동작합니다. 브라우저로 열면 바로 실행됩니다. 설치할 것이 없습니다.

## GitHub Pages로 올리기

1. GitHub에서 새 저장소를 만듭니다 (예: `aqualign`, Public).
2. **Add file → Upload files**로 `index.html`과 `README.md`를 올리고 Commit 합니다.
3. **Settings → Pages**에서 Source를 **Deploy from a branch**, Branch를 **main / (root)** 로 두고 Save 합니다.
4. 1–2분 뒤 `https://aqualign.github.io/` 에서 열립니다.

## 모델

| 항목 | 식 또는 값 | 근거 |
| --- | --- | --- |
| 수평 복원력 | F = −2γL·x / √(h² + x²) | 유도 (표면에너지 미분) |
| 회전 복원 | k_θ = γL³ / (3h) | 유도 |
| 점성 감쇠 | c = μL² / h | 유도 (쿠에트 흐름) |
| 물성 | γ = 0.072 N/m, μ = 1.0 mPa·s, ρ(Si) = 2330 kg/m³ | 물성값 |
| 접촉선 저항 | Δcosθ = 0.01 | 가정 |
| 접촉 | h < 2 µm → 0.15 ms에 접촉, 젖은 면적 40 % | 가정 |
| 브리징 | h > 50 µm → 한쪽 당김 0.3 × 2γL | 가정 |
| 판정 | 50 ms 시점 ±0.2 µm 이내 → 성공 | 설계 기준 |
| AI 재작업 | 20 ms에 판정 → h = 10 µm로 재토출, 최대 3회 | 제안 (실험 전) |

시뮬레이션 결과이며 실험값이 아닙니다.

원리 근거: CEA-Leti·Intel, "Collective Die-to-Wafer Self-Assembly for High Alignment Accuracy and High Throughput 3D Integration," ECTC 2022.
