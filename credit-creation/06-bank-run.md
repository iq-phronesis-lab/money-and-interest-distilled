# 06. 뱅크런의 구조

> **뱅크런은 사기나 실수의 결과가 아니다 — 만기 불일치라는 은행업의 본질적 구조에 내재된 자기실현 예언이다.**

---

## 🎯 핵심 질문

모든 예금자가 동시에 돈을 인출하려 하면 어떤 은행도 버틸 수 없다. 이것은 은행의 나쁜 경영 때문이 아니라, 은행업의 존재 이유 자체 — 단기 부채(예금)로 장기 자산(대출)에 자금을 공급하는 만기 변환 — 에서 비롯된다. 왜 이 구조적 취약성이 필연적으로 존재하며, 어떤 조건에서 자기실현 예언이 되는가? 그리고 예금보험, 최후 대출자, 유동성 규제는 이 문제를 어떻게 다루는가?

---

## 🌍 어디서 마주치나

2023년 3월 미국 실리콘밸리은행(SVB) 붕괴, 2023년 3월 크레디트스위스 긴급 구제, 2008년 인디맥·워싱턴뮤추얼 뱅크런, 1997년 한국 외환위기 당시 종합금융사 뱅크런, 1931년 대공황기 미국 은행 연쇄 도산. 뱅크런은 과거의 유물이 아니다. SNS 시대에는 공황이 몇 시간 만에 확산된다. SVB의 경우 하루에 420억 달러 인출 요청이 발생했는데, 이는 디지털 뱅킹이 뱅크런의 속도를 수십 배 높였음을 보여준다.

---

## 🔍 통념

통념은 뱅크런이 부실한 은행에서만 일어난다고 본다. 운영을 잘 하는 은행은 뱅크런에 취약하지 않으며, 예금자들이 패닉에 빠지지 않는 한 정상적으로 기능한다는 것이다. 따라서 예금자 신뢰를 유지하면 된다. 이 관점은 뱅크런을 정보의 실패 또는 비합리적 공황으로 본다. 그러나 경제학자 다이아몬드(Douglas Diamond)와 디빅(Philip Dybvig)의 1983년 모델은 이 직관이 틀렸음을 수학적으로 증명했다. 완전히 건전한 은행에서도 뱅크런은 균형(equilibrium)으로서 존재할 수 있다.

---

## ⚙️ 메커니즘

### 만기 불일치: 은행업의 본질적 구조

은행의 대차대조표는 구조적으로 만기 불일치(maturity mismatch)를 가진다.

**정상 상태 은행 대차대조표:**

| 차변 (자산) | 만기 | 금액 | 대변 (부채) | 만기 | 금액 |
|------------|------|------|------------|------|------|
| 주택담보대출 | 20~30년 | 500억 | 요구불예금 | 즉시 | 600억 |
| 기업대출 | 3~5년 | 300억 | 정기예금 | 1~3년 | 400억 |
| 국채 | 5~10년 | 200억 | 자기자본 | 영구 | 100억 |
| 현금/준비금 | 즉시 | 100억 | | | |
| **자산 합계** | | **1,100억** | **부채 합계** | | **1,100억** |

유동성 비율: 즉시 상환 가능 자산(현금 100억) vs 즉시 청구 가능 부채(요구불예금 600억) = 16.7%.

이 은행이 완전히 건전하더라도 예금자의 16.7%만이 동시에 인출을 요구할 수 있다. 나머지는 장기 자산이 만기 전에는 현금화되지 않는다.

### 다이아몬드-디빅 모델: 뱅크런의 두 균형

Diamond-Dybvig(1983) 모델은 은행이 두 가지 내쉬 균형(Nash equilibrium)을 가진다는 것을 보였다.

**균형 1 (정상 운영):**
- 예금자들이 "다른 예금자들이 기다릴 것"이라고 믿는다.
- 각자는 필요할 때만 인출한다.
- 은행은 정상 운영된다.

**균형 2 (뱅크런):**
- 예금자들이 "다른 예금자들이 인출할 것"이라고 믿는다.
- 선착순(first-come, first-served) 원칙 때문에 먼저 인출해야 한다.
- 모든 예금자가 동시에 인출 시도 → 은행 도산.

어느 균형이 실현될지는 순수한 코디네이션 문제다. 어떤 신호(루머, 뉴스, 다른 은행의 도산 소식)도 균형 2를 촉발할 수 있다. 이것이 자기실현 예언(self-fulfilling prophecy)이다. 뱅크런이 일어날 것이라는 믿음 자체가 뱅크런을 일어나게 한다.

### 뱅크런의 전개 복식부기

**1단계: 정상 운영 — 예금자 A가 일반 인출 (100만 원)**

| 주체 | 차변 (자산) | 대변 (부채/자본) |
|------|------------|----------------|
| 은행 | 요구불예금(A) −100만 | 현금/준비금 −100만 |
| A | 현금 +100만 | 예금(은행) −100만 |

이것은 정상적인 거래다. 현금 보유고가 충분하면 문제없다.

**2단계: 뱅크런 시작 — 대규모 동시 인출 요구**

은행의 현금은 빠르게 소진된다. 장기 자산(대출채권, 국채)을 즉시 현금화해야 한다.

| 주체 | 차변 (자산) | 대변 (부채/자본) |
|------|------------|----------------|
| 은행 | 국채(할인 매각) −200억 | 현금 +160억 (40억 손실) |
| 은행 | 요구불예금 −160억 | 현금 −160억 |

급매 시 자산은 장부가 이하로 팔린다. 이것이 **'화재 매각(fire sale)'**이다.

**3단계: 자본 소진 → 지급불능**

| 주체 | 차변 (자산) | 대변 (부채/자본) |
|------|------------|----------------|
| 은행 | 화재 매각 누적 손실 | 자기자본 소진 → 음수 |
| 은행 | 잔여 예금자 청구 | 자산 부족으로 일부 상환 불가 |

### Python 시뮬레이션: 뱅크런 동학

```python
import random
from dataclasses import dataclass

@dataclass
class BankRunSimulation:
    total_depositors: int = 1000
    deposit_per_person: float = 100_0000  # 1인당 100만원
    liquid_ratio: float = 0.15  # 즉시 유동성 15%
    fire_sale_discount: float = 0.20  # 화재매각 20% 손실

    def __post_init__(self):
        total_deposits = self.total_depositors * self.deposit_per_person
        self.cash = total_deposits * self.liquid_ratio
        self.illiquid_assets = total_deposits * (1 - self.liquid_ratio)
        self.total_deposits = total_deposits
        self.equity = 0  # 단순화: 레버리지 100%
        self.remaining_depositors = list(range(self.total_depositors))
        self.paid_out = 0
        self.losses = 0

    def process_withdrawal(self, n_withdrawals):
        """n명이 동시에 인출 요청"""
        print(f"\n{'='*55}")
        print(f"  {n_withdrawals}명 인출 요청 "
              f"({n_withdrawals/self.total_depositors*100:.1f}%)")
        print(f"{'='*55}")

        demand = n_withdrawals * self.deposit_per_person
        available_cash = self.cash

        print(f"  인출 요청액:  {demand:>15,.0f}원")
        print(f"  보유 현금:    {available_cash:>15,.0f}원")

        if demand <= available_cash:
            self.cash -= demand
            self.paid_out += demand
            paid = n_withdrawals
            print(f"  결과: 전액 지급 가능. 현금 잔액 {self.cash:,.0f}원")
            return paid, 0

        # 현금 부족 → 비유동성 자산 화재 매각
        shortfall = demand - available_cash
        liquidation_needed = shortfall / (1 - self.fire_sale_discount)
        loss_from_sale = liquidation_needed * self.fire_sale_discount

        print(f"  현금 부족: {shortfall:>13,.0f}원")
        print(f"  화재매각 필요: {liquidation_needed:>11,.0f}원")
        print(f"  화재매각 손실: {loss_from_sale:>11,.0f}원 "
              f"({self.fire_sale_discount*100:.0f}% 할인)")

        if liquidation_needed <= self.illiquid_assets:
            self.illiquid_assets -= liquidation_needed
            self.cash = 0
            self.losses += loss_from_sale
            self.paid_out += demand
            paid = n_withdrawals
            print(f"  결과: 매각으로 충당. 잔여 비유동자산 "
                  f"{self.illiquid_assets:,.0f}원")
        else:
            # 자산 소진 → 지급불능
            max_payable = available_cash + self.illiquid_assets * (1 - self.fire_sale_discount)
            actual_loss = self.illiquid_assets * self.fire_sale_discount
            self.losses += actual_loss
            self.cash = 0
            self.illiquid_assets = 0
            paid = int(max_payable / self.deposit_per_person)
            print(f"  ⛔ 지급불능! 최대 지급: {max_payable:,.0f}원")
            print(f"     {paid}명만 전액 수령, "
                  f"{n_withdrawals - paid}명은 손실")

        return paid, n_withdrawals - paid


# --- 시나리오 1: 점진적 인출 (정상) ---
print("\n[시나리오 1] 정상 상태 — 매일 5%씩 인출 후 재예치")
sim1 = BankRunSimulation()
for day in range(5):
    withdrawals = int(sim1.total_depositors * 0.05)
    paid, defaulted = sim1.process_withdrawal(withdrawals)
    # 재예치 가정 (순환)
    sim1.cash += withdrawals * sim1.deposit_per_person * 0.8

# --- 시나리오 2: 뱅크런 — 갑자기 60% 동시 인출 ---
print("\n\n[시나리오 2] 뱅크런 — 60% 예금자 동시 인출 시도")
sim2 = BankRunSimulation()
withdrawals = int(sim2.total_depositors * 0.60)
paid, defaulted = sim2.process_withdrawal(withdrawals)
print(f"\n  지급 완료: {paid}명")
print(f"  미지급(손실): {defaulted}명")
print(f"  누적 손실: {sim2.losses:,.0f}원")

# --- 예금보험 효과 ---
print("\n\n[예금보험의 역할]")
print("  예금보험이 있으면 예금자는 뱅크런에 참가할 유인이 없다.")
print("  → 균형 2(뱅크런)가 지배적 전략에서 제거됨.")
print("  → '기다리는 것'이 항상 최적 → 균형 1만 남음.")
print("  단, 보험 한도 초과 예금자 또는 기관투자자는 여전히 취약.")
print("  SVB: 91%의 예금이 FDIC 한도(25만달러) 초과 → 뱅크런 발생.")
```

---

## 📜 사례

**실리콘밸리은행(SVB) 뱅크런 (2023년 3월)**

SVB는 2020~2021년 테크 스타트업 붐 당시 급증한 예금을 장기 국채와 MBS(주택저당증권)에 투자했다. 2022년 Fed의 공격적 금리 인상으로 채권 가격이 폭락했고, SVB의 채권 포트폴리오에는 수백억 달러의 미실현 손실이 발생했다. 2023년 3월 8일 SVB가 18억 달러 채권 손실 실현 및 증자 계획을 발표하자, 피터 틸의 파운더스 펀드 등 주요 VC들이 포트폴리오 기업들에게 즉시 예금 이전을 권고했다. 이 정보는 트위터와 슬랙을 통해 수시간 만에 퍼졌다. 3월 9일 하루에만 420억 달러 인출 요청이 몰렸다. SVB는 자산의 90% 이상이 보험 한도 초과 예금이었기에 예금보험의 보호 효과가 없었다. 전형적인 Diamond-Dybvig 균형 2의 현대판이다.

**한국 저축은행 사태 (2011~2012)**

2011년 부산저축은행 영업 정지를 시작으로 여러 저축은행들이 연쇄적으로 정지됐다. 부동산 PF 대출 부실로 자본이 훼손된 상태에서 예금자들이 인출을 시도했다. 이 사태의 구조적 원인은 단기 예금으로 장기 PF 대출에 자금을 공급하는 전형적 만기 불일치였다. 예금보험공사의 5,000만 원 한도 보험이 소액 예금자를 보호했지만, 한도 초과 예금자들은 손실을 입었다.

---

## 🔨 반례

**반례: 예금보험이 없던 캐나다 은행들의 1930년대 생존**

1930년대 대공황 당시 미국에서는 수천 개 은행이 뱅크런으로 도산했다. 같은 시기 캐나다는 예금보험이 없었음에도 단 한 개의 은행도 도산하지 않았다. 이 반례는 주목할 만하다. 당시 캐나다 은행 시스템은 강력한 지점망(branch banking)을 가진 소수의 대형 은행으로 구성됐으며, 지역 분산이 잘 되어 있었다. 미국처럼 단위 은행제(unit banking) 하에서 취약한 소형 은행이 지역 경제에 집중 노출된 구조가 아니었다.

이것은 뱅크런 위험이 은행 구조와 분산도에 크게 의존함을 보여준다. 예금보험만이 유일한 해법이 아니며, 은행 집중도, 지역 분산, 규모에 따른 내재적 유동성 차이도 안정성에 영향을 준다. 단, 이 역사적 경험이 현재 디지털 뱅킹 환경(인출 속도의 혁명적 증가)에 그대로 적용된다고 볼 수는 없다.

---

## 🧬 횡단 연결

- **신용창조 메커니즘** (← 챕터 전체): 은행이 대출로 예금을 창조하는 능력이 곧 만기 불일치를 만드는 원천이다. 신용창조와 뱅크런은 동전의 양면이다.
- **은행간 결제와 지준시장** (← 05): 콜시장 마비는 뱅크런의 도매 버전이다. 신뢰 붕괴가 시스템 전체로 전이되는 경로는 동일하다.
- **피드백 루프와 금융 위기** (→ 이후 챕터): 뱅크런 → 화재매각 → 자산 가격 하락 → 추가 뱅크런은 시스템 리스크(systemic risk)의 원형이다. 이 피드백 루프는 이후 금융 위기 챕터에서 심화된다.
- **최후 대출자와 예금보험**: 뱅크런의 해법으로 제시된 두 제도 — 중앙은행의 최후 대출자 기능(Bagehot 원칙)과 예금보험 — 는 이 구조적 취약성을 완화하지만 도덕적 해이를 낳는다. 이 트레이드오프는 금융 안정 정책 전반의 핵심 문제다.

---

## ⚖️ 트레이드오프

만기 변환(maturity transformation)은 은행의 사회적 기능이자 구조적 취약성의 원천이다. 단기 자금으로 장기 투자에 자금을 공급하는 것은 경제 성장에 필수적이다 — 30년 모기지 대출을 위해 예금자가 30년을 기다릴 수는 없다. 그러나 이 기능이 내재적으로 뱅크런 취약성을 만든다. 만기 불일치를 없애면 은행의 유용성도 사라진다.

예금보험은 소매 예금자의 뱅크런 유인을 제거하지만 모럴 해저드를 낳는다. 보험을 믿는 예금자는 은행의 리스크 행동을 감시하지 않는다. 이것이 저축대부조합(S&L) 위기(1980년대 미국), 부실 저축은행 사태의 구조적 배경이다. 예금보험 한도 이상의 기관 예금(wholesale funding)은 여전히 취약하며, SVB가 그것을 증명했다.

---

## 🧭 판단 규칙

**Principle:** 뱅크런은 정보 비대칭이나 경영 실패의 문제가 아니라, 만기 불일치가 낳는 복수 균형 문제다. 완전히 건전한 은행도 모든 예금자가 동시에 인출하면 도산한다. 이것은 버그가 아니라 은행업의 특성이다.

**Boundary:** 예금보험, 최후 대출자, 유동성 규제(LCR)는 이 균형 문제를 완화하지만 제거하지 못한다. 보험 한도 초과 예금자, 도매 자금 조달(repo, CP 등), 신뢰 붕괴 속도가 제도 반응 속도를 넘을 때는 뱅크런이 여전히 발생한다.

**Rule:** 어떤 금융기관의 안정성을 평가할 때, 자산 건전성만이 아니라 부채 구성(만기 구조, 보험 적용 비율, 기관 자금 조달 의존도)을 반드시 확인하라. 자산이 건전해도 단기 부채 비중이 높고 보험 적용 비율이 낮으면 뱅크런 취약성은 높다. SVB의 재무제표에는 이 신호가 분명히 있었다. '어디서 자금을 조달하는가'가 '어디에 투자하는가'만큼 중요하다.

---

## 🤔 다음 질문

은행 시스템이 신용을 창조하고, 그 신용이 경제 활동의 에너지가 된다면 — 이 신용의 비용, 즉 이자율은 어떻게 결정되는가? 이자율은 시간의 가격인가, 위험의 가격인가, 아니면 다른 무엇인가?

→ [01. 무엇의 가격인가](../interest-rates/01-price-of-what.md)에서 이자율의 본질을 탐구한다.

---

<div align="center">

[![이전](https://img.shields.io/badge/◀_이전-지준시장-lightgrey?style=flat-square)](05-interbank-settlement.md) · [![홈](https://img.shields.io/badge/🧭_홈-목차로-D4AF37?style=flat-square)](../README.md) · [![다음](https://img.shields.io/badge/다음_▶-무엇의_가격-D4AF37?style=flat-square)](../interest-rates/01-price-of-what.md)

</div>
