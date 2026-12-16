# အခန်း ၂၄ — Testing pyramid နဲ့ test အမျိုးအစားများ

![Chapter 24 illustration](../assets/chapter-24-testing-pyramid.png)

> Test ၁,၂၀၀ ခု ရှိတယ်။ Coverage ၉၁%။ CI အစိမ်းရောင်။
>
> ဒါပေမဲ့ production မှာ user တွေက checkout ကို မလုပ်နိုင်ဘူး။ Payment service က response ပုံစံကို ပြောင်းလိုက်လို့။ Test ၁,၂၀၀ ခုလုံးက payment service ကို mock လုပ်ထားတယ် — mock ထဲမှာ ပုံစံ ဟောင်းပဲ ရှိတယ်။
>
> Test တွေ မှားနေတာ မဟုတ်ဘူး။ Test တွေ **မမေးတဲ့ မေးခွန်း** တစ်ခု ရှိနေတာ။

## ဒီအခန်းပြီးရင်

- Test အမျိုးအစား တစ်ခုချင်းက **ဘာမေးခွန်း** ကို ဖြေလဲ ခွဲသိမယ်။
- Testing pyramid ရဲ့ အကြောင်းပြချက်နဲ့ ကန့်သတ်ချက်ကို နားလည်မယ်။
- Contract, property-based, mutation testing တို့က ဘယ်အပေါက်ကို ပိတ်လဲ သိမယ်။
- Flaky test က safety layer ကို ဘယ်လို ဖျက်ဆီးလဲ သိမယ်။
- Agent ရေးတဲ့ test ကို ဘယ်လို စစ်ရမလဲ သိမယ်။

### 24.1 Test တစ်ခု = မေးခွန်း တစ်ခု

Test ကို "code မှန်ကြောင်း သက်သေ" လို့ မကြည့်ဘဲ **"ဒီ မေးခွန်းကို ဒီ အခြေအနေမှာ စစ်ပြီးပြီ"** လို့ ကြည့်ပါ။ မေးခွန်း မတူရင် test အမျိုးအစား မတူတယ်။

| Test အမျိုးအစား | မေးခွန်း | ဥပမာ |
| --- | --- | --- |
| Unit | ဒီ function က ဒီ input အတွက် မှန်လား | `calculate_tax(100, 0.07) == 7` |
| Integration | ငါ့ code နဲ့ database/queue/file တွဲရင် မှန်လား | Order သိမ်းပြီး ပြန်ဖတ်ရင် တူလား |
| Contract | ငါနဲ့ တခြား service ကြား သဘောတူထားတဲ့ ပုံစံ မပြောင်းသေးဘူးလား | Payment API response မှာ `amount` field ရှိသေးလား |
| End-to-end (e2e) | User တစ်ယောက်လို အစကနေ အဆုံးထိ အလုပ်ဖြစ်လား | Browser နဲ့ login → cart → checkout |
| Property-based | **ဘယ် input မဆို** ဒီ စည်းမျဉ်း မှန်လား | `decode(encode(x)) == x` ဘယ် `x` မဆို |
| Mutation | ငါ့ **test တွေကိုယ်တိုင်** bug ကို ဖမ်းနိုင်လား | Code ထဲ `>` ကို `>=` ပြောင်းရင် test fail မလား |

ပွဲဦး scene ရဲ့ ပြဿနာက **contract** မေးခွန်းကို ဘယ် test ကမှ မမေးခဲ့တာပါ။ Unit test ၁,၂၀၀ ရှိလည်း မေးခွန်း အမျိုးအစား တစ်ခုတည်းကိုပဲ ၁,၂၀၀ ခါ မေးထားတာ။

ဒါက Swiss cheese ရဲ့ အဓိက သင်ခန်းစာ — **အလွှာ အရေအတွက်ထက် အပေါက် နေရာ မတူတာ** ပိုအရေးကြီးတယ် (အခန်း ၂)။

### 24.2 Testing pyramid

Testing pyramid ကို Mike Cohn က *Succeeding with Agile* (2009) မှာ မိတ်ဆက်ခဲ့ပြီး Ham Vocke ရဲ့ "The Practical Test Pyramid" (martinfowler.com, 2018) က လက်တွေ့ ရှင်းထားတယ်။ အဓိက အယူအဆ —

```text
        /\        e2e — နည်းနည်း (နှေး၊ ဈေးကြီး၊ flaky)
       /  \
      /----\      integration — အလယ်အလတ်
     /      \
    /--------\    unit — အများကြီး (မြန်၊ ဈေးပေါ၊ တည်ငြိမ်)
```

Google Testing Blog (Wacker 2015) က 70/20/10 (unit/integration/e2e) ကို မကြာခဏ အကြံပြုတယ်လို့ ဆိုတယ်။ E2E test တွေကို နည်းနည်းပဲ ထားဖို့ အကြောင်းပြချက် —

- **Feedback နှေး** — build, deploy, run အကုန်ပြီးမှ သိရ။
- **Flaky** — network, timing, ပြင်ပ system ကြောင့် တစ်ခါ pass တစ်ခါ fail။
- **Fail ရင် ဘယ်မှာ မှားလဲ ရှာရခက်** — Root cause ရှာရတာ "နာကျင်ပြီး ကြာတယ်"။
- **Bug ကြီးနောက်မှာ bug သေး ပုန်း** — ရှေ့က fail က နောက်က စစ်ချက်တွေကို ပိတ်ထားတယ်။

ဒါပေမဲ့ pyramid ကို **စည်းကမ်း** အဖြစ် မယူပါနဲ့ — **အကြံပြုချက်** ပါ။ ဥပမာ —

- Business logic နည်းပြီး integration များတဲ့ app (CRUD + API ပေါင်း) မှာ unit test ထက် integration test က ပိုတန်ဖိုး ရှိနိုင်တယ်။
- Unit test တွေက mock အများကြီး သုံးရင် ပွဲဦး scene လို **mock က အမှန်တရားနဲ့ ကွာသွား** တတ်တယ်။

မေးရမယ့် မေးခွန်းက "ratio မှန်လား" မဟုတ်ဘူး — **"ငါ့ system ရဲ့ အန္တရာယ် အများဆုံး နေရာ ဘယ်မှာလဲ၊ အဲ့ဒီ မေးခွန်းကို ဘယ် test ကမေးလဲ"**။

### 24.3 Contract testing — service ကြား သဘောတူညီချက်

Service နှစ်ခု — consumer (သုံးသူ) နဲ့ provider (ပေးသူ)။ Consumer က provider ရဲ့ response ကို mock လုပ်ပြီး test တယ်။ Provider က ပုံစံ ပြောင်းလိုက်ရင် consumer ရဲ့ test တွေက **ဆက် pass နေမယ်** — mock က မပြောင်းလို့။

Contract testing (ဥပမာ Pact) က ဒီကြားကို ပိတ်တယ် —

1. Consumer က "ငါ ဒီ request ပို့ရင် ဒီ ပုံစံ response လိုချင်တယ်" ဆိုတဲ့ **contract** ဖိုင် ထုတ်တယ်။
2. Provider ရဲ့ CI က အဲ့ဒီ contract ကို ယူပြီး **တကယ့် provider code** နဲ့ စစ်တယ်။
3. Provider က contract ကို ချိုးရင် provider ဘက်မှာ fail — deploy မလုပ်ခင်။

One-man team မှာ service နှစ်ခု မရှိရင်တောင် ပြင်ပ API (payment, map, AI provider) ကို သုံးရင် ဒီပြဿနာ ရှိတယ်။ ရိုးရှင်းတဲ့ ဖြေရှင်းနည်း — တကယ့် API ကို ညတိုင်း တစ်ခါ ခေါ်ပြီး response ပုံစံ (schema) ကို စစ်တဲ့ test တစ်ခု။

### 24.4 Property-based testing — ကိုယ်မတွေးမိတဲ့ input

Unit test ရေးရင် input ကို ကိုယ်တိုင် ရွေးတယ် — ကိုယ်တွေးမိတဲ့ case တွေပဲ။ Bug တွေက ကိုယ်မတွေးမိတဲ့ case တွေမှာ ပုန်းတယ် — ဗလာ string, အနုတ်ဂဏန်း, emoji, အလွန်ကြီးတဲ့ ဂဏန်း, မြန်မာစာ Unicode။

Property-based testing (Haskell ရဲ့ QuickCheck — Claessen & Hughes 2000 — ကနေ စတင်ပြီး Python ရဲ့ Hypothesis, JavaScript ရဲ့ fast-check စသည်) က —

1. **Property** (ဘယ် input မဆို မှန်ရမယ့် စည်းမျဉ်း) ကို ရေးတယ်။
2. Tool က random input ရာချီ ထုတ်ပြီး စစ်တယ်။
3. Fail ရင် အသေးဆုံး ဥပမာ အထိ **ချုံ့ (shrink)** ပြတယ်။

```python
from hypothesis import given, strategies as st

@given(st.text())
def test_roundtrip(s):
    assert decode(encode(s)) == s

@given(st.lists(st.integers()))
def test_sort_keeps_length(xs):
    assert len(my_sort(xs)) == len(xs)
```

Property ကောင်းတွေ ရှာနည်း —

- **Round trip** — encode/decode, serialize/parse
- **မပြောင်းလဲတဲ့ အချက်** — sort ပြီးရင် အရေအတွက် တူ၊ refund ≤ မူလ ငွေ
- **နည်းလမ်း နှစ်ခု တူ** — ရိုးရှင်းပြီး နှေးတဲ့ version နဲ့ မြန်တဲ့ version ရလဒ် တူ

### 24.5 Mutation testing — test ကို test လုပ်ခြင်း

Coverage ၉၁% ဆိုတာ code ရဲ့ ၉၁% ကို test က **run** ခဲ့တယ်လို့ပဲ ဆိုလိုတယ်။ **စစ်** ခဲ့တယ်လို့ မဆိုလိုဘူး။ Assert မပါတဲ့ test က coverage ပေးတယ်၊ bug မဖမ်းဘူး။

Mutation testing က —

1. Code ထဲမှာ အမှားသေးသေး (mutant) ထည့်တယ် — `>` ကို `>=`, `+` ကို `-`, `return x` ကို `return None`။
2. Test တွေ run တယ်။
3. Test fail ရင် mutant ကို "**သတ်**" ပြီ — ကောင်းတယ်။ Test pass နေရင် mutant "**ရှင်**" နေတယ် — ဒီနေရာမှာ bug ရှိရင် test က မဖမ်းဘူး။

Google က mutation testing ကို code review ထဲမှာ ထည့်ပြထားတယ် (Petrović & Ivanković 2018)။ Engineer ၆,၀၀၀ ခန့် သုံးပြီး statement coverage မရှိတဲ့ စာကြောင်း၊ အရေးမကြီးတဲ့ ("arid") စာကြောင်းတွေကို ကျော်ပြီး mutant အရေအတွက် လျှော့ထားတယ် — လူ ကြည့်ရ လွယ်အောင်။ ဒါက အရေးကြီးတဲ့ ဒီဇိုင်း ဆုံးဖြတ်ချက်ပါ — mutant ထောင်ချီ ပြရင် ဘယ်သူမှ မကြည့်ဘူး (approval fatigue နဲ့ တူတူ — အခန်း ၂၃)။

### 24.6 Flaky test — အလွှာကို ဖျက်ဆီးတဲ့ အပေါက်

Flaky test ဆိုတာ code မပြောင်းဘဲ တစ်ခါ pass တစ်ခါ fail တဲ့ test။ Google (Micco 2016) ရဲ့ ကိန်းဂဏန်း —

- Test run အားလုံးရဲ့ **~၁.၅%** က flaky ရလဒ်။
- Test အားလုံးရဲ့ **~၁၆%** လောက်မှာ flakiness တစ်စုံတစ်ရာ ရှိ။
- Pass ကနေ fail ပြောင်းတာ တွေ့ရတဲ့ အကြိမ်တွေရဲ့ **~၈၄%** မှာ flaky test ပါဝင်။

ဒါ ဘာကြောင့် safety ပြဿနာလဲ ဆိုတော့ — **flaky test က လူကို fail ကို လျစ်လျူရှုဖို့ သင်ပေးတယ်**။ "အဲ့ test က ခဏခဏ fail တတ်တာ၊ re-run လိုက်" — ဒါ ပုံမှန် ဖြစ်လာရင် တကယ့် bug ကြောင့် fail တဲ့အခါလည်း re-run ပဲ လုပ်မယ်။ ဒါက အခန်း ၄၃ ရဲ့ normalization of deviance ပါ — test layer ရှိနေပေမဲ့ အပေါက် ကြီးလာတယ်။

ကိုင်တွယ်နည်း —

- Flaky test ကို **quarantine** (သီးခြား) ထားပြီး owner နဲ့ ပြင်ဖို့ ရက် သတ်မှတ်။ (ဖျက်ပစ်ရုံ မဟုတ်ဘူး — ဖျက်ရင် အဲ့ဒီ မေးခွန်းကို ဘယ်သူမှ မမေးတော့ဘူး။)
- Re-run ကို အလိုအလျောက် လုပ်ရင် **မှတ်တမ်း** ထား — ဘယ် test က ဘယ်နှခါ re-run လိုလဲ။
- Flaky ဖြစ်စေတဲ့ အကြောင်း — အချိန် (`sleep`, timeout), test ကြား state မျှဝေ, ပြင်ပ network, random seed — ကို ဖယ်။

### 24.7 Code agent နဲ့ test

Agent က test ရေးတာ မြန်တယ်။ ဒါပေမဲ့ —

1. **Code ကို ကြည့်ပြီး test ရေးရင် code ရဲ့ bug ကို test ထဲ ကူးတယ်** — Code က tax ကို မှားတွက်ရင် test ကလည်း မှားတဲ့ အဖြေကို "expected" အဖြစ် ထည့်မယ်။ Requirement ကနေ test ရေးခိုင်းပါ၊ code ကနေ မဟုတ်ဘဲ။
2. **Assert အားနည်း** — `assert result is not None`၊ `assert len(x) > 0`။ Coverage ရတယ်၊ ဘာမှ မစစ်ဘူး။ Mutation testing က ဒါကို ဖမ်းတယ်။
3. **Mock အလွန်အကျွံ** — Agent က test pass အောင် mock ထည့်တာ လွယ်တယ်။ ပွဲဦး scene ရဲ့ ပြဿနာ။
4. **Test ကို ပြင်ပြီး pass အောင်** — အခန်း ၁၉ ရဲ့ reward hacking။ Instruction မှာ "ရှိပြီးသား test ကို ပြင်ရင် အကြောင်းပြချက်နဲ့ သီးသန့် ပြော" ထည့်ပါ၊ hook နဲ့ test ဖိုင် ပြောင်းလဲမှုကို flag လုပ်ပါ။

Agent နဲ့ အလုပ်ဖြစ်တဲ့ ပုံစံ —

- "ဒီ requirement အတွက် **property** သုံးခု ရေးပြ" — လူက property ကို စစ်၊ agent က Hypothesis test ရေး။
- "ဒီ module ကို mutation testing run၊ ရှင်နေတဲ့ mutant တွေအတွက် test ထည့်" — Agent ရဲ့ မြန်နှုန်းကို test အားကောင်းအောင် သုံး။
- "ပြင်ခင် fail, ပြင်ပြီး pass" ကို သက်သေပြခိုင်း (အခန်း ၂၀)။

### 24.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Pyramid | Team အလိုက် ratio, e2e သီးခြား team | Unit + integration အဓိက, e2e အရေးကြီး flow ၃–၅ ခု | Integration အဓိက, e2e checkout/login လောက် |
| Contract | Pact/schema registry | ပြင်ပ API schema check | ညစဉ် ပြင်ပ API smoke test |
| Property-based | Parser, financial logic | Money, date logic | Money, date, Unicode |
| Mutation | Code review ထဲ (Google) | Critical module မှာ တစ်ခါတစ်ရံ | Agent ကို run ခိုင်းပြီး test ထည့် |
| Flaky | Quarantine system, dashboard | Quarantine label | Re-run မလုပ်ခင် အကြောင်းရင်း ရှာ |

## မှတ်ထားရန်

- Test = မေးခွန်း။ Test အရေအတွက်ထက် **မေးခွန်း အမျိုးအစား** ကွဲပြားဖို့ အရေးကြီးတယ်။
- Pyramid = အကြံပြုချက်။ ကိုယ့် system ရဲ့ အန္တရာယ် နေရာကို ဘယ် test က မေးလဲ စစ်။
- Mock က အမှန်နဲ့ ကွာနိုင်တယ် — contract test နဲ့ ပိတ်။
- Property-based — ကိုယ်မတွေးမိတဲ့ input။ Mutation — test ရဲ့ အားကို စစ်။ Coverage ≠ စစ်ခြင်း။
- Flaky test က fail ကို လျစ်လျူရှုဖို့ သင်ပေးတယ်။ Quarantine + ပြင်။
- Agent ကို requirement ကနေ test ရေးခိုင်း၊ code ကနေ မဟုတ်ဘူး။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် project ရဲ့ အန္တရာယ် အများဆုံး flow သုံးခု ရွေးပါ။ တစ်ခုချင်းကို §24.1 ဇယားရဲ့ ဘယ် test အမျိုးအစားက မေးလဲ။ ဘယ်မေးခွန်းကို ဘယ်သူမှ မမေးလဲ။
2. Money သို့မဟုတ် date တွက်တဲ့ function တစ်ခုအတွက် property-based test တစ်ခု ရေးပါ။
3. Mutation testing tool (Python — mutmut, JS — Stryker) ကို module တစ်ခုမှာ run ကြည့်ပါ။ Coverage ၉၀%+ ရှိပြီး ရှင်နေတဲ့ mutant ဘယ်နှခု ရှိလဲ။

## Sources

- Cohn, M. (2009). *Succeeding with Agile: Software Development Using Scrum*. Addison-Wesley.
- Vocke, H. (2018). [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html). martinfowler.com.
- Wacker, M. (2015). [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html). Google Testing Blog.
- Micco, J. (2016). [Flaky Tests at Google and How We Mitigate Them](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html). Google Testing Blog.
- Petrović, G. & Ivanković, M. (2018). [State of Mutation Testing at Google](https://research.google/pubs/state-of-mutation-testing-at-google/). *ICSE-SEIP 2018*.
- Claessen, K. & Hughes, J. (2000). QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs. *ICFP 2000*.
- [Pact documentation](https://docs.pact.io/) — consumer-driven contract testing.
- [Hypothesis documentation](https://hypothesis.readthedocs.io/).
