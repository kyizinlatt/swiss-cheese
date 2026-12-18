# အခန်း ၂၄ — Testing pyramid နဲ့ test အမျိုးအစားများ

![Chapter 24 illustration](../assets/chapter-24-testing-pyramid.png)

> ဥပမာဆိုပါစို့။ Test ၁,၂၀၀ ခု ရှိတယ်။ Line coverage ၉၁%။ CI အစိမ်းရောင်။
>
> ဒါပေမဲ့ production မှာ user တွေ checkout မလုပ်နိုင်ဘူး။ Payment service က response ပုံစံကို ပြောင်းလိုက်လို့ပါ။ Payment ကို ထိတဲ့ test တွေအားလုံးက payment service ကို mock လုပ်ထားပြီး mock ထဲမှာ ပုံစံဟောင်းပဲ ရှိတယ်။ Payment service အစစ်က ဘာပြန်ပို့နေလဲ စစ်တဲ့ test မရှိဘူး။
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

Test ကို "code မှန်ကြောင်း သက်သေ" လို့ မကြည့်ဘဲ "ဒီမေးခွန်းကို ဒီအခြေအနေမှာ စစ်ပြီးပြီ" လို့ ကြည့်ပါ။ အောက်က ဇယားမှာ ပထမ လေးခုက test ရဲ့ scope (ဘယ်လောက် ကျယ်ကျယ် စစ်လဲ) ပါ၊ pyramid က ဒီ scope အလိုက် စီတာပါ။ နောက်ဆုံး နှစ်ခုက နည်းလမ်းပါ။ Property-based test က unit test လည်း ဖြစ်နိုင်တယ်၊ mutation testing က ရှိပြီးသား test တွေကို စစ်တာပါ။

| Test အမျိုးအစား | မေးခွန်း | ဥပမာ |
| --- | --- | --- |
| Unit | ဒီ function က ဒီ input အတွက် မှန်လား | `calculate_tax(100, 0.07) == 7` |
| Integration | ငါ့ code ကို database, queue, file နဲ့ တွဲရင် မှန်လား | Order သိမ်းပြီး ပြန်ဖတ်ရင် တူလား |
| Contract | ငါနဲ့ တခြား service ကြား သဘောတူထားတဲ့ ပုံစံ မပြောင်းသေးဘူးလား | Payment API response မှာ `amount` က ဂဏန်း (number) ဖြစ်ပြီး ကျပ်နဲ့ ဖြစ်နေသေးလား (field ရှိရုံ မဟုတ်) |
| End-to-end (e2e) | User တစ်ယောက်လို အစကနေ အဆုံးထိ အလုပ်ဖြစ်လား | Browser နဲ့ login, cart, checkout |
| Property-based | ဘယ် input မဆို ဒီစည်းမျဉ်း မှန်လား | ဘယ် `x` မဆို `decode(encode(x)) == x` |
| Mutation | ငါ့ test တွေကိုယ်တိုင် bug ကို ဖမ်းနိုင်လား | Code ထဲ `>` ကို `>=` ပြောင်းရင် test fail မလား |

အစက ပြဿနာက contract မေးခွန်းကို ဘယ် test ကမှ မမေးခဲ့တာပါ။ Test ၁,၂၀၀ က မတူတဲ့ အချက်တွေ စစ်နေနိုင်ပေမဲ့ payment ကို ထိတဲ့ test တိုင်းက mock တစ်ခုတည်းကို မှီထားလို့ payment ဘက်က ပြောင်းလဲမှုကို အကုန်လုံး လွတ်သွားတယ်။

ဒါက Swiss cheese ရဲ့ အဓိကသင်ခန်းစာပါ။ အလွှာ အရေအတွက်ထက် အပေါက်နေရာ မတူတာက ပိုအရေးကြီးတယ် (အခန်း ၂.၆)။ Unit test ရော e2e test ရော payment အဖြေဟောင်း mock ကိုပဲ သုံးထားရင် နာမည်ကွာပေမဲ့ အပေါက်က တစ်နေရာတည်းမှာပဲ ရှိနေတယ်။

### 24.2 Testing pyramid

Mike Cohn က 2009 မှာ ထုတ်ဝေခဲ့တဲ့ *Succeeding with Agile* ထဲမှာ testing pyramid ကို ပုံနဲ့ ရှင်းပြထားတယ် (သူ့မူလ အလွှာနာမည်တွေက unit, service, UI)။ Ham Vocke ရဲ့ "The Practical Test Pyramid" (martinfowler.com, 2018) က လက်တွေ့ ရှင်းပြထားပြီး နာမည်ကွဲတာကိုလည်း ဆွေးနွေးထားတယ်။ အောက်က ပုံက ဒီအခန်းမှာ သုံးတဲ့ unit/integration/e2e ပုံစံပါ (Wacker 2015 လို အုပ်စုခွဲပုံ)။

```text
        /\        e2e: နည်းနည်း (နှေး၊ စျေးကြီး၊ flaky)
       /  \
      /----\      integration: အလယ်အလတ်
     /      \
    /--------\    unit: အများကြီး (မြန်၊ စျေးပေါ၊ တည်ငြိမ်)
```

Google Testing Blog (Wacker 2015) က စစချင်း ခန့်မှန်းဖို့ unit ၇၀%၊ integration ၂၀%၊ e2e ၁၀% နဲ့ စကြည့်လို့ရတယ်၊ ကိုယ့်အဖွဲ့အတွက် အချိုးက ပြောင်းနိုင်တယ်လို့ ဆိုတယ်။ E2E test က user ရဲ့ လမ်းကြောင်း အပြည့်ကို စစ်ပေးပြီး customer ထိခိုက်မယ့် bug တွေကို ဖမ်းနိုင်တယ်။ ဒါပေမဲ့ များများ ထားရင် ကုန်ကျစရိတ် ရှိတတ်တယ်။ Feedback နှေးတတ်တယ် (Wacker ရဲ့ ဥပမာ pipeline မှာ build, deploy, run အကုန်ပြီးမှ သိရတယ်)။ Network, timing, ပြင်ပ system ကြောင့် တစ်ခါ pass တစ်ခါ fail တတ်တယ်။ Fail ရင် ဘယ်မှာ မှားလဲ ရှာရတာ ကြာတတ်တယ်။ ရှေ့က fail က နောက်က စစ်ချက်တွေကို ပိတ်ထားလို့ bug ကြီးနောက်မှာ bug သေးတွေ ပုန်းနေတတ်တယ်။

ဒါပေမဲ့ pyramid ကို စည်းကမ်းလို မယူပါနဲ့၊ အကြံပြုချက်ပါ။ Business logic နည်းပြီး integration များတဲ့ app (CRUD နဲ့ API ပေါင်းထားတာ) မှာ unit test ထက် integration test က ပိုတန်ဖိုးရှိနိုင်တယ်။ Unit test တွေက mock အများကြီး သုံးရင် အစက ဇာတ်လမ်းလို mock က အမှန်တရားနဲ့ ကွာသွားတတ်တယ်။

မေးရမယ့်မေးခွန်းက "ratio မှန်လား" မဟုတ်ဘူး။ "ငါ့ system ရဲ့ အန္တရာယ်အများဆုံး နေရာ ဘယ်မှာလဲ၊ အဲဒီမေးခွန်းကို ဘယ် test က မေးလဲ" ပါ။

### 24.3 Contract testing: service ကြား သဘောတူညီချက်

Service နှစ်ခု ရှိတယ်ဆိုပါစို့။ Consumer (သုံးသူ) နဲ့ provider (ပေးသူ)။ Consumer က provider ရဲ့ response ကို mock လုပ်ပြီး test လုပ်တယ်။ Provider က ပုံစံပြောင်းလိုက်ရင် consumer ရဲ့ test တွေ ဆက် pass နေမယ်၊ mock က မပြောင်းလို့ပါ။

Contract testing (ဥပမာ Pact) က ဒီကြားကို ပိတ်တယ်။ Consumer ရဲ့ test တွေ run တဲ့အခါ "ငါ ဒီ request ပို့ရင် အနည်းဆုံး ဒီပုံစံ response လိုတယ်" ဆိုတာကို contract ဖိုင်အဖြစ် မှတ်ထားတယ်။ Provider ဘက်က အဲဒီ request တွေကို တကယ့် provider code ဆီ ပြန်ပို့ပြီး ရတဲ့ response က consumer မျှော်တဲ့ အနည်းဆုံးပုံစံနဲ့ ကိုက်လား စစ်တယ်။ ဥပမာ consumer က `{"amount": 7000}` (ဂဏန်း) ကို မျှော်ပြီး provider က `{"amount": "7000"}` (စာသား) ပြောင်းပို့ရင် consumer ရဲ့ mock ဟောင်းက ဂဏန်းပဲ ဆက်ပြန်နေပေမဲ့ provider ဘက် စစ်ချက်က ဖမ်းမယ်။ Contract ထဲ မှတ်ထားတဲ့ interaction နဲ့ မျှော်လင့်ချက်တွေကိုပဲ စစ်တာ သတိထားပါ။ ကိုယ့် release workflow ထဲမှာ ဒီရလဒ်ကို gate အဖြစ် စစ်ထားရင် မကိုက်တာကို deploy မတင်ခင် သိနိုင်တယ်။

One-man team မှာ service နှစ်ခု မရှိရင်တောင် payment, map, AI provider လို ပြင်ပ API ကို သုံးရင် ဒီပြဿနာ ရှိတယ်။ ပြင်ပ provider က ကိုယ့် contract ကို စစ်ပေးမှာ မဟုတ်လို့ စာရေးသူ အကြံပြုချင်တာက ပုံမှန် အချိန်ကျ (ဥပမာ တစ်ရက်တစ်ခါ) API ကို ခေါ်ပြီး ကိုယ်မှီတဲ့ field ရဲ့ ပုံစံ (`amount` က ဂဏန်းလား) ကို စစ်တဲ့ smoke test ပါ။ Payment ဆိုရင် provider ရဲ့ sandbox ဒါမှမဟုတ် ငွေမဖြတ်တဲ့ read-only API ကိုပဲ ခေါ်ပါ။ ဒါက စောစော သတိပေးချက် တစ်ခုပဲ၊ run တဲ့ ကြားကာလမှာ ပြောင်းတာ၊ မစမ်းတဲ့ scenario၊ ပုံစံတူပေမဲ့ အဓိပ္ပာယ် ပြောင်းတာတွေကို လွတ်နိုင်တယ်။

### 24.4 Property-based testing: ကိုယ်မတွေးမိတဲ့ input

Unit test ရေးတဲ့အခါ input ကို ကိုယ်တိုင်ရွေးတယ်၊ ကိုယ်တွေးမိတဲ့ case တွေပဲ။ Bug တွေကတော့ ကိုယ်မတွေးမိတဲ့ case တွေမှာ ပုန်းနေတတ်တယ်။ ဗလာ string, အနုတ်ဂဏန်း, emoji, အလွန်ကြီးတဲ့ ဂဏန်း, မြန်မာစာ Unicode။

Haskell အတွက် QuickCheck ကို Claessen နဲ့ Hughes က 2000 မှာ စာတမ်းနဲ့ မိတ်ဆက်ခဲ့တယ်။ အခု Python မှာ Hypothesis, JavaScript မှာ fast-check စသဖြင့် ဒီလို စမ်းလို့ရတယ်။ ဘယ် input မဆို မှန်ရမယ့် စည်းမျဉ်း (property) ကို ရေးလိုက်ရင် tool က သတ်မှတ်ထားတဲ့ input အမျိုးအစားထဲက နမူနာတွေ ထုတ်ပြီး စစ်ပေးတယ် (Hypothesis ရဲ့ default က ၁၀၀ ခု၊ setting နဲ့ ညှိလို့ရ)။ ကျသွားရင် မှားနေဆဲဖြစ်တဲ့ ပိုရိုးတဲ့ နမူနာကို ရှာပြီး (shrink) ပြတတ်တယ်။

```python
from hypothesis import given, strategies as st

@given(st.text())
def test_roundtrip(s):
    assert decode(encode(s)) == s

@given(st.lists(st.integers()))
def test_sort_orders_and_keeps_values(xs):
    result = my_sort(xs)
    assert all(a <= b for a, b in zip(result, result[1:]))  # ငယ်စဉ်ကြီးလိုက်
    assert sorted(result) == sorted(xs)  # တန်ဖိုးတွေ (ထပ်နေတာပါ) မပျောက်၊ မတိုး
```

အရေအတွက်တူတာ တစ်ခုတည်း စစ်ရင် `[3, 1, 1]` ကို မစီဘဲ ပြန်ပေးလည်း pass သွားမယ်။ ဒါကြောင့် property တစ်ခုထက် ပိုလိုတတ်တယ်။

Property ကောင်းတွေ ရှာချင်ရင် round trip (encode နဲ့ decode၊ serialize နဲ့ parse)၊ မပြောင်းလဲတဲ့အချက် (sort ပြီးရင် တန်ဖိုးတွေ အတူတူ၊ တစ်စိတ်တစ်ပိုင်း refund ခွင့်ပြုတဲ့ ဆိုင်ဆိုရင် refund အားလုံးပေါင်းက customer တကယ်ပေးခဲ့တဲ့ ငွေထက် မကျော်)၊ နည်းလမ်းနှစ်ခု ရလဒ်တူတာ (ရိုးရှင်းပြီး နှေးတဲ့ version နဲ့ မြန်တဲ့ version) ကို ကြည့်ပါ။

### 24.5 Mutation testing: test ကို test လုပ်တာ

Line coverage ၉၁% ဆိုတာ run လို့ရတဲ့ စာကြောင်းတွေရဲ့ ၉၁% ကို test က ရောက်ခဲ့တယ်လို့ပဲ ဆိုလိုတယ် (branch coverage ကတော့ စာကြောင်းကြား လမ်းကြောင်း ဘယ်ဟာတွေ သွားခဲ့လဲပါ ကြည့်တယ်)။ ရလဒ်ကို စစ်ခဲ့တယ်လို့ မဆိုလိုဘူး။ ရလဒ်ကို assert မလုပ်ထားတဲ့ test က coverage ပေးတယ်၊ မှားတဲ့ ငွေပမာဏ ပြန်လာတာကို လွတ်သွားနိုင်တယ်။ Code က exception နဲ့ ရပ်သွားတာမျိုးကိုတော့ အဲဒီ test က ဖမ်းမိနိုင်သေးတယ်။

Mutation testing က code ထဲမှာ အမှားသေးသေး (mutant) ထည့်တယ်။ `>` ကို `>=`၊ `+` ကို `-`၊ `return x` ကို `return None` ပြောင်းတာမျိုး။ ပြီးရင် test တွေ run တယ်။ Test fail ရင် mutant ကို "သတ်" လိုက်ပြီ၊ ကောင်းတယ်။ Test pass နေရင် mutant "ရှင်" နေတယ်။ ဆိုလိုတာက test တွေက အဲဒီ ပြောင်းလဲမှုကို မဖမ်းမိဘူး။ ဒါပေမဲ့ mutant တချို့က အပြုအမူ လုံးဝ မပြောင်းဘူး (equivalent mutant)၊ test ဘယ်လိုရေးရေး ဖမ်းလို့ မရဘူး။ ဒါကြောင့် ရှင်နေတဲ့ mutant ကို တွေ့ရင် "ဒီ ပြောင်းလဲမှုက user မြင်ရမယ့် အပြုအမူကို တကယ် ပြောင်းစေလား" အရင်ကြည့်ပါ။ ပြောင်းစေပြီး test အောင်နေသေးရင် အဲဒီအပြုအမူကို စစ်တဲ့ test လိုနိုင်တယ်။

Google က mutation testing ကို code review ထဲမှာ ထည့်ပြထားတယ် (Petrović & Ivanković 2018)။ 2018 စာတမ်းအရ အဲဒီအချိန်မှာ engineer ၆,၀၀၀ လောက် သုံးတယ်။ Statement coverage မရှိတဲ့ စာကြောင်းနဲ့ mutant ပြရင် review အတွက် အသုံးဝင်တာ ထွက်မလာနိုင်ဘူးလို့ heuristic နဲ့ ခန့်မှန်းတဲ့ ("arid") စာကြောင်းတွေကို ကျော်ပြီး mutant အရေအတွက်ကို လျှော့ထားတယ်၊ လူကြည့်ရလွယ်အောင်ပါ။ ဒါ အရေးကြီးတဲ့ ဒီဇိုင်းဆုံးဖြတ်ချက်ပါ။ Mutant ထောင်ချီ ပြရင် ဘယ်သူမှ မကြည့်ဘူး (approval fatigue နဲ့ တူတူပဲ၊ အခန်း ၂၃)။

### 24.6 Flaky test: အလွှာကို ဖျက်ဆီးတဲ့ အပေါက်

Flaky test ဆိုတာ code မပြောင်းဘဲ တစ်ခါ pass တစ်ခါ fail တဲ့ test ပါ။ Google (Micco 2016) ရဲ့ အဲဒီအချိန်က ကိန်းဂဏန်းအရ test run အားလုံးရဲ့ ၁.၅% လောက်က flaky ရလဒ်ပါ။ Test အားလုံးရဲ့ ၁၆% နီးပါးမှာ flakiness တစ်စုံတစ်ရာ ရှိတယ်။ Code သွင်းပြီးနောက် (post-submit) pass ကနေ fail ပြောင်းတာ တွေ့ရတဲ့ အကြိမ်တွေရဲ့ ၈၄% လောက်မှာ flaky test ပါဝင်တယ်။ ဒါက fail တိုင်း အချည်းနှီး alarm ဖြစ်ကြောင်း သက်သေပြထားတာ မဟုတ်ဘူး။

ဒါ ဘာကြောင့် safety ပြဿနာလဲ ဆိုတော့ flaky test က လူတွေကို fail ကို လျစ်လျူရှုဖို့ သင်ပေးလို့ပါ။ "အဲဒီ test က ခဏခဏ fail တတ်တာ၊ re-run လိုက်" ဆိုပြီး re-run မှာ အစိမ်းဖြစ်တာကို လက်ခံ၊ အရင် အနီကို ဆက်မစုံစမ်းတော့တာ ပုံမှန်ဖြစ်လာရင် တကယ့် bug ကြောင့် fail တဲ့အခါမှာလည်း အဲဒီလိုပဲ ကျော်သွားမယ်။ ဒါက အခန်း ၄၃ က normalization of deviance ပါ။ Re-run လုပ်တာကိုယ်တိုင် မဟုတ်ဘဲ fail ကို မစုံစမ်းဘဲ လက်ခံလိုက်တာက ပြဿနာပါ။ Test အလွှာ ရှိနေပေမဲ့ အပေါက်က ကြီးလာတယ်။

ကိုင်တွယ်ဖို့ flaky test ကို quarantine (gate အပြင် သီးခြား) ထားပြီး owner နဲ့ ပြင်ရမယ့်ရက် သတ်မှတ်ပါ။ Quarantine ထဲမှာ ဆက် run နေလား၊ fail ရင် ဘယ်ကို သွားလဲ၊ ဘာဖြစ်မှ gate ထဲ ပြန်ဝင်မလဲ၊ ထုတ်ထားတုန်း အဲဒီ risk ကို ဘာက ကာထားလဲ ရှင်းထားပါ။ Micco ကိုယ်တိုင် သတိပေးထားသလို retry က တကယ့် fail ကို နောက်ကျစေ ဒါမှမဟုတ် ဖုံးနိုင်တယ်၊ quarantine က တကယ့် race condition ကို ဖုံးနိုင်တယ်။ ဖျက်ပစ်ရုံနဲ့ မပြီးဘူး၊ ဖျက်လိုက်ရင် အဲဒီမေးခွန်းကို ဘယ်သူမှ မမေးတော့ဘူး။ Re-run ကို အလိုအလျောက် လုပ်ထားရင် ပထမ fail ရလဒ်ကို သိမ်းထားပြီး ဘယ် test က ဘယ်နှခါ re-run လိုလဲ မှတ်တမ်းထားပါ၊ ရလဒ် မတူတာကို မလွှတ်ခင် စုံစမ်းပါ။ အကြောင်းရင်းကို ပြင်ပါ။ အချိန် ခန့်မှန်းထားတဲ့ `sleep` အစား လိုချင်တဲ့ အခြေအနေကို အချိန်ကန့်သတ်နဲ့ စောင့်ပါ။ Test ကြား မျှဝေတဲ့ data ကို ခွဲပါ။ Random ပါရင် fail တဲ့ seed ကို မှတ်ထားပြီး ပြန်ဖြစ်အောင် လုပ်ပါ။ Test ကိုပဲ အပြစ်မပုံခင် app ထဲက timing နဲ့ concurrency ပြဿနာ ဟုတ်မဟုတ်လည်း စုံစမ်းပါ။

### 24.7 Code agent နဲ့ test

Agent ကို test ရေးခိုင်းရင် အများကြီး မြန်မြန် ရနိုင်တယ်။ ဒါပေမဲ့ သတိထားစရာ လေးခု ရှိတယ်။

1. Code ကို ကြည့်ပြီး test ရေးရင် code ရဲ့ bug ကို test ထဲ ကူးမိနိုင်တယ်။ Code က tax ကို မှားတွက်ရင် test ကလည်း မှားတဲ့အဖြေကို "expected" အဖြစ် ထည့်နိုင်တယ်။ Code ကနေ မဟုတ်ဘဲ requirement ကနေ test ရေးခိုင်းပါ။ ဒါပေမဲ့ requirement ကိုယ်တိုင် မှားရင် code ရော test ရော လိုက်မှားမယ် (အခန်း ၂)။ ဒါကြောင့် ဒီစည်းမျဉ်းက customer တကယ်လိုချင်တာနဲ့ ကိုက်လား အရင်မေးပါ၊ ပြီးမှ agent ရေးတဲ့ test ထဲက expected value ကို ကိုယ်တိုင် တွက်ပြီး တိုက်ကြည့်ပါ။
2. Assert အားနည်းတယ်။ `assert result is not None`၊ `assert len(x) > 0` လိုမျိုး။ တန်ဖိုးတစ်ခု ပြန်လာတာကိုတော့ စစ်တယ်၊ ဒါပေမဲ့ ဘယ်တန်ဖိုး ဖြစ်ရမလဲ မစစ်ဘူး။ ဥပမာ ၀ ကျပ် ပြန်ရမယ့်နေရာမှာ ၅၀၀ ကျပ် ပြန်လာလည်း pass တယ်။ Mutation testing မှာ `return None` mutant ကို ဒီ assert က သတ်နိုင်ပေမဲ့ မှန်တဲ့ ဂဏန်းကို မှားတဲ့ ဂဏန်းပြောင်းတဲ့ mutant (`+` ကို `-`) ကတော့ ရှင်နေမယ်၊ အဲဒီကနေ assert အားနည်းတာ ပေါ်လာတယ်။
3. Mock အလွန်အကျွံ သုံးတယ်။ Test pass အောင် mock ထည့်တာ လွယ်တယ်။ အစက ဇာတ်လမ်းရဲ့ ပြဿနာပါ။
4. Test ကျနေလို့ မှန်ရမယ့် အဖြေကို code နဲ့ ကိုက်အောင် လိုက်ပြောင်းတယ် (အခန်း ၁၉.၄ reward hacking)။ Requirement တကယ် ပြောင်းလို့ test ပြင်ရတာလည်း ရှိနိုင်လို့ instruction ထဲမှာ "ရှိပြီးသား test ကို ပြင်ရင် ဘယ် requirement ပြောင်းလို့လဲ ကိုးကားပြီး သီးသန့်ပြောပါ" လို့ ထည့်ပြီး test ဖိုင် ပြောင်းလဲမှုကို hook နဲ့ flag လုပ်ပါ။

Agent နဲ့ အလုပ်ဖြစ်တဲ့ ပုံစံတွေလည်း ရှိတယ်။ "ဒီ requirement အတွက် property သုံးခု ရေးပြပါ" လို့ ခိုင်းပြီး လူက property ကို စစ်၊ agent က Hypothesis test ရေး။ "ဒီ module ကို mutation testing run ပါ။ ရှင်နေတဲ့ mutant တွေထဲက user မြင်ရမယ့် အပြုအမူကို ပြောင်းစေတဲ့ တစ်ခု ရွေးပြီး ဘာကြောင့် ဖမ်းသင့်လဲ ရှင်းပြ၊ ပြီးမှ test ရေးပါ" လို့ ခိုင်းပါ (ရှင်နေတာ အကုန်အတွက် test ထည့်ခိုင်းရင် implementation detail စစ်တဲ့ test တွေ၊ equivalent mutant တွေကို လိုက်ဖမ်းဖို့ ကြိုးစားတာတွေ ထွက်လာနိုင်တယ်)။ Bug fix ဆိုရင် regression test တစ်ခုတည်းကို ပြင်ခင် version မှာ bug ကြောင့် fail ကြောင်း၊ ပြင်ပြီး version မှာ pass ကြောင်း output နဲ့ ပြခိုင်းပါ (အခန်း ၂၀.၂)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ရေးတဲ့ test တွေ coverage မြင့်ပေမဲ့ assert အားနည်းနေတာ၊ ဒါမှမဟုတ် mock လွန်နေတာ တွေ့ခဲ့ရင်။ ဘယ်လို သိလိုက်လဲ။

### 24.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Pyramid | Team အလိုက် ratio၊ e2e test ပျက်ရင် ဘယ်အဖွဲ့ တာဝန်ယူလဲ သတ်မှတ် | Unit နဲ့ integration အဓိက၊ customer အတွက် အရေးအကြီးဆုံး flow အနည်းငယ် (ဥပမာ signup, checkout, refund) ကို e2e | Integration အဓိက၊ checkout, login လောက်ကို e2e |
| Contract | Pact ဒါမှမဟုတ် schema registry၊ release gate မှာ provider verification | ပြင်ပ API schema check | ပုံမှန် ပြင်ပ API smoke test (sandbox ဒါမှမဟုတ် read-only) |
| Property-based | Parser၊ financial logic | Money၊ date logic | Money၊ date၊ Unicode |
| Mutation | Code review ထဲမှာ (Google) | Critical module မှာ တစ်ခါတလေ | Agent ကို run ခိုင်းပြီး အပြုအမူ ပြောင်းစေတဲ့ mutant အတွက် test ထည့်ခိုင်း |
| Flaky | Quarantine system၊ dashboard | Quarantine label | Re-run မလုပ်ခင် အကြောင်းရင်း ရှာ |

## မှတ်ထားရန်

- Test ဆိုတာ မေးခွန်းတစ်ခုပါ။ Test အရေအတွက်ထက် မေးခွန်းအမျိုးအစား ကွဲပြားဖို့ အရေးကြီးတယ်။
- Pyramid က အကြံပြုချက်ပါ။ ကိုယ့် system ရဲ့ အန္တရာယ်နေရာကို ဘယ် test က မေးလဲ စစ်ပါ။
- Mock က အမှန်နဲ့ ကွာနိုင်တယ်။ Contract test နဲ့ ပိတ်ပါ၊ ဒါပေမဲ့ contract ထဲ မှတ်ထားတဲ့ interaction ကိုပဲ စစ်တာ သတိထားပါ။
- Property-based က ကိုယ်မတွေးမိတဲ့ input ကို စစ်တယ်။ Mutation က test ရဲ့ အားကို စစ်တယ်။ Coverage ဆိုတာ စစ်တာ မဟုတ်ဘူး။
- Flaky test က fail ကို လျစ်လျူရှုဖို့ သင်ပေးတယ်။ Quarantine လုပ်ပြီး ပြင်ပါ၊ quarantine နဲ့ retry က တကယ့် fail ကို ဖုံးနိုင်တာလည်း သတိထားပါ။
- Agent ကို code ကနေ မဟုတ်ဘဲ requirement ကနေ test ရေးခိုင်းပါ။ Requirement ကိုယ်တိုင်နဲ့ expected value ကို လူက ပြန်တိုက်ပါ။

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
- [Coverage.py documentation](https://coverage.readthedocs.io/) — line နဲ့ branch coverage။
- [Pact documentation](https://docs.pact.io/) — consumer-driven contract testing.
- [Hypothesis documentation](https://hypothesis.readthedocs.io/).
