# 구현 Task (Vertical Slices)

`PRD.md`를 바로 구현 가능한 **세로 슬라이스(tracer bullet)** 단위로 쪼갠 것이다.
각 슬라이스는 data → analysis → levels/recommend → report → api → web 전 계층을 관통하며 그 자체로 시연/검증 가능하다.
#1이 리포트 데이터 구조 계약과 샘플 주입 테스트 seam을 박고, 이후 슬라이스가 한 섹션씩 얹는다.

| Slice | 제목 | Blocked by | 비고 |
|---|---|---|---|
| [1](slice-1.md) | Walking skeleton — 리포트 파이프라인 + 샘플 DataSource | — | 계약/테스트 seam 확정 |
| [2](slice-2.md) | 기업 분석(①) 재무 지표 | 1 | |
| [3](slice-3.md) | 차트 분석(②) 기술적 지표 | 1 | ATR은 ④에 재사용 |
| [4](slice-4.md) | 목표가/손절(④) ATR + 손익비 2:1 + 근거 | 3 | ⭐ 최우선·최고 리스크 |
| [5](slice-5.md) | 종목 추천(③) 뉴스 키워드 룰 + 합산 | 2, 3 | |
| [6](slice-6.md) | 종합 리포트(⑤) + 대시보드 완성 | 4, 5 | |
| [7](slice-7.md) | 라이브 크롤러 + 자동 fallback | 2, 3, 5 | 코어 밖 스모크 테스트 |
| [8](slice-8.md) | (가점) 재무 기반 적정주가 병행 표시 | 2, 4 | |
| [9](slice-9.md) | (가점) 다중 종목 비교 분석 | 6 | |

## GitHub 이슈 매핑

같은 task가 양쪽 레포에 발행되어 있다 (레포별 이슈 번호 상이).

| Slice | public (`stock-analysis-system-public`) | private (`stock-analysis-system`) |
|---|---|---|
| 1 | #2 | #3 |
| 2 | #3 | #4 |
| 3 | #4 | #5 |
| 4 | #5 | #6 |
| 5 | #6 | #7 |
| 6 | #7 | #8 |
| 7 | #8 | #9 |
| 8 | #9 | #10 |
| 9 | #10 | #11 |

전부 `ready-for-agent` 라벨로 발행됨 (AFK 에이전트 착수 가능).
