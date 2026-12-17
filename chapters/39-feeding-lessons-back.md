# အခန်း ၃၉ — သင်ခန်းစာကို စနစ်ထဲ ပြန်ထည့်ခြင်း: rule အသစ် vs automation vs design ပြောင်းခြင်း

![Chapter 39 illustration](../assets/chapter-39-systemic-learning.png)

> Postmortem ပြီးတော့ action item ငါးခု ထွက်လာတယ်။
>
> ၁။ Wiki မှာ "production database ကို ထိမယ်ဆိုရင် သတိထားပါ" ထည့်ရန်
> ၂။ Team meeting မှာ ဒီ incident ကို ပြန်ပြောပြရန်
> ၃။ Onboarding doc မှာ စာပိုဒ် တစ်ပိုဒ် ထည့်ရန်
> ၄။ AGENTS.md မှာ "production ကို မထိရ" စာကြောင်း ထည့်ရန်
> ၅။ Deploy checklist မှာ အချက် တစ်ချက် ထည့်ရန်
>
> ငါးခုလုံး ပြီးသွားတယ်။ ငါးခုလုံးက စာတွေချည်းပါ။ ဘယ်ဟာကမှ စက်နဲ့ မတားဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Incident ဒါမှမဟုတ် agent အမှား တစ်ခုပြီးတိုင်း wiki, README ဒါမှမဟုတ် AGENTS.md ထဲ စာကြောင်း ထပ်ထည့်ခဲ့ပေမဲ့ အမှားမျိုး ထပ်ဖြစ်ခဲ့တဲ့ အတွေ့အကြုံ။

## ဒီအခန်းပြီးရင်

- သင်ခန်းစာကို ပြန်ထည့်နည်း အမျိုးအစားတွေကို ထိရောက်မှု အစီအစဉ်နဲ့ ခွဲသိမယ်။
- "ပိုသတိထား" ဆိုတာ ဘာကြောင့် action item မဟုတ်လဲ နားလည်မယ်။
- Action item တစ်ခုကို အဆင့်မြှင့်တတ်မယ်။
- Code agent အတွက် သင်ခန်းစာ ပြန်ထည့်နည်းကို ရွေးတတ်မယ်။

### 39.1 ထိရောက်မှု အစီအစဉ်: hierarchy of controls

လုပ်ငန်းခွင် ဘေးကင်းရေးမှာ hierarchy of controls (ထိန်းချုပ်မှု အဆင့်ဆင့်) ဆိုတာ ရှိတယ်။ အမေရိကန် NIOSH ရဲ့ ပုံစံမှာ ထိရောက်ဆုံးကနေ အနည်းဆုံးအထိ ငါးဆင့် ရှိတယ်။

1. Elimination: အန္တရာယ်ကို အရင်းကနေ ဖယ်ရှား
2. Substitution: ပိုဘေးကင်းတဲ့ အရာနဲ့ အစားထိုး
3. Engineering controls: အကာအရံ၊ လေဝင်လေထွက် လို စက်နဲ့ ပတ်ဝန်းကျင်ကို ပြောင်းပြီး အန္တရာယ်နဲ့ ထိတွေ့မှုကို ကာကွယ်
4. Administrative controls: training, အလှည့်ကျ, အနားယူချိန် လို အလုပ်လုပ်ပုံ စည်းမျဉ်း
5. PPE: လက်အိတ်၊ မျက်မှန် လို ကိုယ်ပေါ် ဝတ်ဆင်တဲ့ ကာကွယ်ပစ္စည်း

ဆေးဝါး အမှား ကာကွယ်ရေးမှာ ISMP (Institute for Safe Medication Practices) ရဲ့ hierarchy of effectiveness က ပိုတိကျတယ်။

| Leverage | Strategy |
| --- | --- |
| မြင့် (system) | Forcing function၊ barrier နဲ့ fail-safe၊ automation |
| အလယ် (system + လူ) | Standardization, protocol၊ redundancy၊ warning, alert, reminder, checklist |
| နိမ့် (လူ) | Rule နဲ့ policy၊ education၊ အချက်အလက် ရနိုင်မှု၊ "ပိုသတိထား" ဆိုတဲ့ အကြံ |

ISMP အရ education က system ကို အဓိကထားတဲ့ strategy တွေထက် ထိရောက်မှု နည်းတယ်။ Education တစ်ခုတည်းနဲ့ လိုချင်တဲ့ ဘေးကင်းမှု အဆင့်ကို မရနိုင်ဘူးတဲ့။ Rule နဲ့ policy က အရေးကြီးပေမဲ့ မကြာခဏ ချိုးဖောက်ခံရလို့ ယုံလို့ မရဘူး။ ပြီးတော့ strategy တစ်ခုတည်းနဲ့ လုံလောက်တာ ရှားတယ်၊ layer တွေ ပေါင်းရမယ်လို့ ဆိုတယ်။

အခန်းအစက action item ငါးခုလုံးက ISMP ဇယားရဲ့ အောက်ဆုံးမှာ ရှိနေတယ်။

### 39.2 Software ဗားရှင်း

ဒီ hierarchy ကို software နဲ့ agent ဘက် ဘာသာပြန်ရင် ဒီလိုပါ။

| အဆင့် | Software ဥပမာ | Agent ဥပမာ | အခန်း |
| --- | --- | --- | --- |
| Elimination | Production DB ကို laptop ကနေ ချိတ်လို့ မရ၊ hard delete API မရှိ | Agent ရဲ့ environment မှာ production credential မရှိ | ၃၅ |
| Substitution | Hard delete အစား soft delete၊ manual deploy အစား pipeline | Agent ကို shell အစား scope ကျဉ်းတဲ့ MCP tool ပေး | ၃၅, ၂၉ |
| Engineering (forcing function, barrier) | Branch protection, required check, type system, migration linter | Hook က `rm -rf` ကို တား၊ sandbox၊ deny rule | ၁၆, ၁၇, ၁၈, ၂၅ |
| Automation | Auto-rollback, cert auto-renew, dependency auto-PR | Stop hook က test run ခိုင်း | ၂၉, ၃၁, ၃၂ |
| Standardization | PR template, runbook, config schema | Handoff ပုံစံ | ၂၀, ၂၂, ၃၆ |
| Warning / checklist | Lint warning, deploy checklist, confirm dialog | Permission prompt | ၂၃ |
| Rule / policy | Wiki "production ကို သတိ" | AGENTS.md "production မထိရ" | ၁၈, ၄၁ |
| Education | Team meeting, onboarding | — | ၄၉ |
| "ပိုသတိထား" | — | — | ၃၇ |

သတိထားစရာက agent instruction file (AGENTS.md, CLAUDE.md) ထဲ စာကြောင်း ထည့်တာဟာ rule/policy အဆင့်ပဲ ဖြစ်တယ် ဆိုတာပါ။ Agent က instruction ကို မေ့နိုင်တယ်၊ လိုက်မနာနိုင်ဘူး (အခန်း ၁၉၊ အခန်း ၃၅ က Replit)။ ဒါကြောင့် agent အတွက်လည်း hook, sandbox, credential ဖယ်တာ လို engineering နဲ့ elimination အဆင့်က ပိုခိုင်တယ်။

### 39.3 Action item ကို အဆင့်မြှင့်

Postmortem action item တစ်ခု ရေးပြီးတိုင်း "ဒါကို တစ်ဆင့် အပေါ် ရွှေ့လို့ ရလား" လို့ မေးပါ။

အခန်းအစက action item တွေကို မြှင့်ကြည့်ရအောင်။

| မူလ (rule/education) | မြှင့်ပြီး |
| --- | --- |
| Wiki "production DB ကို သတိ" | Engineering: Production DB credential ကို default မပေး၊ ၁ နာရီ ယာယီ access + audit |
| Team meeting မှာ ပြန်ပြော | Education ကို ထားလို့ရပေမဲ့ အပိုအဖြစ်ပဲ |
| Onboarding doc | Standardization: "production access" runbook နဲ့ tool |
| AGENTS.md "production မထိရ" | Elimination: Agent environment မှာ production URL/credential မထား။ Engineering: production hostname ပါတဲ့ command ကို hook က တား |
| Deploy checklist | Automation: checklist ထဲက အချက်ကို CI check အဖြစ် ပြောင်း |

ကုန်ကျစရိတ် များလွန်းလို့၊ အချိန်မရလို့၊ နည်းပညာအရ မဖြစ်နိုင်လို့ မြှင့်လို့ မရတာလည်း ရှိမယ်။ အဲ့ဒီအခါ နိမ့်တဲ့ အဆင့်ကို ယာယီ သုံးပါ။ Rule ကို ယာယီ ထည့်ပြီး engineering fix အတွက် ticket ဖွင့်ပါ။ Rule ဘေးမှာ "ယာယီ၊ #ticket ပြီးရင် ဖြုတ်ရန်" လို့ မှတ်ထားပါ (အခန်း ၄၄ ရဲ့ rule debt)။ ISMP ပြောသလို strategy တစ်ခုတည်း မလုံလောက်လို့ checklist (အလယ်) နဲ့ education (နိမ့်) ကို ပေါင်းသုံးပါ။

### 39.4 Design ပြောင်းခြင်း: အကောင်းဆုံး၊ ဒါပေမဲ့ အခက်ဆုံး

Elimination (design ပြောင်းတာ) က ထိရောက်ဆုံးပါ။ ဒါပေမဲ့ postmortem action item တွေထဲမှာ အနည်းဆုံး တွေ့ရတယ်။ "Database access model ကို ပြန်ဒီဇိုင်းဆွဲ" ဆိုတာ sprint တစ်ခုစာ အလုပ် မဟုတ်ဘူး။ Incident ကြုံခဲ့တဲ့ team က design ကို မပိုင်တာ များတယ်။ "ဒီတစ်ခါပဲ ဖြစ်တာပါ၊ incident တစ်ခုအတွက် design ကြီး ပြောင်းဖို့ တန်လို့လား" ဆိုတဲ့ မေးခွန်းလည်း ပေါ်လာတယ်။

ဒါကြောင့် near miss (အခန်း ၃၈) နဲ့ incident တွေကို စုကြည့်ပါ။ ပုံစံတူ incident ၃ ခု ရှိနေရင် "ဒီတစ်ခါပဲ" မဟုတ်တော့ဘူး၊ design ပြောင်းဖို့ အကြောင်းပြချက် ခိုင်လာတယ်။ Error budget (အခန်း ၃၄) ကုန်သွားရင်လည်း reliability ကို ဦးစားပေးရတာမို့ design ပြောင်းဖို့ အချိန်ရတယ်။ SRE စာအုပ်ရဲ့ postmortem အခန်းမှာ ပေးထားတဲ့ action item ဥပမာ တစ်ခုကလည်း page ထပ်မလာအောင် "fragile backend ကို ပြန်ရေး" ဆိုတာပါ။ Design အဆင့်ပါ။

### 39.5 Action item တကယ် ပြီးဖို့

ထိရောက်တဲ့ action item ရေးထားပြီး မလုပ်ဖြစ်ရင် ဘာမှ မပြောင်းဘူး။ Action item တွေ ပျောက်သွားတတ်တာက owner က "team" လို့ပဲ ရေးထားလို့၊ ရက် မရှိလို့၊ ticket မဖွင့်ဘဲ postmortem doc ထဲမှာပဲ ရှိနေလို့၊ feature အလုပ်နဲ့ ယှဉ်ပြိုင်ရပြီး အမြဲရှုံးလို့ပါ။

ကာကွယ်ဖို့ postmortem template (အခန်း ၃၇) မှာ owner တစ်ယောက်၊ ရက်၊ ticket ကို မဖြစ်မနေ ထည့်ခိုင်းပါ။ Priority ကို incident ပြင်းထန်မှုနဲ့ ချိတ်ပါ။ SRE error budget policy မှာ incident တစ်ခုက budget ၂၀% ကျော်သုံးရင် P0 action item အနည်းဆုံး တစ်ခု ထုတ်ရသလိုပါ (အခန်း ၃၄)။ ဖွင့်ထားတဲ့ postmortem action item တွေကို လစဉ် ပြန်ကြည့်ပါ။ "မလုပ်တော့ဘူး" ဆိုတာကိုလည်း ဆုံးဖြတ်ချက် တစ်ခုအဖြစ် လက်ခံပါ။ ပိတ်မယ်ဆိုရင် "ကုန်ကျစရိတ် များလို့ risk ကို လက်ခံတယ်" လို အကြောင်းပြချက်နဲ့ ပိတ်ပါ။ ဒါလည်း ရိုးသားတဲ့ ဆုံးဖြတ်ချက်ပါပဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** စာတစ်ကြောင်း ရေးထားရုံနဲ့ မရခဲ့တာကို hook, lint, CI check, permission ဖယ်တာ လို စက်ပိုင်းဆိုင်ရာ နည်းတစ်ခုနဲ့ အစားထိုးလိုက်လို့ အမှား တကယ် ရပ်သွားခဲ့တဲ့ ဥပမာ။

### 39.6 Rule ထပ်ထည့်တာရဲ့ ကုန်ကျစရိတ်

Rule အသစ် ထည့်တာ အခမဲ့ မဟုတ်ဘူး။ Rule တိုင်းက ဖတ်ရမယ့် စာ တစ်ကြောင်း ထပ်တိုးတယ်၊ တခြား rule နဲ့ ဆန့်ကျင်နိုင်တယ်၊ ပြီးတော့ ဘယ်တော့မှ ပြန်မဖြုတ်ဖြစ်ဘူး။

Rule တွေ စုလာရင် ဘယ်သူမှ မဖတ်တော့တဲ့ rule စာအုပ် ဖြစ်သွားတယ် (အခန်း ၄၁)။ Agent instruction file မှာ ပိုဆိုးတယ်။ Instruction များလေ agent လိုက်နာနှုန်း ကျလေ ဖြစ်တယ် (အခန်း ၁၈ က IFScale လေ့လာချက်)။

Postmortem တိုင်းက rule တစ်ခုစီ ထပ်ထည့်ရင် နှစ်အနည်းငယ်အတွင်း rule ရာချီ ဖြစ်လာမယ်။ ဒါကြောင့် rule မထည့်ခင် မေးခွန်း သုံးခု မေးပါ။ ဒါကို စက်က တားလို့ ရလား၊ ရရင် rule မထည့်ဘဲ guardrail ထည့်ပါ။ Rule ထည့်ရမယ်ဆိုရင် ဘယ် rule ကို ဖြုတ်လို့ ရလဲ။ ဒီ rule မှာ သက်တမ်း ရှိလား၊ ယာယီ rule လား။

### 39.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Hierarchy | Postmortem template မှာ action အမျိုးအစား column | Review မှာ "တစ်ဆင့် မြှင့်လို့ရလား" မေး | Rule ထည့်ခါနီး "hook/sandbox နဲ့ ရလား" မေး |
| Design ပြောင်း | Error budget + quarterly planning | Incident ပုံစံတူ ၃ ခု ဆိုရင် | Incident ပုံစံတူ ၂ ခု ဆိုရင် |
| Tracking | Action item dashboard | Ticket + လစဉ် review | Issue + လစဉ် ပြန်ဖတ် |
| Rule cost | Rule review board | Rule ထည့်ရင် တစ်ခု ဖြုတ် | AGENTS.md ကို တိုတိုထား |

One-man team မှာ အထူးသတိထားရမှာက agent မှားတိုင်း AGENTS.md ထဲ စာကြောင်း ထပ်ထည့်ချင်စိတ်ပါ။ အဲ့ဒါ ISMP ရဲ့ rule/policy အဆင့်ပဲ ရှိတယ်။ မထည့်ခင် hook, deny rule, sandbox, credential ဖယ်တာ နဲ့ ရလား အရင် မေးပါ။

## မှတ်ထားရန်

- ထိရောက်မှု အစီအစဉ်က elimination, substitution, engineering/forcing function, automation, standardization, warning/checklist, rule/policy, education, "ပိုသတိထား" ဆိုပြီး အပေါ်ကနေ အောက် ဆင်းသွားတယ်။
- "ပိုသတိထား" က action item မဟုတ်ဘူး။ Rule နဲ့ education က leverage နိမ့်တယ်။
- AGENTS.md ထဲက စာကြောင်းဟာ rule အဆင့်ပါ။ Hook, sandbox, credential ဖယ်တာက engineering နဲ့ elimination အဆင့်ပါ။
- Action item တိုင်းမှာ "တစ်ဆင့် မြှင့်လို့ ရလား" မေးပါ။ မရရင် ယာယီ rule ထည့်ပြီး engineering ticket ဖွင့်ပါ။
- Strategy တစ်ခုတည်း မလုံလောက်ဘူး၊ layer တွေ ပေါင်းပါ။
- Owner, ရက်, ticket ထားပြီး လစဉ် ပြန်ကြည့်ပါ။ Rule ထည့်တာမှာ ကုန်ကျစရိတ် ရှိတာမို့ ဖြုတ်ဖို့လည်း စဉ်းစားပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး postmortem ၃ ခုရဲ့ action item တွေကို 39.2 ဇယားရဲ့ အဆင့်တွေနဲ့ ခွဲပါ။ ဘယ်နှခုက rule နဲ့ education အဆင့်လဲ။
2. Rule ဒါမှမဟုတ် education action item တစ်ခုကို ယူပြီး engineering ဒါမှမဟုတ် elimination အဖြစ် ပြန်ရေးကြည့်ပါ။
3. ကိုယ့် AGENTS.md (ဒါမှမဟုတ် agent instruction) ထဲက စာကြောင်း တစ်ခုကို hook ဒါမှမဟုတ် deny rule အဖြစ် ပြောင်းပါ။ ပြီးရင် အဲ့ဒီ စာကြောင်းကို ဖြုတ်ပါ။
## Sources

- NIOSH (CDC). [About Hierarchy of Controls](https://www.cdc.gov/niosh/hierarchy-of-controls/about/index.html).
- ISMP (2026). [Implement high-leverage and layered risk-reduction strategies using ISMP's hierarchy of effectiveness](https://home.ecri.org/blogs/ismp-alerts-and-articles-library/implement-high-leverage-and-layered-risk-reduction-strategies-using-ismp-s-hierarchy-of-effectiveness). *ISMP Medication Safety Alert! Acute Care*, 31(1).
- Lunney, J. & Lueder, S. (2016). [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/). In *Site Reliability Engineering*. O'Reilly.
