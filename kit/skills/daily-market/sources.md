# 지표 원천 목록 (indicators.json에 그대로 복사)

상태: 운영 = 기본 6종(시험에서 값 확인) / 미확인 = 넣기 전에 daily-market 4절 값 대조 필수
원천 종류: ecos(한국은행 Open API, 시험용 키 sample) · fred(미국 연준 FRED CSV). Claude가 아침 발행 때 직접 읽는다. derived(두 지표의 차이 계산)도 쓸 수 있다.
Yahoo Finance·네이버 금융은 Claude의 자동 읽기를 막고, 금융투자협회는 해외 서버 접속을 막아 쓰지 않는다.

## 1. 기본 6종 (템플릿 indicators.json과 같음)
```json
{"id": "kr3y", "label": "국고채 3년", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010200000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "cd91", "label": "CD 91일", "group": "금리", "unit": "%", "decimals": 2, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010502000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "usdkrw", "label": "원/달러 환율", "group": "환율", "unit": "원", "decimals": 1, "change": "abs", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "731Y001", "item": "0000001", "cycle": "D"}, "lo": 500, "hi": 3000, "jump_pct": 5}
{"id": "kospi", "label": "KOSPI", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "802Y001", "item": "0001000", "cycle": "D"}, "lo": 100, "hi": 100000, "jump_pct": 20}
{"id": "kosdaq", "label": "KOSDAQ", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "802Y001", "item": "0089000", "cycle": "D"}, "lo": 50, "hi": 100000, "jump_pct": 20}
{"id": "nasdaq", "label": "NASDAQ", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "FRED(NASDAQCOM)", "fetch": {"type": "fred", "series": "NASDAQCOM"}, "lo": 1000, "hi": 1000000, "jump_pct": 15}
```

## 2. 추가 후보
```json
{"id": "kr10y", "label": "국고채 10년", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010210000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "aa3y", "label": "회사채 3년(AA-)", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010300000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "base", "label": "한국은행 기준금리", "group": "금리", "unit": "%", "decimals": 2, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "722Y001", "item": "0101000", "cycle": "D", "calendar": true}, "lo": 0, "hi": 15, "jump": 1}
{"id": "jpykrw", "label": "원/100엔 환율", "group": "환율", "unit": "원", "decimals": 2, "change": "abs", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "731Y001", "item": "0000002", "cycle": "D"}, "lo": 300, "hi": 3000, "jump_pct": 5}
{"id": "eurkrw", "label": "원/유로 환율", "group": "환율", "unit": "원", "decimals": 2, "change": "abs", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "731Y001", "item": "0000003", "cycle": "D"}, "lo": 500, "hi": 4000, "jump_pct": 5}
{"id": "cpi", "label": "소비자물가지수", "group": "물가", "unit": "", "decimals": 2, "change": "pct", "source": "한국은행 경제통계시스템(ECOS)", "note": "월 기준(2020=100)", "fetch": {"type": "ecos", "table": "901Y009", "item": "0", "cycle": "M"}, "lo": 50, "hi": 300, "jump_pct": 5}
{"id": "wti", "label": "WTI 유가", "group": "원자재", "unit": "달러", "decimals": 2, "change": "pct", "source": "FRED(DCOILWTICO)", "note": "미국 에너지정보청 현물가, 며칠 늦게 갱신", "fetch": {"type": "fred", "series": "DCOILWTICO"}, "lo": 0, "hi": 500, "jump_pct": 30}
{"id": "sp500", "label": "S&P 500", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "FRED(SP500)", "fetch": {"type": "fred", "series": "SP500"}, "lo": 500, "hi": 100000, "jump_pct": 15}
{"id": "us10y", "label": "미국 국채 10년", "group": "금리", "unit": "%", "decimals": 2, "change": "bp", "source": "FRED(DGS10)", "fetch": {"type": "fred", "series": "DGS10"}, "lo": 0, "hi": 20, "jump": 0.5}
```
FRED 후보를 넣을 때는 indicators.json `sources`에 해당 줄도 넣는다: `{"FRED(DCOILWTICO)": "https://fred.stlouisfed.org/series/DCOILWTICO", "FRED(SP500)": "https://fred.stlouisfed.org/series/SP500", "FRED(DGS10)": "https://fred.stlouisfed.org/series/DGS10"}`

| id | 지표 | 원천 | 상태 |
|---|---|---|---|
| kr3y·cd91·usdkrw·kospi·kosdaq | 기본 | ECOS | 운영 |
| nasdaq | 기본 | FRED NASDAQCOM | 운영 |
| kr10y | 국고채 10년 | ECOS 817Y002 / 010210000 | 미확인 |
| aa3y | 회사채 3년(AA-) | ECOS 817Y002 / 010300000 | 미확인 |
| base | 한국은행 기준금리 | ECOS 722Y001 / 0101000 | 미확인 |
| jpykrw | 원/100엔 환율 | ECOS 731Y001 / 0000002 | 미확인 |
| eurkrw | 원/유로 환율 | ECOS 731Y001 / 0000003 | 미확인 |
| cpi | 소비자물가지수 | ECOS 901Y009 / 0 (월간 M) | 미확인 |
| wti | WTI 유가 | FRED DCOILWTICO | 미확인 |
| sp500 | S&P 500 | FRED SP500 | 미확인 |
| us10y | 미국 국채 10년 | FRED DGS10 | 미확인 |

- 금융투자협회 원천(여전채 금리·하나캐피탈 발행금리 등)은 Claude가 자동으로 읽을 수 없어 넣지 않는다.
- 금 가격·필라델피아 반도체지수처럼 자동으로 읽을 원천이 없는 지표는 넣지 않는다.
- 월간 지표(cpi)는 사이트 추이가 월 단위로 표시된다.
- 기준금리(base)처럼 주말·공휴일에도 값이 있는 ECOS 일간 지표는 fetch에 `"calendar": true`를 넣는다(10일씩 나눠 읽음). 새 ECOS 일간 지표를 넣을 때 4절 대조에서 주말 날짜가 나오면 이 표시를 넣는다.

## 3. 추천표 (기획 대화 7번에서 '추가 후보 2~4개 + 빼도 되는 지표'를 고를 때)
### 팀별
| 팀(프리셋) | 추가 추천 | 빼도 되는 지표 | 이유 |
|---|---|---|---|
| 재무팀(자금·IR) | aa3y, kr10y, base | nasdaq, kosdaq | 조달 금리 비교(회사채 AA- 신용스프레드), 장기 금리·통화정책 |
| 기획팀(전략·경영기획) | base, cpi, sp500 | kosdaq | 거시 환경(통화정책·물가·해외 증시) 점검 |
| 사업팀(신사업·제휴) | wti, jpykrw, sp500 | cd91 | 원가·해외 제휴 환율·글로벌 시장 분위기 |
| 영업팀(자동차금융·리테일) | wti, base, cpi | nasdaq, kosdaq | 유가·금리·물가가 차량 수요와 고객 금리에 주는 영향 |
| 리스크관리 | aa3y, kr10y, us10y | nasdaq | 신용스프레드·금리 변동 위험 |
| 디지털·IT | sp500 | cd91 | 기술 업종 흐름(NASDAQ과 함께) |

### 관심 주제별 ('이 뉴스레터가 답할 질문'에 이 말이 있으면)
| 주제 | 추천 |
|---|---|
| 조달·회사채·신용스프레드 | aa3y, kr10y |
| 기준금리·통화정책·연준 | base, us10y |
| 자동차금융·차량 수요·유가 | wti |
| 물가·소비·연체 | cpi |
| 해외·글로벌·수출입 | sp500, jpykrw, eurkrw |
| 금융시장 불안·안전자산 | us10y, kr10y |
| AI·반도체·기술주 | nasdaq, sp500 |
