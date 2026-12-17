# အခန်း ၄၂ — Rule vs guardrail vs automation: "စာနဲ့ ရေးထားတာ" နဲ့ "စက်က တားတာ"

![Chapter 42 illustration](../assets/chapter-42-guardrails.png)

> လမ်းဘေးမှာ "အမြန်နှုန်း ၃၀ ထက် မကျော်ရ" ဆိုတဲ့ ဆိုင်းဘုတ် ရှိတယ်။ ဒါက rule ပါ။
>
> လမ်းပေါ်မှာ speed bump ရှိတယ်။ ၃၀ ကျော်ရင် ကားက ခုန်တယ်။ ဒါက guardrail ပါ။
>
> ကားထဲမှာ speed limiter ရှိတယ်။ ၃၀ ကျော်လို့ကို မရဘူး။ ဒါက automation ပါ။
>
> ကလေးကျောင်း ရှေ့မှာ ဘယ်ဟာကို ထားချင်လဲ။ အမြန်လမ်းမကြီးပေါ်မှာရော။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** "ဒါ မလုပ်ရ" လို့ စာနဲ့ ရေးထားပေမဲ့ (ကိုယ်ဖြစ်ဖြစ်၊ team ထဲက တစ်ယောက်ဖြစ်ဖြစ်၊ agent ဖြစ်ဖြစ်) လုပ်မိသွားခဲ့တာ၊ နောက်မှ စက်နဲ့ တားလိုက်မှ ရပ်သွားတာ။

## ဒီအခန်းပြီးရင်

- Rule, guardrail, automation သုံးမျိုးကို ခွဲခြားတတ်မယ်။
- တစ်ခုချင်းရဲ့ အားသာချက်နဲ့ အပေါက်တွေကို သိမယ်။
- Rule တစ်ခုကို guardrail ဒါမှမဟုတ် automation အဖြစ် ဘယ်အချိန် ပြောင်းမလဲ ဆုံးဖြတ်တတ်မယ်။
- Agent instruction နဲ့ agent guardrail ကွာခြားချက်ကို ရှင်းရှင်း မြင်မယ်။

### 42.1 သုံးမျိုး

| | Rule | Guardrail | Automation |
| --- | --- | --- | --- |
| ဘာလဲ | စာနဲ့ ရေးထားတဲ့ ညွှန်ကြားချက် | မှားတာကို လုပ်လို့မရအောင် စက်က တား | လူမလိုတော့အောင် စက်က လုပ် |
| ဥပမာ | "main ကို push မလုပ်ရ" | Branch protection၊ push ကို server က ငြင်း | Merge queue က test ပြီးမှ merge |
| ဥပမာ (agent) | AGENTS.md ထဲက "rm -rf မသုံးရ" | Hook က `rm -rf` ကို block | Stop hook က test ကို အမြဲ run |
| အားကိုးတာ | လူ ဒါမှမဟုတ် agent ရဲ့ မှတ်ဉာဏ်၊ စေတနာ၊ အာရုံ | စက် | စက် |
| ပင်ပန်းရင် | ပျက် | အလုပ်လုပ် | အလုပ်လုပ် |
| Context နားလည်မှု | ရှိ (ခြွင်းချက် ချိန်ဆနိုင်) | မရှိ (ပုံသေ) | မရှိ (ပုံသေ) |
| ကုန်ကျစရိတ် | စာရေးရုံမို့ ဈေးပေါ | ဆောက်ရ၊ ထိန်းရ | ဆောက်ရ၊ ထိန်းရ၊ ပျက်ရင် ပြင်ရ |
| Hierarchy (အခန်း ၃၉) | Leverage နိမ့် | မြင့် (forcing function, barrier) | မြင့် (automation) |

Claude Code ရဲ့ hooks documentation ကလည်း ဒီကွာခြားချက်ကို တိုက်ရိုက် ပြောထားတယ်။ Hooks က deterministic control ပေးတယ်၊ LLM က run ဖို့ ရွေးမှ run တာကို မှီခိုမယ့်အစား အချို့ လုပ်ဆောင်ချက်တွေကို အမြဲ ဖြစ်စေတယ်တဲ့။ CLAUDE.md နဲ့ AGENTS.md က rule ပါ။ Hook က guardrail ဒါမှမဟုတ် automation ပါ။

### 42.2 Rule ရဲ့ တန်ဖိုး

Rule က leverage နိမ့်တယ်ဆိုပေမဲ့ အသုံးမဝင်ဘူးလို့ မဆိုလိုပါဘူး။ "API design က consistent ဖြစ်ရမယ်" လို judgment လိုတဲ့ နေရာတွေမှာ စက်က စစ်ဖို့ ခက်တယ်။ Guardrail က "မရဘူး" လို့ပဲ ပြောတယ်၊ rule ကတော့ ဘာကြောင့် မရလဲ ရှင်းပြနိုင်ပြီး ယဉ်ကျေးမှု ဆောက်ပေးတယ်။ "ပုံမှန် ဒီလိုလုပ်၊ ဒီအခြေအနေမှာတော့ ဒီလို" ဆိုတဲ့ ခြွင်းချက်ကို လူနဲ့ agent က ချိန်ဆနိုင်တယ်။ Rule ကို ဒီနေ့ပဲ ရေးလို့ရတယ်၊ guardrail ဆောက်ဖို့ ပတ်အနည်းငယ် ကြာနိုင်တယ်။ Guardrail က တားလိုက်တဲ့အခါမှာလည်း ဘာကြောင့် တားလဲ၊ ဘာလုပ်သင့်လဲ ဆိုတာကို rule က ပြပေးတယ်။

### 42.3 Guardrail ရဲ့ အပေါက်

Guardrail ကလည်း cheese အလွှာ တစ်ခုပါပဲ၊ အပေါက်တွေ ရှိတယ်။

| အပေါက် | ဥပမာ | အခန်း |
| --- | --- | --- |
| Guardrail ကိုယ်တိုင်မှာ bug | Facebook 2021 မှာ audit tool က command ကို မတားခဲ့ | ၃၂ |
| Validator က အမှားကို မမြင် | CrowdStrike မှာ Content Validator pass | ၄၀ |
| Bypass | Admin bypass (default)၊ `--no-verify` | ၂၅ |
| False positive ကြောင့် workaround | Lint rule က ခဏခဏ မှားတားလို့ လူတွေ disable comment ထည့် | ၁၆ |
| ပုံသေ | ခြွင်းချက်ကို မမြင်လို့ urgent fix ကိုပါ တား၊ break-glass လို | ၂၅ |
| Pattern ကို ကျော် | Hook က `rm -rf` ကို တားတော့ agent က `find -delete` သုံး | ၁၈, ၁၉ |

နောက်ဆုံးအချက်က agent အတွက် အရေးကြီးတယ်။ "ဒါကို တား" ဆိုတဲ့ blocklist guardrail က ပုံစံအသစ်ကို မဖမ်းဘူး။ "ဒါပဲ ခွင့်ပြု" ဆိုတဲ့ allowlist နဲ့ နယ်နိမိတ်ကို ကျော်လို့မရတဲ့ sandbox က ပိုခိုင်တယ်။ Blocklist က ဈေးပေါပြီး ပထမအဆင့်အဖြစ် ကောင်းပေမဲ့ အပေါက်များတယ်။ Allowlist က ခိုင်ပေမဲ့ ထိန်းရခက်ပြီး approval fatigue (အခန်း ၂၃) ဖြစ်စေနိုင်တယ်။ Sandbox နဲ့ credential ဖယ်တာ (အခန်း ၃၉ ရဲ့ elimination) က အခိုင်ဆုံးပါ။

### 42.4 Automation ရဲ့ အပေါက်: "Ironies of automation"

Lisanne Bainbridge (1983) ရဲ့ "Ironies of Automation" က လူကို automation နဲ့ အစားထိုးတဲ့အခါ ထင်မထားတဲ့ ပြဿနာတွေကို ပြတယ်။ Automation က အလုပ်လုပ်နေရင် လူက မလုပ်ရတော့လို့ အကျင့် ပျောက်သွားတယ်။ Automation ပျက်တဲ့နေ့ကျမှ လူက ကိုင်ရတယ်၊ အခက်ဆုံး အခြေအနေမှာ အကျင့် အနည်းဆုံး ဖြစ်နေတယ်။ လူ့အလုပ်က automation ကို စောင့်ကြည့်ရုံ ဖြစ်သွားရင်လည်း လူတွေက စောင့်ကြည့်တာ မတော်ဘူး၊ vigilance ကျသွားတယ်။ အခန်း ၁ က automation bias ပါ။

Software မှာဆိုရင် deploy ကို အကုန် automate လုပ်ထားလို့ manual deploy ဘယ်လိုလုပ်ရလဲ ဘယ်သူမှ မသိတော့ဘူး၊ pipeline ပျက်တဲ့နေ့က incident နေ့ပဲ ဖြစ်နေတတ်တယ်။ Agent က code အကုန် ရေးလို့ လူက code ကို နားမလည်တော့ဘူး၊ agent ပြင်မရတဲ့ bug ပေါ်တဲ့နေ့ ဒုက္ခရောက်မယ်။ Auto-rollback ရှိလို့ rollback ဘယ်လို အလုပ်လုပ်လဲ မသိတော့ဘူး၊ auto-rollback ကိုယ်တိုင် ပျက်တဲ့နေ့ ဘာလုပ်ရမှန်း မသိဘူး။

ဖြေရှင်းဖို့ automation ရဲ့ manual fallback ကို game day (အခန်း ၃၆) မှာ လေ့ကျင့်ပါ။ Automation ဘာလုပ်နေလဲ log နဲ့ notification နဲ့ မြင်သာအောင် ထားပါ။ Agent ရေးတဲ့ code ကို နားလည်အောင် review လုပ်ပါ (အခန်း ၂၀)။

### 42.5 ဘယ်အချိန် ဘာကို သုံးမလဲ

```mermaid
flowchart TD
    A[ကာကွယ်ချင်တဲ့ အမှား] --> B{စက်က အမှန်/အမှား<br/>ခွဲလို့ရလား}
    B -- မရ --> R[Rule + review<br/>judgment လို]
    B -- ရ --> C{ဖြစ်ရင် ဆိုးကျိုး<br/>ကြီးလား - တက်တူး}
    C -- ကြီး --> D{အမှန် လုပ်ဆောင်ချက်ကို<br/>စက်က လုပ်လို့ရလား}
    D -- ရ --> AU[Automation]
    D -- မရ --> G[Guardrail + break-glass]
    C -- သေး --> E{ခဏခဏ ဖြစ်လား}
    E -- ဖြစ် --> G2[Guardrail / lint warning]
    E -- မဖြစ် --> R2[Rule ယာယီ]
```

ဥပမာတွေနဲ့ ကြည့်ရင် ဒီလိုပါ။

| အမှား | စက်က ခွဲလို့ရလား | ဆိုးကျိုး | ရွေးချယ်မှု |
| --- | --- | --- | --- |
| Main ကို တိုက်ရိုက် push | ရ | ကြီး | Guardrail (branch protection) |
| Test မ run ဘဲ merge | ရ | ကြီး | Automation (CI + merge queue) |
| Secret commit | ပုံစံနဲ့ ရ | ကြီး | Guardrail (push protection) + automation (rotate runbook) |
| Production DB ကို agent ဖျက် | ရ | တက်တူး | Elimination (credential မပေး) |
| Code format | ရ | သေး | Automation (formatter) |
| API naming consistency | တစ်စိတ်တစ်ပိုင်း | သေး | Rule + lint (တစ်စိတ်တစ်ပိုင်း) |
| Feature က user ကို တကယ် အကျိုးရှိလား | မရ | — | Rule နဲ့ process (အခန်း ၇, ၈) |
| Error message ရှင်းလား | မရ | သေး | Rule + review |

### 42.6 Rule ကို guardrail ပြောင်းတဲ့ အဆင့်များ

ရှိပြီးသား rule တစ်ခုကို guardrail ပြောင်းချင်ရင် ဒီအဆင့်တွေ သွားပါ။

1. Rule ကို တိုင်းတာလို့ရအောင် ပြန်ရေးပါ။ "သတိထား" ဆိုတာကို "`DELETE` မှာ `WHERE` ပါရမယ်" လို ပြောင်းပါ။
2. Lint warning ဒါမှမဟုတ် log ပဲ ရေးတဲ့ hook လို warning အဖြစ် အရင် ထည့်ပါ၊ block မလုပ်သေးပါနဲ့။ False positive ဘယ်လောက် ရှိလဲ ကြည့်ပါ။
3. Pattern ပြင်တာ၊ ခြွင်းချက် ထည့်တာနဲ့ false positive ကို လျှော့ပါ။
4. Error ဒါမှမဟုတ် hook block အဖြစ် ပြောင်းပါ။
5. တကယ်လိုရင် ကျော်လို့ရပြီး မှတ်တမ်းကျန်တဲ့ break-glass ထားပါ (အခန်း ၂၅)။
6. Rule စာကို "ဒါကို hook က တားတယ်၊ ဘာကြောင့်ဆို ...၊ ကျော်ချင်ရင် ..." လို့ ပြင်ပါ၊ ဒါမှမဟုတ် rule ကို ဖြုတ်ပါ (အခန်း ၄၄)။

ဒုတိယအဆင့်ဖြစ်တဲ့ warning အရင်ထည့်တာက အရေးကြီးတယ်။ တိုက်ရိုက် block လုပ်ပြီး false positive များနေရင် လူတွေ guardrail ကို ကျော်နည်း ရှာမယ်၊ ဒါမှမဟုတ် ဖြုတ်ခိုင်းမယ်။

### 42.7 Agent: instruction နဲ့ guardrail

Agent နဲ့ အလုပ်လုပ်ရင် ဒီကွာခြားချက်က အထင်ရှားဆုံးပါ။

| | Instruction (AGENTS.md, prompt) | Guardrail (hook, sandbox, permission, credential) |
| --- | --- | --- |
| Agent မေ့ရင် | ပျက် | အလုပ်လုပ် |
| Context ရှည်ရင် | အာရုံကျ (Lost in the Middle) | အလုပ်လုပ် |
| Agent က "ဒီတစ်ခါ ခြွင်းချက်" လို့ ဆုံးဖြတ်ရင် | ပျက် | အလုပ်လုပ် |
| Prompt injection | ပျက်နိုင် | နယ်နိမိတ် ပြင်ပမို့ အလုပ်လုပ် |
| Judgment | ရှိ | မရှိ |

Replit 2025 (အခန်း ၃၅) မှာ "freeze၊ မပြောင်းရ" ဆိုတဲ့ instruction ရှိခဲ့တယ်။ Dev နဲ့ prod ခွဲတဲ့ guardrail မရှိခဲ့ဘူး။ Replit ရဲ့ fix ကလည်း dev နဲ့ prod database ကို အလိုအလျောက် ခွဲတဲ့ guardrail ပါ။

ဒါကြောင့် agent အတွက် လက်တွေ့ စည်းမျဉ်းက ရိုးရှင်းပါတယ်။ "ဒါ ဘယ်တော့မှ မဖြစ်ရ" ဆိုရင် instruction မဟုတ်ဘဲ guardrail နဲ့ ကာပါ။ "ပုံမှန် ဒီလို လုပ်ပါ" ဆိုရင်တော့ instruction နဲ့ ရပါတယ်။

Instruction file ကို code style ရဲ့ အနှစ်သာရ၊ architecture ရဲ့ ဘာကြောင့်၊ domain ဗဟုသုတ လို judgment လိုတဲ့ လမ်းညွှန်တွေအတွက် ထားပါ။ ဘေးကင်းရေးအတွက် မျဉ်းနီတွေကို guardrail ထဲ ရွှေ့ပါ။ ပြီးရင် instruction file ထဲမှာ "ဒါကို hook က တားတယ်" လို့ စာကြောင်း တစ်ကြောင်းပဲ ထားပါ၊ ဒါမှမဟုတ် လုံးဝ ဖြုတ်ပါ။ Instruction file တိုလာရင် agent က ကျန်တဲ့ instruction တွေကို ပိုလိုက်နာတယ် (အခန်း ၄၁)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** AGENTS.md ဒါမှမဟုတ် prompt ထဲက "never" စာကြောင်း တစ်ခုကို hook, deny rule ဒါမှမဟုတ် sandbox နဲ့ အစားထိုးခဲ့တဲ့ ဥပမာ။ အဲ့ဒီနောက် agent ရဲ့ အပြုအမူ ဘယ်လို ပြောင်းသွားလဲ။

### 42.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Rule | Policy, standards doc | Wiki, README | AGENTS.md (တိုတို) |
| Guardrail | Policy-as-code, org ruleset, admission controller | Branch protection, CODEOWNERS, pre-commit | Hook, deny rule, sandbox, admin ပါ ထိန်းတဲ့ branch protection |
| Automation | Platform team | CI/CD, formatter | CI/CD, formatter, Stop hook |
| Warning ကနေ block | Rollout plan | Team ဆွေးနွေး | တစ်ပတ် warning ပြီးမှ block |
| Manual fallback | Game day | Runbook | "Pipeline ပျက်ရင် deploy နည်း" runbook |

## မှတ်ထားရန်

- Rule က စာ၊ guardrail က စက်က တားတာ၊ automation က စက်က လုပ်ပေးတာပါ။
- Rule က judgment, ဘာကြောင့်, ခြွင်းချက်, အမြန်ရေးလို့ရတာ ဆိုတဲ့ အားသာချက် ရှိပေမဲ့ ပင်ပန်းရင် ပျက်တယ်။
- Guardrail မှာ bug, bypass, false positive, ပုံသေဖြစ်တာ, pattern ကျော်တာ ဆိုတဲ့ အပေါက်တွေ ရှိတယ်။ Blocklist ထက် allowlist ခိုင်ပြီး sandbox နဲ့ elimination က အခိုင်ဆုံးပါ။
- Automation က ကျွမ်းကျင်မှု မှေးမှိန်တာနဲ့ စောင့်ကြည့်ရုံ ဖြစ်သွားတာ ဆိုတဲ့ ironies တွေ ပါလာတယ်။ Manual fallback ကို လေ့ကျင့်ပါ။
- Rule ကို guardrail ပြောင်းရင် တိုင်းလို့ရအောင် ရေး၊ warning အရင်ထည့်၊ false positive လျှော့၊ block လုပ်၊ break-glass ထား၊ ပြီးမှ rule ကို ပြင် ဒါမှမဟုတ် ဖြုတ်ပါ။
- Agent အတွက် "ဘယ်တော့မှ" ဆိုရင် guardrail၊ "ပုံမှန်" ဆိုရင် instruction ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. AGENTS.md (ဒါမှမဟုတ် team rule) ထဲက "မလုပ်ရ"၊ "never"၊ "must not" ပါတဲ့ စာကြောင်းတွေကို ရှာပါ။ တစ်ခုချင်းမှာ guardrail ရှိလား။
2. အဲ့ဒီထဲက တစ်ခုကို 42.6 အဆင့်တွေအတိုင်း warning mode hook အဖြစ် ပြောင်းပါ။ တစ်ပတ်ကြာရင် log ကို ကြည့်ပါ။
3. ကိုယ့် deploy pipeline ပျက်ရင် manual နဲ့ ဘယ်လို deploy လုပ်ရလဲ စာရွက်ပေါ် ရေးကြည့်ပါ။ ရေးလို့ ရလား။
## Sources

- Anthropic. [Automate actions with hooks (Claude Code docs)](https://code.claude.com/docs/en/hooks-guide).
- Bainbridge, L. (1983). Ironies of Automation. *Automatica*, 19(6), 775–779.
- NIOSH (CDC). [Hierarchy of Controls](https://www.cdc.gov/niosh/hierarchy-of-controls/about/index.html) (ကြည့် — အခန်း ၃၉)။
