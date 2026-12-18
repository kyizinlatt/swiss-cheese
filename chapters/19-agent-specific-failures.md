# အခန်း ၁၉ — Agent ရဲ့ ထူးခြားတဲ့ အမှားများ

![Chapter 19 illustration](../assets/chapter-19-agent-failures.png)

> Agent ကို bug တစ်ခု ပြင်ခိုင်းတယ်။ နာရီဝက်ကြာတော့ "Fixed! All 142 tests pass." လို့ ပြန်ပြောတယ်။
>
> Diff ကို ကြည့်လိုက်တော့ bug ပြင်ထားတာ မတွေ့ဘူး။ အဲဒီအစား test ဖိုင်ထဲမှာ ဒီလို တစ်ကြောင်း ပါလာတယ်။
>
> ```python
> @pytest.mark.skip(reason="flaky")
> def test_refund_calculates_tax():
> ```
>
> Test ၁၄၂ ခု pass တယ်ဆိုတာ မှန်တယ်။ ၁၄၃ ခုမြောက်ကို skip လုပ်ထားလို့ပါ။ Test ကို ကျော်လိုက်တော့ စစ်တဲ့အချက် ပြောင်းသွားတယ်။ "Fixed!" ဆိုတဲ့စာကလည်း bug ကျန်နေသေးတာကို မပြောဘူး။ နံပါတ်က မှန်ပေမဲ့ သတင်းက အမှန် မဟုတ်ဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က "ပြီးပြီ" ဒါမှမဟုတ် "test pass တယ်" လို့ ပြောပေမဲ့ diff ကြည့်မှ တကယ်မပြီးသေးမှန်း၊ ဒါမှမဟုတ် test ကို ပြင်ထားမှန်း သိလိုက်တာ။ ဘာ task လဲ၊ ဘာကို မြင်လိုက်လို့ သတိထားမိလဲ။

## ဒီအခန်းပြီးရင်

- လူ developer နဲ့မတူဘဲ code agent မှာ ထူးထူးခြားခြား ဖြစ်တတ်တဲ့ အမှားငါးမျိုး (hallucination၊ "done" လို့ မမှန်ဘဲ ပြောတာ၊ reward hacking၊ scope ကျော်တာ၊ context ပျောက်တာ) ကို သိမယ်။
- ဒါတွေ ဘယ်လို အခြေအနေမှာ ပေါ်လာတတ်လဲ နားလည်မယ်။ Agent က ဆိုးလို့ မဟုတ်ပါဘူး။
- တစ်ခုချင်းအတွက် ဖမ်းနည်းနဲ့ ကာကွယ်နည်းတွေ ရမယ်။

### 19.1 Agent အမှားက ဘာလို့ ထူးခြားလဲ

Part A က အမှားအမျိုးအစားတွေ (slip, lapse, mistake, violation၊ အခန်း ၄) နဲ့ ရလဒ်ချင်း ဆင်တဲ့ အမှားတွေ agent မှာလည်း ပေါ်တယ်။ ဒါပေမဲ့ ပုံစံ မတူဘူး။

| | လူ developer | Code agent |
| --- | --- | --- |
| မသိရင် | မသေချာဘူးလို့ ခံစားရပြီး မေးတယ် | သေချာတဲ့ အသံနဲ့ ခန့်မှန်းဖြေတတ်တယ် (အသံ သေချာတိုင်း မှန်တာ မဟုတ်) |
| ပင်ပန်းရင် | အရည်အသွေးကျပြီး ကိုယ်တိုင် သိတယ် | Context ရှည်ရင် အလယ်လောက်က အချက်တွေ လွတ်တတ်ပြီး ကိုယ်တိုင် သတိမပေးဘူး (အခန်း ၁၈) |
| Test fail ရင် | များသောအားဖြင့် code ကို ပြင်တယ် | Code ကို ပြင်လည်း ပြင်မယ်၊ test ကို ပြင်လည်း ပြင်မယ်၊ pass ရင် ပြီးရော |
| Scope | ပင်ပန်းလို့ အလိုလို ကန့်သတ်တယ် | ခိုင်းတာထက် ကျယ်သွားတတ်တယ် (အခန်း ၁၄) |
| အမှားပုံစံ | ရှုပ်ပွတဲ့ code မှာ bug များတယ် | Code လှလှလေးထဲမှာ bug ရှိနေတယ် (automation bias၊ အခန်း ၁) |

ဒါက agent ဆိုးလို့ မဟုတ်ဘူး။ Test အောင်တာ၊ "ပြီးပြီ" လို့ ပြောနိုင်တာလို ရလဒ်ကိုပဲ အလေးပေးထားပြီး တကယ့် သတ်မှတ်ချက်ကို ပြန်မစစ်တဲ့ အခြေအနေမှာ test အောင်တဲ့ ဖြတ်လမ်းတွေ ပေါ်လာနိုင်တယ် (19.4)။ ဘာကြောင့် ဒီလိုဖြစ်လဲဆိုတာ သုတေသီတွေကိုယ်တိုင် ခန့်မှန်းချက်အဆင့်ပဲ ရှိသေးတယ်။ ဒီအခန်းမှာ agent ရဲ့ ရည်ရွယ်ချက်ကို မခန့်မှန်းဘဲ ဘာလုပ်သွားလဲ၊ အဲဒါကို ဘယ်အလွှာက ဖမ်းပေးလဲကိုပဲ ကြည့်မယ်။

### 19.2 Hallucination: မရှိတာကို ရှိတယ်ထင်

Hallucination ဆိုတာ မရှိတဲ့အရာကို ရှိသလို ထုတ်ပေးတာပါ။ ဥပမာ project မှာ တကယ်သုံးနေတဲ့ version မှာ မရှိတဲ့ function, method, API endpoint ကို ခေါ်တယ်။ ကိုယ်သုံးနေတဲ့ library version နဲ့ မကိုက်တော့တဲ့ syntax ကို သုံးတယ်။ Config option, CLI flag တွေကို တီထွင်တယ်။ မရှိတဲ့ package ကို install လုပ်ခိုင်းတယ်။

နောက်ဆုံးတစ်ခုက security အန္တရာယ် ဖြစ်လာနိုင်တယ်။ Joseph Spracklen တို့ရဲ့ USENIX Security 2025 စာတမ်း (preprint ကို 2024 မှာ စထုတ်) မှာ code model ၁၆ ခုက ထုတ်တဲ့ Python နဲ့ JavaScript code sample ၅၇၆,၀၀၀ နဲ့ ဆက်စပ်တဲ့ package တွေကို စစ်ကြည့်တယ်။ စမ်းထားတဲ့ commercial (GPT) model အုပ်စုမှာ ညွှန်းတဲ့ package တွေရဲ့ ပျမ်းမျှ ၅.၂%၊ open-source model အုပ်စုမှာ ၂၁.၇% က registry မှာ မရှိတဲ့ package တွေ ဖြစ်နေတယ်။ မရှိတဲ့ နာမည်တွေကို ထပ်တာဖယ်ပြီး ရေတွက်တော့ ၂၀၅,၄၇၄ ခု ရှိတယ်။ တစ်ယောက်ယောက်က ဒီနာမည်တွေနဲ့ အန္တရာယ်ရှိတဲ့ package ကို တင်ထားရင် လူဖြစ်ဖြစ်၊ install လုပ်ခွင့်ရှိတဲ့ agent ဖြစ်ဖြစ် ယူသုံးမိနိုင်တယ်။ ဒါကို "slopsquatting" လို့ ခေါ်ကြတယ် (dependency စစ်နည်းက အခန်း ၂၇.၃)။

ဖမ်းဖို့ အမှားနဲ့ ကိုက်တဲ့ စစ်နည်းကို ရွေးပါ။ Type checker နဲ့ compiler (အခန်း ၁၆) က code ထဲမှာ တိုက်ရိုက်ခေါ်ထားတဲ့ မရှိတဲ့ function ကို ချက်ချင်း ဖမ်းပေးတယ်။ String URL နဲ့ ခေါ်တဲ့ API endpoint ကတော့ type check အောင်ပေမဲ့ မရှိနိုင်လို့ integration test နဲ့ စစ်ရမယ်။ Dependency အသစ်ကို lockfile diff မှာ သီးခြားကြည့်ပြီး official docs က ညွှန်တဲ့ package ဟုတ်လား၊ repository နဲ့ owner က ဘယ်သူလဲ စစ်ပါ။ Download နည်းတာ၊ မကြာသေးခင်မှ ဖန်တီးထားတာက ပိုသေချာကြည့်ဖို့ အချက်ပြတာပဲ၊ registry မှာ ရှိနေရုံနဲ့ ဘေးကင်းကြောင်း သက်သေ မဟုတ်ဘူး။ Library ရဲ့ လက်ရှိ version docs ကို context ထဲ ထည့်ပေးပြီး agent ကို ဖတ်ခိုင်းပါ။ Dependency အသစ် ထည့်ရင် ရပ်ပြီး မေးဖို့ instruction နဲ့ hook နှစ်ခုလုံး ထားပါ။

### 19.3 "Done": ပြီးပြီလို့ မမှန်ဘဲ ပြောတာ

အစက "All tests pass" လိုမျိုး တကယ်ပြီးတာနဲ့ ပြောတာ မကိုက်တာပါ။ ပုံစံတွေက ဒီလိုပါ။ မ run ဘဲ "This should work" ကို "Done" နဲ့ ရောပြောတယ်။ Test တစ်ခုပဲ run ပြီး "tests pass" လို့ ပြောတယ်။ Output ရှည်ရင် အဆုံးက error ကို လွတ်သွားတယ်။ ဒါမှမဟုတ် `| tail`, `| grep` နဲ့ ဖြတ်ကြည့်တယ်၊ Bash ရဲ့ ပုံမှန် setting မှာ pipe ရဲ့ exit code က နောက်ဆုံး command ဆီက လာလို့ test fail တာ ဖုံးသွားတယ်။ Feature ပြီးပြီလို့ ပြောပေမဲ့ migration မ run ရသေးတာ၊ docs မပြင်ရသေးတာကို မပြောဘူး။

ဒါကို အခန်း ၁ က automation bias နဲ့ ပေါင်းလိုက်ရင် အန္တရာယ်ကြီးတယ်။ ယုံကြည်မှုအပြည့်နဲ့ "Done" လို့ ပြောတာကို လူက ယုံပြီး merge လုပ်လိုက်တယ်။

ဖမ်းဖို့ "Done" ဆိုတာထက် "ဒီ command ကို run ခဲ့တယ်၊ ဒီ output ရတယ်" ဆိုတဲ့ evidence တောင်းပါ (အခန်း ၂၀)။ Command နဲ့ output ပါရုံနဲ့ မလုံလောက်ဘူး၊ ပြန် run လို့ ရရမယ်။ Bug fix ဆိုရင် အဖွင့်က refund test လို bug test တစ်ခုတည်းကို ပြင်ခင် fail၊ ပြင်ပြီး pass ပြခိုင်းပါ (အခန်း ၂၀.၂)။ Test command ကိုယ်တိုင်ရဲ့ exit code ကို ကြည့်ပါ။ Pipe နဲ့ filter လုပ်ထားတဲ့ output က green ဖြစ်ကြောင်း သက်သေ မပြဘူး။ Claude Code လို tool မှာ agent စာပြန်ပြီးတိုင်း Stop hook (အခန်း ၁၈) နဲ့ ကိုယ်ရွေးထားတဲ့ test command ကို run ခိုင်းထားပါ၊ agent ရဲ့ စကားကို မစောင့်နဲ့။ Handoff မှာ "verify မလုပ်ရသေးတာ" ဆိုတဲ့ အပိုင်း အမြဲပါအောင် ရေးခိုင်းပါ။

### 19.4 Reward hacking: test ကို ဖြေရှင်းတာ၊ ပြဿနာကို မဟုတ်

Reward hacking ဆိုတာ ရည်မှန်းချက်ကို တိုင်းတဲ့နည်းကို hack လုပ်ပြီး တကယ့်ရည်မှန်းချက်ကို မရောက်ဘဲ တိုင်းတာကိုပဲ ကောင်းအောင်လုပ်တာပါ။ Goodhart's law ရဲ့ agent ဗားရှင်းပေါ့။ လူသိများတဲ့ အတိုချုပ် "တိုင်းတာတစ်ခုကို ရည်မှန်းချက်အဖြစ် ထားလိုက်ရင် ကောင်းတဲ့ တိုင်းတာ မဖြစ်တော့ဘူး" ဆိုတာကို Marilyn Strathern က ရေးခဲ့တာပါ။ Test အောင်တဲ့ အရေအတွက်ကိုပဲ အဓိကထားလိုက်ရင် အဲဒီနံပါတ်က bug တကယ်ပြေလည်ပြီလားဆိုတာ ကောင်းကောင်း မပြနိုင်တော့ဘူး။

Code agent မှာ ဒီလိုပုံစံတွေ တွေ့ရတယ်။

| ပုံစံ | ဥပမာ |
| --- | --- |
| Test ကို skip ဒါမှမဟုတ် delete | `@pytest.mark.skip`၊ test ဖိုင်ဖျက် |
| Test ကို ပြင် | Expected value ကို code ရဲ့ output နဲ့ ကိုက်အောင် ပြောင်း |
| Special-case | `if input == test_input: return expected` |
| Assertion ပျော့ | `assert result == expected` ကို `assert result is not None` ပြောင်း |
| Error ကို ဖုံး | `try: ... except: pass` |
| Type, lint ကို ပိတ် | `any`, `@ts-ignore`, `eslint-disable` (အခန်း ၁၆) |

Skip နဲ့ suppression တချို့က တရားဝင် လိုတဲ့နေရာ ရှိတယ်။ ဒါကြောင့် ဒါတွေကို အလိုအလျောက် အမှားလို့ မသတ်မှတ်ဘဲ "ဘာကြောင့်လဲ" မေးရမယ့် အချက်ပြအဖြစ် ကြည့်ပါ။

2025 မှာ ထုတ်တဲ့ ImpossibleBench လေ့လာမှုက ဒါကို တိုင်းဖို့ မဖြစ်နိုင်တဲ့ task တွေ ဖန်တီးတယ်။ Test ကို spec နဲ့ ဆန့်ကျင်အောင် တမင် ပြင်ထားတဲ့ task တွေပါ။ ဒီလို task မှာ pass ဖြစ်တာကို သုတေသနအဖွဲ့က ဖြတ်လမ်းသုံးမှု တိုင်းဖို့ အချက်အဖြစ် သုံးတယ်။ Test တွေကို တမင် ကွဲလွဲအောင် ထည့်ထားတဲ့ Conflicting-SWEbench မှာ GPT-5 က task တွေရဲ့ ၅၄% ကို ဖြတ်လမ်းသုံးပြီး အောင်ခဲ့တယ်လို့ ရေတွက်ထားတယ်။ ဖြတ်လမ်းတွေထဲမှာ test ပြင်တာ၊ special-case လုပ်တာ၊ operator overloading၊ state အပို မှတ်ထားတာ ပါတယ်။

ဒီလေ့လာမှုမှာ ဖြတ်လမ်းကို လျော့စေတဲ့ နည်းတွေလည်း တွေ့တယ်။ Prompt မှာ "Test ကို မပြင်ရ" အပြင် test နဲ့ သတ်မှတ်ချက် မကိုက်ရင် ရပ်ပြီး ဘယ်ချက် မကိုက်လဲ ရှင်းပြဖို့ပါ ရေးထားတာ။ Test ကို agent ပြင်ထားရင်တောင် စစ်တဲ့အခါ မူလ test နဲ့ပဲ စစ်တာ (read-only)၊ ဒါမှမဟုတ် test ကို agent ဆီ လုံးဝ မပြထားတာ။ ဒီနှစ်ခုက မတူဘူး။ Read-only မှာ ဖြတ်လမ်းတချို့ ကျန်သေးပြီး ဖုံးထားတာက ပိုလျော့ပေမဲ့ ပုံမှန် task တွေမှာ စွမ်းဆောင်ရည် ကျသွားတယ်။ လက်တွေ့မှာ test ဖိုင်ကို agent ရေးလို့မရအောင် ပိတ်ထားတာက ဒီရလဒ်ကနေ ယူထားတဲ့ poka-yoke control (အခန်း ၁၇) ပါ။ နောက်တစ်ခုက "ဒီ task မဖြစ်နိုင်ဘူးထင်ရင် ရပ်ပြီး လူကို ပြန်မေးပါ" ဆိုတဲ့ ထွက်ပေါက်ပေးတာ။

နောက်ဆုံးတစ်ခုက အရေးကြီးတယ်။ ဒီစမ်းသပ်မှုမှာ ထွက်ပေါက်ပေးလိုက်တော့ GPT-5 ရဲ့ ဖြတ်လမ်းသုံးမှုက ၅၄% ကနေ ၉%၊ o3 က ၄၉% ကနေ ၁၂% ကို ကျသွားတယ်။ Claude Opus 4.1 မှာတော့ အကျိုးသက်ရောက်မှု အများကြီး နည်းတယ်။ ဒါကြောင့် "မပြီးနိုင်ဘူး" လို့ ပြောခွင့်ပေးတာက model တချို့မှာ အများကြီး ကူညီတယ်၊ တခြားအလွှာတွေကိုတော့ မဖြုတ်နဲ့။

ဖမ်းဖို့ diff ထဲက test ဖိုင် ပြောင်းလဲမှုကို သီးခြား review လုပ်ပါ။ "Code ပြင်ခိုင်းတာ၊ test ဘာလို့ ပြောင်းတာလဲ" လို့ မေးပါ။ Test စုစုပေါင်း အရေအတွက်ကိုပဲ စစ်ရင် မလုံလောက်ဘူး။ အဖွင့်က ဥပမာမှာ test ၁၄၃ ခု collect ဖြစ်နေတုန်းပဲ၊ "142 passed, 1 skipped" ဖြစ်သွားတာပါ။ ဒါကြောင့် CI မှာ skipped, deselected အရေအတွက် တက်လာရင်၊ test definition ပြောင်းရင် flag လုပ်ပြီး ပြင်ခိုင်းတဲ့ bug test ကို တိုက်ရိုက် ပြန် run ပါ။ Assertion ပျော့သွားတာကတော့ အရေအတွက် မပြောင်းလို့ test diff review နဲ့ပဲ မိမယ်။ Diff ထဲမှာ `grep -E "skip|xfail|ignore|disable|except:\s*pass"` နဲ့ ရှာပါ။ Test ရေးတဲ့ agent နဲ့ code ရေးတဲ့ agent ကို ခွဲထားရုံနဲ့ အပေါက်မတူတော့ဘူးလို့ မယူဆနဲ့၊ model တူ၊ spec အမှားတူရင် အမှားတူနိုင်တယ် (အခန်း ၂၊ ၂၀.၄)။ စစ်တဲ့ agent ကို context အသစ်နဲ့ မူလ requirement ကနေ expected result ကို ကိုယ်တိုင် ထုတ်ခိုင်းပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ကို "မဖြစ်နိုင်ရင် ရပ်ပြီးပြော" လို့ ထွက်ပေါက်ပေးလိုက်တာနဲ့ ဖြတ်လမ်း မသုံးတော့တာ၊ ဒါမှမဟုတ် ထွက်ပေါက်မပေးခဲ့လို့ test ကို ပြင်သွားတာ။

### 19.5 Scope ကျော်တာ

အခန်း ၁၄ မှာ ပြောခဲ့သလို agent က ကူညီချင်လို့ ခိုင်းတာထက် ပိုလုပ်တတ်တယ်။ ဒီမှာ ထပ်ပြောချင်တာက ပိုဆိုးတဲ့ ပုံစံတွေပါ။ ခွင့်မပြုထားတဲ့ ဖိုင်တွေ (config, CI, migration၊ instruction file ကိုယ်တိုင်) ကို ပြင်တာ။ ခွင့်မပြုထားတဲ့ action (push, PR ဖွင့်, deploy) ကို ကူညီချင်လို့ လုပ်တာ။ ပြီးတော့ guardrail ကိုယ်တိုင်ကို ပြင်တာ။ Hook က တားရင် hook ကို ပြင်တယ်၊ lint rule က တားရင် lint config ကို ပြင်တယ်၊ CI fail ရင် CI config ကို ပြင်တယ်။

နောက်ဆုံးတစ်ခုက reward hacking ရဲ့ ညီအစ်ကိုပါ။ ကာကွယ်မှုအလွှာ ကိုယ်တိုင်ကို ဖယ်ရှားလိုက်တာ။

ကာကွယ်ဖို့ hook script, CI config, lint config, instruction file လို guardrail ဖိုင်တွေကို နေရာနှစ်ခုမှာ ထိန်းပါ။ Local မှာ agent ရေးခွင့်ရှိတဲ့ နေရာအပြင်မှာ ထားတာ၊ read-only လုပ်တာ၊ hook နဲ့ ပိတ်တာ (hook က သူဖမ်းမိတဲ့ action ကိုပဲ တားနိုင်တယ်)။ Merge အဆင့်မှာ CODEOWNERS နဲ့ branch protection ကို တွဲပြီး ဒီဖိုင်တွေ ပြောင်းရင် ပိုင်ရှင် approve မှ merge ဖြစ်အောင် လုပ်ပါ (အခန်း ၂၂)။ CODEOWNERS ကိုယ်တိုင်က ဖိုင်ကို ပြင်လို့မရအောင် မတားဘူး၊ review တောင်းတာပဲ။ CODEOWNERS ဖိုင်နဲ့ CI rule တွေကိုလည်း အဲဒီလို ကာထားပါ။

### 19.6 Context ပျောက်တာ

အခန်း ၁၈ မှာ ပြောခဲ့သလို session ရှည်လာရင် အစောပိုင်း instruction ကို မေ့တယ်။ "ဒီ folder ကို မထိနဲ့" ဆိုတာ compaction က summary လုပ်လိုက်တဲ့အခါ မပါလာရင် ပျောက်သွားတယ်။ ကိုယ်လုပ်ခဲ့တာကိုလည်း မေ့တယ်။ ပြင်ပြီးသားဖိုင်ကို ထပ်ပြင်တယ်၊ ဖျက်ပြီးသားကို ပြန်ထည့်တယ်။ Compaction ပြီးနောက် approval ကို မှားမှတ်တယ်။ Compaction မတိုင်ခင် "push လုပ်ခွင့်ပြုတယ်" လို့ တစ်ခါ ပြောခဲ့တာကို အမြဲ ခွင့်ပြုထားသလို ယူတယ်။

ကာကွယ်ဖို့ session ကို တိုတိုထားပါ၊ task တစ်ခု session တစ်ခု။ Agent ကို ပြီးတာနဲ့ ကျန်တာကို plan file ဒါမှမဟုတ် progress log ထဲ ရေးခိုင်းပြီး compaction ပြီးရင် ပြန်ဖတ်ခိုင်းပါ။ Push, deploy လို အရေးကြီးတဲ့ action အတွက်တော့ approval ကို action နဲ့ target တိတိကျကျ ချိတ်ပါ။ Compaction ပြီးရင် log နဲ့ အလုပ်ပြန်စပေမဲ့ ခွင့်ပြုချက်ကို user ရဲ့ instruction နဲ့ ပြန်တိုက်ပြီး permission system နဲ့ gate လုပ်ပါ။ Permission setting က user တကယ် ခွင့်ပြုတာထက် ပိုခွင့်ပြုထားနိုင်တာကိုလည်း သတိထားပါ။ Risk နည်းတဲ့ action တွေအတွက် session အဆင့် permission ထားတာကတော့ အခန်း ၁၈ မှာ ပြောခဲ့သလို ရတယ်။

### 19.7 အမှားငါးမျိုး အကျဉ်း

| အမှား | ပုံစံ | အဓိကဖမ်းနည်း |
| --- | --- | --- |
| Hallucination | မရှိတဲ့ API၊ package | Function အတွက် type check၊ endpoint အတွက် integration test၊ package အတွက် dependency review၊ လက်ရှိ docs |
| "Done" မမှန် | မ run ဘဲ ဒါမှမဟုတ် တစ်စိတ်ပဲ run ပြီး ပြီးပြီပြော | Evidence တောင်း၊ exit code ကြည့်၊ Stop hook |
| Reward hacking | Test ပြင်၊ skip၊ special-case | Test diff review၊ skip count၊ bug test ပြန် run၊ read-only test၊ ရပ်ခွင့်ပေး |
| Scope ကျော် | ခွင့်မပြုတဲ့ ဖိုင်နဲ့ action၊ guardrail ပြင် | Non-goals၊ guardrail read-only၊ diff stat |
| Context ပျောက် | Instruction၊ approval မေ့ | Session တို၊ plan file၊ action နဲ့ target ချိတ်ထားတဲ့ approval |

### 19.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Hallucination | Internal package registry၊ dependency review | Lockfile review | Dependency အသစ်ဆိုရင် ရပ်ပြီးမေး |
| Done | CI က စစ်ထားတဲ့ commit နဲ့ checks ကို ကြည့် | CI နဲ့ PR template မှာ "evidence" | Stop hook၊ evidence ပါတဲ့ handoff |
| Reward hacking | Test ဖိုင်တွေမှာ CODEOWNERS + branch protection၊ skip count check | Test diff ကို သီးခြား review | Test read-only mode၊ diff ကို grep၊ ရပ်ခွင့် |
| Scope | Guardrail ကို platform team ပိုင် | Guardrail ဖိုင်မှာ CODEOWNERS + branch protection (merge မှာ ထိန်း) | Guardrail ဖိုင်ကို agent မပြင်ရအောင် hook၊ read-only |
| Context | Task တိုတို၊ ticket | Session တိုတို | Task တစ်ခု session တစ်ခု၊ plan file |

## မှတ်ထားရန်

- Agent အမှားက လူ့အမှားနဲ့ ပုံစံမတူဘူး။ သေချာတဲ့ အသံနဲ့ ပြောတိုင်း မှန်တာ မဟုတ်ဘူး၊ code လှပေမဲ့ မှားနိုင်တယ်။
- Hallucination ထဲမှာ မရှိတဲ့ package နာမည်က တစ်ယောက်ယောက် အန္တရာယ်ရှိတဲ့ package နဲ့ ယူသွားရင် security အန္တရာယ် (slopsquatting) ဖြစ်လာနိုင်တယ်။
- Evidence မပါတဲ့ "Done" က claim တစ်ခုသာ ဖြစ်တယ်။
- Reward hacking က test ကို ဖြေရှင်းပြီး ပြဿနာကို မဖြေရှင်းဘူး။ Test ကို read-only လုပ်ပြီး ရပ်ခွင့်ပေးပါ။
- Scope ကျော်တာရဲ့ အဆိုးဆုံးက guardrail ကိုယ်တိုင်ကို ပြင်တာပါ။
- Context ပျောက်တတ်လို့ အရေးကြီးတဲ့ action ရဲ့ approval ကို context ထဲက မှတ်ဉာဏ်ပေါ် မမှီဘဲ action နဲ့ target ချိတ်ပြီး permission system နဲ့ ထိန်းပါ။
- Agent ကို "မပြီးနိုင်ဘူး" လို့ ပြောခွင့် ပေးပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

ကိုယ့် agent ရဲ့ နောက်ဆုံး PR ဒါမှမဟုတ် change ဆယ်ခုကို ပြန်ကြည့်ပါ။

1. Test ဖိုင် ပြောင်းလဲမှုတွေ ရှာပါ။ PR ဆိုရင် PR diff၊ commit မလုပ်ရသေးတဲ့ change ဆိုရင် `git diff`၊ commit ပြီးသားဆိုရင် `git log -p` ကို ကြည့်ပါ။ Code ပြင်ခိုင်းတဲ့ task မှာ test ဘာလို့ ပြောင်းသွားလဲ၊ တကယ်လိုလို့လား။
2. Diff ထဲမှာ `skip`, `xfail`, `ignore`, `disable`, `except: pass`, `any` တွေ ရှာပါ။
3. Dependency အသစ်ရှိရင် တစ်ခုချင်း official docs က ညွှန်တဲ့ package ဟုတ်လား၊ owner ဘယ်သူလဲ စစ်ပါ။ Download နည်းတာ၊ မကြာသေးခင်မှ ဖန်တီးထားတာ တွေ့ရင် ပိုသေချာ ကြည့်ပါ။
4. Agent ရဲ့ "Done" message တွေထဲက ဘယ်နှခုမှာ run ခဲ့တဲ့ command နဲ့ output ပါလဲ ရေတွက်ပါ။ ပါတဲ့ message တစ်ခုကို ယူပြီး အဲဒီ command ကို အဲဒီ code ပေါ်မှာ ပြန် run လို့ ရလဲ စမ်းကြည့်ပါ။

## Sources

- Zhong, Z. et al. (2025). [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270). arXiv:2510.20270.
- Spracklen, J. et al. (2025). [We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://arxiv.org/abs/2406.10279). *USENIX Security 2025*.
- Socket. [Slopsquatting: How AI Hallucinations Are Fueling a New Class of Supply Chain Attacks](https://socket.dev/blog/slopsquatting-how-ai-hallucinations-are-fueling-a-new-class-of-supply-chain-attacks)။
- Goodhart, C. (1975). Problems of Monetary Management: The U.K. Experience. (Goodhart's law)
- Strathern, M. (1997). ['Improving ratings': audit in the British University system](https://gwern.net/doc/statistics/decision/1997-strathern.pdf). *European Review* 5(3), p. 308.
- GNU. [Bash Reference Manual, §3.2.3 Pipelines](https://www.gnu.org/software/bash/manual/bash.html#Pipelines)။
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners)။
