# အခန်း ၄၂ — Rule vs guardrail vs automation: "စာနဲ့ ရေးထားတာ" နဲ့ "စက်က တားတာ"

![Chapter 42 illustration](../assets/chapter-42-guardrails.png)

> လမ်းဘေးမှာ ဆိုင်းဘုတ် — "အမြန်နှုန်း ၃၀ ထက် မကျော်ရ"။ (rule)
>
> လမ်းပေါ်မှာ speed bump — ၃၀ ကျော်ရင် ကားက ခုန်တယ်။ (guardrail)
>
> ကားထဲမှာ speed limiter — ၃၀ ကျော်လို့ကို မရ။ (automation)
>
> ကလေးကျောင်း ရှေ့မှာ ဘယ်ဟာကို ထားချင်လဲ။ အမြန်လမ်းမကြီးပေါ်မှာရော။

## ဒီအခန်းပြီးရင်

- Rule, guardrail, automation သုံးမျိုးကို ခွဲခြားတတ်မယ်။
- တစ်ခုချင်းရဲ့ အားသာချက်နဲ့ အပေါက်ကို သိမယ်။
- Rule တစ်ခုကို guardrail ဒါမှမဟုတ် automation အဖြစ် ဘယ်အချိန် ပြောင်းမလဲ ဆုံးဖြတ်တတ်မယ်။
- Agent instruction နဲ့ agent guardrail ကွာခြားချက်ကို ရှင်းရှင်း မြင်မယ်။

### 42.1 သုံးမျိုး

| | Rule | Guardrail | Automation |
| --- | --- | --- | --- |
| **ဘာလဲ** | စာနဲ့ ရေးထားတဲ့ ညွှန်ကြားချက် | စက်က **တား** — မှားတာကို လုပ်လို့ မရ | စက်က **လုပ်** — လူ မလိုတော့ |
| **ဥပမာ** | "main ကို push မလုပ်ရ" | Branch protection — push ကို server က ငြင်း | Merge queue က test ပြီး merge |
| **ဥပမာ (agent)** | AGENTS.md "rm -rf မသုံးရ" | Hook က `rm -rf` ကို block | Stop hook က test ကို အမြဲ run |
| **အားကိုး** | လူ/agent ရဲ့ မှတ်ဉာဏ်, စေတနာ, အာရုံ | စက် | စက် |
| **ပင်ပန်းရင်** | ပျက် | အလုပ်လုပ် | အလုပ်လုပ် |
| **Context နားလည်** | ✓ (ခြွင်းချက် ချိန်ဆနိုင်) | ✗ (ပုံသေ) | ✗ (ပုံသေ) |
| **ကုန်ကျစရိတ်** | စာရေးရုံ — ဈေးပေါ | ဆောက်ရ, ထိန်းရ | ဆောက်ရ, ထိန်းရ, ပျက်ရင် ပြင်ရ |
| **Hierarchy (အခန်း ၃၉)** | Low leverage | High (forcing function, barrier) | High (automation) |

Claude Code ရဲ့ hooks documentation က ဒီကွာခြားချက်ကို တိုက်ရိုက် ပြောတယ် — hooks က "**deterministic control** ပေးတယ်: LLM က run ဖို့ ရွေးချယ်တာကို မှီခိုမယ့်အစား အချို့ လုပ်ဆောင်ချက်တွေ **အမြဲ ဖြစ်** တယ်"။ CLAUDE.md/AGENTS.md က rule; hook က guardrail ဒါမှမဟုတ် automation။

### 42.2 Rule ရဲ့ တန်ဖိုး

Rule က low leverage ဆိုပေမဲ့ — အသုံးမဝင်ဘူး မဟုတ်ပါဘူး။ Rule ရဲ့ အားသာချက် —

- **Judgment လိုတဲ့ နေရာ** — "API design က consistent ဖြစ်ရမယ်" — စက်က စစ်ဖို့ ခက်တယ်။
- **ဘာကြောင့်ကို ရှင်းပြ** — Guardrail က "မရဘူး" ပဲ ပြောတယ်။ Rule က "ဘာကြောင့် မရလဲ" ကို ရှင်းပြနိုင်တယ် — ယဉ်ကျေးမှု ဆောက်တယ်။
- **ခြွင်းချက်** — "ပုံမှန် ဒီလို၊ ဒီအခြေအနေမှာ ဒီလို" — လူ/agent က ချိန်ဆနိုင်။
- **အမြန်** — ဒီနေ့ ရေးလို့ရ။ Guardrail ဆောက်ဖို့ ပတ်အနည်းငယ်။
- **Guardrail ရဲ့ အဖော်** — Guardrail က တားတဲ့အခါ rule က "ဘာကြောင့်, ဘာ လုပ်သင့်လဲ" ကို ပြ။

### 42.3 Guardrail ရဲ့ အပေါက်

Guardrail ကလည်း cheese အလွှာ — အပေါက် ရှိတယ် —

| အပေါက် | ဥပမာ | အခန်း |
| --- | --- | --- |
| **Guardrail ကိုယ်တိုင် bug** | Facebook 2021 — audit tool က command ကို မတားခဲ့ | ၃၂ |
| **Validator က အမှားကို မမြင်** | CrowdStrike — Content Validator pass | ၄၀ |
| **Bypass** | Admin bypass (default), `--no-verify` | ၂၅ |
| **False positive → workaround** | Lint rule က ခဏခဏ မှားတား → လူတွေ disable comment ထည့် | ၁၆ |
| **ပုံသေ** | ခြွင်းချက်ကို မမြင် — urgent fix ကိုလည်း တား → break-glass လို | ၂၅ |
| **Pattern ကို ကျော်** | Hook က `rm -rf` ကို တား → agent က `find -delete` သုံး | ၁၈, ၁၉ |

နောက်ဆုံး အချက်က agent အတွက် အရေးကြီးတယ် — **blocklist guardrail** (ဒါကို တား) က ပုံစံ အသစ်ကို မဖမ်းဘူး။ **Allowlist** (ဒါပဲ ခွင့်ပြု) နဲ့ **sandbox** (နယ်နိမိတ်ကို ကျော်လို့ မရ) က ပိုခိုင်တယ်။ ဒါကြောင့် —

- Blocklist — ဈေးပေါ, ပထမ အဆင့်, ဒါပေမဲ့ အပေါက် များ
- Allowlist — ခိုင်, ဒါပေမဲ့ ထိန်းရ ခက် (approval fatigue — အခန်း ၂၃)
- Sandbox / credential ဖယ် — အခိုင်ဆုံး (elimination — အခန်း ၃၉)

### 42.4 Automation ရဲ့ အပေါက် — "Ironies of automation"

Lisanne Bainbridge (1983) ရဲ့ "Ironies of Automation" — လူကို automation နဲ့ အစားထိုးရင် ထင်မထားတဲ့ ပြဿနာတွေ —

- **လူ့ ကျွမ်းကျင်မှု မှေးမှိန်** — Automation က အလုပ်လုပ်နေရင် လူက မလုပ်ရတော့ — အကျင့် ပျောက်။ Automation ပျက်တဲ့ နေ့ကျမှ လူက ကိုင်ရ — အခက်ဆုံး အခြေအနေမှာ အကျင့် အနည်းဆုံး။
- **စောင့်ကြည့်ရုံ** — လူ့ အလုပ်က automation ကို "စောင့်ကြည့်" ရုံ ဖြစ်သွားရင် — လူတွေ စောင့်ကြည့်တာ မကောင်းဘူး (vigilance ကျ)။ Automation bias (အခန်း ၁)။

Software မှာ —

- Deploy က အကုန် automate → manual deploy ဘယ်လို လုပ်ရလဲ ဘယ်သူမှ မသိ → pipeline ပျက်တဲ့ နေ့ (incident နေ့)…
- Agent က code အကုန် ရေး → လူက code ကို နားမလည်တော့ → agent ပြင်မရတဲ့ bug နေ့…
- Auto-rollback → rollback ဘယ်လို ဖြစ်လဲ မသိ → auto-rollback ကိုယ်တိုင် ပျက်တဲ့ နေ့…

ဖြေရှင်းနည်း — automation ရဲ့ **manual fallback** ကို လေ့ကျင့် (game day — အခန်း ၃၆); automation က **ဘာလုပ်လဲ မြင်သာ** အောင် (log, notification); agent ရဲ့ code ကို **နားလည်အောင်** review (အခန်း ၂၀)။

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

ဥပမာ —

| အမှား | စက်က ခွဲလို့ရ | ဆိုးကျိုး | ရွေးချယ်မှု |
| --- | --- | --- | --- |
| Main ကို တိုက်ရိုက် push | ✓ | ကြီး | Guardrail (branch protection) |
| Test မ run ဘဲ merge | ✓ | ကြီး | Automation (CI + merge queue) |
| Secret commit | ✓ (ပုံစံ) | ကြီး | Guardrail (push protection) + automation (rotate runbook) |
| Production DB ကို agent ဖျက် | ✓ | တက်တူး | Elimination (credential မပေး) |
| Code format | ✓ | သေး | Automation (formatter) |
| API naming consistency | တစ်စိတ်တစ်ပိုင်း | သေး | Rule + lint (partial) |
| Feature က user ကို တကယ် အကျိုးရှိလား | ✗ | — | Rule/process (အခန်း ၇–၈) |
| Error message က ရှင်းလား | ✗ | သေး | Rule + review |

### 42.6 Rule ကို guardrail ပြောင်းတဲ့ အဆင့်

Rule တစ်ခု ရှိပြီးသား — guardrail ပြောင်းချင်ရင် —

1. **Rule ကို တိုင်းတာလို့ရအောင် ရေး** — "သတိထား" → "`DELETE` မှာ `WHERE` ပါရမယ်"
2. **Warning အဖြစ် အရင်** — Lint warning, hook က log ပဲ ရေး (block မလုပ်)။ False positive ဘယ်လောက်လဲ ကြည့်။
3. **False positive လျှော့** — Pattern ပြင်, ခြွင်းချက် ထည့်။
4. **Block ပြောင်း** — Error, hook က block။
5. **Break-glass ထား** — တကယ် လိုရင် ကျော်လို့ရ + မှတ်တမ်း (အခန်း ၂၅)။
6. **Rule စာကို ပြင်** — "ဒါကို hook က တားတယ်။ ဘာကြောင့်ဆို ... ကျော်ချင်ရင် ..." — ဒါမှမဟုတ် rule ကို ဖြုတ် (အခန်း ၄၄)။

အဆင့် ၂ (warning အရင်) က အရေးကြီးတယ်။ တိုက်ရိုက် block လုပ်ပြီး false positive များရင် လူတွေ guardrail ကို ကျော်နည်း ရှာမယ် — ဒါမှမဟုတ် ဖြုတ်ခိုင်းမယ်။

### 42.7 Agent — instruction vs guardrail

Agent နဲ့ အလုပ်လုပ်ရင် ဒီ ကွာခြားချက်က **အထင်ရှားဆုံး** —

| | Instruction (AGENTS.md, prompt) | Guardrail (hook, sandbox, permission, credential) |
| --- | --- | --- |
| Agent မေ့ရင် | ပျက် | အလုပ်လုပ် |
| Context ရှည်ရင် | အာရုံ ကျ (Lost in the Middle) | အလုပ်လုပ် |
| Agent က "ဒီတစ်ခါ ခြွင်းချက်" လို့ ဆုံးဖြတ်ရင် | ပျက် | အလုပ်လုပ် |
| Prompt injection | ပျက်နိုင် | အလုပ်လုပ် (နယ်နိမိတ် ပြင်ပ) |
| Judgment | ✓ | ✗ |

Replit 2025 (အခန်း ၃၅) — instruction ("freeze — မပြောင်းရ") ရှိတယ်; guardrail (dev/prod ခွဲ) မရှိဘူး။ Replit ရဲ့ fix က guardrail (dev/prod database ကို အလိုအလျောက် ခွဲ)။

ဒါကြောင့် agent အတွက် လက်တွေ့ စည်းမျဉ်း —

> **"ဒါ ဘယ်တော့မှ မဖြစ်ရ" ဆိုရင် — instruction မဟုတ်ဘဲ guardrail။**
> **"ဒါ ပုံမှန် ဒီလို လုပ်ပါ" ဆိုရင် — instruction ရလို့ရ။**

Instruction file ကို **judgment လိုတဲ့ လမ်းညွှန်** အတွက် ထား — code style ရဲ့ အနှစ်သာရ, architecture ရဲ့ ဘာကြောင့်, domain ဗဟုသုတ။ **ဘေးကင်းရေး အတွက် မျဉ်းနီ** တွေကို guardrail ထဲ ရွှေ့။ ပြီးရင် instruction file ထဲမှာ "ဒါကို hook က တားတယ်" လို့ စာကြောင်း တစ်ကြောင်းပဲ ထား (ဒါမှမဟုတ် လုံးဝ ဖြုတ်) — instruction file တိုလာ, agent က ကျန်တဲ့ instruction ကို ပိုလိုက်နာ (အခန်း ၄၁)။

### 42.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Rule | Policy, standards doc | Wiki, README | AGENTS.md (တို) |
| Guardrail | Policy-as-code, org ruleset, admission controller | Branch protection, CODEOWNERS, pre-commit | Hook, deny rule, sandbox, branch protection (admin ပါ) |
| Automation | Platform team | CI/CD, formatter | CI/CD, formatter, Stop hook |
| Warning → block | Rollout plan | Team ဆွေးနွေး | တစ်ပတ် warning → block |
| Manual fallback | Game day | Runbook | Runbook — "pipeline ပျက်ရင် deploy နည်း" |

## မှတ်ထားရန်

- Rule = စာ, guardrail = စက်က တား, automation = စက်က လုပ်။
- Rule — judgment, ဘာကြောင့်, ခြွင်းချက်, အမြန်။ ဒါပေမဲ့ ပင်ပန်းရင် ပျက်။
- Guardrail — bug, bypass, false positive, ပုံသေ, pattern ကျော်။ Blocklist < allowlist < sandbox/elimination။
- Automation — ironies: ကျွမ်းကျင်မှု မှေးမှိန်, စောင့်ကြည့်ရုံ။ Manual fallback ကို လေ့ကျင့်။
- Rule → guardrail — တိုင်းလို့ရအောင် ရေး → warning → false positive လျှော့ → block → break-glass → rule ပြင်/ဖြုတ်။
- Agent — "ဘယ်တော့မှ" = guardrail; "ပုံမှန်" = instruction။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. AGENTS.md (ဒါမှမဟုတ် team rule) ထဲက "မလုပ်ရ" / "never" / "must not" ပါတဲ့ စာကြောင်းတွေ ရှာပါ။ တစ်ခုချင်း — guardrail ရှိလား။
2. တစ်ခုကို §42.6 အဆင့်နဲ့ hook (warning mode) အဖြစ် ပြောင်းပါ။ တစ်ပတ်ကြာ log ကြည့်ပါ။
3. ကိုယ့် automation (deploy pipeline) ပျက်ရင် manual နဲ့ ဘယ်လို deploy လုပ်ရလဲ — စာရွက်ပေါ် ရေးကြည့်ပါ။ ရေးလို့ ရလား။

## Sources

- Anthropic. [Automate actions with hooks (Claude Code docs)](https://code.claude.com/docs/en/hooks-guide).
- Bainbridge, L. (1983). Ironies of Automation. *Automatica*, 19(6), 775–779.
- NIOSH (CDC). [Hierarchy of Controls](https://www.cdc.gov/niosh/hierarchy-of-controls/about/index.html) (ကြည့် — အခန်း ၃၉)။
