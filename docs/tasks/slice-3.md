# Slice 3 — 차트 분석(②) 기술적 지표 (MA/RSI/MACD/볼린저/거래량/ATR)

## What to build

차트 분석(②) 한 갈래를 전 계층으로 관통한다. 샘플 OHLCV(과거 시세)를 입력받아 `analysis`가 **MA·RSI·MACD·볼린저밴드·거래량·ATR**을 순수 함수로 계산하고, 이를 종합한 **매수/매도/관망 시그널**을 룰 기반으로 산출한다. 결과가 리포트의 chart indicators 섹션에 담겨 대시보드에 지표 + 차트 시각화로 표시된다.

**ATR은 ④ 목표가/손절 계산에 재사용**되므로 이 슬라이스에서 신뢰할 수 있게 계산되어야 한다.

## Acceptance criteria

- [ ] 샘플 OHLCV → MA·RSI·MACD·볼린저밴드·거래량·ATR 계산 (순수 함수)
- [ ] 차트 지표를 종합한 매수/매도/관망 룰 시그널이 산출된다
- [ ] 리포트 구조에 chart indicators 섹션이 포함되고 API 응답에 실린다
- [ ] 대시보드에 차트 지표 + 시각화(지표 오버레이)가 렌더된다
- [ ] 알려진 시계열에 대한 지표 스폿 단위 테스트가 있다 (특히 ④에 재사용되는 ATR)

## Blocked by

- Slice 1 — Walking skeleton (리포트 파이프라인 + 샘플 DataSource)
