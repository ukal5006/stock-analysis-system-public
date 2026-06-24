# Slice 2 — 기업 분석(①) 재무 지표 (PER/PBR/ROE/EPS/부채비율/배당)

## What to build

기업 분석(①) 한 갈래를 전 계층으로 관통한다. 샘플 재무 데이터를 입력받아 `analysis`가 **PER·PBR·ROE·EPS·부채비율·배당수익률**을 순수 함수로 계산하고, 동종 업종/과거 대비 **저평가/고평가 시그널**을 산출한다. 결과가 리포트의 financials 섹션에 담겨 API를 거쳐 대시보드의 재무 영역에 표시된다.

## Acceptance criteria

- [ ] 샘플 재무 데이터 → PER·PBR·ROE·EPS·부채비율·배당수익률 계산 (순수 함수)
- [ ] 저평가/고평가 간단 시그널이 각 지표(또는 종합)에 표시된다
- [ ] 리포트 구조에 financials 섹션이 포함되고 API 응답에 실린다
- [ ] 대시보드에 재무 지표 영역이 렌더된다
- [ ] 알려진 입력에 대한 지표 계산 스폿 단위 테스트가 있다

## Blocked by

- Slice 1 — Walking skeleton (리포트 파이프라인 + 샘플 DataSource)
