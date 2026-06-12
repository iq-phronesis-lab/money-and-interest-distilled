# 05. 은행간 결제와 지준시장

> **기준금리가 실제로 작동하는 장소는 은행 간 익일물 준비금 대차 시장이다 — 중앙은행은 이 시장의 가격을 목표치에 고정하여 신용 비용 전체를 조정한다.**

---

## 🎯 핵심 질문

중앙은행이 "기준금리를 3.5%로 인상한다"고 발표하면 실제로 무슨 일이 일어나는가? 그 금리는 어디에 적용되며, 어떤 메커니즘으로 개인 대출금리, 회사채 금리, 주택담보대출 금리까지 영향을 미치는가? 답은 은행 간 결제 시스템, 즉 준비금이 이동하는 중앙은행 계좌 장부에 있다.

---

## 🌍 어디서 마주치나

매달 열리는 한국은행 금융통화위원회, 미 연방공개시장위원회(FOMC), ECB 통화정책회의의 결정은 전 세계 금융시장을 움직인다. 언론은 "기준금리 0.25%포인트 인상"을 대서특필하지만, 그것이 어떤 메커니즘으로 실물 경제에 전달되는지는 거의 설명하지 않는다. 이 메커니즘의 핵심은 콜시장(overnight interbank market)과 실시간 총액결제(RTGS) 시스템이다. 이를 이해하지 못하면 기준금리와 시장금리의 관계, QE의 작동 방식, 금리 역전 현상을 제대로 해석할 수 없다.

---

## 🔍 통념

통념은 중앙은행이 기준금리를 '정하면' 은행들이 그 금리로 서로 돈을 빌리고, 그것이 자동으로 대출금리에 반영된다고 본다. 또는 중앙은행이 통화량을 조절하면 자금 수요공급에 의해 금리가 결정된다고 본다. 이 그림은 너무 단순하다. 실제로 중앙은행은 준비금 공급량을 능동적으로 조작하여 콜시장 금리를 목표치 근방에 '고정'하는 작업을 매일 수행한다.

---

## ⚙️ 메커니즘

### 은행 간 결제의 기본 구조: RTGS

한국의 경우 금융결제원이 운영하는 BOK-Wire+(한국은행 거액결제시스템)가 RTGS(Real-Time Gross Settlement) 시스템이다. 각 은행은 한국은행에 당좌예금(준비금) 계좌를 보유하고, 은행 간 대규모 자금 이동은 이 계좌 간 이체로 실시간 최종 결제된다.

**A고객이 신한은행에서 국민은행 계좌로 1억 원 이체:**

| 주체 | 차변 (자산) | 대변 (부채/자본) |
|------|------------|----------------|
| 신한은행 | 요구불예금(A고객) −1억 | 한국은행 당좌(준비금) −1억 |
| 한국은행 | 신한은행 준비금 −1억 | 국민은행 준비금 +1억 |
| 국민은행 | 한국은행 당좌(준비금) +1억 | 요구불예금(B고객) +1억 |

하루 영업이 끝나면 많은 이체가 상쇄되지만 불균형이 남는다. 어떤 은행은 준비금 흑자, 어떤 은행은 준비금 적자다.

### 콜시장: 당일 준비금 불균형 해소

준비금 불균형은 콜시장에서 익일물(overnight) 대차로 해소된다. 콜시장 금리(콜금리)는 준비금의 수요와 공급에 의해 실시간으로 형성된다.

**준비금 부족 은행이 콜시장에서 100억 원 차입 (콜금리 3.5%):**

| 주체 | 차변 (자산) | 대변 (부채/자본) |
|------|------------|----------------|
| 차입 은행 | 한국은행 준비금 +100억 | 콜머니(익일물 부채) +100억 |
| 대여 은행 | 콜론(익일물 자산) +100억 | 한국은행 준비금 −100억 |

다음날 만기가 되면 차입 은행이 원금 100억 + 이자를 상환하며 역방향 기입이 이루어진다.

### 중앙은행의 금리 방어 메커니즘

콜금리가 기준금리를 이탈하면 중앙은행이 개입한다.

**콜금리 > 기준금리 (준비금 공급 부족):**
중앙은행이 은행들이 보유한 국채를 RP(환매조건부) 매입하여 준비금을 공급한다.

| 주체 | 차변 (자산) | 대변 (부채/자본) |
|------|------------|----------------|
| 한국은행 | 국채(RP매입) +1,000억 | 은행들 준비금 +1,000억 |
| 은행 시스템 | 한국은행 준비금 +1,000억 | 한국은행에 환매채무 +1,000억 |

준비금 공급 증가 → 콜시장 공급 증가 → 콜금리 하락 → 기준금리 근방으로 수렴.

**콜금리 < 기준금리 (준비금 과잉):**
중앙은행이 RP 매도하여 준비금을 흡수한다. 반대 방향의 기입이 이루어진다.

### 금리 복도(Corridor) 시스템

현대 중앙은행은 금리 복도(interest rate corridor)를 운용한다.

```
[대기 대출 금리 = 기준금리 + α]  ← 상한(ceiling)
        │
[기준금리 목표]                   ← 콜금리 목표
        │
[지준 예치 금리 = 기준금리 − β]  ← 하한(floor)
```

한국은행의 경우 (2024년 기준):
- 자금조정대출(Overnight Lending Facility): 기준금리 + 1.0%p
- 기준금리 목표: 한국은행이 공표
- 자금조정예금(Overnight Deposit Facility): 기준금리 − 1.0%p

어떤 은행도 기준금리 이상으로 콜머니를 빌릴 필요가 없다(중앙은행에서 대출 가능하므로). 어떤 은행도 기준금리 이하로 콜론을 제공할 필요가 없다(중앙은행에 예치하면 되므로). 따라서 콜금리는 자연스럽게 이 복도 안에 갇힌다.

### Python 시뮬레이션: 콜시장 균형과 금리 복도

```python
import random

class CallMarket:
    """간단화된 콜시장 시뮬레이션"""
    def __init__(self, base_rate=0.035, corridor_width=0.01):
        self.base_rate = base_rate
        self.lending_facility_rate = base_rate + corridor_width
        self.deposit_facility_rate = base_rate - corridor_width
        self.banks = {}

    def add_bank(self, name, reserve_balance):
        self.banks[name] = {"reserve": reserve_balance, "call_borrowed": 0}

    def settle_payments(self, transfers):
        """은행 간 이체 처리 → 준비금 불균형 발생"""
        print("\n[은행간 이체 결제]")
        for sender, receiver, amount in transfers:
            self.banks[sender]["reserve"] -= amount
            self.banks[receiver]["reserve"] += amount
            print(f"  {sender} → {receiver}: {amount:,.0f}원")

    def show_reserves(self):
        print("\n[현재 준비금 잔액]")
        for name, data in self.banks.items():
            status = "흑자" if data["reserve"] > 0 else "❗ 적자"
            print(f"  {name:<10} {data['reserve']:>12,.0f}원  [{status}]")

    def clear_call_market(self):
        """콜시장에서 준비금 재배분"""
        print("\n[콜시장 정산]")
        surplus = [(n, d) for n, d in self.banks.items() if d["reserve"] > 0]
        deficit = [(n, d) for n, d in self.banks.items() if d["reserve"] < 0]

        total_surplus = sum(d["reserve"] for _, d in surplus)
        total_deficit = sum(abs(d["reserve"]) for _, d in deficit)

        if total_deficit == 0:
            print("  준비금 불균형 없음 — 콜시장 거래 불필요")
            return self.base_rate

        # 수요/공급으로 금리 결정 (단순 선형 모델)
        if total_surplus >= total_deficit:
            # 공급 충분 → 기준금리 근방
            equilibrium_rate = self.base_rate - 0.001 * (total_surplus - total_deficit) / total_deficit
        else:
            # 공급 부족 → 기준금리 상회
            equilibrium_rate = self.base_rate + 0.002 * (total_deficit - total_surplus) / total_deficit

        # 금리 복도 강제
        equilibrium_rate = max(self.deposit_facility_rate,
                               min(self.lending_facility_rate, equilibrium_rate))

        # 매칭
        for d_name, d_data in deficit:
            needed = abs(d_data["reserve"])
            for s_name, s_data in surplus:
                if s_data["reserve"] > 0 and needed > 0:
                    transfer = min(s_data["reserve"], needed)
                    s_data["reserve"] -= transfer
                    d_data["reserve"] += transfer
                    d_data["call_borrowed"] += transfer
                    needed -= transfer
                    interest = transfer * equilibrium_rate / 365
                    print(f"  {s_name} → {d_name}: {transfer:,.0f}원 "
                          f"(콜금리 {equilibrium_rate*100:.3f}%, "
                          f"하루이자 {interest:,.0f}원)")

        return equilibrium_rate

    def central_bank_intervention(self, target_rate):
        """중앙은행 공개시장조작"""
        total_deficit = sum(
            abs(d["reserve"]) for d in self.banks.values() if d["reserve"] < 0
        )
        if total_deficit > 0:
            print(f"\n[한국은행 개입] RP매입 {total_deficit:,.0f}원 → 준비금 공급")
            for name, data in self.banks.items():
                if data["reserve"] < 0:
                    supply = abs(data["reserve"])
                    data["reserve"] += supply
                    print(f"  {name}에 {supply:,.0f}원 준비금 공급 (목표금리: {target_rate*100:.2f}%)")


# --- 시뮬레이션 실행 ---
market = CallMarket(base_rate=0.035)
market.add_bank("신한은행", 300_0000)
market.add_bank("국민은행", 500_0000)
market.add_bank("하나은행", 200_0000)
market.add_bank("우리은행", 100_0000)

print("=" * 55)
print("  초기 준비금 상태")
print("=" * 55)
market.show_reserves()

# 은행 간 결제 발생
market.settle_payments([
    ("신한은행", "국민은행", 400_0000),
    ("하나은행", "신한은행", 150_0000),
    ("우리은행", "하나은행", 200_0000),
])

market.show_reserves()

# 콜시장 정산
call_rate = market.clear_call_market()
print(f"\n  콜시장 균형금리: {call_rate*100:.3f}%")
print(f"  기준금리: {market.base_rate*100:.2f}%")
print(f"  복도 하한: {market.deposit_facility_rate*100:.2f}%  상한: {market.lending_facility_rate*100:.2f}%")

market.show_reserves()
```

---

## 📜 사례

**Fed의 IOER 도입과 풍부한 준비금 체계 전환 (2008~현재)**

2008년 이전 Fed는 '희소 준비금(scarce reserves)' 체계를 운용했다. 은행 시스템 전체의 준비금 잔액이 수백억 달러에 불과했고, Fed는 매일 소규모 RP 조작으로 콜금리(Fed Funds Rate)를 목표치에 맞췄다. 2008년 QE 이후 초과준비금이 수조 달러에 달하는 '풍부한 준비금(ample reserves)' 체계로 전환됐다. 이 환경에서 콜금리 하한은 IOER(현 IORB)로 고정되고, 상한은 ON RRP(역RP) 금리로 관리된다. 콜금리는 이 두 경계 사이에서 형성된다. 이 체계 변화는 중앙은행이 준비금 공급량 조절에서 금리 복도 설계로 운영 방식을 근본적으로 바꿨음을 보여준다.

**ECB의 2014~2019년 마이너스 금리와 지준 예치 비용**

ECB는 2014년 6월 예금 금리(Deposit Facility Rate)를 −0.1%로 낮춰 마이너스 금리를 도입했다. 이것은 금리 복도의 하한이 마이너스가 됨을 의미한다. 은행들은 초과 준비금을 ECB에 예치하면 비용을 지불해야 했다. 이로 인해 유럽 단기 금융시장에서 금리가 마이너스로 형성됐다. 2022년 ECB가 금리를 인상하기 시작할 때까지 이 구조가 8년 동안 유지됐다. 이 사례는 기준금리가 금리 복도 설계를 통해 단기 시장금리 전체를 구속한다는 것을 보여준다.

**한국은행 BOK-Wire+ 와 채권시장 금리 연동**

한국에서 하루 BOK-Wire+를 통해 결제되는 금액은 수백조 원 규모다. 이 시스템을 통한 준비금 이동이 콜금리를 형성하고, 콜금리는 단기 채권(통화안정증권, 국고채 단기물) 금리의 기준점이 된다. 채권 금리는 다시 은행의 예금·대출금리 결정에 영향을 준다. 이것이 한국은행의 기준금리 결정이 주택담보대출 금리 변화로 이어지는 실제 전달 경로다.

---

## 🔨 반례

**반례: 2008년 9월 리먼 파산 직후 콜시장 붕괴**

2008년 9월 15일 리먼브러더스 파산 이후 수일간 글로벌 단기 금융시장이 사실상 마비됐다. 은행들은 상대방 신용 위험(counterparty risk)을 우려하여 익일물 대출조차 꺼렸다. 리보(LIBOR)와 OIS(Overnight Index Swap) 금리 차이인 'LIBOR-OIS 스프레드'가 급등하여 365bp(3.65%p)까지 치솟았다. 이는 콜시장 기능이 신뢰 붕괴로 작동을 멈추면 금리 복도 메커니즘이 무력화될 수 있음을 보여준다.

이 상황에서 Fed는 기준금리 인하와 함께 금융기관들에게 직접 대출을 제공하는 특수 유동성 프로그램(TAF, TSLF, PDCF 등)을 운영했다. 중앙은행이 최후 대출자로서 콜시장을 대체했다. 이 반례는 콜시장이 정상 작동한다는 전제 하에서만 기준금리 전달 메커니즘이 원활히 기능한다는 중요한 경계 조건을 확인한다.

---

## 🧬 횡단 연결

- **준비금의 실제 역할** (← 03): 준비금의 결제 기능을 이해했다면, 이 문서는 그 결제가 실제로 일어나는 시장의 미시구조를 보여준다.
- **기준금리란 무엇의 가격인가** (→ 이자율 챕터): 콜금리가 기준이 되는 것은 시장의 우연이 아니라 중앙은행 설계의 결과다. 이자율 챕터는 이 가격 신호가 어떻게 경제 전체로 파급되는지를 다룬다.
- **뱅크런** (→ 06): 콜시장 신뢰 붕괴는 뱅크런과 동일한 신뢰 메커니즘의 도매시장 버전이다.
- **양적완화와 금리 구조**: QE가 장기 금리를 낮추는 것은 콜금리(단기) 하락만으로는 설명이 안 된다. 포트폴리오 재조정 채널, 기대 채널, 신용 프리미엄 압축이 함께 작동한다.

---

## ⚖️ 트레이드오프

금리 복도 시스템은 중앙은행이 양적 목표(준비금 공급량)가 아닌 가격 목표(금리)로 전환하는 데 핵심적 역할을 했다. 이 전환의 장점은 통화정책의 가격 신호가 더 투명해졌다는 것이다. 시장 참여자들은 중앙은행의 의도를 수량이 아닌 금리 공시로 직접 읽을 수 있다.

단점은 금리 목표제 하에서 준비금이 내생적으로 공급되므로, 중앙은행이 통화량 총량을 직접 통제하지 못한다는 것이다. 이것은 인플레이션이 통화량 성장에 의해 결정된다는 통화주의적 시각과 긴장을 만든다. 또한 풍부한 준비금 체계는 금융 시스템의 중앙은행 의존도를 높여, 시장 규율보다 중앙은행 정책에 대한 기대가 금융 안정에 과도한 영향을 미치는 구조를 만들 수 있다.

---

## 🧭 판단 규칙

**Principle:** 기준금리는 선언이 아니라 준비금 시장의 매일 조작을 통해 유지된다. 콜시장 금리 = 모든 단기 신용의 비용 기준점이며, 이것이 장단기 금리 차이(수익률 곡선)를 통해 경제 전반으로 파급된다.

**Boundary:** 이 전달 메커니즘은 콜시장이 정상 작동한다는 전제를 요구한다. 거래상대방 위험이 급증하거나 은행 시스템 신뢰가 붕괴하면(리먼 사태, 2023년 SVB 위기) 금리 신호보다 유동성 공급이 우선적 정책 수단이 된다.

**Rule:** 중앙은행의 금리 결정을 해석할 때, 그것이 콜시장 금리 목표 설정 → 단기 금융시장 파급 → 은행 예·대출금리 변화 → 기업·가계 차입 비용 변화의 순서로 작동한다는 점을 인식하라. 각 단계에 시간 지연과 마찰이 있다. "기준금리 인상 즉시 대출금리 급등"이라는 보도는 이 지연을 무시하는 과장이다.

---

## 🤔 다음 질문

콜시장 마비가 뱅크런과 유사한 메커니즘을 가진다면, 뱅크런은 정확히 어떤 구조적 취약성에서 비롯되는가? 만기 불일치는 무엇이며 왜 은행 시스템에 내재적인가?

→ [06. 뱅크런의 구조](06-bank-run.md)에서 만기 불일치와 자기실현 예언을 해부한다.

---

<div align="center">

[![이전](https://img.shields.io/badge/◀_이전-돈의_소멸-lightgrey?style=flat-square)](04-money-destruction.md) · [![홈](https://img.shields.io/badge/🧭_홈-목차로-D4AF37?style=flat-square)](../README.md) · [![다음](https://img.shields.io/badge/다음_▶-뱅크런-D4AF37?style=flat-square)](06-bank-run.md)

</div>
