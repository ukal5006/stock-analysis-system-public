# Slice 1 — Walking skeleton (리포트 파이프라인 + 샘플 DataSource)

## What to build

리포트 파이프라인의 walking skeleton. 종목 코드/이름을 입력하면 최소한의 리포트(종목 식별 + 현재가 수준)가 만들어져 API를 거쳐 Vue 화면에 렌더되는, 전 계층을 관통하는 가장 얇은 경로다. 외부 크롤링은 **DataSource 인터페이스** 뒤에 두고 이번 슬라이스에서는 **샘플/캐시 구현**만 제공한다. `generate_report(ticker)`가 1차 통합 지점이며, `GET /api/report/{ticker}`가 이를 호출해 리포트 JSON을 반환한다.

이 슬라이스가 이후 모든 슬라이스가 한 섹션씩 얹게 될 **리포트 데이터 구조 계약**과 **샘플 데이터 주입 테스트 seam**(코드베이스 최초의 테스트 패턴 = prior art)을 확정한다.

## Acceptance criteria

- [ ] DataSource 인터페이스가 정의되고, 라이브/샘플을 교체 가능한 형태로 샘플 구현이 존재한다
- [ ] `generate_report(ticker)`가 샘플 데이터를 주입받아 리포트 객체를 반환한다
- [ ] `GET /api/report/{ticker}`가 `generate_report`를 호출해 리포트 JSON을 반환한다
- [ ] Vue 대시보드에서 종목을 입력하면 리포트가 화면에 렌더된다 (최소 필드)
- [ ] 샘플 데이터 주입으로 `generate_report`/API를 오프라인·결정적으로 통과시키는 통합 테스트가 있다

## Blocked by

None - can start immediately
