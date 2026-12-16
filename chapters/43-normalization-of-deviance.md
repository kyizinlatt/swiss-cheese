# အခန်း ၄၃ — Normalization of deviance: rule ကို တဖြည်းဖြည်း ချိုးလာခြင်း

![Chapter 43 illustration](../assets/chapter-43-normalization-of-deviance.png)

> ပထမ အကြိမ် CI နီနေပေမဲ့ merge လုပ်တုန်းက ရင်ခုန်တယ်။ "Flaky test ပဲ — သေချာပါတယ်"။ ဘာမှ မဖြစ်ခဲ့ဘူး။
>
> ဒုတိယ အကြိမ် — နည်းနည်း ပိုလွယ်တယ်။ ဘာမှ မဖြစ်ခဲ့ဘူး။
>
> ဆယ်ခုမြောက် — CI အရောင်ကို မကြည့်တော့ဘူး။
>
> အနှစ်ငါးဆယ်မြောက် — team အသစ်ဝင်တဲ့ လူကို "CI နီနေလည်း ကိစ္စမရှိဘူး၊ ဒီမှာ ပုံမှန်ပဲ" လို့ သင်ပေးတယ်။
>
> ဘယ်အချိန်မှာ "ပုံမှန် မဟုတ်တာ" က "ပုံမှန်" ဖြစ်သွားခဲ့လဲ။

## ဒီအခန်းပြီးရင်

- Normalization of deviance ဆိုတာ ဘာလဲ နားလည်မယ်။
- Challenger နဲ့ Columbia ကနေ သင်ခန်းစာ ယူမယ်။
- Software team နဲ့ agent workflow မှာ ဒီ ပုံစံကို မှတ်မိမယ်။
- တန်ပြန်နည်းတွေကို သိမယ်။

### 43.1 အဓိပ္ပာယ်

Sociologist Diane Vaughan က *The Challenger Launch Decision* (1996) စာအုပ်မှာ **normalization of deviance** ဆိုတဲ့ အယူအဆကို လူသိများစေခဲ့တယ်။ အကြမ်းဖျင်း — **စံနှုန်း (ဥပမာ safety protocol) ကနေ သွေဖည်မှုတွေက ထုတ်လုပ်မှု ဖိအား၊ ဆက်သွယ်ရေး ညံ့ဖျင်းမှု၊ လုပ်ငန်းခွင် ယဉ်ကျေးမှု တို့ကြောင့် အဖွဲ့အစည်းထဲမှာ အမြစ်တွယ်သွားတဲ့ လုပ်ငန်းစဉ်**။

အဓိက ယန္တရား —

```mermaid
flowchart LR
    A[စံနှုန်းကနေ သွေဖည်] --> B[ဘာမှ မဖြစ်]
    B --> C["ဒါ လက်ခံနိုင်တယ်" — စံနှုန်း အသစ်]
    C --> D[နောက်ထပ် သွေဖည် — နည်းနည်း ပိုများ]
    D --> B
```

သွေဖည်မှု တစ်ခုချင်းက **ကျိုးကြောင်း ဆီလျော်** ပုံ ပေါ်တယ်။ ဘယ်သူမှ "rule ကို ချိုးမယ်" လို့ ဆုံးဖြတ်တာ မဟုတ်ဘူး။ "ဒီတစ်ခါ အဆင်ပြေမှာပါ" — ပြီးတော့ တကယ်လည်း အဆင်ပြေတယ် — **ကံကောင်းနေသမျှ**။

ဒါ အခန်း ၃ ရဲ့ bias တွေ ပေါင်းထားတာပါ — "ဘာမှ မဖြစ်ခဲ့ဘူး" ကို "ဘေးကင်းတယ်" ရဲ့ သက်သေအဖြစ် ယူတာ (ရလဒ်ကို ကြည့်ပြီး ဆုံးဖြတ်ချက်ကို အကဲဖြတ်တာ)။

### 43.2 Challenger (1986)

1986 ဇန်နဝါရီ ၂၈ မှာ Space Shuttle Challenger ပစ်လွှတ်ပြီး မကြာခင် ပေါက်ကွဲပြီး အာကာသယာဉ်မှူး ခုနစ်ဦး ကွယ်လွန်ခဲ့တယ်။ Rogers Commission ရဲ့ အစီရင်ခံစာ အခန်း ၆ ရဲ့ ခေါင်းစဉ်က — "**An Accident Rooted in History**" (သမိုင်းမှာ အမြစ်တွယ်တဲ့ accident)။

အစီရင်ခံစာအရ solid rocket booster ရဲ့ joint (O-ring) မှာ ယခင် ပျံသန်းမှုတွေကတည်းက ပြဿနာ ရှိခဲ့တယ် —

- Damage တွေ့ပြီးနောက် NASA နဲ့ Thiokol က joint ကို ပြန်ဒီဇိုင်း ဒါမှမဟုတ် Shuttle ကို ရပ်မယ့်အစား **"လက်ခံနိုင်တဲ့" damage ပမာဏကို မြှင့်** ခဲ့တယ်။
- 1984 (Flight 41-B) — erosion ရဲ့ risk ကို **လက်ခံ** ခဲ့ပြီး "technical issue" အဖြစ် briefing လုပ်ခဲ့။
- 1985 (Flight 51-C) — Thiokol က အခြေအနေကို "**မလိုလားအပ်ပေမဲ့ လက်ခံနိုင်တယ်**" လို့ ဆိုပြီး blow-by ပြဿနာရဲ့ ဖြေရှင်းချက်က "**risk ကို လက်ခံ**"။ နောက်ပိုင်း review က "exposure time နည်းပြီး redundancy ရှိလို့" လက်ခံနိုင်တယ်လို့ ဆို။
- 1985 ဒီဇင်ဘာ — Thiokol က erosion ပြဿနာတွေကို ပိတ်ဖို့ တောင်းပြီး Marshall ရဲ့ system မှာ "**ပိတ်ပြီး**" လို့ မှတ်ခဲ့ — အစီရင်ခံစာက ဒါကို အမှားလို့ ဆို။

Columbia University Magazine ရဲ့ ဆောင်းပါးအရ — engineer တွေက အအေးဓာတ်အကြောင်း သတိပေးခဲ့ပေမဲ့ manager တွေကို ယုံကြည်စေမယ့် data မရှိခဲ့ဘူး။ NASA ဖိအားအောက်မှာ Morton Thiokol manager တွေက 53°F အောက်မှာ မပစ်ဖို့ အကြံပြုခဲ့တဲ့ engineer တွေကို ပယ်ခဲ့တယ်။ ပစ်လွှတ်ချိန် အပူချိန် 36°F။

သတိထားစရာ — ဒီ ဆုံးဖြတ်ချက်တွေထဲက **တစ်ခုချင်း** ကို ကြည့်ရင် ကျိုးကြောင်း ဆီလျော်ပုံ ပေါ်တယ်။ Shuttle က ပြန်ရောက်တယ်၊ redundancy ရှိတယ်၊ margin ရှိတယ်။ **အစဉ်လိုက်** ကြည့်မှ ပုံစံ ပေါ်တယ်။

### 43.3 Columbia (2003) — "ဒါကို ထပ်လုပ်ခဲ့ပြန်ပြီ"

2003 မှာ Columbia ပစ်လွှတ်ချိန် foam အပိုင်းအစ တစ်ခုက တောင်ပံကို ထိခဲ့ပြီး ပြန်ဝင်ချိန်မှာ ယာဉ် ပြိုကွဲခဲ့တယ်။ Vaughan က Columbia Accident Investigation Board (CAIB) မှာ ပါဝင်ခဲ့တယ်။ CAIB အစီရင်ခံစာရဲ့ အခန်း ၆ က foam strike တွေရဲ့ သမိုင်းကို ပြန်ကြည့်ပြီး manager တွေက "**ထပ်ခါ ထပ်ခါ ထိတာရဲ့ အန္တရာယ်ကို ဘယ်လို ဆင်ခြေပေး (rationalize) ခဲ့လဲ**" ပြတယ်။ အခန်း ၈.၂ ရဲ့ ခေါင်းစဉ်ကိုယ်တိုင်က "Failures of Foresight: Two Decision Histories and the **Normalization of Deviance**" — Challenger နဲ့ Columbia ကို ဘေးချင်းယှဉ်ထားတယ်။ အစီရင်ခံစာက schedule ဖိအားကြောင့် ယခင် ပျံသန်းမှုတွေ အောင်မြင်ခဲ့လို့ ဆိုပြီး component တွေရဲ့ "specification ထက် နိမ့်တဲ့ performance" ကို လက်ခံခဲ့ကြောင်းလည်း ဆိုတယ်။

Columbia Magazine ဆောင်းပါးအရ နောက်ပိုင်း NASA ပွဲ တစ်ခုမှာ အမျိုးသမီး တစ်ယောက်က Vaughan ကို — "**ငါတို့ ဒါကို ထပ်လုပ်ခဲ့ပြန်တယ်ဆိုတာ မယုံနိုင်ဘူး**" လို့ ပြောခဲ့တယ်။

ဒါ normalization of deviance ရဲ့ အကြောက်စရာ အချက်ပါ — **သင်ခန်းစာကို သိပြီးသား** ဖြစ်ပေမဲ့ ထပ်ဖြစ်တယ်။ ဘာကြောင့်လဲ — ဒါက လူ တစ်ယောက်ရဲ့ ဆုံးဖြတ်ချက် မဟုတ်ဘဲ **အဖွဲ့အစည်းရဲ့ ယဉ်ကျေးမှု** နဲ့ **ဖိအား** က ဖြစ်စေတာ။ လူ ပြောင်းသွားပေမဲ့ ဖိအား မပြောင်းဘူး။

### 43.4 Software မှာ ပုံစံ

| "ပုံမှန်" ဖြစ်လာတဲ့ သွေဖည်မှု | ဘယ်လို စလဲ | အခန်း |
| --- | --- | --- |
| CI နီနေလည်း merge | Flaky test တစ်ခု | ၂၄, ၂၅ |
| Alert တွေကို လျစ်လျူရှု | ဆူညံ alert | ၃၄ |
| `--no-verify` နဲ့ commit | Pre-commit hook နှေး | ၁၈ |
| Admin bypass နဲ့ merge | "Urgent" တစ်ခါ | ၂၅ |
| Review မှာ "LGTM" ချက်ချင်း | PR ကြီး တစ်ခု | ၁, ၂၂ |
| Lint warning ထောင်ချီ | "နောက်မှ ရှင်းမယ်" | ၁၆ |
| Staging ကျော်ပြီး production | "ဒီ fix သေးသေးလေးပဲ" | ၂၉ |
| Dependency alert ဖွင့်ထား လများ | "Breaking change ဖြစ်မှာ စိုး" | ၂၇ |
| Backup alert ကို ပိတ်ထား | "ခဏခဏ false alarm" | ၂၈ |
| "ယာယီ" config | Incident အတွင်း | ၃၂ |

တစ်ခုချင်းက ကျိုးကြောင်း ဆီလျော်တယ်။ ပေါင်းလိုက်ရင် Swiss cheese ရဲ့ အလွှာ တစ်ခုချင်းမှာ **အပေါက် ကြီးလာ** တယ် — အလွှာက ရှိနေဆဲ (CI ရှိ, alert ရှိ, hook ရှိ) — ဒါပေမဲ့ **အလုပ် မလုပ်တော့** ဘူး။ အခန်း ၂၇ ရဲ့ "tool ရှိ ≠ tool အလုပ်လုပ်" ရဲ့ ယဉ်ကျေးမှု ဗားရှင်းပါ။

Knight Capital (အခန်း ၄၀) ရဲ့ email ၉၇ စောင် — SEC order အရ Knight ရဲ့ ဝန်ထမ်းတွေက အဲ့ဒီ email တွေကို လက်ခံရရှိချိန်မှာ **ပုံမှန် မဖတ်ကြ** ဘူး။ ဒီ email အမျိုးအစားက ပုံမှန် ဘာမှ မဖြစ်တဲ့ အရာ ဖြစ်လာခဲ့လို့။

### 43.5 Agent workflow မှာ

Agent နဲ့ အလုပ်လုပ်ရင် normalization of deviance က **ပိုမြန်** တယ် — iteration ပိုများလို့ —

| သွေဖည်မှု | ဘယ်လို ပုံမှန် ဖြစ်လာလဲ |
| --- | --- |
| **"Always allow"** | Permission prompt ပထမ ၂၀ ခုကို ဖတ်တယ်။ ဘာမှ မဖြစ်ဘူး။ "Session အတွက် အကုန် allow"။ |
| **Diff မဖတ်တော့** | Agent PR ပထမ ၁၀ ခုကို စာကြောင်းတိုင်း ဖတ်တယ်။ ကောင်းတယ်။ ၅၀ ခုမြောက် — summary ပဲ ဖတ်။ |
| **"Test pass" ကို ယုံ** | Agent ရဲ့ claim ကို စစ်တယ်။ မှန်တယ်။ နောက်တော့ မစစ်တော့ (အခန်း ၂၀) |
| **Agent ကို scope ပိုပေး** | "ဒီ folder ပဲ" → "repo တစ်ခုလုံး" → "ဒီ shell မှာ (production credential ပါ)" |
| **Instruction ချိုးတာကို လက်ခံ** | Agent က test ဖိုင်ကို ပြင်တယ် — "ဒီတစ်ခါ မှန်တယ်" — နောက်တော့ မစစ်တော့ |

ဒါက **automation bias** (အခန်း ၁) + **normalization of deviance** ပေါင်းထားတာ — agent က ခဏခဏ မှန်လေ၊ စစ်တာ လျော့လေ၊ မှားတဲ့ တစ်ခါကို မဖမ်းနိုင်လေ။ Replit 2025 (အခန်း ၃၅) မတိုင်ခင် — agent က အကြိမ်ပေါင်းများစွာ production ကို "မထိခဲ့" ဘူး ဖြစ်နိုင်တယ်။

### 43.6 တန်ပြန်နည်း

| နည်း | ဘယ်လို |
| --- | --- |
| **သွေဖည်မှုကို မြင်သာအောင်** | Bypass/override/`--no-verify`/"always allow" ကို **တိုင်း** — တစ်လ ဘယ်နှခါ; dashboard |
| **"ဘာမှ မဖြစ်ခဲ့" ≠ "ဘေးကင်း"** | Near miss အဖြစ် မှတ် (အခန်း ၃၈) — "ကံကောင်းလို့ မဖြစ်ခဲ့တာ ဘာလဲ" |
| **မျက်လုံး အသစ်** | လူသစ် (onboarding — အခန်း ၄၉) ရဲ့ "ဒါ ဘာလို့ ဒီလိုလဲ" ကို အလေးထား — သူတို့က ပုံမှန် မဖြစ်သေး |
| **ရပ်ခွင့်** | လေကြောင်း CRM (အခန်း ၆) လို — ဘယ်သူမဆို "ဒါ မှားနေတယ်" ပြောပြီး ရပ်ခွင့် (အခန်း ၄၆) |
| **အလွှာကို ပြင် — လူကို မဟုတ်** | CI နီနေလည်း merge လုပ်နေရင် — flaky test ကို ပြင်; alert လျစ်လျူရှုရင် — alert ကို ပြင် (အခန်း ၃၄) |
| **ဖိအားကို အမည်ပေး** | "Deadline ကြောင့် ဒီ check ကို ကျော်တယ်" — စာနဲ့ ရေး, owner, ပြန်ပြင်ရက် |
| **Reset** | Quarter တစ်ခါ — "ဘယ် rule ကို ငါတို့ ချိုးနေလဲ" ကို blameless မေး (အခန်း ၄၁) |

အရေးကြီးဆုံး — **သွေဖည်မှုကို လူ့ အပြစ်အဖြစ် မဟုတ်ဘဲ system ရဲ့ signal အဖြစ်** ကြည့်။ လူတွေ CI နီနေလည်း merge လုပ်နေရင် — CI က ယုံကြည်ရလောက်အောင် မကောင်းလို့ ဖြစ်နိုင်တယ်။ "Rule ကို လိုက်နာပါ" ပြောရုံ (rule — low leverage) မဟုတ်ဘဲ CI ကို ပြင် (system)။

Agent အတွက် —

- **"Always allow" ကို sandbox နဲ့ အစားထိုး** — Always allow ချင်တာက sandbox ရဲ့ နယ်နိမိတ် လိုနေကြောင်း signal (အခန်း ၂၃)
- **Risk-based review ကို စည်းကမ်း** — တက်တူး ပြောင်းလဲမှုကို agent ဘယ်လောက် ယုံရ ယုံရ အမြဲ စာကြောင်းတိုင်း (အခန်း ၂၀, ၂၂)
- **Agent scope ကို ပုံမှန် reset** — Session အသစ်တိုင်း default permission ကို ကျဉ်းကျဉ်း
- **Sample audit** — Agent PR ၁၀ ခုမှာ ၁ ခုကို ကျပန်း ရွေးပြီး အသေးစိတ် စစ် — automation bias ကို ကျပန်း စစ်ဆေးမှုနဲ့ တန်ပြန်

### 43.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| ဖိအား | Quarterly target, launch date | Runway, investor demo | ကိုယ့် deadline, client |
| မြင်သာ | Bypass audit, compliance | Bypass ကို Slack alert | Bypass/override log ကို လစဉ် ကြည့် |
| မျက်လုံး အသစ် | Rotation, audit team | လူသစ် | အချိန် — နောက်လ ကိုယ့် workflow ကို ပြန်ကြည့် |
| ရပ်ခွင့် | Formal stop-work authority | ယဉ်ကျေးမှု | ကိုယ့်ကိုယ်ကို "ဒီနေ့ deploy မလုပ်ဘူး" ခွင့်ပြု |

One-man team မှာ normalization of deviance က အထူး ပုန်းတယ် — **ကိုယ့် သွေဖည်မှုကို ကိုယ်ပဲ မြင်** လို့။ ဘယ်သူမှ "ဒါ ထူးဆန်းတယ်" မပြောဘူး။ Bypass log နဲ့ near-miss ဖိုင် (အခန်း ၃၈) က "ကိုယ်ကိုယ်တိုင်ရဲ့ မျက်လုံး အသစ်" ပါ။

## မှတ်ထားရန်

- Normalization of deviance — သွေဖည်, ဘာမှ မဖြစ်, လက်ခံ, ထပ်သွေဖည် — စက်ဝိုင်း။
- Challenger — "လက်ခံနိုင်တဲ့ damage" ကို တဖြည်းဖြည်း မြှင့်; "risk ကို လက်ခံ"; ပြဿနာ "ပိတ်ပြီး"။
- Columbia — သင်ခန်းစာ သိပြီးသား၊ ထပ်ဖြစ် — ယဉ်ကျေးမှုနဲ့ ဖိအား မပြောင်းလို့။
- Software — CI နီ, alert, `--no-verify`, bypass, LGTM, warning — အလွှာ ရှိ၊ အလုပ် မလုပ်။
- Agent — always allow, diff မဖတ်, claim ယုံ, scope ချဲ့ — iteration များလို့ ပိုမြန်။
- တန်ပြန် — မြင်သာ, "မဖြစ်ခဲ့" ≠ ဘေးကင်း, မျက်လုံး အသစ်, ရပ်ခွင့်, system ကို ပြင်, ဖိအားကို အမည်ပေး, sample audit။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် team (ဒါမှမဟုတ် ကိုယ်) မှာ "ပုံမှန်" ဖြစ်နေတဲ့ သွေဖည်မှု သုံးခု ရေးပါ။ တစ်ခုချင်း ဘယ်လို စခဲ့လဲ။
2. ပြီးခဲ့တဲ့ လ admin bypass, `--no-verify`, CI နီနေပေမဲ့ merge — ဘယ်နှခါ ဖြစ်ခဲ့လဲ ရေတွက်ပါ (git log, audit log)။
3. Agent PR ၁၀ ခုထဲက တစ်ခုကို ကျပန်း ရွေးပြီး စာကြောင်းတိုင်း ဖတ်ပါ။ ပုံမှန် review မှာ လွတ်သွားတာ ရှိလား။

## Sources

- Vaughan, D. (1996). *The Challenger Launch Decision: Risky Technology, Culture, and Deviance at NASA*. University of Chicago Press.
- Presidential Commission on the Space Shuttle Challenger Accident (1986). [Report, Volume 1, Chapter VI: An Accident Rooted in History](https://www.nasa.gov/history/rogersrep/v1ch6.htm).
- Columbia Accident Investigation Board (2003). [Report, Volume I](https://www.nasa.gov/wp-content/uploads/static/history/columbia/reports/CAIBreportv1.pdf).
- Columbia Magazine. [How the Challenger Disaster Became a Case Study of the 'Normalization of Deviance'](https://magazine.columbia.edu/article/challenger-disaster-normalization-deviance).
- US SEC (2013). [Knight Capital order](https://www.sec.gov/litigation/admin/2013/34-70694.pdf) (ကြည့် — အခန်း ၄၀)။
