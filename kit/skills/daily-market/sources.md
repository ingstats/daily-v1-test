# 지표 원천 목록 (indicators.json에 그대로 복사)

상태: 운영 = axdaily.site에서 매일 쓰는 원천(기본 9종) / 미확인 = 넣기 전에 daily-market 4절 값 대조 필수

## 1. 기본 9종 (템플릿 indicators.json과 같음)
```json
{"id": "kr3y", "label": "국고채 3년", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010200000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "yjc3y", "label": "여전채 3년(AA-)", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "금융투자협회 채권정보센터(시가평가 평가사 평균)", "note": "하나캐피탈 등급(AA-) 기준", "fetch": {"type": "axdaily", "id": "yjc3y"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "yjcsp", "label": "여전채 스프레드(3년)", "group": "금리", "unit": "bp", "decimals": 1, "change": "bpv", "source": "금융투자협회 채권정보센터(시가평가 평가사 평균)", "note": "여전채 AA- 3년 − 국고채 3년", "fetch": {"type": "axdaily", "id": "yjcsp"}, "lo": -100, "hi": 1000, "jump": 50}
{"id": "cd91", "label": "CD 91일", "group": "금리", "unit": "%", "decimals": 2, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010502000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "hana3y", "label": "하나캐피탈 발행금리(3년)", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "금융투자협회 채권정보센터", "fetch": {"type": "axdaily", "id": "hana3y"}, "lo": 0.1, "hi": 15}
{"id": "usdkrw", "label": "원/달러 환율", "group": "환율", "unit": "원", "decimals": 1, "change": "abs", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "731Y001", "item": "0000001", "cycle": "D"}, "lo": 500, "hi": 3000, "jump_pct": 5}
{"id": "kospi", "label": "KOSPI", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "802Y001", "item": "0001000", "cycle": "D"}, "lo": 100, "hi": 100000, "jump_pct": 20}
{"id": "kosdaq", "label": "KOSDAQ", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "802Y001", "item": "0089000", "cycle": "D"}, "lo": 50, "hi": 100000, "jump_pct": 20}
{"id": "nasdaq", "label": "NASDAQ", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "Yahoo Finance(^IXIC)", "fetch": {"type": "yahoo", "symbol": "^IXIC"}, "lo": 1000, "hi": 1000000, "jump_pct": 15}
```

## 2. 추가 후보
```json
{"id": "kr10y", "label": "국고채 10년", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010210000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "aa3y", "label": "회사채 3년(AA-)", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "817Y002", "item": "010300000", "cycle": "D"}, "lo": 0.1, "hi": 15, "jump": 0.5}
{"id": "base", "label": "한국은행 기준금리", "group": "금리", "unit": "%", "decimals": 2, "change": "bp", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "722Y001", "item": "0101000", "cycle": "D"}, "lo": 0, "hi": 15, "jump": 1}
{"id": "jpykrw", "label": "원/100엔 환율", "group": "환율", "unit": "원", "decimals": 2, "change": "abs", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "731Y001", "item": "0000002", "cycle": "D"}, "lo": 300, "hi": 3000, "jump_pct": 5}
{"id": "eurkrw", "label": "원/유로 환율", "group": "환율", "unit": "원", "decimals": 2, "change": "abs", "source": "한국은행 경제통계시스템(ECOS)", "fetch": {"type": "ecos", "table": "731Y001", "item": "0000003", "cycle": "D"}, "lo": 500, "hi": 4000, "jump_pct": 5}
{"id": "cpi", "label": "소비자물가지수", "group": "물가", "unit": "", "decimals": 2, "change": "pct", "source": "한국은행 경제통계시스템(ECOS)", "note": "월 기준(2020=100)", "fetch": {"type": "ecos", "table": "901Y009", "item": "0", "cycle": "M"}, "lo": 50, "hi": 300, "jump_pct": 5}
{"id": "wti", "label": "WTI 유가", "group": "원자재", "unit": "달러", "decimals": 2, "change": "pct", "source": "Yahoo Finance(CL=F)", "fetch": {"type": "yahoo", "symbol": "CL=F"}, "lo": 0, "hi": 500, "jump_pct": 30}
{"id": "gold", "label": "금 가격", "group": "원자재", "unit": "달러", "decimals": 1, "change": "pct", "source": "Yahoo Finance(GC=F)", "fetch": {"type": "yahoo", "symbol": "GC=F"}, "lo": 100, "hi": 20000, "jump_pct": 15}
{"id": "sp500", "label": "S&P 500", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "Yahoo Finance(^GSPC)", "fetch": {"type": "yahoo", "symbol": "^GSPC"}, "lo": 500, "hi": 100000, "jump_pct": 15}
{"id": "sox", "label": "필라델피아 반도체지수", "group": "주가", "unit": "", "decimals": 2, "change": "pct", "source": "Yahoo Finance(^SOX)", "fetch": {"type": "yahoo", "symbol": "^SOX"}, "lo": 100, "hi": 100000, "jump_pct": 20}
{"id": "us10y", "label": "미국 국채 10년", "group": "금리", "unit": "%", "decimals": 3, "change": "bp", "source": "Yahoo Finance(^TNX)", "fetch": {"type": "yahoo", "symbol": "^TNX"}, "lo": 0, "hi": 20, "jump": 0.5}
```
Yahoo 후보를 넣을 때는 indicators.json `sources`에 해당 줄도 넣는다: `{"Yahoo Finance(CL=F)": "https://finance.yahoo.com/quote/CL%3DF/", "Yahoo Finance(GC=F)": "https://finance.yahoo.com/quote/GC%3DF/", "Yahoo Finance(^GSPC)": "https://finance.yahoo.com/quote/%5EGSPC/", "Yahoo Finance(^SOX)": "https://finance.yahoo.com/quote/%5ESOX/", "Yahoo Finance(^TNX)": "https://finance.yahoo.com/quote/%5ETNX/"}`

| id | 지표 | 원천 | 상태 |
|---|---|---|---|
| kr3y·cd91·usdkrw·kospi·kosdaq | 기본 | ECOS | 운영 |
| nasdaq | 기본 | Yahoo ^IXIC | 운영 |
| yjc3y·yjcsp·hana3y | 기본 | 금융투자협회 → AX Daily(axdaily) | 운영 |
| kr10y | 국고채 10년 | ECOS 817Y002 / 010210000 | 미확인 |
| aa3y | 회사채 3년(AA-) | ECOS 817Y002 / 010300000 | 미확인 |
| base | 한국은행 기준금리 | ECOS 722Y001 / 0101000 | 미확인 |
| jpykrw | 원/100엔 환율 | ECOS 731Y001 / 0000002 | 미확인 |
| eurkrw | 원/유로 환율 | ECOS 731Y001 / 0000003 | 미확인 |
| cpi | 소비자물가지수 | ECOS 901Y009 / 0 (월간 M) | 미확인 |
| wti | WTI 유가 | Yahoo CL=F | 미확인 |
| gold | 금 가격 | Yahoo GC=F | 미확인 |
| sp500 | S&P 500 | Yahoo ^GSPC | 미확인 |
| sox | 필라델피아 반도체지수 | Yahoo ^SOX | 미확인 |
| us10y | 미국 국채 10년 | Yahoo ^TNX | 미확인 |

- 금융투자협회의 다른 채권 금리(여전채 1·5년, 다른 등급 등)는 공개 API가 없어 넣을 수 없다. AX Daily가 모으는 3종만 axdaily로 받는다.
- 월간 지표(cpi)는 사이트 추이가 월 단위로 표시된다.

## 3. 추천표 (기획 대화 7번에서 '추가 후보 2~4개 + 빼도 되는 지표'를 고를 때)
### 팀별
| 팀(프리셋) | 추가 추천 | 빼도 되는 지표 | 이유 |
|---|---|---|---|
| 재무팀(자금·IR) | aa3y, kr10y, base | nasdaq, kosdaq | 조달 금리 비교(여전채 vs 회사채), 장기 금리·통화정책 |
| 기획팀(전략·경영기획) | base, cpi, sp500 | yjcsp | 거시 환경(통화정책·물가·해외 증시) 점검 |
| 사업팀(신사업·제휴) | wti, jpykrw, sp500 | yjcsp, hana3y | 원가·해외 제휴 환율·글로벌 시장 분위기 |
| 영업팀(자동차금융·리테일) | wti, base, cpi | nasdaq, kosdaq, yjcsp | 유가·금리·물가가 차량 수요와 고객 금리에 주는 영향 |
| 리스크관리 | aa3y, kr10y, us10y | nasdaq | 신용스프레드·금리 변동 위험 |
| 디지털·IT | sox, sp500 | yjcsp, hana3y | 기술 업종 흐름(AI·반도체) |

### 관심 주제별 ('이 뉴스레터가 답할 질문'에 이 말이 있으면)
| 주제 | 추천 |
|---|---|
| 조달·회사채·신용스프레드 | aa3y, kr10y |
| 기준금리·통화정책·연준 | base, us10y |
| 자동차금융·차량 수요·유가 | wti |
| 물가·소비·연체 | cpi |
| 해외·글로벌·수출입 | sp500, jpykrw, eurkrw |
| 안전자산·금융시장 불안 | gold, us10y |
| AI·반도체·기술주 | sox, nasdaq |
