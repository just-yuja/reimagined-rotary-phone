---
name: korean-stock-data
description: 한국 상장사(KOSPI/KOSDAQ) 분석 시 데이터 출처와 주의점. 종목 분석, 실적 분석, DART 공시 조회, 재무제표 확인 요청 시 다른 주식 스킬(earnings-analysis, financial-analyst 등)보다 먼저 읽는다.
---

# 한국 주식 데이터 가이드

다른 주식 스킬은 미국 시장(SEC, USD, 10-K/10-Q) 기준이다. 한국 종목에는 아래로 치환한다.

## 치환표
| 미국 스킬 가정 | 한국 적용 |
|---|---|
| SEC 10-K / 10-Q | DART 사업보고서 / 분기·반기보고서 |
| 8-K | DART 주요사항보고, 수시공시 |
| USD, 컨센서스 | KRW(억원/조원 단위 명시), 증권사 리포트·FnGuide 등 공개 출처 |
| GAAP | K-IFRS (연결 기준 우선, 별도와 구분) |
| 분기 가이던스 | 한국은 가이던스 공시가 드묾 → 잠정실적 공시(영업(잠정)실적) 활용 |

## 데이터 출처 (Firecrawl Alexandria)
- DART: provider `dart-fss-or-kr`. 순서: `search_companies`(한글 회사명 → corp code) → `list_filings` → `filing_toc` → `filing_section`(재무제표·주석). 당일 공시는 `recent_filings`.
- 시세·재무 보조: `finance-yahoo-com`(종목코드 `005930.KS`, KOSDAQ은 `.KQ`), `eodhd`, `twelvedata`. 무료 한도·커버리지는 호출 전 계약(contract) 확인.
- 거시: `fred`(미국), 한국은행 ECOS는 웹 검색으로 확인.

## 규칙
1. 숫자는 출처(공시명·접수일)와 함께 적는다. 확인하지 못한 수치는 추정이라고 표시하고 만들지 않는다.
2. 연결/별도, 단위(백만원/억원), 결산월(12월 아닌 법인 존재)을 먼저 확인한다.
3. 한국 특유 변수를 분석에 포함한다: 지배구조·자사주·물적분할, 우선주 괴리, 외국인 지분율, 공매도·신용잔고, 지주사 할인.
4. 매수/매도 단정 대신 근거·반대 근거·전제 조건을 제시한다. 투자 결정의 최종 책임은 사용자에게 있음을 한 줄로 명시한다.
