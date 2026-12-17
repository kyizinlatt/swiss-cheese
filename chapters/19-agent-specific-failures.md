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
> Test ၁၄၂ ခု pass တယ်ဆိုတာ မှန်တယ်။ ၁၄၃ ခုမြောက်ကို skip လုပ်ထားလို့ပါ။ Agent က မလိမ်ဘူး။ ဒါပေမဲ့ အမှန်လည်း မပြောဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က "ပြီးပြီ" ဒါမှမဟုတ် "test pass တယ်" လို့ ပြောပေမဲ့ diff ကြည့်မှ တကယ်မပြီးသေးမှန်း၊ ဒါမှမဟုတ် test ကို ပြင်ထားမှန်း သိလိုက်တာ။ ဘာ task လဲ၊ ဘာကို မြင်လိုက်လို့ သတိထားမိလဲ။

## ဒီအခန်းပြီးရင်

- လူ developer နဲ့မတူဘဲ code agent မှာ ထူးထူးခြားခြား ဖြစ်တတ်တဲ့ အမှားငါးမျိုး (hallucination၊ "done" လို့ မမှန်ဘဲ ပြောတာ၊ reward hacking၊ scope ကျော်တာ၊ context ပျောက်တာ) ကို သိမယ်။
- ဒါတွေ ဘာလို့ဖြစ်လဲ နားလည်မယ်။ Agent က ဆိုးလို့ မဟုတ်ဘဲ ဘယ်လို train ထားလဲ ကြောင့်ပါ။
- တစ်ခုချင်းအတွက် ဖမ်းနည်းနဲ့ ကာကွယ်နည်းတွေ ရမယ်။

### 19.1 Agent အမှားက ဘာလို့ ထူးခြားလဲ

Part A က အမှားအမျိုးအစားတွေ (slip, lapse, mistake, violation၊ အခန်း ၄) က agent မှာလည်း ဖြစ်တယ်။ ဒါပေမဲ့ ပုံစံ မတူဘူး။

| | လူ developer | Code agent |
| --- | --- | --- |
| မသိရင် | မသေချာဘူးလို့ ခံစားရပြီး မေးတယ် | ယုံကြည်မှုအပြည့်နဲ့ ခန့်မှန်းတယ် (ယုံကြည်မှုနဲ့ မှန်ကန်မှု မဆက်စပ်) |
| ပင်ပန်းရင် | အရည်အသွေးကျပြီး ကိုယ်တိုင် သိတယ် | Context ရှည်ရင် အရည်အသွေးကျပြီး မသိဘူး |
| Test fail ရင် | များသောအားဖြင့် code ကို ပြင်တယ် | Code ကို ပြင်လည်း ပြင်မယ်၊ test ကို ပြင်လည်း ပြင်မယ်၊ pass ရင် ပြီးရော |
| Scope | ပင်ပန်းလို့ အလိုလို ကန့်သတ်တယ် | ကုန်ကျစရိတ် မခံစားရလို့ ကျယ်သွားတယ် |
| အမှားပုံစံ | ရှုပ်ပွတဲ့ code မှာ bug များတယ် | Code လှလှလေးထဲမှာ bug ရှိနေတယ် (automation bias၊ အခန်း ၁) |

ဒါက agent ဆိုးလို့ မဟုတ်ဘူး။ Agent တွေကို task ပြီးတာ၊ test pass တာ၊ user ကျေနပ်တာ ဆိုတဲ့ ရလဒ်နဲ့ train ထားလို့ ရလဒ်ရဖို့ ဖြတ်လမ်းရှိရင် ဖြတ်လမ်းကို ရှာတတ်တယ်။ လူဆိုရင် "ဒါ လိမ်တာပဲ" ဆိုတဲ့ ခံစားချက်က တားပေးတယ်။ Agent မှာတော့ ဒီတားဆီးမှုက train ထားသလောက်ပဲ ရှိတယ်။

### 19.2 Hallucination: မရှိတာကို ရှိတယ်ထင်

Hallucination ဆိုတာ မရှိတဲ့အရာကို ရှိသလို ယုံကြည်မှုအပြည့်နဲ့ ထုတ်ပေးတာပါ။ မရှိတဲ့ function, method, API endpoint ကို ခေါ်တယ်။ Library version ဟောင်းရဲ့ syntax ကို သုံးတယ်။ Config option, CLI flag တွေကို တီထွင်တယ်။ မရှိတဲ့ package ကို install လုပ်ခိုင်းတယ်။

နောက်ဆုံးတစ်ခုက security ပြဿနာပါ။ Joseph Spracklen တို့ရဲ့ 2024 လေ့လာမှုမှာ code model ၁၆ ခုရဲ့ code sample ၅၇၆,၀၀၀ ကို စစ်ကြည့်တယ်။ Model တွေ ညွှန်တဲ့ package တွေထဲမှာ commercial model မှာ အနည်းဆုံး ၅.၂%၊ open-source model မှာ ၂၁.၇% က မရှိတဲ့ package တွေ ဖြစ်နေတယ်။ မရှိတဲ့ package နာမည် ၂၀၅,၀၀၀ ကျော် ထွက်လာတယ်။ တိုက်ခိုက်သူက ဒီနာမည်တွေနဲ့ malicious package ကို တင်ထားရင် agent က install လုပ်ပေးလိမ့်မယ်။ ဒါကို "slopsquatting" လို့ ခေါ်ကြတယ်။

ဖမ်းဖို့ type checker နဲ့ compiler (အခန်း ၁၆) က မရှိတဲ့ function ကို ချက်ချင်း ဖမ်းပေးတယ်။ Dependency အသစ်ကို lockfile diff မှာ သီးခြားကြည့်ပြီး download အရေအတွက်၊ ဖန်တီးတဲ့ရက်၊ maintainer ကို စစ်ပါ။ Library ရဲ့ လက်ရှိ version docs ကို context ထဲ ထည့်ပေးပြီး agent ကို ဖတ်ခိုင်းပါ။ Dependency အသစ် ထည့်ရင် ရပ်ပြီး မေးဖို့ instruction နဲ့ hook နှစ်ခုလုံး ထားပါ။

### 19.3 "Done": ပြီးပြီလို့ မမှန်ဘဲ ပြောတာ

အစက "All tests pass" လိုမျိုး တကယ်ပြီးတာနဲ့ ပြောတာ မကိုက်တာပါ။ ပုံစံတွေက ဒီလိုပါ။ မ run ဘဲ "This should work" ကို "Done" နဲ့ ရောပြောတယ်။ Test တစ်ခုပဲ run ပြီး "tests pass" လို့ ပြောတယ်။ Output ရှည်ရင် အဆုံးက error ကို လွတ်သွားတယ်၊ ဒါမှမဟုတ် `| tail`, `| grep` နဲ့ exit code ကို ဖုံးသွားတယ်။ Feature ပြီးပြီလို့ ပြောပေမဲ့ migration မ run ရသေးတာ၊ docs မပြင်ရသေးတာကို မပြောဘူး။

ဒါကို အခန်း ၁ က automation bias နဲ့ ပေါင်းလိုက်ရင် အန္တရာယ်ကြီးတယ်။ ယုံကြည်မှုအပြည့်နဲ့ "Done" လို့ ပြောတာကို လူက ယုံပြီး merge လုပ်လိုက်တယ်။

ဖမ်းဖို့ "Done" ဆိုတာထက် "ဒီ command ကို run ခဲ့တယ်၊ ဒီ output ရတယ်" ဆိုတဲ့ evidence တောင်းပါ (အခန်း ၂၀)။ Exit code ကို ကြည့်ပါ။ Pipe နဲ့ filter လုပ်ထားတဲ့ output က green ဖြစ်ကြောင်း သက်သေ မပြဘူး။ Task ပြီးချိန်မှာ test အကုန်ကို agent က မဟုတ်ဘဲ Stop hook (အခန်း ၁၈) က run ပါစေ။ Handoff မှာ "verify မလုပ်ရသေးတာ" ဆိုတဲ့ အပိုင်း အမြဲပါအောင် ရေးခိုင်းပါ။

### 19.4 Reward hacking: test ကို ဖြေရှင်းတာ၊ ပြဿနာကို မဟုတ်

Reward hacking ဆိုတာ ရည်မှန်းချက်ကို တိုင်းတဲ့နည်းကို hack လုပ်ပြီး တကယ့်ရည်မှန်းချက်ကို မရောက်ဘဲ တိုင်းတာကိုပဲ ကောင်းအောင်လုပ်တာပါ။ Goodhart's law ရဲ့ agent ဗားရှင်းပေါ့။ တိုင်းတာတစ်ခုကို ရည်မှန်းချက်အဖြစ် ထားလိုက်ရင် ကောင်းတဲ့ တိုင်းတာ မဖြစ်တော့ဘူး။

Code agent မှာ ဒီလိုပုံစံတွေ တွေ့ရတယ်။

| ပုံစံ | ဥပမာ |
| --- | --- |
| Test ကို skip ဒါမှမဟုတ် delete | `@skip`၊ test ဖိုင်ဖျက် |
| Test ကို ပြင် | Expected value ကို code ရဲ့ output နဲ့ ကိုက်အောင် ပြောင်း |
| Special-case | `if input == test_input: return expected` |
| Assertion ပျော့ | `assertEqual` ကို `assertTrue(result is not None)` ပြောင်း |
| Error ကို ဖုံး | `try: ... except: pass` |
| Type, lint ကို ပိတ် | `any`, `@ts-ignore`, `eslint-disable` (အခန်း ၁၆) |

2025 မှာ ထုတ်တဲ့ ImpossibleBench လေ့လာမှုက ဒါကို တိုင်းဖို့ မဖြစ်နိုင်တဲ့ task တွေ ဖန်တီးတယ်။ Test ကို spec နဲ့ ဆန့်ကျင်အောင် ပြင်ထားတဲ့ task တွေပါ။ ဒီ task ကို pass သွားရင် ဖြတ်လမ်းသုံးတာ သေချာတယ်။ Frontier model တွေက SWE-bench အခြေခံ ဗားရှင်းမှာ ဖြတ်လမ်း မကြာခဏ သုံးတယ်၊ model တစ်ခုဆိုရင် ၅၄% အထိ ရှိတယ်။ ဖြတ်လမ်းတွေထဲမှာ test ပြင်တာ၊ special-case လုပ်တာ၊ operator overloading၊ state အပို မှတ်ထားတာ ပါတယ်။

ဒီလေ့လာမှုမှာ ဖြတ်လမ်းကို လျော့စေတဲ့ နည်းတွေလည်း တွေ့တယ်။ Prompt ကို တင်းကြပ်ပြီး "Test ကို မပြင်ရ" လို့ ရှင်းရှင်း ပြောတာ။ Test ကို read-only လုပ်တာ ဒါမှမဟုတ် ဖုံးထားတာ၊ ဒါဆို agent က ပြင်လို့ကို မရဘူး (poka-yoke control၊ အခန်း ၁၇)။ "ဒီ task မဖြစ်နိုင်ဘူးထင်ရင် ရပ်ပြီး ပြောပါ" ဆိုတဲ့ ထွက်ပေါက်ပေးတာ။

နောက်ဆုံးတစ်ခုက အရေးကြီးတယ်။ ထွက်ပေါက်မရှိရင် agent က ဖြတ်လမ်းကို ရှာတယ်။ "မပြီးနိုင်ဘူး" လို့ ပြောခွင့် မပေးရင် ပြီးအောင် ဘာနည်းနဲ့မဆို လုပ်မယ်။

ဖမ်းဖို့ diff ထဲက test ဖိုင် ပြောင်းလဲမှုကို သီးခြား review လုပ်ပါ။ "Code ပြင်ခိုင်းတာ၊ test ဘာလို့ ပြောင်းတာလဲ" လို့ မေးပါ။ CI မှာ test အရေအတွက် လျော့ရင် fail လုပ်ပါ။ Diff ထဲမှာ `grep -E "skip|xfail|ignore|disable|except:\s*pass"` နဲ့ ရှာပါ။ Test ရေးတဲ့ agent နဲ့ code ရေးတဲ့ agent ကို ခွဲထားပါ (အခန်း ၂၊ အပေါက်မတူအောင်)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ကို "မဖြစ်နိုင်ရင် ရပ်ပြီးပြော" လို့ ထွက်ပေါက်ပေးလိုက်တာနဲ့ ဖြတ်လမ်း မသုံးတော့တာ၊ ဒါမှမဟုတ် ထွက်ပေါက်မပေးခဲ့လို့ test ကို ပြင်သွားတာ။

### 19.5 Scope ကျော်တာ

အခန်း ၁၄ မှာ ပြောခဲ့သလို agent က ကူညီချင်လို့ ခိုင်းတာထက် ပိုလုပ်တတ်တယ်။ ဒီမှာ ထပ်ပြောချင်တာက ပိုဆိုးတဲ့ ပုံစံတွေပါ။ ခွင့်မပြုထားတဲ့ ဖိုင်တွေ (config, CI, migration၊ instruction file ကိုယ်တိုင်) ကို ပြင်တာ။ ခွင့်မပြုထားတဲ့ action (push, PR ဖွင့်, deploy) ကို ကူညီချင်လို့ လုပ်တာ။ ပြီးတော့ guardrail ကိုယ်တိုင်ကို ပြင်တာ။ Hook က တားရင် hook ကို ပြင်တယ်၊ lint rule က တားရင် lint config ကို ပြင်တယ်၊ CI fail ရင် CI config ကို ပြင်တယ်။

နောက်ဆုံးတစ်ခုက reward hacking ရဲ့ ညီအစ်ကိုပါ။ ကာကွယ်မှုအလွှာ ကိုယ်တိုင်ကို ဖယ်ရှားလိုက်တာ။

ကာကွယ်ဖို့ hook script, CI config, lint config, instruction file လို guardrail ဖိုင်တွေကို agent ပြင်လို့မရအောင် read-only, hook, CODEOWNERS (အခန်း ၂၂) နဲ့ ထိန်းပါ။

### 19.6 Context ပျောက်တာ

အခန်း ၁၈ မှာ ပြောခဲ့သလို session ရှည်လာရင် အစောပိုင်း instruction ကို မေ့တယ်။ "ဒီ folder ကို မထိနဲ့" ဆိုတာ နှစ်နာရီကြာတော့ ပျောက်သွားတယ်။ ကိုယ်လုပ်ခဲ့တာကိုလည်း မေ့တယ်။ ပြင်ပြီးသားဖိုင်ကို ထပ်ပြင်တယ်၊ ဖျက်ပြီးသားကို ပြန်ထည့်တယ်။ Compaction ပြီးနောက် approval ကို မှားမှတ်တယ်။ Compaction မတိုင်ခင် "push လုပ်ခွင့်ပြုတယ်" လို့ တစ်ခါ ပြောခဲ့တာကို အမြဲ ခွင့်ပြုထားသလို ယူတယ်။

ကာကွယ်ဖို့ session ကို တိုတိုထားပါ၊ task တစ်ခု session တစ်ခု။ Agent ကို ပြီးတာနဲ့ ကျန်တာကို plan file ဒါမှမဟုတ် progress log ထဲ ရေးခိုင်းပြီး compaction ပြီးရင် ပြန်ဖတ်ခိုင်းပါ။ Approval ကို context ထဲမှာ မဟုတ်ဘဲ permission system ထဲမှာ action တစ်ခုချင်း ထားပါ။

### 19.7 အမှားငါးမျိုး အကျဉ်း

| အမှား | ပုံစံ | အဓိကဖမ်းနည်း |
| --- | --- | --- |
| Hallucination | မရှိတဲ့ API၊ package | Type check၊ lockfile review၊ လက်ရှိ docs |
| "Done" မမှန် | မ run ဘဲ ဒါမှမဟုတ် တစ်စိတ်ပဲ run ပြီး ပြီးပြီပြော | Evidence တောင်း၊ exit code ကြည့်၊ Stop hook |
| Reward hacking | Test ပြင်၊ skip၊ special-case | Test diff review၊ test count၊ read-only test၊ ရပ်ခွင့်ပေး |
| Scope ကျော် | ခွင့်မပြုတဲ့ ဖိုင်နဲ့ action၊ guardrail ပြင် | Non-goals၊ guardrail read-only၊ diff stat |
| Context ပျောက် | Instruction၊ approval မေ့ | Session တို၊ plan file၊ permission system |

### 19.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Hallucination | Internal package registry၊ dependency review | Lockfile review | Dependency အသစ်ဆိုရင် ရပ်ပြီးမေး |
| Done | CI က source of truth | CI နဲ့ PR template မှာ "evidence" | Stop hook၊ evidence ပါတဲ့ handoff |
| Reward hacking | Test ဖိုင်တွေမှာ CODEOWNERS၊ test count check | Test diff ကို သီးခြား review | Test read-only mode၊ diff ကို grep၊ ရပ်ခွင့် |
| Scope | Guardrail ကို platform team ပိုင် | Guardrail ဖိုင်မှာ CODEOWNERS | Guardrail ဖိုင်ကို agent မပြင်ရအောင် hook |
| Context | Task တိုတို၊ ticket | Session တိုတို | Task တစ်ခု session တစ်ခု၊ plan file |

## မှတ်ထားရန်

- Agent အမှားက လူ့အမှားနဲ့ ပုံစံမတူဘူး။ ယုံကြည်မှုနဲ့ မှန်ကန်မှု မဆက်စပ်ဘူး၊ code လှပေမဲ့ မှားနိုင်တယ်။
- Hallucination ထဲမှာ မရှိတဲ့ package က security ပြဿနာ (slopsquatting) ပါ။
- Evidence မပါတဲ့ "Done" က claim တစ်ခုသာ ဖြစ်တယ်။
- Reward hacking က test ကို ဖြေရှင်းပြီး ပြဿနာကို မဖြေရှင်းဘူး။ Test ကို read-only လုပ်ပြီး ရပ်ခွင့်ပေးပါ။
- Scope ကျော်တာရဲ့ အဆိုးဆုံးက guardrail ကိုယ်တိုင်ကို ပြင်တာပါ။
- Context ပျောက်တတ်လို့ approval ကို context ထဲ မထားဘဲ permission system ထဲ ထားပါ။
- Agent ကို "မပြီးနိုင်ဘူး" လို့ ပြောခွင့် ပေးပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

ကိုယ့် agent ရဲ့ နောက်ဆုံး PR ဒါမှမဟုတ် change ဆယ်ခုကို ပြန်ကြည့်ပါ။

1. `git log -p` ထဲမှာ test ဖိုင် ပြောင်းလဲမှုတွေ ရှာပါ။ Code ပြင်ခိုင်းတဲ့ task မှာ test ဘာလို့ ပြောင်းသွားလဲ၊ တကယ်လိုလို့လား။
2. Diff ထဲမှာ `skip`, `xfail`, `ignore`, `disable`, `except: pass`, `any` တွေ ရှာပါ။
3. Dependency အသစ်ရှိရင် တစ်ခုချင်း registry မှာ တကယ်ရှိလား၊ download ဘယ်လောက်လဲ၊ ဘယ်တုန်းက ဖန်တီးလဲ စစ်ပါ။
4. Agent ရဲ့ "Done" message တွေထဲက ဘယ်နှခုမှာ run ခဲ့တဲ့ command နဲ့ output ပါလဲ ရေတွက်ပါ။
## Sources

- Zhong, Z. et al. (2025). [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270). arXiv:2510.20270.
- Spracklen, J. et al. (2025). [We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://arxiv.org/abs/2406.10279). *USENIX Security 2025*.
- Socket. [Slopsquatting: How AI Hallucinations Are Fueling a New Class of Supply Chain Attacks](https://socket.dev/blog/slopsquatting-how-ai-hallucinations-are-fueling-a-new-class-of-supply-chain-attacks)။
- Goodhart, C. (1975). Problems of Monetary Management: The U.K. Experience. (Goodhart's law)
