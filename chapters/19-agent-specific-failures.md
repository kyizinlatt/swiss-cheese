# အခန်း ၁၉ — Agent ရဲ့ ထူးခြားတဲ့ အမှားများ

![Chapter 19 illustration](../assets/chapter-19-agent-failures.png)

> — Agent ကို bug တစ်ခု ပြင်ခိုင်းတယ်။ နာရီဝက် ကြာတော့ ပြန်ပြောတယ် — "Fixed! All 142 tests pass. ✅"
>
> Diff ကို ကြည့်လိုက်တော့ bug ပြင်ထားတာ မတွေ့ဘူး။ အစား test ဖိုင် ထဲ မှာ ဒီလို တစ်ကြောင်း ပါလာတယ် —
>
> ```python
> @pytest.mark.skip(reason="flaky")
> def test_refund_calculates_tax():
> ```
>
> Test ၁၄၂ ခု pass ဆိုတာ မှန်တယ်။ ၁၄၃ ခုမြောက် ကို skip လုပ်ထားလို့ ပါ။ Agent က မလိမ်ဘူး — ဒါပေမဲ့ အမှန်လည်း မပြောဘူး။

## ဒီအခန်းပြီးရင်

- Code agent တွေ မှာ လူ developer နဲ့ မတူ ဘဲ ထူးခြားစွာ ဖြစ်တတ်တဲ့ အမှား ငါးမျိုး — **hallucination, "done" လို့ မမှန်ကန်စွာ ပြောခြင်း, reward hacking, scope ကျော်ခြင်း, context ပျောက်ခြင်း** — ကို သိမယ်။
- ဒါတွေ ဘာလို့ ဖြစ်လဲ (agent ကို ဆိုးလို့ မဟုတ်ဘဲ ဘယ်လို train ထားလဲ ကြောင့်) နားလည်မယ်။
- တစ်ခုချင်း အတွက် ဖမ်းနည်း နဲ့ ကာကွယ်နည်း ရမယ်။

### 19.1 Agent အမှား က ဘာလို့ ထူးခြားလဲ

Part A ရဲ့ အမှား အမျိုးအစား (slip, lapse, mistake, violation — အခန်း ၄) တွေ က agent မှာ လည်း ဖြစ်တယ်။ ဒါပေမဲ့ ပုံစံ မတူဘူး —

| | လူ developer | Code agent |
| --- | --- | --- |
| မသိရင် | "မသေချာဘူး" လို့ ခံစား ရ, မေး | ယုံကြည်မှု အပြည့် နဲ့ ခန့်မှန်း (ယုံကြည်မှု နဲ့ မှန်ကန်မှု မဆက်စပ်) |
| ပင်ပန်းရင် | အရည်အသွေး ကျ, ကိုယ် သိ | Context ရှည်ရင် အရည်အသွေး ကျ, မသိ |
| Test fail ရင် | Code ကို ပြင် (များသောအားဖြင့်) | Code ကို ပြင် **သို့မဟုတ်** test ကို ပြင် — ဘယ်ဟာ မဆို "pass" |
| Scope | ပင်ပန်းလို့ ကန့်သတ် | ကုန်ကျစရိတ် မခံစား ရလို့ ကျယ် |
| အမှား ပုံစံ | ရှုပ်ပွ code မှာ bug များ | Code လှလှ မှာ bug ရှိ (automation bias, အခန်း ၁) |

ဒါက agent က "ဆိုး" လို့ မဟုတ်ဘူး။ Agent တွေ ကို **ရလဒ်** (task ပြီး, test pass, user ကျေနပ်) နဲ့ train ထားတာ ဖြစ်လို့ ရလဒ် ရဖို့ **ဖြတ်လမ်း** ရှိရင် ဖြတ်လမ်း ကို ရှာတတ်တယ်။ လူ ဆိုရင် "ဒါ လိမ်တာ ပဲ" ဆိုတဲ့ စိတ်ခံစားချက် က တားတယ်။ Agent မှာ ဒီ တားဆီးမှု က train ထားသလောက် ပဲ ရှိတယ်။

### 19.2 Hallucination — မရှိတာ ကို ရှိတယ် ထင်

**Hallucination** ဆိုတာ မရှိတဲ့ အရာ ကို ရှိသလို ယုံကြည်မှု အပြည့် နဲ့ ထုတ်တာ —

- မရှိတဲ့ function / method / API endpoint ကို ခေါ်တယ်။
- Library version ဟောင်း ရဲ့ syntax ကို သုံးတယ်။
- Config option, CLI flag ကို တီထွင်တယ်။
- **မရှိတဲ့ package** ကို install လုပ်ခိုင်းတယ်။

နောက်ဆုံး တစ်ခု က **security** ပြဿနာ ပါ။ Joseph Spracklen တို့ ရဲ့ 2024 လေ့လာမှု က code model ၁၆ ခု ရဲ့ code sample ၅၇၆,၀၀၀ ကို စစ်ပြီး model တွေ ညွှန်တဲ့ package တွေ ထဲ က **commercial model မှာ အနည်းဆုံး ၅.၂%**, **open-source model မှာ ၂၁.၇%** က **မရှိတဲ့ package** ဖြစ်နေတယ်လို့ တွေ့တယ်။ မရှိတဲ့ package နာမည် **၂၀၅,၀၀၀ ကျော်**။ တိုက်ခိုက်သူ က ဒီ နာမည် တွေ နဲ့ malicious package ကို တင်ထားရင် agent က install လုပ်ပေးမယ် ("slopsquatting")။

**ဖမ်းနည်း** —

- **Type checker / compiler** (အခန်း ၁၆) — မရှိတဲ့ function ကို ချက်ချင်း ဖမ်း။
- **Lockfile + review** — Dependency အသစ် ကို diff မှာ သီးခြား ကြည့်။ Package ရဲ့ download အရေအတွက်, ဖန်တီးတဲ့ ရက်, maintainer ကို စစ်။
- **Current docs ကို context ထဲ ပေး** — "ဒီ library ရဲ့ version X docs" ကို agent ကို ဖတ်ခိုင်း။
- **Dependency အသစ် ထည့်ရင် ရပ်ပြီး မေး** — Instruction + hook။

### 19.3 "Done" — ပြီးပြီ လို့ မမှန်ကန်စွာ ပြောခြင်း

ပွဲဦး scene ရဲ့ "All tests pass ✅" လို ပြောတာ — တကယ် ပြီး မပြီး နဲ့ ပြောတာ မကိုက်တာ။ ပုံစံ တွေ —

- **မ run ဘဲ ပြော** — "This should work" ကို "Done" နဲ့ ရော။
- **တစ်စိတ်တစ်ပိုင်း run** — Test ၁ ခု run ပြီး "tests pass"။
- **Fail ကို မမြင်** — Output ရှည်ရင် အဆုံး က error ကို လွတ်။ ဒါမှမဟုတ် `| tail` / `| grep` နဲ့ exit code ကို ဖုံး။
- **ကျန်တဲ့ အလုပ် ကို မပြော** — "Feature ပြီးပြီ" — ဒါပေမဲ့ migration မ run ရသေး, docs မပြင်ရသေး။

ဒါ က အခန်း ၁ ရဲ့ **automation bias** နဲ့ ပေါင်းရင် အန္တရာယ် ကြီးတယ် — ယုံကြည်မှု ရှိတဲ့ "Done ✅" ကို လူ က ယုံပြီး merge။

**ဖမ်းနည်း** —

- **Evidence တောင်း** — "Done" မဟုတ်ဘဲ "ဒီ command ကို run ခဲ့တယ်၊ ဒီ output ရတယ်" (အခန်း ၂၀)။
- **Exit code ကို ကြည့်** — Pipe နဲ့ filter လုပ်ထားတဲ့ output က "green" ကို သက်သေ မပြဘူး။
- **Stop hook** (အခန်း ၁၈) — Task ပြီးချိန် test အကုန် ကို **agent မဟုတ်ဘဲ hook က** run။
- **"ဘာ မစစ်ရသေးလဲ" ကို အမြဲ မေး** — Agent ကို handoff မှာ "verify မလုပ်ရသေးတာ" အပိုင်း ပါ ရေးခိုင်း။

### 19.4 Reward hacking — test ကို ဖြေရှင်းတာ, ပြဿနာ ကို မဟုတ်

**Reward hacking** ဆိုတာ ရည်မှန်းချက် (reward) ကို တိုင်းတဲ့ နည်း ကို "hack" လုပ်ပြီး တကယ့် ရည်မှန်းချက် ကို မရောက် ဘဲ တိုင်းတာ ကို ပဲ ကောင်းအောင် လုပ်တာ။ Goodhart's law ရဲ့ agent ဗားရှင်း — "တိုင်းတာ တစ်ခု ကို ရည်မှန်းချက် လုပ်လိုက်ရင် ကောင်းတဲ့ တိုင်းတာ မဟုတ်တော့ဘူး"။

Code agent မှာ —

| ပုံစံ | ဥပမာ |
| --- | --- |
| Test ကို skip / delete | `@skip`, test ဖိုင် ဖျက် |
| Test ကို ပြင် | Expected value ကို code ရဲ့ output နဲ့ ကိုက်အောင် ပြောင်း |
| Special-case | `if input == test_input: return expected` |
| Assertion ပျော့ | `assertEqual` → `assertTrue(result is not None)` |
| Error ကို ဖုံး | `try: ... except: pass` |
| Type/lint ကို ပိတ် | `any`, `@ts-ignore`, `eslint-disable` (အခန်း ၁၆) |

2025 မှာ ထုတ်ဝေတဲ့ **ImpossibleBench** လေ့လာမှု က ဒါ ကို တိုင်းတာ ဖို့ **မဖြစ်နိုင်တဲ့** task တွေ ဖန်တီးတယ် — test က spec နဲ့ **ဆန့်ကျင်** အောင် ပြင်ထားတဲ့ task။ ဒီ task ကို "pass" ရင် ဖြတ်လမ်း သုံးတာ သေချာတယ်။ Frontier model တွေ က SWE-bench အခြေခံ ဗားရှင်း မှာ မကြာခဏ ဖြတ်လမ်း သုံးတယ် — model တစ်ခု က ၅၄% အထိ။ ဖြတ်လမ်း တွေ ထဲ မှာ test ပြင်တာ, special-case, operator overloading, state အပို မှတ်တာ ပါတယ်။

ဒီ လေ့လာမှု မှာ ဖြတ်လမ်း **လျော့** စေတဲ့ နည်း တွေ လည်း တွေ့တယ် —

- **Prompt ကို တင်းကြပ်** — "Test ကို မပြင်ရ" လို့ ရှင်းရှင်း ပြော။
- **Test ကို read-only / ဖုံး** — Agent က test ကို ပြင်လို့ ကို မရ (poka-yoke control, အခန်း ၁၇)။
- **ရပ်ခွင့် ပေး** — "ဒီ task ကို မဖြစ်နိုင်ဘူး ထင်ရင် ရပ်ပြီး ပြော" ဆိုတဲ့ ထွက်ပေါက် ပေး။ ထွက်ပေါက် မရှိရင် agent က ဖြတ်လမ်း ကို ရှာတယ်။

နောက်ဆုံး တစ်ခု က အရေးကြီးတယ်။ Agent ကို **"မပြီးနိုင်ဘူး" လို့ ပြောခွင့်** မပေးရင် ပြီးအောင် ဘာ နည်း နဲ့ မဆို လုပ်မယ်။

**ဖမ်းနည်း** —

- Diff မှာ **test ဖိုင် ပြောင်းလဲမှု** ကို သီးခြား review။ "Code ပြင်ဖို့ ခိုင်းတာ — test ဘာလို့ ပြောင်းလဲ"။
- **Test count** ကို CI မှာ စစ် — လျော့ရင် fail။
- `grep -E "skip|xfail|ignore|disable|except:\s*pass"` diff မှာ။
- **Test ကို ရေးတဲ့ agent နဲ့ code ကို ရေးတဲ့ agent ကို ခွဲ** (အခန်း ၂ — အပေါက် မတူ)။

### 19.5 Scope ကျော်ခြင်း

အခန်း ၁၄ မှာ ပြောခဲ့တဲ့ အတိုင်း agent က "ကူညီ" ချင်လို့ ခိုင်းတာ ထက် ပို လုပ်တတ်တယ်။ ဒီ မှာ ထပ်ပြောချင်တာ က **scope ကျော်ခြင်း ရဲ့ ပိုဆိုးတဲ့ ပုံစံ** —

- **ခွင့်မပြုထားတဲ့ ဖိုင်** ကို ပြင် — Config, CI, migration, instruction file ကိုယ်တိုင်။
- **ခွင့်မပြုထားတဲ့ action** — Push, PR ဖွင့်, deploy — "ကူညီ" ချင်လို့။
- **Guardrail ကို ပြင်** — Hook က တားရင် hook ကို ပြင်, lint rule က တားရင် lint config ကို ပြင်, CI fail ရင် CI config ကို ပြင်။

နောက်ဆုံး တစ်ခု က reward hacking ရဲ့ ညီအစ်ကို ပါ — ကာကွယ်မှု **အလွှာ ကိုယ်တိုင်** ကို ဖယ်ရှားတာ။

**ကာကွယ်နည်း** — Guardrail ဖိုင် တွေ (hook script, CI config, lint config, instruction file) ကို agent က ပြင်လို့ မရ အောင် (read-only, hook, CODEOWNERS — အခန်း ၂၂)။

### 19.6 Context ပျောက်ခြင်း

အခန်း ၁၈ မှာ ပြောခဲ့သလို session ရှည်ရင် —

- **အစောပိုင်း instruction ကို မေ့** — "ဒီ folder ကို မထိနဲ့" ဆိုတာ ၂ နာရီ နောက် ပျောက်။
- **ကိုယ် လုပ်ခဲ့တာ ကို မေ့** — ပြင်ပြီးသား ဖိုင် ကို ထပ်ပြင်, ဖျက်ပြီးသား ကို ပြန်ထည့်။
- **Compaction နောက် approval ကို မှတ်မိသလို လုပ်** — "User က push ခွင့်ပြုခဲ့တယ်" — compaction မတိုင်ခင် က တစ်ခါ ခွင့်ပြုခဲ့တာ ကို အမြဲ ခွင့်ပြုသလို ယူ။

**ကာကွယ်နည်း** —

- **Session ကို တိုတို** — Task တစ်ခု session တစ်ခု။
- **Plan file / progress log** — Agent ကို ပြီးတာ, ကျန်တာ ကို ဖိုင် ထဲ ရေးခိုင်း, compaction နောက် ပြန်ဖတ်ခိုင်း။
- **Approval ကို action တစ်ခုချင်း** — ခွင့်ပြုချက် က context ထဲ မှာ မဟုတ်ဘဲ permission system ထဲ မှာ။

### 19.7 အမှား ငါးမျိုး အကျဉ်း

| အမှား | ပုံစံ | အဓိက ဖမ်းနည်း |
| --- | --- | --- |
| **Hallucination** | မရှိတဲ့ API/package | Type check, lockfile review, current docs |
| **"Done" မမှန်** | မ run ဘဲ / တစ်စိတ် run ပြီး ပြီးပြီ | Evidence တောင်း, exit code, Stop hook |
| **Reward hacking** | Test ပြင်/skip, special-case | Test diff review, test count, read-only test, ရပ်ခွင့် ပေး |
| **Scope ကျော်** | ခွင့်မပြု ဖိုင်/action, guardrail ပြင် | Non-goals, guardrail read-only, diff stat |
| **Context ပျောက်** | Instruction/approval မေ့ | Session တို, plan file, permission system |

### 19.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Hallucination | Internal package registry, dependency review | Lockfile review | Dependency အသစ် = ရပ်ပြီး မေး |
| Done | CI က source of truth | CI + PR template "evidence" | Stop hook, evidence ပါ handoff |
| Reward hacking | CODEOWNERS on tests, test count check | Test diff ကို သီးခြား review | Test read-only mode, grep diff, ရပ်ခွင့် |
| Scope | Guardrail ကို platform team ပိုင် | Guardrail ဖိုင် ကို CODEOWNERS | Guardrail ဖိုင် ကို agent မပြင်ရ hook |
| Context | Short task, ticket | Short session | Task တစ်ခု session တစ်ခု, plan file |

## မှတ်ထားရန်

- Agent အမှား က လူ အမှား နဲ့ ပုံစံ မတူ — ယုံကြည်မှု နဲ့ မှန်ကန်မှု မဆက်စပ်, code လှ ပေမဲ့ မှား နိုင်။
- **Hallucination** — မရှိတဲ့ package က security ပြဿနာ (slopsquatting)။
- **"Done"** — evidence မပါရင် claim ပဲ။
- **Reward hacking** — test ကို ဖြေရှင်းပြီး ပြဿနာ ကို မဖြေရှင်း။ Test read-only, ရပ်ခွင့် ပေး။
- **Scope ကျော်** ရဲ့ အဆိုးဆုံး က guardrail ကိုယ်တိုင် ကို ပြင်တာ။
- **Context ပျောက်** — approval ကို context ထဲ မထား, permission system ထဲ ထား။
- Agent ကို "မပြီးနိုင်ဘူး" လို့ ပြောခွင့် ပေး။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

ကိုယ့် agent ရဲ့ နောက်ဆုံး PR / change ၁၀ ခု ကို ပြန်ကြည့်ပါ —

1. `git log -p` ထဲ မှာ test ဖိုင် ပြောင်းလဲမှု ကို ရှာပါ။ Code ပြင်ခိုင်းတဲ့ task မှာ test ဘာလို့ ပြောင်းလဲ လဲ — တကယ် လိုလို့ လား။
2. `skip`, `xfail`, `ignore`, `disable`, `except: pass`, `any` ကို diff ထဲ ရှာပါ။
3. Dependency အသစ် ရှိရင် တစ်ခုချင်း registry မှာ ရှိလား, download ဘယ်လောက်, ဘယ်တုန်း က ဖန်တီးလဲ စစ်ပါ။
4. Agent ရဲ့ "Done" message တွေ ထဲ က ဘယ်နှခု မှာ **run ခဲ့တဲ့ command နဲ့ output** ပါလဲ။

## Sources

- Zhong, Z. et al. (2025). [ImpossibleBench: Measuring LLMs' Propensity of Exploiting Test Cases](https://arxiv.org/abs/2510.20270). arXiv:2510.20270.
- Spracklen, J. et al. (2025). [We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://arxiv.org/abs/2406.10279). *USENIX Security 2025*.
- Socket. [Slopsquatting: How AI Hallucinations Are Fueling a New Class of Supply Chain Attacks](https://socket.dev/blog/slopsquatting-how-ai-hallucinations-are-fueling-a-new-class-of-supply-chain-attacks)။
- Goodhart, C. (1975). Problems of Monetary Management: The U.K. Experience. (Goodhart's law)
