---
name: daily-market
description: 팀 데일리 사이트의 주요 시장 지표를 정할 때 쓴다 — 기본 9종(AX Daily와 같음)을 보여 주고, 팀·관심 주제에 맞는 지표를 추천해 추가·삭제한 뒤 원천 값을 대조해 indicators.json에 넣는다. "○○ 지표 추가해 줘", "○○은 빼 줘", "우리 팀에 맞는 지표 추천해 줘".
---

# 주요 시장 지표 — 기본값·추천·추가·삭제

값은 Claude가 옮겨 적지 않는다. Claude는 **어디서 받을지만 indicators.json에 적고**, 평일 06:20(07:50 재시도)과 indicators.json이 바뀔 때마다
GitHub Actions 수집기(`.github/workflows/market.yml` → `kit/scripts/market.py`)가 원천에서 직접 받아 data/market.json을 커밋한다.

## 1. 기본 9종 (템플릿 indicators.json에 이미 들어 있음 = axdaily.site와 같음)
| 칸 | id | 지표 | 원천 (fetch) |
|---|---|---|---|
| 금리 | kr3y | 국고채 3년 | 한국은행 ECOS |
| 금리 | yjc3y | 여전채 3년(AA-) | 금융투자협회 — AX Daily가 매일 모은 값을 받음(axdaily) |
| 금리 | yjcsp | 여전채 스프레드(3년) | 금융투자협회 — axdaily |
| 금리 | cd91 | CD 91일 | 한국은행 ECOS |
| 금리 | hana3y | 하나캐피탈 발행금리(3년) | 금융투자협회 — axdaily. 고르면 사이트에 '하나캐피탈 최근 발행' 칸도 함께 나옴 |
| 환율 | usdkrw | 원/달러 환율 | 한국은행 ECOS |
| 주가 | kospi | KOSPI | 한국은행 ECOS |
| 주가 | kosdaq | KOSDAQ | 한국은행 ECOS |
| 주가 | nasdaq | NASDAQ | Yahoo Finance(^IXIC) |
- 기본 9종은 운영 중 검증된 원천이라 값 대조 없이 그대로 둔다.
- 금융투자협회 지표 3종은 공개 API가 없어, AX Daily Report 저장소(`ingstats/axdaily`)의 data/market.json에서 같은 값을 받는다(`"fetch":{"type":"axdaily","id":"…"}`). AX Daily가 갱신하는 평일 07시 무렵 이후 07:50 수집에서 반영된다.

## 2. 추천 → 고르기 (기획 대화 7번)
1. 기본 9종을 표로 보여 준다.
2. 팀(프리셋)과 '이 뉴스레터가 답할 질문'에 맞춰 **추가 후보 2~4개와 빼도 되는 지표**를 `sources.md` 3절 추천표에서 골라 한 줄씩 이유와 함께 제안한다. 예: "자동차금융 수요를 보신다면 WTI 유가를 추가하고, NASDAQ은 빼도 됩니다."
3. AskUserQuestion이 있으면 추가할 것(여러 개 선택)·뺄 것(여러 개 선택)을 선택지로 묻는다. 교육생이 표에 없는 지표를 말하면 3절로 원천을 찾는다.
4. 화면 칸 배치: group `금리`는 왼쪽 칸, 나머지(`환율`·`주가`·`원자재`·`물가` 등)는 오른쪽 칸. 목록 순서 = 화면 순서. 한 칸에 6개를 넘기지 않는다(전체 12개 이내).

## 3. 새 지표 원천 찾기
1. `sources.md` 2절(후보 원천)에 있으면 그 항목을 쓴다. 상태가 '미확인'이면 4절 대조를 꼭 한다.
2. 없으면 검색한다: "<지표 이름> ECOS 통계표 코드", 한국은행 ECOS 통계 검색(ecos.bok.or.kr). Yahoo Finance 기호(예: `CL=F`, `^GSPC`).
3. 공개 API가 없는 지표(월간 업계 통계, 금융투자협회의 다른 채권 금리 등)는 넣지 않고 "자동 수집 원천이 없어 지금은 넣을 수 없음"으로 알린다. AX Daily에 있는 3종(axdaily)만 예외.

## 4. 값 대조 (새로 넣는 지표만, 교육생과 함께 확인)
- ECOS: 브라우저로 아래 주소를 열어 최근 값을 읽는다(시험용 키 `sample`, 10건까지).
  `https://ecos.bok.or.kr/api/StatisticSearch/sample/json/kr/1/10/<통계표>/<D|M>/<시작>/<끝>/<항목>`
  (일간 D: 날짜 YYYYMMDD 최근 2주, 월간 M: YYYYMM 최근 10개월)
- Yahoo: `https://finance.yahoo.com/quote/<기호>/` 화면의 전일 종가.
- 원천 화면과 값·기준일을 나란히 보여 주고 "맞나요?"라고 묻는다. 원천 화면을 열지 못하면 넣지 않는다.

## 5. indicators.json 고치기
- 추가: `sources.md`의 JSON 한 줄을 `indicators` 배열의 알맞은 자리(같은 group 끼리)에 넣는다. `sources`에 원천 이름·주소가 없으면 함께 넣는다.
  형식: `{"id","label","group","unit","decimals","change","source","note?","fetch","lo","hi","jump|jump_pct"}`
  change: 금리 `bp`, 스프레드(단위 bp) `bpv`, 지수·가격 `pct`, 환율 `abs`. 월간 지표는 `note`에 "월 기준".
  검사 한도: lo·hi(값 범위), jump(하루 변동 값) 또는 jump_pct(%). sources.md 값을 따른다.
- 삭제: 그 항목 한 줄을 지운다. 다음 수집 때 market.json에서도 빠진다. hana3y를 빼면 '하나캐피탈 최근 발행' 칸도 사라진다.
- 기본 9종으로 되돌리기: 템플릿(`ingstats/daily-template`)의 indicators.json을 그대로 복사한다.

## 6. 반영·확인
- 작업 폴더(사이트 저장소 clone)에서 `python3 kit/scripts/publish.py --message "지표 변경" indicators.json`.
- 올라가면 GitHub Actions '지표 수집'이 바로 돌아 약 1분 뒤 data/market.json이 커밋되고 사이트에 반영된다(새 지표는 1년치).
  `git pull -q` 후 data/market.json에서 새 지표의 최근 값과 일수를 확인한다.
- Actions 실행이 실패하면(원천 차단·검사 걸림) 저장소 Actions 탭의 '수집' 단계 '문제:' 줄을 읽어 교육생에게 알리고, 그 지표를 고치거나 뺀다.
- 확인 기준: 사이트 '주요 시장 지표'에 고른 지표와 1년 추이가 보임.
