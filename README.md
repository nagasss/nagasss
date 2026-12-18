# 김승주 · Data Analyst

**현업 데이터에서 문제를 찾고, 도입 전에 숫자로 검증하는 데이터 분석가입니다.**<br>
생산관리 → 사업기획 → B2B 영업·데이터 관리 → AI 학습 데이터 구축까지, 현장 실무를 직접 해 본 경험으로 지표를 설계합니다.

[Email](mailto:zmffotm57@gmail.com) · [Notion 포트폴리오](https://app.notion.com/p/542bb860b5fd83829ccd81a21eb6edaf) · [프로젝트 케이스 스터디](./portfolio)

## 숫자로 보는 주요 성과

| **47%** | **3% → 56%** | **−5.3%** |
| :-- | :-- | :-- |
| 사람 검수 612건을 유형별로 분해해, 텍스트만 보는 LLM이 대체할 수 있는 **상한을 실험 전에 정량화** | 같은 4B 모델이 **역할만 좁혀도** 재현율 상승. 더 큰 14B 모델보다 순효과가 크고 약 3배 빠름 | 매출 총액에 가려진 **카테고리 역마진**을 찾아내 공급가 수정으로 연결 |
| **63.7% vs 고단가** | **±10일 Trip ID** | **1초 / 5초** |
| 신규 고객은 투어로 진입, 재구매 고객은 골프·호텔 중심이라는 **구매 패턴 차이**를 정량 확인 | 흩어진 결제 기록을 **한 번의 여행 단위로 묶는 로직**을 설계해 크로스셀 분석 가능하게 함 | 단가 조회 1초, 가견적서 작성 5초. 관리자 페이지 수동 조회를 **시트 하나로 통합** |

## 주요 프로젝트

**1. 로컬 LLM은 STT 검수를 얼마나 대신할 수 있나** · 셀렉트스타 · 2026.12 · [상세 →](./portfolio/01-stt-llm-review.md)<br>
사람이 고친 612건을 13개 유형으로 분해해 대체 상한(47%)을 먼저 정하고, 틀린 수정까지 빼는 **순효과 지표**로 규칙 엔진 + 로컬 LLM 3종을 비교했습니다. "큰 모델일수록 좋다"는 가정이 맞지 않았고, 결과를 바꾼 건 모델이 아니라 역할 설계였습니다. <sub>Python · Ollama (Qwen3 · Kanana) · difflib</sub>

**2. 로컬 STT 초벌 자동화 툴 (Claude Code 개발 하네스 구성)** · 셀렉트스타 · 2026.12 · [상세 →](./portfolio/06-stt-draft-tool.md)<br>
음원과 가이드를 넣으면 전사 초벌과 업로드용 JSON까지 만드는 로컬 툴을 비개발자 PM용으로 만들었습니다. 모델 원본과 툴 결과를 글자 단위로 비교하는 **충실도 검사**로 툴이 바꾼 글자를 0으로 맞추고, 가이드는 코드 수정 없이 규칙으로 반영되게 했습니다(예시 83개 중 80개 통과). <sub>Python · faster-whisper · FastAPI · Claude Code</sub>

**3. 매출이 오르는 파트너사에 숨은 역마진 찾기** · 토토부킹 · [상세 →](./portfolio/02-b2b-margin-dashboard.md)<br>
B2B 파트너사·지역·카테고리 실적을 한 화면에 모으고 매출·마진·마진율을 결합해, 매출 총액에 가려진 역마진 구간과 평균 이상 취소 구간을 찾아냈습니다. <sub>Elasticsearch · Kibana</sub>

**4. 신규 vs 재구매 고객의 첫 구매와 연계 구매 패턴** · 토토부킹 · [상세 →](./portfolio/03-customer-journey.md)<br>
예약 로그를 여행 단위(Trip ID)로 묶어 신규/재구매 고객의 선호 차이와 크로스셀·업셀 경로를 분석하고, 대용량 수집은 PIT + 분할 조회로 누락 없이 자동화했습니다. <sub>Elasticsearch · Kibana · n8n · JavaScript</sub>

**5. CRM 타겟팅을 위한 유저 행동 데이터 결합** · 토토부킹 · [상세 →](./portfolio/04-crm-data-join.md)<br>
Kibana가 화면에서 Join을 못 하는 한계를 Elasticsearch Enrich 파이프라인으로 우회해, 마케팅팀이 쿼리 요청 없이 수신 동의 기반 타겟 세그먼트를 뽑게 했습니다. <sub>Elasticsearch · Kibana</sub>

**6. 자동 견적·단가 검색 시스템** · 토토부킹 · [상세 →](./portfolio/05-quote-automation.md)<br>
스케줄러(요약 인덱스 적재)와 실시간 Webhook으로 파이프라인을 나눠 1초 응답을 만들고, 태국 공휴일·옵션별 요금 판정을 코드로 옮겼습니다. <sub>n8n · Google Apps Script · Elasticsearch</sub>

<details>
<summary>교육과정 프로젝트 3개</summary>

- **종로구 익일 미세먼지 농도 예측** (코리아IT아카데미): 대기환경·기상청 API 데이터 통합, 결측치·이상치 보정, 시계열 모델 비교
- **영화 흥행 스코어 분석 및 매출 예측** (제로베이스): 장르·배우·스크린 수·계절성 변수 설계, EDA로 메가 히트작 편향 보정
- **신발 리뷰 기반 추천 시스템** (제로베이스): 리뷰 크롤링, Okt 형태소 분석 + TF-IDF, 벡터 유사도 매칭

결과물: [Google Drive](https://drive.google.com/drive/folders/1IC4H1JTfho1QPz1TbC5xnzT8HWs-btf1?usp=drive_link)
</details>

## 일하는 방식

- **오차는 원인까지 추적합니다.** 데이터가 안 맞으면 끝까지 파고들어 정합성을 확보한 뒤, 영업·마케팅이 쓸 수 있는 지표로 바꿉니다.
- **도입 전에 숫자로 검증합니다.** AI도 "맞힌 것"만이 아니라 사람이 되돌려야 하는 틀린 수정까지 비용으로 셉니다.
- **개인정보는 로컬에서만 다룹니다.** 원본을 열지 않고 구조만 출력하는 스크립트로 데이터를 확인합니다.

## 기술

| 분류 | 사용 기술 |
| --- | --- |
| Core | Python, SQL |
| 분석 · 모델링 | Pandas, NumPy, scikit-learn, TensorFlow, PyTorch, 로컬 LLM (Ollama · Qwen3 · Kanana), 로컬 STT (faster-whisper · Silero VAD · WeSpeaker) |
| 데이터 · BI | Elasticsearch, Kibana, Tableau, Looker Studio, Matplotlib |
| 자동화 · 도구 | n8n, Google Apps Script, Google Sheets, Git, Claude Code |

## 경력

| 기간 | 회사 | 역할 |
| --- | --- | --- |
| 2026.09 – 현재 | 셀렉트스타 | 데이터 어시스턴트 · AI 학습 데이터(음성 전사) 구축, 로컬 LLM 검수 자동화 검증, 로컬 STT 초벌 툴 개발 |
| 2025.08 – 2026.05 | 토토부킹 | B2B 영업 및 데이터 관리 · BI 대시보드, 고객 분석, 업무 자동화 |
| 2023.05 – 2025.03 | 에이아이다이콤 | 사업관리 · 정부과제 사업 지표 관리, 신규 사업 기획 |
| 2019.11 – 2021.07 | 코다코 | 생산관리 · 생산 실적·재고 데이터 트래킹, 수불 오차 관리 |

**학력** 배재대학교 신소재공학과 졸업 (2016)
