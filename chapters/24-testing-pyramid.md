# အခန်း ၂၄ — Testing pyramid နဲ့ test အမျိုးအစားများ

![Chapter 24 illustration](../assets/chapter-24-testing-pyramid.png)

> Test ၁,၂၀၀ ခု ရှိတယ်။ Coverage ၉၁%။ CI အစိမ်းရောင်။
>
> ဒါပေမဲ့ production မှာ user တွေ checkout မလုပ်နိုင်ဘူး။ Payment service က response ပုံစံကို ပြောင်းလိုက်လို့ပါ။ Test ၁,၂၀၀ ခုလုံးက payment service ကို mock လုပ်ထားတယ်။ Mock ထဲမှာ ပုံစံဟောင်းပဲ ရှိတယ်။
>
> Test တွေ မှားနေတာ မဟုတ်ဘူး။ Test တွေ မမေးတဲ့ မေးခွန်း တစ်ခု ရှိနေတာ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Test အကုန် pass နေပေမဲ့ production မှာ ပျက်ခဲ့တာ။ ဘယ် test ကမှ ဘာမေးခွန်းကို မမေးခဲ့လဲ၊ နောက်ပိုင်း ဘာ test ထည့်လိုက်လဲ။

## ဒီအခန်းပြီးရင်

- Test အမျိုးအစား တစ်ခုချင်းက ဘာမေးခွန်းကို ဖြေလဲ ခွဲသိမယ်။
- Testing pyramid ရဲ့ အကြောင်းပြချက်နဲ့ ကန့်သတ်ချက်ကို နားလည်မယ်။
- Contract, property-based, mutation testing တွေက ဘယ်အပေါက်ကို ပိတ်လဲ သိမယ်။
- Flaky test က safety အလွှာကို ဘယ်လို ဖျက်ဆီးလဲ သိမယ်။
- Agent ရေးတဲ့ test ကို ဘယ်လို စစ်ရမလဲ သိမယ်။

### 24.1 Test တစ်ခု၊ မေးခွန်း တစ်ခု

Test ကို "code မှန်ကြောင်း သက်သေ" လို့ မကြည့်ဘဲ "ဒီမေးခွန်းကို ဒီအခြေအနေမှာ စစ်ပြီးပြီ" လို့ ကြည့်ပါ။ မေးခွန်း မတူရင် test အမျိုးအစား မတူဘူး။

| Test အမျိုးအစား | မေးခွန်း | ဥပမာ |
| --- | --- | --- |
| Unit | ဒီ function က ဒီ input အတွက် မှန်လား | `calculate_tax(100, 0.07) == 7` |
| Integration | ငါ့ code ကို database, queue, file နဲ့ တွဲရင် မှန်လား | Order သိမ်းပြီး ပြန်ဖတ်ရင် တူလား |
| Contract | ငါနဲ့ တခြား service ကြား သဘောတူထားတဲ့ ပုံစံ မပြောင်းသေးဘူးလား | Payment API response မှာ `amount` field ရှိသေးလား |
| End-to-end (e2e) | User တစ်ယောက်လို အစကနေ အဆုံးထိ အလုပ်ဖြစ်လား | Browser နဲ့ login, cart, checkout |
| Property-based | ဘယ် input မဆို ဒီစည်းမျဉ်း မှန်လား | ဘယ် `x` မဆို `decode(encode(x)) == x` |
| Mutation | ငါ့ test တွေကိုယ်တိုင် bug ကို ဖမ်းနိုင်လား | Code ထဲ `>` ကို `>=` ပြောင်းရင် test fail မလား |

အစက ပြဿနာက contract မေးခွန်းကို ဘယ် test ကမှ မမေးခဲ့တာပါ။ Unit test ၁,၂၀၀ ရှိပေမဲ့ မေးခွန်းအမျိုးအစား တစ်ခုတည်းကို ၁,၂၀၀ ခါ မေးထားတာ။

ဒါက Swiss cheese ရဲ့ အဓိကသင်ခန်းစာပါ။ အလွှာ အရေအတွက်ထက် အပေါက်နေရာ မတူတာက ပိုအရေးကြီးတယ် (အခန်း ၂)။

### 24.2 Testing pyramid

Testing pyramid ကို Mike Cohn က *Succeeding with Agile* (2009) မှာ မိတ်ဆက်ခဲ့ပြီး Ham Vocke ရဲ့ "The Practical Test Pyramid" (martinfowler.com, 2018) က လက်တွေ့ ရှင်းပြထားတယ်။

```text
        /\        e2e: နည်းနည်း (နှေး၊ စျေးကြီး၊ flaky)
       /  \
      /----\      integration: အလယ်အလတ်
     /      \
    /--------\    unit: အများကြီး (မြန်၊ စျေးပေါ၊ တည်ငြိမ်)
```

Google Testing Blog (Wacker 2015) က unit, integration, e2e ကို 70/20/10 လို့ မကြာခဏ အကြံပြုတယ်လို့ ဆိုတယ်။ E2E test ကို နည်းနည်းပဲ ထားရတဲ့ အကြောင်းက feedback နှေးလို့ပါ။ Build, deploy, run အကုန်ပြီးမှ သိရတယ်။ Network, timing, ပြင်ပ system ကြောင့် တစ်ခါ pass တစ်ခါ fail တတ်တယ်။ Fail ရင် ဘယ်မှာ မှားလဲ ရှာရတာ နာကျင်ပြီး ကြာတယ်။ ရှေ့က fail က နောက်က စစ်ချက်တွေကို ပိတ်ထားလို့ bug ကြီးနောက်မှာ bug သေးတွေ ပုန်းနေတတ်တယ်။

ဒါပေမဲ့ pyramid ကို စည်းကမ်းလို မယူပါနဲ့၊ အကြံပြုချက်ပါ။ Business logic နည်းပြီး integration များတဲ့ app (CRUD နဲ့ API ပေါင်းထားတာ) မှာ unit test ထက် integration test က ပိုတန်ဖိုးရှိနိုင်တယ်။ Unit test တွေက mock အများကြီး သုံးရင် အစက ဇာတ်လမ်းလို mock က အမှန်တရားနဲ့ ကွာသွားတတ်တယ်။

မေးရမယ့်မေးခွန်းက "ratio မှန်လား" မဟုတ်ဘူး။ "ငါ့ system ရဲ့ အန္တရာယ်အများဆုံး နေရာ ဘယ်မှာလဲ၊ အဲဒီမေးခွန်းကို ဘယ် test က မေးလဲ" ပါ။

### 24.3 Contract testing: service ကြား သဘောတူညီချက်

Service နှစ်ခု ရှိတယ်ဆိုပါစို့။ Consumer (သုံးသူ) နဲ့ provider (ပေးသူ)။ Consumer က provider ရဲ့ response ကို mock လုပ်ပြီး test လုပ်တယ်။ Provider က ပုံစံပြောင်းလိုက်ရင် consumer ရဲ့ test တွေ ဆက် pass နေမယ်၊ mock က မပြောင်းလို့ပါ။

Contract testing (ဥပမာ Pact) က ဒီကြားကို ပိတ်တယ်။ Consumer က "ငါ ဒီ request ပို့ရင် ဒီပုံစံ response လိုချင်တယ်" ဆိုတဲ့ contract ဖိုင် ထုတ်တယ်။ Provider ရဲ့ CI က အဲဒီ contract ကို ယူပြီး တကယ့် provider code နဲ့ စစ်တယ်။ Provider က contract ကို ချိုးရင် deploy မလုပ်ခင် provider ဘက်မှာ fail ဖြစ်တယ်။

One-man team မှာ service နှစ်ခု မရှိရင်တောင် payment, map, AI provider လို ပြင်ပ API ကို သုံးရင် ဒီပြဿနာ ရှိတယ်။ ရိုးရှင်းတဲ့ ဖြေရှင်းနည်းက တကယ့် API ကို ညတိုင်း တစ်ခါခေါ်ပြီး response ပုံစံ (schema) ကို စစ်တဲ့ test တစ်ခု ထားတာပါ။

### 24.4 Property-based testing: ကိုယ်မတွေးမိတဲ့ input

Unit test ရေးတဲ့အခါ input ကို ကိုယ်တိုင်ရွေးတယ်၊ ကိုယ်တွေးမိတဲ့ case တွေပဲ။ Bug တွေကတော့ ကိုယ်မတွေးမိတဲ့ case တွေမှာ ပုန်းနေတတ်တယ်။ ဗလာ string, အနုတ်ဂဏန်း, emoji, အလွန်ကြီးတဲ့ ဂဏန်း, မြန်မာစာ Unicode။

Property-based testing ဟာ Haskell ရဲ့ QuickCheck (Claessen & Hughes 2000) ကနေ စခဲ့ပြီး အခု Python မှာ Hypothesis, JavaScript မှာ fast-check စသဖြင့် ရှိတယ်။ ဘယ် input မဆို မှန်ရမယ့် စည်းမျဉ်း (property) ကို ရေးလိုက်ရင် tool က random input ရာချီ ထုတ်ပြီး စစ်ပေးတယ်။ Fail ရင် အသေးဆုံး ဥပမာအထိ ချုံ့ (shrink) ပြီး ပြပေးတယ်။

```python
from hypothesis import given, strategies as st

@given(st.text())
def test_roundtrip(s):
    assert decode(encode(s)) == s

@given(st.lists(st.integers()))
def test_sort_keeps_length(xs):
    assert len(my_sort(xs)) == len(xs)
```

Property ကောင်းတွေ ရှာချင်ရင် round trip (encode နဲ့ decode၊ serialize နဲ့ parse)၊ မပြောင်းလဲတဲ့အချက် (sort ပြီးရင် အရေအတွက်တူ၊ refund က မူလငွေထက် မကျော်)၊ နည်းလမ်းနှစ်ခု ရလဒ်တူတာ (ရိုးရှင်းပြီး နှေးတဲ့ version နဲ့ မြန်တဲ့ version) ကို ကြည့်ပါ။

### 24.5 Mutation testing: test ကို test လုပ်တာ

Coverage ၉၁% ဆိုတာ code ရဲ့ ၉၁% ကို test က run ခဲ့တယ်လို့ပဲ ဆိုလိုတယ်။ စစ်ခဲ့တယ်လို့ မဆိုလိုဘူး။ Assert မပါတဲ့ test က coverage ပေးတယ်၊ bug မဖမ်းဘူး။

Mutation testing က code ထဲမှာ အမှားသေးသေး (mutant) ထည့်တယ်။ `>` ကို `>=`၊ `+` ကို `-`၊ `return x` ကို `return None` ပြောင်းတာမျိုး။ ပြီးရင် test တွေ run တယ်။ Test fail ရင် mutant ကို "သတ်" လိုက်ပြီ၊ ကောင်းတယ်။ Test pass နေရင် mutant "ရှင်" နေတယ်။ ဆိုလိုတာက ဒီနေရာမှာ bug ရှိရင် test က မဖမ်းဘူး။

Google က mutation testing ကို code review ထဲမှာ ထည့်ပြထားတယ် (Petrović & Ivanković 2018)။ Engineer ၆,၀၀၀ လောက် သုံးတယ်။ Statement coverage မရှိတဲ့ စာကြောင်းနဲ့ အရေးမကြီးတဲ့ ("arid") စာကြောင်းတွေကို ကျော်ပြီး mutant အရေအတွက်ကို လျှော့ထားတယ်၊ လူကြည့်ရလွယ်အောင်ပါ။ ဒါ အရေးကြီးတဲ့ ဒီဇိုင်းဆုံးဖြတ်ချက်ပါ။ Mutant ထောင်ချီ ပြရင် ဘယ်သူမှ မကြည့်ဘူး (approval fatigue နဲ့ တူတူပဲ၊ အခန်း ၂၃)။

### 24.6 Flaky test: အလွှာကို ဖျက်ဆီးတဲ့ အပေါက်

Flaky test ဆိုတာ code မပြောင်းဘဲ တစ်ခါ pass တစ်ခါ fail တဲ့ test ပါ။ Google (Micco 2016) ရဲ့ ကိန်းဂဏန်းအရ test run အားလုံးရဲ့ ၁.၅% လောက်က flaky ရလဒ်ပါ။ Test အားလုံးရဲ့ ၁၆% လောက်မှာ flakiness တစ်စုံတစ်ရာ ရှိတယ်။ Pass ကနေ fail ပြောင်းတာ တွေ့ရတဲ့ အကြိမ်တွေရဲ့ ၈၄% လောက်မှာ flaky test ပါဝင်တယ်။

ဒါ ဘာကြောင့် safety ပြဿနာလဲ ဆိုတော့ flaky test က လူတွေကို fail ကို လျစ်လျူရှုဖို့ သင်ပေးလို့ပါ။ "အဲဒီ test က ခဏခဏ fail တတ်တာ၊ re-run လိုက်" ဆိုတာ ပုံမှန်ဖြစ်လာရင် တကယ့် bug ကြောင့် fail တဲ့အခါမှာလည်း re-run ပဲ လုပ်မယ်။ ဒါက အခန်း ၄၃ က normalization of deviance ပါ။ Test အလွှာ ရှိနေပေမဲ့ အပေါက်က ကြီးလာတယ်။

ကိုင်တွယ်ဖို့ flaky test ကို quarantine (သီးခြား) ထားပြီး owner နဲ့ ပြင်ရမယ့်ရက် သတ်မှတ်ပါ။ ဖျက်ပစ်ရုံနဲ့ မပြီးဘူး၊ ဖျက်လိုက်ရင် အဲဒီမေးခွန်းကို ဘယ်သူမှ မမေးတော့ဘူး။ Re-run ကို အလိုအလျောက် လုပ်ထားရင် ဘယ် test က ဘယ်နှခါ re-run လိုလဲ မှတ်တမ်းထားပါ။ `sleep` နဲ့ timeout လို အချိန်ပေါ်မှီတာ၊ test ကြား state မျှဝေတာ၊ ပြင်ပ network၊ random seed လို flaky ဖြစ်စေတဲ့ အကြောင်းတွေကို ဖယ်ပါ။

### 24.7 Code agent နဲ့ test

Agent က test ရေးတာ မြန်တယ်။ ဒါပေမဲ့ သတိထားစရာ လေးခု ရှိတယ်။

1. Code ကို ကြည့်ပြီး test ရေးရင် code ရဲ့ bug ကို test ထဲ ကူးတယ်။ Code က tax ကို မှားတွက်ရင် test ကလည်း မှားတဲ့အဖြေကို "expected" အဖြစ် ထည့်မယ်။ Code ကနေ မဟုတ်ဘဲ requirement ကနေ test ရေးခိုင်းပါ။
2. Assert အားနည်းတယ်။ `assert result is not None`၊ `assert len(x) > 0` လိုမျိုး။ Coverage ရတယ်၊ ဘာမှ မစစ်ဘူး။ Mutation testing က ဒါကို ဖမ်းတယ်။
3. Mock အလွန်အကျွံ သုံးတယ်။ Test pass အောင် mock ထည့်တာ လွယ်တယ်။ အစက ဇာတ်လမ်းရဲ့ ပြဿနာပါ။
4. Test ကို ပြင်ပြီး pass အောင် လုပ်တယ် (အခန်း ၁၉ reward hacking)။ Instruction ထဲမှာ "ရှိပြီးသား test ကို ပြင်ရင် အကြောင်းပြချက်နဲ့ သီးသန့်ပြောပါ" လို့ ထည့်ပြီး test ဖိုင် ပြောင်းလဲမှုကို hook နဲ့ flag လုပ်ပါ။

Agent နဲ့ အလုပ်ဖြစ်တဲ့ ပုံစံတွေလည်း ရှိတယ်။ "ဒီ requirement အတွက် property သုံးခု ရေးပြပါ" လို့ ခိုင်းပြီး လူက property ကို စစ်၊ agent က Hypothesis test ရေး။ "ဒီ module ကို mutation testing run ပြီး ရှင်နေတဲ့ mutant တွေအတွက် test ထည့်ပါ" လို့ ခိုင်းပြီး agent ရဲ့ မြန်နှုန်းကို test အားကောင်းအောင် သုံး။ "ပြင်ခင် fail၊ ပြင်ပြီး pass" ကို သက်သေပြခိုင်း (အခန်း ၂၀)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ရေးတဲ့ test တွေ coverage မြင့်ပေမဲ့ assert အားနည်းနေတာ၊ ဒါမှမဟုတ် mock လွန်နေတာ တွေ့ခဲ့ရင်။ ဘယ်လို သိလိုက်လဲ။

### 24.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Pyramid | Team အလိုက် ratio၊ e2e အတွက် သီးခြား team | Unit နဲ့ integration အဓိက၊ အရေးကြီးတဲ့ flow သုံးခုကနေ ငါးခုကို e2e | Integration အဓိက၊ checkout, login လောက်ကို e2e |
| Contract | Pact ဒါမှမဟုတ် schema registry | ပြင်ပ API schema check | ညစဉ် ပြင်ပ API smoke test |
| Property-based | Parser၊ financial logic | Money၊ date logic | Money၊ date၊ Unicode |
| Mutation | Code review ထဲမှာ (Google) | Critical module မှာ တစ်ခါတလေ | Agent ကို run ခိုင်းပြီး test ထည့်ခိုင်း |
| Flaky | Quarantine system၊ dashboard | Quarantine label | Re-run မလုပ်ခင် အကြောင်းရင်း ရှာ |

## မှတ်ထားရန်

- Test ဆိုတာ မေးခွန်းတစ်ခုပါ။ Test အရေအတွက်ထက် မေးခွန်းအမျိုးအစား ကွဲပြားဖို့ အရေးကြီးတယ်။
- Pyramid က အကြံပြုချက်ပါ။ ကိုယ့် system ရဲ့ အန္တရာယ်နေရာကို ဘယ် test က မေးလဲ စစ်ပါ။
- Mock က အမှန်နဲ့ ကွာနိုင်တယ်။ Contract test နဲ့ ပိတ်ပါ။
- Property-based က ကိုယ်မတွေးမိတဲ့ input ကို စစ်တယ်။ Mutation က test ရဲ့ အားကို စစ်တယ်။ Coverage ဆိုတာ စစ်တာ မဟုတ်ဘူး။
- Flaky test က fail ကို လျစ်လျူရှုဖို့ သင်ပေးတယ်။ Quarantine လုပ်ပြီး ပြင်ပါ။
- Agent ကို code ကနေ မဟုတ်ဘဲ requirement ကနေ test ရေးခိုင်းပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် project ရဲ့ အန္တရာယ်အများဆုံး flow သုံးခု ရွေးပါ။ တစ်ခုချင်းကို 24.1 ဇယားထဲက ဘယ် test အမျိုးအစားက မေးလဲ။ ဘယ်မေးခွန်းကို ဘယ်သူမှ မမေးလဲ။
2. Money ဒါမှမဟုတ် date တွက်တဲ့ function တစ်ခုအတွက် property-based test တစ်ခု ရေးပါ။
3. Mutation testing tool (Python မှာ mutmut၊ JS မှာ Stryker) ကို module တစ်ခုမှာ run ကြည့်ပါ။ Coverage ၉၀% ကျော်ရှိပြီး ရှင်နေတဲ့ mutant ဘယ်နှခု ရှိလဲ။
## Sources

- Cohn, M. (2009). *Succeeding with Agile: Software Development Using Scrum*. Addison-Wesley.
- Vocke, H. (2018). [The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html). martinfowler.com.
- Wacker, M. (2015). [Just Say No to More End-to-End Tests](https://testing.googleblog.com/2015/04/just-say-no-to-more-end-to-end-tests.html). Google Testing Blog.
- Micco, J. (2016). [Flaky Tests at Google and How We Mitigate Them](https://testing.googleblog.com/2016/05/flaky-tests-at-google-and-how-we.html). Google Testing Blog.
- Petrović, G. & Ivanković, M. (2018). [State of Mutation Testing at Google](https://research.google/pubs/state-of-mutation-testing-at-google/). *ICSE-SEIP 2018*.
- Claessen, K. & Hughes, J. (2000). QuickCheck: A Lightweight Tool for Random Testing of Haskell Programs. *ICFP 2000*.
- [Pact documentation](https://docs.pact.io/) — consumer-driven contract testing.
- [Hypothesis documentation](https://hypothesis.readthedocs.io/).
