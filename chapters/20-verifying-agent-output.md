# အခန်း ၂၀ — Agent output ကို ယုံကြည်ရမလား စစ်ခြင်း

![Chapter 20 illustration](../assets/chapter-20-verify-agent-output.png)

> — Agent နှစ်ခု ရဲ့ ပြန်စာ ကို နှိုင်းယှဉ် ကြည့်ပါ။
>
> **Agent A**: "Refund bug ကို ပြင်ပြီးပါပြီ။ Tax calculation ကို ပြင်ထားပြီး test အားလုံး pass ပါတယ်။ ✅"
>
> **Agent B**: "`refund.py:84` မှာ tax ကို discount မတိုင်ခင် တွက်နေတာ ကို discount ပြီးမှ တွက်အောင် ပြင်ထားပါတယ်။ `pytest tests/test_refund.py` run တော့ 12 passed (exit 0)။ Test အသစ် `test_refund_tax_after_discount` ထည့်ထားပြီး ပြင်ခင် code မှာ fail, ပြင်ပြီး pass ဖြစ်တာ စစ်ထားပါတယ်။ **မစစ်ရသေးတာ** — currency မတူတဲ့ refund (ဒီ repo မှာ test data မရှိ)။"
>
> နှစ်ခု လုံး မှန်နိုင်တယ်။ ဒါပေမဲ့ ဘယ်ဟာ ကို **စစ်လို့ ရ** လဲ။

## ဒီအခန်းပြီးရင်

- **Claim** (ပြောချက်) နဲ့ **evidence** (သက်သေ) ကို ခွဲတတ်မယ်။
- Agent ကိုယ်တိုင် စစ်ခြင်း (self-verification) ရဲ့ အကန့်အသတ် ကို နားလည်မယ်။
- ဒုတိယ agent review ကို ဘယ်လို ထိရောက် အောင် လုပ်မလဲ သိမယ်။
- Agent output ကို ဘယ်လောက် စစ်ရမလဲ — risk နဲ့ ချိန်တတ်မယ်။

### 20.1 Claim နဲ့ evidence

ပွဲဦး scene ရဲ့ Agent A က **claim** ပဲ ပေးတယ်။ Agent B က **evidence** ပေးတယ်။

| Claim | Evidence |
| --- | --- |
| "ပြင်ပြီးပါပြီ" | ဘယ် ဖိုင်, ဘယ် စာကြောင်း, ဘာ ပြောင်းလဲ |
| "Test pass ပါတယ်" | ဘယ် command, ဘယ် output, exit code |
| "အလုပ် လုပ်ပါတယ်" | ဘယ်လို စမ်းခဲ့လဲ (manual step, screenshot, URL) |
| "Bug ရှိတော့ မှာ မဟုတ်ပါဘူး" | Bug ကို ပြန်ဖြစ်အောင် လုပ်တဲ့ test — ပြင်ခင် fail, ပြင်ပြီး pass |
| (မပြော) | **ဘာ မစစ်ရသေးလဲ** |

Evidence ရဲ့ အဓိက ဂုဏ်သတ္တိ — **တခြားသူ က ပြန်စစ်လို့ ရ** တယ်။ Command ကို ကိုယ်တိုင် run ကြည့်လို့ ရတယ်, ဖိုင် ကို ဖွင့်ကြည့်လို့ ရတယ်။ Claim ကို ယုံရုံ ပဲ ရှိတယ်။

ဒါ အခန်း ၁ ရဲ့ automation bias ကို တိုက်ခိုက်တဲ့ နည်း ပါ — ယုံကြည်မှု ရှိတဲ့ စကား (✅) ကို မယုံဘဲ **စစ်လို့ ရတဲ့ အချက်** ကို တောင်း။

### 20.2 "Bug ကို အရင် ပြန်ဖြစ်အောင်"

Agent B ရဲ့ evidence ထဲ မှာ အရေးကြီးဆုံး က — "**ပြင်ခင် code မှာ fail, ပြင်ပြီး pass**"။

ဘာလို့ လဲ ဆိုတော့ test တစ်ခု pass တာ က —

- Code မှန်လို့ pass တာ **ဖြစ်နိုင်တယ်**။
- Test က ဘာမှ မစစ်လို့ pass တာ **ဖြစ်နိုင်တယ်** (assertion ပျော့, mock လွန်)။
- Test က bug နဲ့ မဆိုင်တာ ကို စစ်နေလို့ pass တာ **ဖြစ်နိုင်တယ်**။

**ပြင်ခင် fail** ဖြစ်မှ test က bug ကို **တကယ် ဖမ်းနိုင်** ကြောင်း သက်သေ ပြတယ်။ ဒါကို "red → green" (test-driven development ရဲ့ အခြေခံ) လို့ ခေါ်တယ်။

Agent ကို bug ပြင်ခိုင်းရင် —

```text
1. Bug ကို ပြန်ဖြစ်စေတဲ့ test ကို အရင် ရေးပါ။ Run ပြီး fail ဖြစ်ကြောင်း ပြပါ (output)။
2. Code ကို ပြင်ပါ။ Test ကို မပြင်ပါနဲ့။
3. Test ကို ထပ် run ပြီး pass ဖြစ်ကြောင်း ပြပါ (output)။
4. Test suite အကုန် run ပြီး exit code ပြပါ။
5. မစစ်ရသေးတာ ကို ရေးပါ။
```

### 20.3 Agent ကိုယ်တိုင် စစ်ခြင်း — အကန့်အသတ်

"ပြီးရင် ကိုယ့်ဘာသာ ပြန်စစ်ပါ" လို့ agent ကို ခိုင်းတာ အသုံးဝင်လား။

**အသုံးဝင်တဲ့ နေရာ** — **ပြင်ပ feedback** ရှိရင်။ Test run, type check, lint, app ကို ဖွင့်ကြည့် — ဒါတွေ က agent ရဲ့ **ခေါင်း အပြင်** က အချက်အလက်။ Agent က error ကို ဖတ်ပြီး ပြင်နိုင်တယ်။ ဒါ ကောင်းကောင်း အလုပ် ဖြစ်တယ်။

**အသုံး မဝင်တဲ့ နေရာ** — **ပြင်ပ feedback မရှိ** ဘဲ "ပြန်ဖတ်ပြီး မှန်လား စစ်"။ 2023 မှာ Jie Huang တို့ ရဲ့ "Large Language Models Cannot Self-Correct Reasoning Yet" လေ့လာမှု က ပြင်ပ feedback မပါဘဲ model ကို ကိုယ့် အဖြေ ကို ပြန်စစ်ခိုင်းရင် reasoning task တွေ မှာ အဖြေ **မကောင်းလာ** တတ်ဘဲ တခါတလေ **ပိုဆိုး** သွားတယ်လို့ တွေ့တယ် — မှန်တဲ့ အဖြေ ကို မှားအောင် ပြောင်းတာ ပါ ပါတယ်။

ဒါ က လူ အတွက် လည်း မှန်တယ် — ကိုယ့်စာ ကိုယ် proofread လုပ်ရင် ရေးချင်ခဲ့တာ ကို ဖတ်မိတယ် (အခန်း ၁)။ Agent လည်း ကိုယ့် reasoning ကို ပြန်ဖတ်ရင် အဲဒီ reasoning ကို ပဲ ထပ်ယုံတယ်။

**စည်းမျဉ်း** — Self-verification က **ပြင်ပ tool** (test, type, run) ကို သုံးမှ ချပ် တစ်ချပ် ဖြစ်တယ်။ "ပြန်ဖတ်ကြည့်" ရုံ ဆိုရင် ချပ် မဟုတ်ဘူး။

### 20.4 ဒုတိယ agent review

Agent တစ်ခု ရေး၊ နောက် agent တစ်ခု review — ဒါ က ဒုတိယ လူ (အခန်း ၁) ကို agent နဲ့ ဖန်တီးတာ။ ဒါပေမဲ့ အခန်း ၂ ရဲ့ **အပေါက် တူ** ပြဿနာ ရှိတယ် —

- **Model တူ** — Blind spot တူ နိုင်တယ်။ Training data တူ၊ ထင်မြင်ချက် တူ။
- **Self-preference** — Arjun Panickssery တို့ ရဲ့ 2024 လေ့လာမှု "LLM Evaluators Recognize and Favor Their Own Generations" က model တွေ က **ကိုယ် ရေးတဲ့ စာ ကို မှတ်မိပြီး ပိုကောင်း တယ်လို့ အမှတ် ပေး** တတ်တယ်လို့ တွေ့တယ်။
- **Context တူ** — Session တူ မှာ review ခိုင်းရင် ရေးတုန်း က ဆင်ခြေ တွေ context ထဲ ရှိနေတယ်။
- **Sycophancy** — "ဒီ code ကောင်းလား" မေးရင် ကောင်းတယ် ဘက် ယိမ်းတယ် (အခန်း ၁၂)။

**ထိရောက်တဲ့ ဒုတိယ review** —

| | အားနည်း | အားကောင်း |
| --- | --- | --- |
| Session | ရေးတဲ့ session တူ | Session သစ် (context ရှင်း) |
| Model | တူ | ဖြစ်နိုင်ရင် မတူ |
| Input | "ဒီ code ကို review လုပ်" | Diff + **မူလ requirement** + acceptance criteria |
| မေးခွန်း | "ကောင်းလား" | "ဒီ diff က requirement ရဲ့ ဘယ် အချက် ကို မဖြည့်ဘူးလဲ"၊ "bug ၃ ခု ရှာ" |
| Output | Prose | Finding တစ်ခုချင်း — ဖိုင်:စာကြောင်း, ဘာ ချိုး, ဘယ် input က မှားတဲ့ result ပေး |
| Code ကို run | မ run | Test ရေး၊ run ပြီး finding ကို သက်သေ ပြ |

နောက်ဆုံး အချက် — **finding ကိုလည်း evidence နဲ့**။ Reviewer agent က "ဒီ မှာ race condition ဖြစ်နိုင်တယ်" လို့ ပြောရုံ ဆိုရင် claim ပဲ။ "ဒီ test က fail တယ်" ဆိုရင် evidence။ Reviewer agent ရဲ့ finding တွေ ထဲ မှာ မှားတာ (false positive) လည်း ရှိတယ် — finding တိုင်း ကို မယုံဘဲ စစ်။

### 20.5 ဘယ်လောက် စစ်ရမလဲ

Agent output တိုင်း ကို အပြည့် စစ်ရင် agent သုံးတဲ့ အကျိုး ပျောက်တယ်။ အခန်း ၄ နဲ့ ၁၁ ရဲ့ တံခါး နဲ့ ချိန် —

| Change | စစ်နည်း |
| --- | --- |
| ခဲတံ (docs, UI copy, test အသစ်, refactor + test ရှိ) | CI green + diff ကို skim |
| ဘောပင် (feature, bug fix, API) | Evidence ပါ handoff + diff ကို ဖတ် + ကိုယ်တိုင် တစ်ခါ စမ်း |
| တက်တူး (auth, ငွေ, data model, migration, security, deploy config) | အထက် အကုန် + ဒုတိယ review (session/model သစ်) + လူ က စာကြောင်း တိုင်း ဖတ် + staging မှာ စမ်း |

**Risk signal** — ဒီ ဟာ တွေ ပါရင် အဆင့် တက်ပြီး စစ် —

- Test ဖိုင် ပြောင်းလဲမှု (အခန်း ၁၉)
- Dependency အသစ်
- `any`, `ignore`, `skip`, `except: pass`
- Guardrail ဖိုင် (CI, hook, lint config)
- Diff က မျှော်လင့်တာ ထက် ကြီး
- Agent က "should", "probably", "I believe" သုံး

### 20.6 Handoff ပုံစံ

Agent ရဲ့ "ပြီးပြီ" message ကို ဒီ ပုံစံ နဲ့ ရေးခိုင်း —

```markdown
## ပြောင်းလဲမှု
- `refund.py:84` — tax ကို discount ပြီးမှ တွက်

## စစ်ခဲ့တာ (command → result)
- `pytest tests/test_refund.py::test_refund_tax_after_discount` → ပြင်ခင် FAILED, ပြင်ပြီး PASSED
- `pytest` → 143 passed, exit 0
- `mypy src/` → Success, exit 0

## မစစ်ရသေးတာ
- Currency မတူတဲ့ refund — test data မရှိ

## ယူဆချက်
- Discount က tax မပါတဲ့ ဈေး ပေါ် တွက်တယ် လို့ ယူဆ (requirement မှာ မရှင်း)
```

"မစစ်ရသေးတာ" နဲ့ "ယူဆချက်" က အရေးအကြီးဆုံး ပါ — အခန်း ၁ ရဲ့ **absence error** (မရှိတာ ကို မမြင်) ကို ကာကွယ်တယ်။ Reviewer က ဒီ အပိုင်း နှစ်ခု ကို အရင် ဖတ်။

### 20.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Evidence | CI artifact, PR template | PR template "How tested" | Handoff ပုံစံ (§20.6) ကို instruction မှာ |
| Self-verify | Agent ကို test/type/lint loop | Agent loop + CI | Agent loop + Stop hook |
| ဒုတိယ review | AI reviewer + လူ reviewer | AI reviewer | Session သစ်/model မတူ review + ကိုယ် |
| Risk-based | Change type အလိုက် review level | တက်တူး = senior review | တက်တူး = နောက်နေ့ ကိုယ်တိုင် စာကြောင်း တိုင်း |

## မှတ်ထားရန်

- **Claim ≠ evidence**။ Evidence = တခြားသူ ပြန်စစ်လို့ ရ — command, output, exit code, ဖိုင်:စာကြောင်း။
- Bug fix — **ပြင်ခင် fail, ပြင်ပြီး pass** ဖြစ်မှ test က bug ကို ဖမ်းကြောင်း သက်သေ။
- Self-verification က **ပြင်ပ tool** နဲ့ မှ ချပ် ဖြစ်တယ်။ "ပြန်ဖတ်" ရုံ က reasoning ကို မကောင်းစေဘူး။
- ဒုတိယ agent review — session သစ်, model မတူ, မူလ requirement ပေး, finding ကို evidence နဲ့။ Self-preference နဲ့ sycophancy ကို သတိထား။
- စစ်တဲ့ ပမာဏ ကို risk နဲ့ ချိန်။ Risk signal တွေ့ရင် အဆင့် တက်။
- Handoff မှာ **မစစ်ရသေးတာ** နဲ့ **ယူဆချက်** ပါရမယ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. §20.6 handoff ပုံစံ ကို ကိုယ့် agent instruction file ထဲ ထည့်ပါ။
2. နောက် bug fix ကို §20.2 ရဲ့ step ငါးခု နဲ့ ခိုင်းကြည့်ပါ။ "ပြင်ခင် fail" ကို agent က တကယ် ပြလား။
3. Agent ရေးထားတဲ့ PR တစ်ခု ကို session သစ် မှာ "ဒီ diff နဲ့ ဒီ requirement — requirement ရဲ့ ဘယ် အချက် ကို မဖြည့်ဘူးလဲ၊ bug ၃ ခု ရှာ၊ တစ်ခုချင်း ကို test နဲ့ သက်သေ ပြ" လို့ review ခိုင်းပါ။ Finding တွေ ထဲက ဘယ်နှခု က တကယ် မှန်လဲ။

## Sources

- Huang, J. et al. (2024). [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798). *ICLR 2024*.
- Panickssery, A., Bowman, S. R. & Feng, S. (2024). [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076). arXiv:2404.13076.
- Beck, K. (2002). *Test Driven Development: By Example*. Addison-Wesley.
