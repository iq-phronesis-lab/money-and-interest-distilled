<div align="center">

# 💵 Money & Interest Distilled

**"금리 뉴스를 읽는 것과, 그 금리가 어디서 만들어져 어떤 경로로 내 현금흐름에 도달하는지 아는 것은 다르다"**

<br/>

> *"돈을 버는 법을 아는 것과, 돈이 무엇이고 어떻게 창조·소멸되며 그 가격(금리)이 모든 가치평가의 분모가 되는 구조를 아는 것은 다르다"*

은행이 예금을 빌려주는 게 아니라 *대출이 예금을 창조*한다는 사실부터,
금리가 왜 돈의 가격인지, 현재가치·할인이 어떻게 유도되는지(이 레이어의 척추),
수익률 곡선이 무엇을 말하는지, 기준금리가 내 대출금리까지 오는 전달 경로를 —
**원장과 유도까지** 해부해 돈의 작동 원리를 손에 쥐여줍니다

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-phronesis--lab-181717?style=flat-square&logo=github)](https://github.com/phronesis-lab)
[![Series](https://img.shields.io/badge/Phronesis-Layer_1-D4AF37?style=flat-square&logo=compass&logoColor=white)](https://github.com/phronesis-lab)
[![Docs](https://img.shields.io/badge/Docs-38개-C9A227?style=flat-square&logo=readthedocs&logoColor=white)](./README.md)
[![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org)
[![Data](https://img.shields.io/badge/Data-ECOS·FRED-B8860B?style=flat-square&logo=databricks&logoColor=white)](./README.md)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=flat-square&logo=opensourceinitiative&logoColor=white)](./LICENSE)

</div>

---

## 🎯 이 레포에 대하여

금리·통화 해설은 넘쳐납니다. 하지만 대부분은 **"뉴스를 옮기는"** 데서 멈춥니다.
"기준금리가 올랐다"는 알지만, 그 돈이 어디서 만들어져 어떤 마디를 거쳐 내 대출 이자가 되는지는 비어 있습니다.

이 레포는 해설이 아니라 **돈의 창조·소멸 메커니즘**과 **할인이라는 단 하나의 공식**을 원장과 유도로 다룹니다.

| 일반 자료 | 이 레포 |
|----------|---------|
| "은행은 예금을 모아 빌려준다" | 대출이 예금을 *창조*함을 복식부기 원장으로 추적 — 통화승수 교과서 모델이 아니라 인과의 방향이 반대임을(BoE 2014) 차변/대변으로 증명 |
| "현재가치로 할인해라" | PV = CF/(1+r)^t 를 *차익거래 불가 원리에서 유도*하고, L1 전체(채권·LTV·DCF·복리)가 이 한 줄의 변주임을 선언 |
| "장단기 금리가 역전되면 침체다" | 기대이론·기간프리미엄으로 분해하고, 침체 예측의 *실적과 틀렸던 경우*(QE로 기간프리미엄이 눌린 시대)까지 |
| "금리가 오르면 채권 가격이 떨어진다" | 외우지 않는다 — 고정 현금흐름 할인에서 *직접 유도*, 볼록성과 듀레이션까지 |
| "기준금리가 올랐다" | 기준금리 → 콜 → 은행 조달(코픽스) → 내 대출금리의 *마디별 시차와 마찰*을 전달 경로 지도로 |
| "돈을 풀면 인플레가 온다" | 화폐적 원인의 *조건을 명시*하고, 인플레가 채무자·채권자 사이에서 부를 옮기는 숨은 세금을 정량화 |
| 금리 용어 사전 | 깊게 다룬 38개 + pandas 원장 시뮬레이션 + **ECOS·FRED 백테스트** + **전달 경로 추적**(금리 인상 1회를 신용창조→내 사업까지) |

> **이 레포의 존재 이유**: 금리는 모든 자산 가격의 *분모*다. 분모가 어디서 오는지 모르면, 분자(현금흐름)만 들여다보다 자산 전체가 재평가되는 순간을 놓친다.

> **함께 보면 좋은 레포**: [probabilistic-thinking-distilled](https://github.com/phronesis-lab) — 기댓값·복리의 수학 감각을 먼저 잡으면 Chapter 3(할인의 유도)가 깊어집니다.

---

## 🚀 빠른 시작

각 챕터의 첫 문서부터 바로 학습을 시작하세요!

[![What is Money](https://img.shields.io/badge/💵_Ch1-돈이란_무엇인가-D4AF37?style=for-the-badge)](./what-is-money/01-three-functions.md)
[![Credit Creation](https://img.shields.io/badge/💵_Ch2-신용창조-C9A227?style=for-the-badge)](./credit-creation/01-money-multiplier-myth.md)
[![Interest Rates](https://img.shields.io/badge/💵_Ch3-금리:_돈의_가격-B8860B?style=for-the-badge)](./interest-rates/01-price-of-what.md)
[![Yield Curve](https://img.shields.io/badge/💵_Ch4-수익률_곡선-CD853F?style=for-the-badge)](./yield-curve/01-what-curve-says.md)
[![Central Banking](https://img.shields.io/badge/💵_Ch5-중앙은행-DAA520?style=for-the-badge)](./central-banking/01-why-central-banks.md)
[![Inflation](https://img.shields.io/badge/💵_Ch6-인플레이션-BDB76B?style=for-the-badge)](./inflation-and-money-value/01-monetary-cause.md)
[![In Practice](https://img.shields.io/badge/💵_Ch7-실전-8B7500?style=for-the-badge)](./money-in-practice/01-path-to-your-life.md)

---

## 📚 전체 학습 지도

> 💡 각 섹션을 클릭하면 상세 문서 목록이 펼쳐집니다

<br/>

### 💵 Chapter 1: 돈이란 무엇인가

> **핵심 질문:** "진짜 돈"은 어느 층위에 있으며, 돈은 결국 누구의 부채인가?

<details>
<summary><b>세 기능, 상품화폐→신용화폐, 신뢰 기반, 돈의 층위, 디지털 화폐까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 돈의 세 기능](./what-is-money/01-three-functions.md) | 교환·가치저장·계산단위 — *셋이 분리될 때* 생기는 일(하이퍼인플레 하에서 계산단위만 외화로 갈아타는 현상) |
| [02. 상품화폐에서 신용화폐로](./what-is-money/02-commodity-to-credit.md) | 금에서 장부로 — *"돈은 누군가의 부채다"*, 신용화폐의 회계적 정체 |
| [03. 화폐의 신뢰 기반](./what-is-money/03-trust-foundation.md) | 법정화폐가 작동하는 이유 — 세금·네트워크 효과·강제력, 신뢰가 무너지는 임계 |
| [04. 돈의 층위](./what-is-money/04-money-layers.md) | M0/M1/M2 — 본원통화와 *파생된 돈*, 어느 층이 "진짜 돈"인가, 층 간 변환의 마찰 |
| [05. 디지털 화폐](./what-is-money/05-digital-money.md) | 스테이블코인·CBDC는 돈인가 — *세 기능 기준의 판정*, 발행자 부채의 성격 |

</details>

<br/>

### 💵 Chapter 2: 신용창조 — 대출이 예금을 만든다

> **핵심 질문:** 통화량의 진짜 엔진은 중앙은행인가, 은행의 대출 수요인가?

<details>
<summary><b>통화승수 신화, 대출 원장, 지급준비금, 돈의 소멸, 지준시장, 뱅크런까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 통화승수 신화](./credit-creation/01-money-multiplier-myth.md) | 교과서 모델 vs 실제(BoE 2014) — *인과의 방향이 반대다*, 예금이 먼저가 아니다 |
| [02. 대출의 원장](./credit-creation/02-loan-ledger.md) | 은행이 대출하는 순간 예금이 생기는 *복식부기 추적* — 어디서도 기존 예금이 줄지 않는다 |
| [03. 지급준비금의 실제 역할](./credit-creation/03-reserves-real-role.md) | 대출 제약이 아니라 *결제 수요* — 준비금이 먼저가 아니라 사후 조달된다 |
| [04. 돈의 소멸](./credit-creation/04-money-destruction.md) | 대출 상환이 통화량을 줄이는 메커니즘 — *디레버리징*의 회계적 정체 |
| [05. 은행간 결제와 지준시장](./credit-creation/05-interbank-settlement.md) | 콜시장·지준 이동 — *기준금리가 실제로 작동하는 장소* |
| [06. 뱅크런의 구조](./credit-creation/06-bank-run.md) | 만기 불일치라는 본질적 취약성 — *자기실현 예언*(feedback-loops 예고) |

</details>

<br/>

### 💵 Chapter 3: 금리 — 돈의 가격

> **핵심 질문:** 금리(분모)가 움직이면 왜 모든 자산 가격이 동시에 재평가되는가?

<details>
<summary><b>무엇의 가격, 할인의 유도(척추), 복리, 실질vs명목, 금리 분해, 마이너스 금리까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 금리는 무엇의 가격인가](./interest-rates/01-price-of-what.md) | 시간선호·유동성 포기·리스크의 *합성 가격* — 하나의 숫자에 섞인 세 요소 |
| [02. 현재가치와 할인의 유도](./interest-rates/02-present-value.md) | 차익거래 불가에서 PV 공식까지 — **L1 전체의 척추**, 모든 가치평가의 분모 |
| [03. 복리의 수학](./interest-rates/03-compounding.md) | 복리 주기와 *e의 등장*, 연속복리, 단리와의 격차가 벌어지는 속도 |
| [04. 실질 vs 명목](./interest-rates/04-real-vs-nominal.md) | 피셔 방정식 — *인플레 기대가 금리에 들어가는 경로*, 실질금리의 의미 |
| [05. 금리의 분해](./interest-rates/05-rate-decomposition.md) | 무위험 + 기간 프리미엄 + 신용 스프레드 — *내 대출금리 해부* |
| [06. 마이너스 금리](./interest-rates/06-negative-rates.md) | 어떻게 가능한가(현금 보관 비용·안전 수요) — *무엇이 깨지나* |

</details>

<br/>

### 💵 Chapter 4: 수익률 곡선

> **핵심 질문:** 곡선의 모양은 미래에 대한 무엇을 말하며, 그 신호는 언제 약해지는가?

<details>
<summary><b>곡선이 말하는 것, 장단기 역전, 가격-금리 역관계, 듀레이션, 곡선 읽기 실전까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 곡선이 말하는 것](./yield-curve/01-what-curve-says.md) | 기대이론·기간프리미엄·시장분할 — *세 해석의 분리*, 같은 곡선의 다른 독법 |
| [02. 장단기 역전](./yield-curve/02-inversion.md) | 침체 예측의 메커니즘과 실적 — *틀렸던 경우의 공통점*(QE로 기간프리미엄이 눌린 시대) |
| [03. 채권 가격과 금리의 역관계](./yield-curve/03-price-yield-inverse.md) | 고정 현금흐름 할인에서 *직접 유도* — 외우지 않는다, 볼록성까지 |
| [04. 듀레이션](./yield-curve/04-duration.md) | 금리 1%p에 가격이 몇 % 움직이나 — *만기·쿠폰과의 관계*, 금리 민감도 측정 |
| [05. 곡선 읽기 실전](./yield-curve/05-reading-the-curve.md) | 스프레드 지표(10y-2y, 10y-3m) — *현재 곡선 해석 절차* |

</details>

<br/>

### 💵 Chapter 5: 중앙은행

> **핵심 질문:** 기준금리 한 번의 변경은 어떤 마디를 거쳐 내 대출금리에 도달하는가?

<details>
<summary><b>존재 이유, 전달 경로, OMO·QE, 인플레 타게팅, 한계, 한은과 Fed까지 (6개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 중앙은행의 존재 이유](./central-banking/01-why-central-banks.md) | 최종대부자 — *뱅크런 시대가 만든 제도*(Ch2 직결), 신뢰의 백스톱 |
| [02. 전달 경로](./central-banking/02-transmission.md) | 기준금리→콜→은행채·코픽스→대출금리 — *마디별 시차와 마찰*의 지도 |
| [03. 공개시장조작과 QE](./central-banking/03-omo-and-qe.md) | 국채 매입이 돈을 "푸는" *실제 회계* — QE 오해 바로잡기(지준 ≠ 시중 통화) |
| [04. 인플레이션 타게팅](./central-banking/04-inflation-targeting.md) | 왜 2%인가 — *기대 관리*라는 본업, 신뢰가 정책의 실탄 |
| [05. 중앙은행의 한계](./central-banking/05-limits.md) | 밀어도 안 가는 끈(유동성 함정) — *공급발 인플레 앞의 무력* |
| [06. 한국은행과 Fed](./central-banking/06-bok-and-fed.md) | 소규모 개방경제의 제약 — *금리 격차와 자본 이동*(macro 환율 예고) |

</details>

<br/>

### 💵 Chapter 6: 인플레이션과 화폐가치

> **핵심 질문:** 인플레는 누구에게서 누구에게로 부를 옮기는 숨은 세금인가?

<details>
<summary><b>화폐적 원인, 하이퍼인플레, 디플레의 공포, 재분배, 측정의 함정까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 인플레의 화폐적 원인](./inflation-and-money-value/01-monetary-cause.md) | 너무 많은 돈이 너무 적은 재화를 쫓을 때 — *조건의 명시*(언제 성립하고 언제 안 하나) |
| [02. 하이퍼인플레이션](./inflation-and-money-value/02-hyperinflation.md) | 재정 화폐화→신뢰 붕괴의 *가속 루프* — 바이마르·짐바브웨 |
| [03. 디플레이션이 더 무서운 이유](./inflation-and-money-value/03-deflation.md) | 실질 부채 증가·지출 연기의 *자기강화* — 왜 중앙은행이 더 두려워하나 |
| [04. 인플레의 재분배](./inflation-and-money-value/04-redistribution.md) | 채무자 vs 채권자, 자산 보유자 vs 임금 생활자 — *숨은 세금*의 정량화 |
| [05. 측정의 함정](./inflation-and-money-value/05-measurement-trap.md) | CPI 바스켓·주거비 처리·*체감과의 괴리*(stat 지표 정의 직결) |

</details>

<br/>

### 💵 Chapter 7: 실전

> **핵심 질문:** 금리 인상 1회는 신용창조에서 내 사업까지 어떤 경로로 전파되는가?

<details>
<summary><b>내 삶에 도달하는 경로, 금리 사이클, FOMC·금통위 해독, 사업자의 금리 감각, 종합까지 (5개 문서)</b></summary>

<br/>

| 문서 | 다루는 내용 |
|------|------------|
| [01. 금리가 내 삶에 도달하는 경로](./money-in-practice/01-path-to-your-life.md) | 대출·전세·예금·자산가격 — *경로별 시차 지도*, 체감 시차의 정체 |
| [02. 금리 사이클 읽기](./money-in-practice/02-rate-cycle.md) | 인상기·동결기·인하기의 패턴 — *지금 어디인가* 판단 절차 |
| [03. FOMC·금통위 해독](./money-in-practice/03-decoding-fomc.md) | 성명서·점도표 읽는 법 — *시장이 반응하는 건 서프라이즈뿐* |
| [04. 사업자의 금리 감각](./money-in-practice/04-founders-rate-sense.md) | 금리 = 내 *자본비용의 바닥* — 허들레이트 설정(valuation 예고) |
| [05. 종합](./money-in-practice/05-synthesis.md) | 금리 인상 1회가 신용창조→은행→내 사업까지 전파되는 *풀 추적* |

</details>

---

## 🗺️ 목적별 학습 경로

<details>
<summary><b>🟢 "신용창조·할인·전달 경로" 3대 골격만 빠르게 잡고 싶다 (2주)</b></summary>

<br/>

**Week 1 — 돈이 만들어지고 가격이 매겨지는 법**
```
Ch1-02  상품화폐에서 신용화폐로  (돈은 누군가의 부채)
Ch2-01  통화승수 신화
Ch2-02  대출의 원장
Ch3-02  현재가치와 할인의 유도   (L1의 척추)
```

**Week 2 — 금리가 내게 도달하는 법**
```
Ch3-05  금리의 분해
Ch4-03  채권 가격과 금리의 역관계
Ch5-02  전달 경로
Ch7-05  종합               (금리 인상 1회 풀 추적)
```

</details>

<details>
<summary><b>🔵 돈·금리 구조를 체계적으로 익히고 싶은 사람 (7주)</b></summary>

<br/>

```
Week 1  Chapter 1 전체 — 돈이란 무엇인가
Week 2  Chapter 2 전체 — 신용창조
Week 3  Chapter 3 전체 — 금리: 돈의 가격
Week 4  Chapter 4 전체 — 수익률 곡선
Week 5  Chapter 5 전체 — 중앙은행
Week 6  Chapter 6 전체 — 인플레이션과 화폐가치
Week 7  Chapter 7 전체 — 실전
```

</details>

<details>
<summary><b>🔴 "분모(할인율)가 어디서 오는지" 잡으려는 개발자·창업가 (집중 코스)</b></summary>

<br/>

```
핵심 경로 (원장 시뮬레이션·유도를 손으로 돌리며 진행)

Step 1  Ch2-02  대출의 원장 — 돈이 어디서 만들어지나
Step 2  Ch3-01  금리는 무엇의 가격인가
Step 3  Ch3-02  현재가치와 할인의 유도 — 모든 분모의 원점
Step 4  Ch3-03  복리의 수학 — 할인의 역방향
Step 5  Ch4-03  채권 가격과 금리의 역관계 — 분모가 움직일 때
Step 6  Ch4-04  듀레이션 — 내 노출의 측정
Step 7  Ch7-04  사업자의 금리 감각 — 허들레이트 = 자본비용의 바닥

각 문서의 "📜 사례"와 "🔨 반례" 섹션에서 모델이 성립·실패한 실제 기록을 확인하세요.
```

</details>

---

## 📖 각 문서 구성 방식 (phronesis 표준)

모든 문서는 동일한 10개 섹션으로 작성되며, 문서 하단에는 `◀ 이전 · 🧭 홈 · 다음 ▶` 네비게이션이 붙어 순서대로 읽기 쉽습니다.

| 섹션 | 설명 |
|------|------|
| 🎯 **핵심 질문** | 이 문서가 바꾸려는 *결정* |
| 🌍 **어디서 마주치나** | 사업·일상에서 이 원리가 작동하는 장면 |
| 🔍 **통념** | 흔한 오해, 그 오해가 *비싼 이유* |
| ⚙️ **메커니즘** | 왜 그렇게 작동하는가 (복식부기 원장·할인 공식 유도) |
| 📜 **사례** | 실제 통화 데이터(ECOS·FRED)와 역사 에피소드 |
| 🔨 **반례** | *깨지는 조건* — 경계는 어디인가 |
| 🧬 **횡단 연결** | 할인·복리가 L1 전체에서 재등장하는 지점의 예고 |
| ⚖️ **트레이드오프** | 이 원리를 적용하는 비용 |
| 🧭 **판단 규칙** | Principle → Boundary → Rule |
| 🤔 **다음 질문** | 미해결 질문, 다음 문서 연결 |

> 이 레포의 검증 원칙: **결정을 바꾸지 못하는 지식은 잡학이다.** 모든 문서는 "그래서 내 대출·사업·투자에서 뭐가 달라지나"로 끝납니다. **⚙️ 메커니즘**은 말이 아니라 *차변/대변 원장과 공식 유도*로, **📜 사례**는 *ECOS·FRED 실데이터*로 증명합니다.

### 🔨 반례 데이터베이스 (맛보기)

각 챕터에서 *규칙이 실제로 깨진* 공개 사례를 가져옵니다. 성공 사례와 같은 비중으로 실패 사례를 함께 봅니다.

| 챕터 | 규칙이 깨진 실제 사례 |
|------|----------------------|
| 1. 돈이란 무엇인가 | 비트코인의 세 기능 분리 실패 · 엘살바도르 비트코인 법정화폐 실험(2021~) · 유로존 신뢰 역설(2010~12) |
| 2. 신용창조 | 1970s 미국 지준 제약 · 2011~12 유럽 은행 자본 제약 · 리먼 직후 콜시장 붕괴(2008) |
| 3. 금리 | 마이너스 금리에서 깨지는 시간선호 가정 · 인플레 기대의 비이성적 앵커링(피셔식의 한계) |
| 4. 수익률 곡선 | 2019 역전 후 코로나 충격(예측의 인과 단절) · QE기 기간프리미엄 압착 · 볼록성 무시 오류 |
| 5. 중앙은행 | 볼커 신화의 한계(의지만으로 안 잡힌다) · 2021~22 "일시적 인플레" 오판 · QE 초인플레 경고의 반증 |
| 6. 인플레이션 | 2008~15 대규모 QE에도 인플레 미발생(화폐수량설의 한계) · 기술 주도 무해한 디플레 |
| 7. 실전 | 점도표 vs 실제 경로 괴리(2021~22) · "금리 오르면 전세가 즉시 상승" 반례 · 금리 사이클 비규칙성 |

---

## 🔬 검증 프로토콜

> 원장 시뮬레이션 + 공식 유도 + 실데이터(ECOS·FRED) 백테스트. 핵심은 **"돈의 이동을 회계로 추적하고, 할인·채권가격을 유도로 재현하며, 실데이터로 대조한다"** 입니다.
>
> 각 문서의 코드는 `pip install pandas numpy matplotlib` 환경에서 문서 위에서부터 순서대로 실행됩니다.

```python
# 환경: Python 3 + pandas (ECOS·FRED 공개 데이터)

# 1) 신용창조 원장 시뮬레이션  ── 이 레포의 척추 (1)
#    은행 2개·가계 2명의 미니 경제: 대출 실행→예금 생성→이체→상환
#    → 각 단계의 대차대조표 출력, 통화량(M2)의 증감 추적
#    → "예금이 먼저"가 아니라 "대출이 먼저"임을 원장으로 확인

# 2) 할인·채권가격 유도 검증  ── 이 레포의 척추 (2)
#    액면 100, 쿠폰 3%, 5년 채권 → 시장금리 2/3/4%에서 가격 계산
#    → 역관계·볼록성 확인, 듀레이션 근사 vs 실제 가격 변화 대조

# 3) 수익률 곡선 역전 백테스트
#    FRED: 10y-2y 스프레드 1980~현재 → 역전 후 침체까지 개월 수 집계
#    → 적중·오경보·시차 분포 → "신호의 신뢰구간"을 직접 산출

# 4) 복리 주기와 e
#    연 100% 금리를 연1회/12회/365회/연속 복리로 → e 수렴 확인

# 5) 전달 경로 시차 측정
#    한은 기준금리 vs 코픽스 vs 주담대 금리(ECOS) 시계열
#    → 교차상관으로 마디별 전달 시차 추정

# 6) 인플레 재분배 계산
#    고정금리 부채 1억, 인플레 2% vs 5% 시나리오 10년
#    → 실질 부채 가치 경로, 채무자 이득의 정량화
```

---

## 🧠 핵심 분석 대상

```
신용창조 (대출이 예금을 만든다):
  [은행 대차대조표]           [가계 대차대조표]
  자산: 대출채권 +1억    ⇄    자산: 예금 +1억
  부채: 예금   +1억           부채: 대출 +1억
  → 어디서도 기존 예금이 줄지 않았다 = 돈이 "창조"됐다
  → 상환하면 역방향 = 돈이 "소멸"한다
  → 통화량의 주 엔진은 중앙은행이 아니라 은행 대출 수요

할인 — L1 전체의 척추:
  1년 뒤 100만원 = 지금 100/(1+r) 만원   (차익거래 불가에서 유도)
  ┌─ 같은 공식의 변주 ──────────────────────┐
  │ 채권 가격   = Σ 쿠폰·원금의 PV          │ ← 이 레포
  │ LTV         = Σ 미래 마진의 PV          │ ← unit-economics
  │ 기업 가치   = Σ FCF의 PV (DCF)          │ ← valuation
  │ 평생 자산   = 복리(할인의 역방향)        │ ← personal-finance
  └──────────────────────────────────────────┘
  → r(분모)이 움직이면 모든 자산 가격이 같은 방향으로 재평가된다
  → "금리 인상에 성장주가 더 빠지는" 이유: 현금흐름이 먼 미래일수록 분모 충격이 크다

전달 경로 (기준금리 → 내 삶):
  기준금리 ─→ 콜금리 ─→ 은행 조달(은행채·코픽스) ─→ 대출금리
     │            (즉시)         (수주)              (1~3개월)
     └─→ 기대 변화 ─→ 채권금리·환율·자산가격 (발표 순간 선반영)
  → 빠른 건 기대 경로, 느린 건 은행 경로 — 체감 시차의 정체

판단 규칙 예시 (Principle → Boundary → Rule):
  Principle : 고정 현금흐름 자산의 가치는 금리와 반대로 움직인다
  Boundary  : 신용 리스크가 지배하는 자산(부실 채권)은 금리보다
              생존 확률이 가격을 정한다 — 분모가 아니라 분자 문제
  Rule      : 금리 방향에 베팅하지 말고 노출을 측정한다 — 내 자산·
              부채의 듀레이션(금리 민감도)을 적고, 감당 못 할 금리
              시나리오가 있으면 베팅이 아니라 구조를 바꾼다(고정금리화·만기 분산)
```

---

## 🔗 레포 연결

```
⬆️ 선행 학습
  probabilistic-thinking-distilled  → 기댓값·복리의 수학 감각
  (없어도 진행 가능하나, 병행하면 Chapter 3의 할인 유도가 깊어진다)

🤝 시너지
  macro-cycles-distilled       → 신용창조의 집계가 부채 사이클
  personal-finance-distilled   → 할인·복리의 개인 스케일

🧬 수렴 (이 레포가 L1 테제 "같은 할인·복리가 스케일만 바꿔 반복된다"의 원점)
  valuation-distilled          → 할인율이 DCF의 분모
  unit-economics-distilled     → LTV는 할인된 마진
  compounding-everywhere       → 복리·할인은 같은 지수함수의 양방향
```

---

## 🙏 Reference

- *Money Creation in the Modern Economy* — Bank of England Quarterly Bulletin (2014) · 신용창조 원전
- *The Price of Time* — Edward Chancellor · 금리의 역사
- *How the Economic Machine Works* — Ray Dalio · 신용과 거래의 기계 모형
- *Economics of Money and Banking* — Perry Mehrling (Coursera) · 결제·지준의 실제
- 한국은행 경제통계시스템(ECOS) · 통화신용정책보고서
- *Lords of Finance* — Liaquat Ahamed · 중앙은행의 역사

---

<div align="center">

**⭐️ 도움이 되셨다면 Star를 눌러주세요!**

Made with 💵 by [Phronesis Lab](https://github.com/phronesis-lab)

<br/>

**"금리 뉴스를 읽는 것과, 그 금리가 어디서 만들어져 내 현금흐름에 도달하는지 아는 것은 다르다"**

</div>
