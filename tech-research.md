# 📑 주식 분석 시스템 — 구현 기술 문서 조사 리포트

> 조사 도구: **context7** (실시간 최신 공식 문서 기반) · 조사일 2026-06-24
> 대상 스펙: `final_spec.md` (V1 = 분석·추천 시스템)
> 스펙 매핑: 각 라이브러리가 어느 스펙 기능(①~⑤)에 쓰이는지 표시

## 0. 버전 요약표

| 영역 | 라이브러리 | 최신 버전 | 설치 | 스펙 연결 |
|------|-----------|----------|------|----------|
| 데이터 처리 | **pandas** | 2.2.x (Python ≥3.9) | `pip install pandas` | ①②④ |
| 기술적 지표 | **ta** | 0.11.0 | `pip install ta` | ② ④(ATR) |
| 크롤링 | **requests** | 2.x | `pip install requests` | ①②③ |
| 크롤링 | **beautifulsoup4** | 4.12+ | `pip install beautifulsoup4` | ①②③ |
| 백엔드 | **FastAPI** | 0.128.0 (0.115+ 현행) | `pip install "fastapi[standard]"` | ⑤ |
| 저장소 | **SQLAlchemy** | 2.0.x (SQLite 내장) | `pip install SQLAlchemy` | 전체 |
| 프론트 | **Vue** | 3.x (안정판 `vue@3`) | `npm create vue@latest` | ⑤ |

> ⚠️ 버전 호환: pandas 2.x·FastAPI 모두 Python ≥3.9 요구 → 스펙의 "Python 3.9+"와 일치. ta 0.11.0은 pandas 위에서 동작.

---

## 1. 기술적 지표 — `ta` (스펙 ②, ④의 핵심)

스펙 ④ "ATR 기반 손절가"가 최우선이므로 `ta`가 가장 중요합니다. **클래스 API**(권장, 명시적·튜닝 가능)를 사용합니다.

```python
import pandas as pd
from ta.momentum import RSIIndicator
from ta.trend import MACD, SMAIndicator, EMAIndicator
from ta.volatility import BollingerBands, AverageTrueRange

df = pd.read_csv("ohlcv.csv")  # Open, High, Low, Close, Volume

# RSI
df["rsi14"] = RSIIndicator(close=df["Close"], window=14).rsi()

# MACD (line / signal / histogram)
macd = MACD(df["Close"], window_slow=26, window_fast=12, window_sign=9)
df["macd"], df["macd_signal"], df["macd_hist"] = macd.macd(), macd.macd_signal(), macd.macd_diff()

# Bollinger Bands (20, 2σ)
bb = BollingerBands(df["Close"], window=20, window_dev=2)
df["bb_high"], df["bb_mid"], df["bb_low"] = bb.bollinger_hband(), bb.bollinger_mavg(), bb.bollinger_lband()

# 이동평균
df["sma20"] = SMAIndicator(df["Close"], window=20).sma_indicator()
df["sma60"] = SMAIndicator(df["Close"], window=60).sma_indicator()
```

### ⭐ ATR(14) → 손절가 (스펙 ④ 1단계, 기본 룰 B)

```python
# ATR은 High/Low/Close 모두 필요
df["atr14"] = AverageTrueRange(df["High"], df["Low"], df["Close"], window=14).average_true_range()

# 스펙 ④: 손절가 = 현재가 − (ATR배수 × ATR), ATR배수=2
ATR_MULT, R = 2, 2                       # ← 설정 상수로 분리 (스펙 요구: 튜닝 가능)
price    = df["Close"].iloc[-1]
atr      = df["atr14"].iloc[-1]
stop     = price - ATR_MULT * atr        # 손절가
target   = price + R * (price - stop)    # 목표가 = 현재가 + R×(현재가−손절가)
```

이 코드가 스펙 ④의 "ATR 손절 + 손익비 2:1 역산"을 그대로 구현합니다. `ATR_MULT`, `R`을 상수로 분리해 스펙의 "magic number 금지·튜닝 가능" 원칙을 충족합니다.

**볼륨 지표 (선택):**

```python
from ta.volume import OnBalanceVolumeIndicator, MFIIndicator

df["obv"] = OnBalanceVolumeIndicator(close=df["Close"], volume=df["Volume"]).on_balance_volume()
df["mfi"] = MFIIndicator(high=df["High"], low=df["Low"], close=df["Close"],
                         volume=df["Volume"], window=14).money_flow_index()
```

**구현 주의:**
- 모든 지표는 정렬된 `Series` 반환 → 컬럼으로 바로 대입.
- `window=14`면 앞 13행은 `NaN` (`fillna=True`로 채울 수 있음).
- 행은 **오래된→최신** 순 정렬 필수 (`.iloc[-1]`이 최신 봉이 되도록).
- 빠른 프로토타입엔 `ta.add_all_ta_features(df, open=..., high=..., low=..., close=..., volume=..., fillna=True)`로 전체 지표 일괄 생성 가능.
- 문서: https://technical-analysis-library-in-python.readthedocs.io

---

## 2. 데이터 처리 — `pandas` (전 영역 기반)

```python
df = pd.read_csv("ohlcv.csv", parse_dates=["date"], index_col="date").sort_index()

df["sma20"]  = df["Close"].rolling(20).mean()             # 카운트 기반 MA
df["ema20"]  = df["Close"].ewm(span=20, adjust=False).mean()
df["return"] = df["Close"].pct_change()
df = df.dropna()                                          # 워밍업 NaN 제거

# 일봉 → 주봉 리샘플 (DatetimeIndex 필요)
weekly = df.resample("W").agg(
    {"Open": "first", "High": "max", "Low": "min", "Close": "last", "Volume": "sum"}
)
```

- `parse_dates`+`index_col`로 DatetimeIndex 설정 → `.rolling("5D")`, `.resample("W")` 등 시간 기반 연산 가능.
- 네이버에서 받은 한글 컬럼은 `df.rename(columns={"종가":"Close","거래량":"Volume"})`로 표준화.
- `rolling(n)`은 앞 `n-1`행이 `NaN`; 부분 윈도우 값이 필요하면 `min_periods=1`.
- 문서: https://pandas.pydata.org/docs/

---

## 3. 크롤링 — `requests` + `BeautifulSoup` (스펙 ①②③)

**네이버 금융은 EUC-KR 인코딩 + 브라우저 User-Agent 필요** — 이 두 가지가 핵심 함정입니다.

```python
import requests
from bs4 import BeautifulSoup

headers = {"User-Agent": "Mozilla/5.0 (Windows NT 10.0; Win64; x64)"}  # 기본 UA는 차단됨
res = requests.get("https://finance.naver.com/item/main.naver?code=005930", headers=headers)
res.encoding = "euc-kr"                       # ← UTF-8 아님!
soup = BeautifulSoup(res.text, "html.parser")

price = soup.find("p", class_="no_today").get_text(strip=True)     # 현재가
for row in soup.select("table.tb_type1 tr"):                       # 재무 요약 표 (①)
    cells = [td.get_text(strip=True) for td in row.find_all("td")]

for a in soup.select("a.tit"):                                     # 뉴스 헤드라인 (③)
    print(a.get_text(strip=True), a.get("href"))
```

- **OHLCV 수집(②)**: `sise_day.naver?code=...&page=N` 엔드포인트의 HTML 표를 페이지별로 순회 → `soup.select("table.type2 tr")`에서 날짜/시고저종/거래량 추출.
- `select()`(CSS 선택자)는 pip 설치 시 함께 들어오는 Soup Sieve로 바로 동작.
- 스펙 위험요소 대응: 크롤링이 토대이므로 실패 시 **샘플/캐시 CSV fallback** 설계를 같이 둘 것 (Week 0 최우선 착수).

---

## 4. 백엔드 — `FastAPI` (스펙 ⑤ 리포트 API)

```python
from fastapi import FastAPI, HTTPException
from fastapi.middleware.cors import CORSMiddleware
from pydantic import BaseModel

app = FastAPI(title="Stock Analysis API")

# ⭐ CORS — Vue 개발서버(다른 포트)에서 호출하려면 필수
app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:5173"],   # Vite 기본 포트
    allow_methods=["*"], allow_headers=["*"],
)

class AnalysisReport(BaseModel):       # 대시보드 응답 페이로드
    ticker: str; company_name: str
    financial_score: float; news_score: float
    target_price: int; stop_loss_price: int
    recommendation: str                # BUY / HOLD / SELL

@app.get("/report/{ticker}", response_model=AnalysisReport)
def get_report(ticker: str):           # ← 블로킹 크롤링/SQLAlchemy 쓰면 'def' (async X)
    report = load_report_from_db(ticker)
    if report is None:
        raise HTTPException(404, "Ticker not found")
    return report
```

**핵심 포인트:**
- **`async def` vs `def`**: 동기 크롤링(requests)·동기 SQLAlchemy를 쓰므로 **그냥 `def`** 사용 (FastAPI가 스레드풀에서 실행). 블로킹 호출을 `async def`에 넣지 말 것.
- `allow_origins=["*"]`와 `allow_credentials=True`는 **동시 사용 불가** → 해커톤은 Vue 포트를 명시.
- 실행: `uvicorn main:app --reload --port 8000` (또는 `fastapi dev main.py`) / 자동 문서 `http://localhost:8000/docs`.

---

## 5. 저장소 — `SQLAlchemy` 2.0 + SQLite

SQLite는 Python 내장이라 별도 설치 불필요. SQLAlchemy 2.0 선언형 스타일:

```python
from datetime import datetime
from sqlalchemy import create_engine, select
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, Session

class Base(DeclarativeBase): pass

class StockAnalysis(Base):
    __tablename__ = "stock_analysis"
    id: Mapped[int] = mapped_column(primary_key=True)
    ticker: Mapped[str] = mapped_column(index=True)
    rsi: Mapped[float]; news_score: Mapped[float]
    target_price: Mapped[int]; stop_loss_price: Mapped[int]
    recommendation: Mapped[str]
    analyzed_at: Mapped[datetime] = mapped_column(default=datetime.utcnow)

engine = create_engine("sqlite+pysqlite:///stocks.db")   # 파일 기반 (재시작 후 유지)
Base.metadata.create_all(engine)

with Session(engine) as s:                                # 저장
    s.add(StockAnalysis(ticker="005930", rsi=58.3, news_score=0.71,
                        target_price=85000, stop_loss_price=68000, recommendation="BUY"))
    s.commit()

with Session(engine) as s:                                # 최신 리포트 조회 (/report용)
    row = s.scalars(select(StockAnalysis)
        .where(StockAnalysis.ticker=="005930")
        .order_by(StockAnalysis.analyzed_at.desc()).limit(1)).first()
```

- `:memory:` 대신 **파일 기반**(`stocks.db`)으로 데이터 영속화.
- FastAPI 연동: Pydantic 모델에 `model_config = ConfigDict(from_attributes=True)` → `AnalysisReport.model_validate(row)`.
- 동시 쓰기 시 `connect_args={"check_same_thread": False}` + WAL 모드 고려. (해커톤 규모엔 기본값으로 충분)

---

## 6. 프론트엔드 — `Vue 3` (스펙 ⑤ 대시보드)

`<script setup>` Composition API + Vite 스캐폴딩:

```bash
npm create vue@latest   # 공식 스캐폴더 → cd, npm install, npm run dev (포트 5173)
```

```vue
<!-- App.vue : 백엔드 호출 + 로딩/에러/데이터 3-상태 패턴 -->
<script setup>
import { ref, onMounted } from 'vue'
const data = ref(null); const error = ref(null); const loading = ref(true)

onMounted(async () => {
  try { data.value = await (await fetch('http://localhost:8000/report/005930')).json() }
  catch (e) { error.value = e }
  finally { loading.value = false }
})
</script>

<template>
  <div v-if="loading">불러오는 중...</div>
  <div v-else-if="error">에러: {{ error.message }}</div>
  <StockReport v-else :report="data" />
</template>
```

```vue
<!-- StockReport.vue : 자식 컴포넌트 (props로 데이터 전달) -->
<script setup>
const props = defineProps({ report: Object })
</script>
<template>
  <h2>{{ report.company_name }}</h2>
  <p>목표가: {{ report.target_price }} / 손절가: {{ report.stop_loss_price }}</p>
</template>
```

- `axios` 사용 시 `const { data } = await axios.get(url)`로 동일.
- 티커 변경 시 재조회는 `watch(symbol, ...)`.
- **차트 시각화(스펙 우수 가점)**: Vue 자체엔 차트 기능 없음 → **Chart.js(`vue-chartjs`)** 또는 **ECharts(`vue-echarts`)** 래핑. 컴포넌트에서 reactive `report` 데이터를 차트 옵션에 바인딩.

---

## 7. 종합 권고 (스펙 일정 연결)

| 스펙 단계 | 사용 기술 | 비고 |
|----------|----------|------|
| **Week 0** | requests + BeautifulSoup | 네이버 크롤링 **먼저 뚫기** + 샘플 CSV fallback (토대 리스크 조기 제거) |
| **Week 1** | pandas + ta | 재무지표 + MA/RSI/MACD/볼린저/**ATR(14)** 계산 |
| **Week 2** | pandas + 키워드 룰 | 뉴스 점수화 + ④ 손절/목표가 역산 (`ATR_MULT`,`R` 상수 분리) |
| **Week 3** | FastAPI + SQLAlchemy + Vue 3 | API 노출 + DB 저장 + 대시보드(+차트 가점) |

**가장 주의할 함정 3가지:**
1. 네이버 금융 = **EUC-KR 인코딩 + 브라우저 User-Agent** (둘 다 없으면 깨지거나 차단).
2. FastAPI ↔ Vue = **CORSMiddleware 필수** (포트가 8000 vs 5173로 다름).
3. 동기 크롤링/DB는 FastAPI에서 **`def`(async 아님)** 핸들러로 (이벤트 루프 블로킹 방지).
