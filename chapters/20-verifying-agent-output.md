# အခန်း ၂၀ — Agent output ကို ယုံကြည်ရမလား စစ်ခြင်း

![Chapter 20 illustration](../assets/chapter-20-verify-agent-output.png)

> Agent နှစ်ခုရဲ့ ပြန်စာကို နှိုင်းယှဉ်ကြည့်ပါ။
>
> Agent A: "Refund bug ကို ပြင်ပြီးပါပြီ။ Tax calculation ကို ပြင်ထားပြီး test အားလုံး pass ပါတယ်။"
>
> Agent B: "`refund.py:84` မှာ tax ကို discount မတိုင်ခင် တွက်နေတာကို discount ပြီးမှ တွက်အောင် ပြင်ထားပါတယ်။ `pytest tests/test_refund.py` run တော့ 12 passed (exit 0)။ Test အသစ် `test_refund_tax_after_discount` ထည့်ထားပြီး ပြင်ခင် code မှာ fail၊ ပြင်ပြီး pass ဖြစ်တာ စစ်ထားပါတယ်။ မစစ်ရသေးတာက currency မတူတဲ့ refund ပါ (ဒီ repo မှာ test data မရှိလို့)။"
>
> နှစ်ခုလုံး မှန်နိုင်တယ်။ ဒါပေမဲ့ ဘယ်ဟာကို စစ်လို့ရလဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ရဲ့ "ပြီးပြီ" ကို ယုံပြီး merge လုပ်ခဲ့လို့ နောက်မှ ပြန်ပြင်ရတာ၊ ဒါမှမဟုတ် evidence တောင်းလိုက်လို့ ပြဿနာကို အချိန်မီ မိခဲ့တာ။

## ဒီအခန်းပြီးရင်

- Claim (ပြောချက်) နဲ့ evidence (သက်သေ) ကို ခွဲတတ်မယ်။
- Agent က ကိုယ့်ဘာသာ ပြန်စစ်တာ (self-verification) ရဲ့ အကန့်အသတ်ကို နားလည်မယ်။
- ဒုတိယ agent review ကို ဘယ်လို ထိရောက်အောင် လုပ်မလဲ သိမယ်။
- Agent output ကို ဘယ်လောက်စစ်ရမလဲ ဆိုတာ risk နဲ့ ချိန်တတ်မယ်။

### 20.1 Claim နဲ့ evidence

အစက Agent A က claim ပဲ ပေးတယ်။ Agent B က evidence ပေးတယ်။

| Claim | Evidence |
| --- | --- |
| "ပြင်ပြီးပါပြီ" | ဘယ်ဖိုင်၊ ဘယ်စာကြောင်း၊ ဘာပြောင်းလဲ |
| "Test pass ပါတယ်" | ဘယ် command၊ ဘယ် output၊ exit code |
| "အလုပ်လုပ်ပါတယ်" | ဘယ်လို စမ်းခဲ့လဲ (manual step, screenshot, URL) |
| "Bug ရှိတော့မှာ မဟုတ်ပါဘူး" | Bug ကို ပြန်ဖြစ်စေတဲ့ test၊ ပြင်ခင် fail၊ ပြင်ပြီး pass |
| (မပြောဘူး) | ဘာ မစစ်ရသေးလဲ |

Evidence ရဲ့ အဓိကဂုဏ်သတ္တိက တခြားသူ ပြန်စစ်လို့ရတာပါ။ Command ကို ကိုယ်တိုင် run ကြည့်လို့ရတယ်၊ ဖိုင်ကို ဖွင့်ကြည့်လို့ရတယ်။ Claim ကိုတော့ ယုံရုံပဲ ရှိတယ်။

ဒါက အခန်း ၁ က automation bias ကို တိုက်တဲ့နည်းပါ။ ယုံကြည်မှုအပြည့်နဲ့ ပြောတဲ့ စကားကို ယုံမယ့်အစား စစ်လို့ရတဲ့ အချက်ကို တောင်းပါ။

### 20.2 Bug ကို အရင် ပြန်ဖြစ်အောင်လုပ်

Agent B ရဲ့ evidence ထဲမှာ အရေးကြီးဆုံးက "ပြင်ခင် code မှာ fail၊ ပြင်ပြီး pass" ဆိုတာပါ။

ဘာလို့လဲ ဆိုတော့ test တစ်ခု pass တာဟာ code မှန်လို့ pass တာ ဖြစ်နိုင်သလို test က ဘာမှ မစစ်လို့ (assertion ပျော့၊ mock လွန်) pass တာလည်း ဖြစ်နိုင်တယ်။ Bug နဲ့ မဆိုင်တာကို စစ်နေလို့ pass တာလည်း ဖြစ်နိုင်တယ်။

ပြင်ခင်မှာ fail ဖြစ်မှသာ test က bug ကို တကယ် ဖမ်းနိုင်ကြောင်း သက်သေပြတယ်။ ဒါကို red → green (test-driven development ရဲ့ အခြေခံ) လို့ ခေါ်တယ်။

Agent ကို bug ပြင်ခိုင်းတဲ့အခါ ဒီလို ခိုင်းပါ။

```text
1. Bug ကို ပြန်ဖြစ်စေတဲ့ test ကို အရင်ရေးပါ။ Run ပြီး fail ဖြစ်ကြောင်း output ပြပါ။
2. Code ကို ပြင်ပါ။ Test ကို မပြင်ပါနဲ့။
3. Test ကို ထပ် run ပြီး pass ဖြစ်ကြောင်း output ပြပါ။
4. Test suite အကုန် run ပြီး exit code ပြပါ။
5. မစစ်ရသေးတာကို ရေးပါ။
```

### 20.3 Agent ကိုယ်တိုင် စစ်တာရဲ့ အကန့်အသတ်

"ပြီးရင် ကိုယ့်ဘာသာ ပြန်စစ်ပါ" လို့ agent ကို ခိုင်းတာ အသုံးဝင်လား။

ပြင်ပ feedback ရှိရင် အသုံးဝင်တယ်။ Test run, type check, lint၊ app ကို ဖွင့်ကြည့်တာ စတာတွေက agent ရဲ့ ခေါင်းအပြင်ကလာတဲ့ အချက်အလက်ပါ။ Agent က error ကို ဖတ်ပြီး ပြင်နိုင်တယ်။ ဒါ ကောင်းကောင်း အလုပ်ဖြစ်တယ်။

ပြင်ပ feedback မရှိဘဲ "ပြန်ဖတ်ပြီး မှန်လား စစ်ပါ" ဆိုရင်တော့ သိပ်အသုံးမဝင်ဘူး။ 2023 မှာ Jie Huang တို့ရဲ့ "Large Language Models Cannot Self-Correct Reasoning Yet" လေ့လာမှုက ပြင်ပ feedback မပါဘဲ model ကို ကိုယ့်အဖြေ ပြန်စစ်ခိုင်းရင် reasoning task တွေမှာ အဖြေ မကောင်းလာတတ်ဘဲ တခါတလေ ပိုဆိုးသွားတယ်လို့ တွေ့တယ်။ မှန်နေတဲ့ အဖြေကို မှားအောင် ပြောင်းတာတောင် ပါတယ်။

လူအတွက်လည်း ဒီအတိုင်းပါပဲ။ ကိုယ့်စာကို ကိုယ် proofread လုပ်ရင် ရေးချင်ခဲ့တာကိုပဲ ဖတ်မိတယ် (အခန်း ၁)။ Agent လည်း ကိုယ့် reasoning ကို ပြန်ဖတ်ရင် အဲဒီ reasoning ကိုပဲ ထပ်ယုံတယ်။

ဒါကြောင့် self-verification က test, type, run လို ပြင်ပ tool ကို သုံးမှ ချပ်တစ်ချပ် ဖြစ်တယ်။ "ပြန်ဖတ်ကြည့်" ရုံဆိုရင် ချပ်မဟုတ်ဘူး။

### 20.4 ဒုတိယ agent review

Agent တစ်ခုက ရေး၊ နောက် agent တစ်ခုက review လုပ်တာဟာ အခန်း ၁ က ဒုတိယလူကို agent နဲ့ ဖန်တီးတာပါ။ ဒါပေမဲ့ အခန်း ၂ က အပေါက်တူတဲ့ ပြဿနာ ရှိတယ်။ Model တူရင် training data တူလို့ blind spot တူနိုင်တယ်။ Arjun Panickssery တို့ရဲ့ 2024 လေ့လာမှု "LLM Evaluators Recognize and Favor Their Own Generations" က model တွေဟာ ကိုယ်ရေးတဲ့စာကို မှတ်မိပြီး ပိုကောင်းတယ်လို့ အမှတ်ပေးတတ်တယ်လို့ တွေ့တယ် (self-preference)။ Session တူမှာ review ခိုင်းရင် ရေးတုန်းက ဆင်ခြေတွေ context ထဲ ရှိနေတယ်။ "ဒီ code ကောင်းလား" လို့ မေးရင်လည်း ကောင်းတယ်ဘက် ယိမ်းတယ် (sycophancy၊ အခန်း ၁၂)။

| | အားနည်းတဲ့ review | အားကောင်းတဲ့ review |
| --- | --- | --- |
| Session | ရေးတဲ့ session တူ | Context ရှင်းတဲ့ session သစ် |
| Model | တူ | ဖြစ်နိုင်ရင် မတူ |
| Input | "ဒီ code ကို review လုပ်ပါ" | Diff၊ မူလ requirement နဲ့ acceptance criteria |
| မေးခွန်း | "ကောင်းလား" | "ဒီ diff က requirement ရဲ့ ဘယ်အချက်ကို မဖြည့်ဘူးလဲ"၊ "bug သုံးခု ရှာပါ" |
| Output | စာပိုဒ်ရှည် | Finding တစ်ခုချင်း၊ ဖိုင်:စာကြောင်း၊ ဘာကို ချိုးလဲ၊ ဘယ် input က မှားတဲ့ result ပေးလဲ |
| Code ကို run | မ run | Test ရေးပြီး run၊ finding ကို သက်သေပြ |

နောက်ဆုံးအချက်က finding ကိုလည်း evidence နဲ့ တောင်းပါ။ Reviewer agent က "ဒီမှာ race condition ဖြစ်နိုင်တယ်" လို့ ပြောရုံဆိုရင် claim ပါ။ "ဒီ test က fail တယ်" ဆိုမှ evidence။ Reviewer agent ရဲ့ finding တွေထဲမှာ မှားတာ (false positive) လည်း ပါတတ်လို့ finding တိုင်းကို မယုံဘဲ စစ်ပါ။

### 20.5 ဘယ်လောက် စစ်ရမလဲ

Agent output တိုင်းကို အပြည့်စစ်ရင် agent သုံးတဲ့ အကျိုး ပျောက်သွားတယ်။ အခန်း ၄ နဲ့ ၁၁ က တံခါးနဲ့ ချိန်ပါ။

| Change | စစ်နည်း |
| --- | --- |
| ခဲတံ (docs, UI copy, test အသစ်၊ test ရှိတဲ့ refactor) | CI green ဖြစ်ပြီး diff ကို skim |
| ဘောပင် (feature, bug fix, API) | Evidence ပါတဲ့ handoff၊ diff ကို ဖတ်၊ ကိုယ်တိုင် တစ်ခါ စမ်း |
| တက်တူး (auth, ငွေ, data model, migration, security, deploy config) | အပေါ်ကဟာ အကုန်၊ session/model သစ်နဲ့ ဒုတိယ review၊ လူက စာကြောင်းတိုင်း ဖတ်၊ staging မှာ စမ်း |

ဒီလက္ခဏာတွေ ပါရင် စစ်တဲ့အဆင့်ကို တိုးပါ။ Test ဖိုင် ပြောင်းထားတာ (အခန်း ၁၉)။ Dependency အသစ်။ `any`, `ignore`, `skip`, `except: pass`။ CI, hook, lint config လို guardrail ဖိုင် ပြောင်းထားတာ။ Diff က မျှော်လင့်တာထက် ကြီးနေတာ။ Agent က "should", "probably", "I believe" လို စကားတွေ သုံးနေတာ။

### 20.6 Handoff ပုံစံ

Agent ရဲ့ "ပြီးပြီ" message ကို ဒီပုံစံနဲ့ ရေးခိုင်းပါ။

```markdown
## ပြောင်းလဲမှု
- `refund.py:84`: tax ကို discount ပြီးမှ တွက်

## စစ်ခဲ့တာ (command နဲ့ result)
- `pytest tests/test_refund.py::test_refund_tax_after_discount`: ပြင်ခင် FAILED၊ ပြင်ပြီး PASSED
- `pytest`: 143 passed, exit 0
- `mypy src/`: Success, exit 0

## မစစ်ရသေးတာ
- Currency မတူတဲ့ refund (test data မရှိ)

## ယူဆချက်
- Discount ကို tax မပါတဲ့ စျေးပေါ်မှာ တွက်တယ်လို့ ယူဆထားတယ် (requirement မှာ မရှင်းလို့)
```

"မစစ်ရသေးတာ" နဲ့ "ယူဆချက်" က အရေးအကြီးဆုံးပါ။ အခန်း ၁ က absence error (မရှိတာကို မမြင်တာ) ကို ကာကွယ်ပေးတယ်။ Reviewer က ဒီအပိုင်းနှစ်ခုကို အရင်ဖတ်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Handoff ထဲက "မစစ်ရသေးတာ" ဒါမှမဟုတ် "ယူဆချက်" အပိုင်းကို ဖတ်လိုက်လို့ ပြဿနာကို ကြိုမြင်လိုက်တဲ့ ဥပမာ။

### 20.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Evidence | CI artifact၊ PR template | PR template မှာ "How tested" | Handoff ပုံစံ (20.6) ကို instruction ထဲမှာ |
| Self-verify | Agent ကို test/type/lint loop နဲ့ | Agent loop နဲ့ CI | Agent loop နဲ့ Stop hook |
| ဒုတိယ review | AI reviewer နဲ့ လူ reviewer | AI reviewer | Session သစ် ဒါမှမဟုတ် model မတူတာနဲ့ review၊ ပြီးမှ ကိုယ်တိုင် |
| Risk-based | Change အမျိုးအစားအလိုက် review level | တက်တူးဆို senior review | တက်တူးဆို နောက်နေ့ ကိုယ်တိုင် စာကြောင်းတိုင်း ဖတ် |

## မှတ်ထားရန်

- Claim နဲ့ evidence မတူဘူး။ Evidence ဆိုတာ တခြားသူ ပြန်စစ်လို့ရတာ၊ command, output, exit code, ဖိုင်:စာကြောင်း။
- Bug fix မှာ ပြင်ခင် fail၊ ပြင်ပြီး pass ဖြစ်မှ test က bug ကို ဖမ်းကြောင်း သက်သေပြတယ်။
- Self-verification က ပြင်ပ tool နဲ့မှ ချပ်ဖြစ်တယ်။ ပြန်ဖတ်ရုံနဲ့ reasoning မကောင်းလာဘူး။
- ဒုတိယ agent review ကို session သစ်၊ model မတူတာ၊ မူလ requirement ပေးပြီး လုပ်ပါ။ Finding ကို evidence နဲ့ တောင်းပါ။ Self-preference နဲ့ sycophancy ကို သတိထားပါ။
- စစ်တဲ့ပမာဏကို risk နဲ့ ချိန်ပါ။ Risk လက္ခဏာ တွေ့ရင် အဆင့်တိုးပါ။
- Handoff မှာ မစစ်ရသေးတာနဲ့ ယူဆချက် ပါရမယ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. 20.6 က handoff ပုံစံကို ကိုယ့် agent instruction file ထဲ ထည့်ပါ။
2. နောက် bug fix ကို 20.2 က အဆင့်ငါးဆင့်နဲ့ ခိုင်းကြည့်ပါ။ "ပြင်ခင် fail" ကို agent က တကယ်ပြလား။
3. Agent ရေးထားတဲ့ PR တစ်ခုကို session သစ်မှာ "ဒီ diff နဲ့ ဒီ requirement ကို ကြည့်ပါ။ Requirement ရဲ့ ဘယ်အချက်ကို မဖြည့်ဘူးလဲ၊ bug သုံးခု ရှာပြီး တစ်ခုချင်းကို test နဲ့ သက်သေပြပါ" လို့ review ခိုင်းပါ။ Finding တွေထဲက ဘယ်နှခု တကယ်မှန်လဲ။
## Sources

- Huang, J. et al. (2024). [Large Language Models Cannot Self-Correct Reasoning Yet](https://arxiv.org/abs/2310.01798). *ICLR 2024*.
- Panickssery, A., Bowman, S. R. & Feng, S. (2024). [LLM Evaluators Recognize and Favor Their Own Generations](https://arxiv.org/abs/2404.13076). arXiv:2404.13076.
- Beck, K. (2002). *Test Driven Development: By Example*. Addison-Wesley.
