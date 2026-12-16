# အခန်း ၃၉ — သင်ခန်းစာကို စနစ်ထဲ ပြန်ထည့်ခြင်း: rule အသစ် vs automation vs design ပြောင်းခြင်း

![Chapter 39 illustration](../assets/chapter-39-systemic-learning.png)

> Postmortem ပြီးတော့ action item ငါးခု —
>
> ၁။ Wiki မှာ "production database ကို ထိမယ်ဆိုရင် သတိထားပါ" ထည့်ရန်
> ၂။ Team meeting မှာ ဒီ incident ကို ပြန်ပြောပြရန်
> ၃။ Onboarding doc မှာ စာပိုဒ် တစ်ပိုဒ် ထည့်ရန်
> ၄။ AGENTS.md မှာ "production ကို မထိရ" စာကြောင်း ထည့်ရန်
> ၅။ Deploy checklist မှာ အချက် တစ်ချက် ထည့်ရန်
>
> ငါးခုလုံး ပြီးတယ်။ ငါးခုလုံး **စာ** ပါ။ ဘယ်ဟာမှ စက်က မတားဘူး။

## ဒီအခန်းပြီးရင်

- သင်ခန်းစာကို ပြန်ထည့်နည်း အမျိုးအစားတွေကို ထိရောက်မှု အစီအစဉ်နဲ့ ခွဲသိမယ်။
- "ပိုသတိထား" က ဘာကြောင့် action item မဟုတ်လဲ နားလည်မယ်။
- Action item တစ်ခုကို အဆင့် မြှင့်တင်တတ်မယ်။
- Code agent အတွက် သင်ခန်းစာ ပြန်ထည့်နည်းကို ရွေးတတ်မယ်။

### 39.1 ထိရောက်မှု အစီအစဉ် — hierarchy of controls

လုပ်ငန်းခွင် ဘေးကင်းရေးမှာ **hierarchy of controls** (ထိန်းချုပ်မှု အဆင့်ဆင့်) ရှိတယ်။ အမေရိကန် NIOSH ရဲ့ ပုံစံ — ထိရောက်ဆုံးကနေ အနည်းဆုံးထိ —

1. **Elimination** — အန္တရာယ်ကို အရင်းကနေ ဖယ်
2. **Substitution** — ပိုဘေးကင်းတဲ့ အရာနဲ့ အစားထိုး
3. **Engineering controls** — စက်/ပတ်ဝန်းကျင် ပြောင်းပြီး အန္တရာယ်နဲ့ ထိတွေ့မှု ကာကွယ် (အကာအရံ, လေဝင်လေထွက်)
4. **Administrative controls** — အလုပ်လုပ်ပုံ စည်းမျဉ်း (training, အလှည့်ကျ, အနားယူ)
5. **PPE** — ကိုယ်ပေါ် ဝတ်ဆင်တဲ့ ကာကွယ်ပစ္စည်း (လက်အိတ်, မျက်မှန်)

ဆေးဝါး အမှား ကာကွယ်ရေးမှာ ISMP (Institute for Safe Medication Practices) ရဲ့ **hierarchy of effectiveness** က ပိုတိကျတယ် —

| Leverage | Strategy |
| --- | --- |
| **မြင့် (system)** | Forcing function; barrier နဲ့ fail-safe; automation |
| **အလယ် (system + လူ)** | Standardization, protocol; redundancy; warning, alert, reminder, checklist |
| **နိမ့် (လူ)** | Rule နဲ့ policy; education; အချက်အလက် ရရှိနိုင်မှု; **"ပိုသတိထား" ဆိုတဲ့ အကြံ** |

ISMP ရဲ့ ဆိုချက် — education က system-focused strategy ထက် ထိရောက်မှု နည်းတယ်၊ "education တစ်ခုတည်းနဲ့ ဒီအဆင့် ဘေးကင်းမှုကို မရနိုင်ဘူး"။ Rule နဲ့ policy က အရေးကြီးပေမဲ့ **မကြာခဏ ချိုးဖောက်ခံရလို့** ယုံကြည်လို့ မရဘူး။ ပြီးတော့ — "**strategy တစ်ခုတည်း နဲ့ ရှားရှားပါးပါးမှ လုံလောက်တယ်**" — layer ပေါင်းရမယ်။

ပွဲဦး scene ရဲ့ action item ငါးခုလုံးက ISMP ဇယားရဲ့ **အောက်ဆုံး** မှာ ရှိတယ်။

### 39.2 Software ဗားရှင်း

ဒီ hierarchy ကို software နဲ့ agent မှာ ဘာသာပြန်ရင် —

| အဆင့် | Software ဥပမာ | Agent ဥပမာ | အခန်း |
| --- | --- | --- | --- |
| **Elimination** | Production DB ကို laptop ကနေ ချိတ်လို့ **မရ**; hard delete API မရှိ | Agent ရဲ့ environment မှာ production credential **မရှိ** | ၃၅ |
| **Substitution** | Hard delete → soft delete; manual deploy → pipeline | Agent ကို shell အစား MCP tool (scope ကျဉ်း) | ၃၅, ၂၉ |
| **Engineering (forcing function, barrier)** | Branch protection, required check, type system, migration linter | Hook က `rm -rf` တား; sandbox; deny rule | ၁၆, ၁၇, ၁၈, ၂၅ |
| **Automation** | Auto-rollback, cert auto-renew, dependency auto-PR | Stop hook က test run ခိုင်း | ၂၉, ၃၁, ၃၂ |
| **Standardization** | PR template, runbook, config schema | Handoff ပုံစံ | ၂၀, ၂၂, ၃၆ |
| **Warning / checklist** | Lint warning, deploy checklist, confirm dialog | Permission prompt | ၂၃ |
| **Rule / policy** | Wiki "production ကို သတိ" | AGENTS.md "production မထိရ" | ၁၈, ၄၁ |
| **Education** | Team meeting, onboarding | — | ၄၉ |
| **"ပိုသတိထား"** | — | — | ၃၇ |

သတိထားစရာ — **agent instruction file (AGENTS.md, CLAUDE.md) ထဲ စာကြောင်း ထည့်တာ = rule/policy အဆင့်**။ Agent က instruction ကို မေ့နိုင်, လိုက်မနာနိုင် (အခန်း ၁၉, ၃၅ Replit)။ ဒါကြောင့် agent အတွက်လည်း hook/sandbox/credential (engineering/elimination) က ပိုခိုင်တယ်။

### 39.3 Action item ကို အဆင့် မြှင့်

Postmortem action item တစ်ခု ရေးပြီးရင် မေးပါ — **"ဒါကို တစ်ဆင့် အပေါ် ရွှေ့လို့ ရလား"**။

ပွဲဦး scene ရဲ့ action item တွေကို မြှင့်ကြည့် —

| မူလ (rule/education) | မြှင့်ပြီး |
| --- | --- |
| Wiki "production DB ကို သတိ" | **Engineering** — Production DB credential ကို default ပေးမထား; ယာယီ access (1 နာရီ) + audit |
| Team meeting ပြန်ပြော | (education ကို ထားနိုင် — ဒါပေမဲ့ **အပို** အဖြစ်သာ) |
| Onboarding doc | **Standardization** — "production access" runbook + tool |
| AGENTS.md "production မထိရ" | **Elimination** — Agent environment မှာ production URL/credential မရှိ; **Engineering** — hook က production hostname ပါတဲ့ command တား |
| Deploy checklist | **Automation** — checklist ထဲက အချက်ကို CI check လုပ် |

မြှင့်လို့ မရတဲ့ အခြေအနေတွေ ရှိတယ် — ကုန်ကျစရိတ် များလွန်း, အချိန် မရှိ, နည်းပညာ မရ။ အဲ့ဒီအခါ —

- **နိမ့်တဲ့ အဆင့် ကို ယာယီ** — rule ကို ယာယီ ထည့်ပြီး engineering fix ကို ticket ဖွင့်။ Rule ကို "ယာယီ — #ticket ပြီးရင် ဖြုတ်" လို့ မှတ် (အခန်း ၄၄ rule debt)။
- **Layer ပေါင်း** — ISMP — strategy တစ်ခုတည်း မလုံလောက်။ Checklist (အလယ်) + education (နိမ့်) ကို ပေါင်း။

### 39.4 Design ပြောင်းခြင်း — အကောင်းဆုံး ဒါပေမဲ့ အခက်ဆုံး

Elimination (design ပြောင်း) က ထိရောက်ဆုံး — ဒါပေမဲ့ postmortem action item တွေမှာ အနည်းဆုံး တွေ့ရတယ်။ ဘာကြောင့်လဲ —

- **ကြီးတယ်** — "Database access model ကို ပြန်ဒီဇိုင်း" က sprint တစ်ခုစာ မဟုတ်ဘူး။
- **ပိုင်ရှင် မရှင်း** — Incident ကို ကြုံခဲ့တဲ့ team က design ကို မပိုင်ဘူး။
- **"ဒီတစ်ခါပဲ ဖြစ်တာ"** — Incident တစ်ခုတည်းအတွက် design ကြီး ပြောင်းဖို့ တန်လား။

ဒါကြောင့် —

- **Near miss (အခန်း ၃၈) နဲ့ incident တွေကို စုကြည့်** — ပုံစံ တူတဲ့ incident ၃ ခု ရှိရင် "ဒီတစ်ခါပဲ" မဟုတ်တော့ဘူး။ Design ပြောင်းဖို့ အကြောင်းပြချက် ခိုင်လာတယ်။
- **Error budget (အခန်း ၃၄)** — Budget ကုန်ရင် reliability ကို ဦးစားပေး — design ပြောင်းဖို့ အချိန်ရ။
- **SRE ရဲ့ ဥပမာ** — SRE စာအုပ်ရဲ့ postmortem အခန်းမှာ action item ဥပမာက "**fragile backend ကို ပြန်ရေး**" — ထပ်ခါ page ကို ကာကွယ်ဖို့ — design အဆင့်။

### 39.5 Action item တကယ် ပြီးဖို့

ထိရောက်တဲ့ action item ရေးပြီး **မလုပ်ဖြစ်ရင်** — ဘာမှ မပြောင်းဘူး။ Action item ပျောက်တတ်တဲ့ အကြောင်း —

- Owner မရှိ ("team")
- ရက် မရှိ
- Ticket မရှိ — postmortem doc ထဲမှာပဲ
- Feature အလုပ်နဲ့ ယှဉ်ပြိုင် — အမြဲ ရှုံး

ကာကွယ်နည်း —

- **Owner တစ်ယောက်, ရက်, ticket** — postmortem template မှာ မဖြစ်မနေ (အခန်း ၃၇)
- **Priority ကို incident ပြင်းထန်မှုနဲ့ ချိတ်** — SRE error budget policy — incident တစ်ခုက budget ၂၀% ကျော်သုံးရင် P0 action item အနည်းဆုံး တစ်ခု (အခန်း ၃၄)
- **ပုံမှန် ပြန်ကြည့်** — လစဉ် "ဖွင့်ထားတဲ့ postmortem action item" review
- **"မလုပ်တော့ဘူး" ကိုလည်း ဆုံးဖြတ်ချက်အဖြစ်** — ပိတ်ရင် အကြောင်းပြချက်နဲ့ ပိတ် — "ကုန်ကျစရိတ် များလို့ risk ကို လက်ခံ" — ဒါလည်း ရိုးသားတဲ့ ဆုံးဖြတ်ချက်

### 39.6 Rule ထပ်ထည့်တာရဲ့ ကုန်ကျစရိတ်

Rule အသစ် ထည့်တာ **အခမဲ့ မဟုတ်ဘူး**။ Rule တိုင်း —

- ဖတ်ရမယ့် စာ တစ်ကြောင်း ထပ်တိုး
- တခြား rule နဲ့ ဆန့်ကျင်နိုင်
- ဘယ်တော့မှ မဖြုတ်ဖြစ်

Rule တွေ စုလာရင် — **ဘယ်သူမှ မဖတ်တော့တဲ့ rule စာအုပ်** (အခန်း ၄၁)။ Agent instruction file မှာ ပိုဆိုးတယ် — instruction များလေ agent က လိုက်နာနှုန်း ကျလေ (အခန်း ၁၈ — IFScale လေ့လာချက်)။

ဒါကြောင့် postmortem တိုင်းက rule တစ်ခု ထပ်ထည့်ရင် — နှစ်အနည်းငယ် ကြာရင် rule ရာချီ။ မေးရမယ့် မေးခွန်း —

1. ဒါကို **စက်က** တားလို့ ရလား → ရရင် rule မထည့်ဘဲ guardrail
2. Rule ထည့်ရမယ်ဆိုရင် — **ဘယ် rule ကို ဖြုတ်** လို့ ရလဲ
3. Rule မှာ **သက်တမ်း** ရှိလား (ယာယီ rule)

### 39.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Hierarchy | Postmortem template မှာ action အမျိုးအစား column | Review မှာ "တစ်ဆင့် မြှင့်လို့ရလား" မေး | Rule ထည့်ခါနီး "hook/sandbox နဲ့ ရလား" မေး |
| Design ပြောင်း | Error budget + quarterly planning | Incident ပုံစံ ၃ ခုရင် | Incident ပုံစံ ၂ ခုရင် |
| Tracking | Action item dashboard | Ticket + လစဉ် review | Issue + လစဉ် ပြန်ဖတ် |
| Rule cost | Rule review board | Rule ထည့်ရင် တစ်ခု ဖြုတ် | AGENTS.md ကို တိုတို ထား |

One-man team အတွက် အထူး သတိ — agent မှားတိုင်း AGENTS.md ထဲ စာကြောင်း ထပ်ထည့်ချင်တယ်။ အဲ့ဒါ ISMP ရဲ့ "rule/policy" အဆင့်။ အရင် မေးပါ — hook, deny rule, sandbox, credential ဖယ်ခြင်းနဲ့ ရလား။

## မှတ်ထားရန်

- Hierarchy — elimination > substitution > engineering/forcing function > automation > standardization > warning/checklist > rule/policy > education > "ပိုသတိထား"။
- "ပိုသတိထား" ≠ action item။ Rule နဲ့ education = low leverage။
- AGENTS.md စာကြောင်း = rule အဆင့်။ Hook/sandbox/credential ဖယ် = engineering/elimination။
- Action item တိုင်း "တစ်ဆင့် မြှင့်လို့ ရလား" မေး။ မရရင် ယာယီ rule + engineering ticket။
- Strategy တစ်ခုတည်း မလုံလောက် — layer ပေါင်း။
- Owner, ရက်, ticket, လစဉ် review။ Rule ထည့်ရင် ကုန်ကျစရိတ် ရှိ — ဖြုတ်ဖို့ စဉ်းစား။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး postmortem ၃ ခုရဲ့ action item တွေကို §39.2 ဇယားရဲ့ အဆင့်နဲ့ ခွဲပါ။ ဘယ်နှခုက rule/education အဆင့်လဲ။
2. Rule/education action item တစ်ခုကို ယူပြီး engineering ဒါမှမဟုတ် elimination အဖြစ် ပြန်ရေးကြည့်ပါ။
3. ကိုယ့် AGENTS.md (ဒါမှမဟုတ် agent instruction) ထဲက စာကြောင်း တစ်ခုကို hook ဒါမှမဟုတ် deny rule အဖြစ် ပြောင်းပါ။ ပြီးရင် စာကြောင်းကို ဖြုတ်ပါ။

## Sources

- NIOSH (CDC). [About Hierarchy of Controls](https://www.cdc.gov/niosh/hierarchy-of-controls/about/index.html).
- ISMP (2026). [Implement high-leverage and layered risk-reduction strategies using ISMP's hierarchy of effectiveness](https://home.ecri.org/blogs/ismp-alerts-and-articles-library/implement-high-leverage-and-layered-risk-reduction-strategies-using-ismp-s-hierarchy-of-effectiveness). *ISMP Medication Safety Alert! Acute Care*, 31(1).
- Lunney, J. & Lueder, S. (2016). [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/). In *Site Reliability Engineering*. O'Reilly.
