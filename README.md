# CAD 곡면에서 로봇 궤적까지

CAD 곡면 위에 공구 경로를 만들고, 산업용 로봇 UR5e가 그 경로를 따라가는 관절 궤적으로 바꾼 뒤 정확도·속도·충돌을 검사한 프로젝트입니다.
**계산과 시뮬레이션으로 검증했으며, 실물 로봇은 움직이지 않았습니다.**

![공정 구간](evidence/UR-ANALYTIC-IK-SPRAY-DEMO/captures/process.png)

**[브라우저에서 움직임 보기](https://pf.koraiagent.com/cad-less-robotics/spray-demo/)** · 저장소 안의 [뷰어 파일](evidence/UR-ANALYTIC-IK-SPRAY-DEMO/viewer/index.html)

## 결과

| 확인한 것 | 결과 | 기준 |
| --- | --- | --- |
| 공구 위치 오차 | 최대 0.93 mm | 1 mm 이하 |
| 공구 방향 오차 | 최대 0.0076 rad (약 0.44°) | 0.01 rad 이하 |
| 관절 속도 | 최대 0.93 rad/s | π rad/s 이하 |
| 관절 가속도 | 최대 5.0 rad/s² (한계값에 맞춰 시간 배분) | 5.0 rad/s² 이하 |
| 충돌 | 표본 94,301개에서 0건 | 로봇 자체와 시험 형상 |

궤적은 관절 점 944개, 약 195초입니다. 원값은 [검사 보고서](evidence/UR-ANALYTIC-IK-QUINTIC-TIMESCALE-R1/report.md)에 있습니다.

## 처리 순서

```text
CAD 곡면(STEP) → 공구 경로와 방향 → UR5e 관절값 944점 → 시간 배분 → 정확도·속도·충돌 검사
```

## 막혔던 곳과 해결

1. **MoveIt 직선 경로 기능으로는 전체 경로를 만들지 못했습니다.** 기준을 낮추지 않고 실패로 기록했습니다. ([기록](evidence/P-022/README.md))
2. **관절값 후보를 직접 계산하고, 전체 구간을 한 번에 연결하는 조합을 골랐습니다.** ([기록](evidence/UR-ANALYTIC-IK-PROCESS-FULL-LAYERED-GRAPH/report.md))
3. **MoveIt의 시간 배분 방식(TOTG)은 가속도와 경로 정확도 검사에서 실패했습니다.** ([기록](evidence/UR-ANALYTIC-IK-TOTG-TRAJECTORY-R1/report.md))
4. **점마다 멈추는 5차 시간 배분으로 바꿔 모든 검사를 통과했습니다.** ([기록](evidence/UR-ANALYTIC-IK-QUINTIC-TIMESCALE-R1/report.md))

## 한계

- 점마다 멈추므로 연속 분사 작업에 맞는 속도가 아닙니다.
- 충돌은 정해진 표본에서만 검사했습니다. 표본 사이는 확인하지 않았습니다.
- 실제 컨트롤러, 토크, 진동, 도포 품질은 검증하지 않았습니다.
- 형상은 직접 만든 시험용 곡면이며 실제 제품이 아닙니다.

## 폴더

| 폴더 | 내용 |
| --- | --- |
| `assets/cad` | 직접 만든 시험용 곡면(STEP) |
| `scripts` | 경로 생성, 역기구학, 검사 코드(Python·C++) |
| `reproduction` | 검증에 쓴 UR5e 모델과 출처 |
| `evidence` | 단계별 보고서와 측정값. 폴더 이름의 `P-011` 등은 작업 번호 |

검증 환경은 Ubuntu 24.04, ROS 2 Jazzy, MoveIt 2.12.4입니다. 이 저장소는 개발 원본에서 관련 부분만 추린 공개본이라, 보고서가 언급하는 중간 산출물 일부는 들어 있지 않습니다.

UR5e 모델은 Universal Robots의 공개 패키지에서 생성했습니다(URDF BSD-3-Clause, SRDF Apache-2.0). 출처와 버전은 [model_provenance.json](reproduction/model_provenance.json)에 있습니다.
