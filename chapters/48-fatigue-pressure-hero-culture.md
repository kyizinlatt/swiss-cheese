# အခန်း ၄၈ — ပင်ပန်းမှု၊ အချိန်ဖိအား၊ "hero culture" ရဲ့ အန္တရာယ်

![Chapter 48 illustration](../assets/chapter-48-fatigue.png)

> ည ၃ နာရီ။ ဒီ အပတ်ထဲ တတိယ အကြိမ် page ခံရတာ။
>
> ကိုကို က ဒီ system ကို အကောင်းဆုံး သိတဲ့ လူ။ အကြိမ်တိုင်း သူ ထပြင်တယ်။ Slack မှာ "🙏 ကိုကို legend" တွေ တက်လာတယ်။ Quarterly review မှာ "most valuable engineer" ဆု ရတယ်။
>
> ဒီည သူ မျက်လုံး မှုန်နေတယ်။ `prod` နဲ့ `staging` terminal နှစ်ခု ဖွင့်ထားတယ်။ `DROP` ကို မှားတဲ့ window မှာ ရိုက်လိုက်တယ်။
>
> မနက်ကျတော့ လူတိုင်း မေးတယ် — "ကိုကို လို လူက ဘယ်လို ဒီလို မှားနိုင်တာလဲ"။

## ဒီအခန်းပြီးရင်

- ပင်ပန်းမှုနဲ့ အချိန်ဖိအားက အမှား ပုံစံကို ဘယ်လို ပြောင်းလဲ နားလည်မယ်။
- "Hero culture" က ဘာလို့ latent condition ဖြစ်လဲ မြင်မယ်။
- On-call load နဲ့ burnout ကို စနစ်တကျ ကန့်သတ်တတ်မယ်။
- Agent က ဖိအား လျှော့ပေးနိုင်သလို ဖိအား ပိုပေးနိုင်တာကိုလည်း သိမယ်။

### 48.1 ပင်ပန်းတဲ့ ဦးနှောက် = အရက်သောက်ထားတဲ့ ဦးနှောက်

အခန်း ၃ မှာ Williamson နဲ့ Feyer (2000) ရဲ့ study ကို ပြောခဲ့တယ် — ၁၇–၁၉ နာရီ နိုးနေရင် စမ်းသပ်မှု တချို့မှာ သွေးထဲ အရက် 0.05% နဲ့ တူတူ သို့မဟုတ် ပိုဆိုးတယ်။

အပေါ်က ကိုကို ရဲ့ အမှားကို ပြန်ကြည့် —

- **သူ မသိလို့ မဟုတ်ဘူး** — သူ ဒီ system ကို အကောင်းဆုံး သိတယ်။
- **Slip** (အခန်း ၄) — လုပ်ချင်တာ မှန်ပေမဲ့ လုပ်တဲ့အခါ လွဲ။ ပင်ပန်းရင် slip နဲ့ lapse တွေ အထူး များတယ်။
- ကျွမ်းကျင်မှုက ပင်ပန်းမှုကို မကာကွယ်ဘူး။ ကျွမ်းကျင်တဲ့လူက **အလိုအလျောက်** လုပ်တတ်လို့ attention လျော့ချိန်မှာ ပိုလို့တောင် ချော်နိုင်တယ်။

ဒါကြောင့် "ကိုကို လို လူက ဘယ်လို မှားလဲ" ဆိုတဲ့ မေးခွန်းက မှားနေတယ်။ မှန်တဲ့ မေးခွန်းက **"ဒီ အပတ်ထဲ တတိယ အကြိမ် ည ၃ နာရီ page ခံရအောင် ဘာက ဖြစ်စေလဲ"**။

### 48.2 အချိန်ဖိအား က ဘာ ပြောင်းလဲလဲ

Deadline ကပ်လာရင် ပထမဆုံး ဖြတ်ချခံရတာ ဘာလဲ —

| ဖြတ်ချခံရတာ | အခန်း | ဘာ ဖြစ်လာလဲ |
| --- | --- | --- |
| Design review | ၁၀ | "Code ရေးရင်း စဉ်းစားမယ်" |
| Test | ၂၄ | "နောက် sprint မှာ ထည့်မယ်" |
| Review အရည်အသွေး | ၂၂, ၂၃ | Rubber-stamp approve |
| Staged rollout | ၃၀ | "အကုန် တစ်ခါတည်း ထုတ်လိုက်" |
| Postmortem | ၃၇ | "ပြင်ပြီးပြီ၊ ရှေ့ဆက်" |

ဒါက **အချိန်ဖိအားက layer တွေကို တစ်ပြိုင်နက် ပါးစေတယ်** ဆိုတဲ့ အဓိပ္ပာယ်ပါ။ အပေါက်တွေ တစ်ခုချင်း ဖြစ်တာ မဟုတ်ဘဲ **အကြောင်းရင်း တစ်ခုတည်း** ကနေ layer အများ ပါးသွားလို့ အပေါက်တွေ တန်းစီဖို့ အခွင့်အလမ်း မြင့်တယ်။

ဒါ့အပြင် ဖိအားအောက်မှာ normalization of deviance (အခန်း ၄၃) မြန်တယ် — "တစ်ခါ ကျော်လိုက်ရုံ" က "အမြဲ ကျော်" ဖြစ်သွားတယ်။

### 48.3 Hero culture — ဘာလို့ အန္တရာယ်ရှိလဲ

Hero culture ဆိုတာ ပြဿနာကို **စနစ်က ကာကွယ်တာ** ထက် **လူတစ်ယောက်က ကယ်တင်တာ** ကို ချီးကျူးတဲ့ ယဉ်ကျေးမှု။

Gene Kim တို့ရဲ့ ဝတ္ထု *The Phoenix Project* (2013) ထဲက "Brent" ဆိုတဲ့ ဇာတ်ကောင်က ဒီ ပုံစံကို ကောင်းကောင်း ပြတယ် — အရာအားလုံး သူ့ဆီ ရောက်လာပြီး သူ မရှိရင် ဘာမှ မဖြစ်ဘူး။ (ဝတ္ထုဖြစ်ပေမဲ့ engineer အများ "ငါတို့ ရုံးမှာလည်း Brent ရှိတယ်" လို့ မှတ်ချက်ပေးကြတယ်။)

Hero culture ရဲ့ ပြဿနာ —

| ပြဿနာ | ရှင်းလင်းချက် |
| --- | --- |
| **Single point of failure** | Hero ဖျား/ထွက်/ပင်ပန်း = system ကျ (bus factor = 1) |
| **Knowledge silo** | Hero ခေါင်းထဲမှာပဲ ရှိ — doc မရှိ (အခန်း ၄၅, ၄၉) |
| **Root cause မပြင်** | Hero က အမြဲ ကယ်လို့ "ပြဿနာ ပြေလည်ပြီ" ထင် — ထပ်ခါ ထပ်ခါ ဖြစ် |
| **Incentive လွဲ** | Fire ငြိမ်းသူ ဆုရ; fire မဖြစ်အောင် ကာကွယ်သူ မမြင်ရ |
| **Hero ကိုယ်တိုင် burnout** | ပြီးတော့ ပင်ပန်းမှု အမှား (48.1) |

နောက်ဆုံး အချက်က အရေးကြီးဆုံး — **ကာကွယ်တဲ့ အလုပ်က မမြင်ရဘူး**။ Incident မဖြစ်တဲ့ နေ့ကို ဘယ်သူမှ ဂုဏ်မပြုဘူး။ Test ရေးတဲ့သူ၊ alert noise လျှော့တဲ့သူ၊ runbook ပြင်တဲ့သူ — ဒါတွေက ည ၃ နာရီ ကယ်တင်တာထက် တန်ဖိုး ပိုရှိနိုင်ပေမဲ့ ချီးကျူးခံရ နည်းတယ်။

### 48.4 Google SRE ရဲ့ on-call ကန့်သတ်ချက်

Google SRE book ရဲ့ "Being On-Call" အခန်းက ကန့်သတ်ချက်တွေကို နံပါတ်နဲ့ ချမှတ်ထားတယ် —

| ကန့်သတ်ချက် | တန်ဖိုး |
| --- | --- |
| Operational work (ops) | အချိန်ရဲ့ **50%** ထက် မပို |
| On-call | ကျန်တဲ့ အချိန်ထဲက **25%** ထက် မပို |
| Incident | 12-hour shift တစ်ခုမှာ **အများဆုံး 2** ခု |
| Rotation အရွယ် | Single-site မှာ အနည်းဆုံး **8** ယောက်; dual-site မှာ site တစ်ခုစီ **6** ယောက် |

နှစ်ခု သိသာတယ် —

1. **"ကြိုးစားပါ" မဟုတ်ဘဲ နံပါတ်** — rule ကို တိုင်းတာလို့ ရအောင် လုပ်ထားတယ် (အခန်း ၄၁, ၄၂)။
2. **ကျော်ရင် စနစ်ကို ပြင်** — load များနေရင် လူကို "ပိုကြိုးစား" ခိုင်းတာ မဟုတ်ဘဲ ops ကို dev team ဆီ ပြန်ပို့တာ၊ alert ကို ပြင်တာ စသဖြင့်။ အဲဒီ အခန်းက "misconfigured monitoring is a common cause of operational overload" လို့ ဆိုတယ် — noisy alert (အခန်း ၃၄) က burnout ရဲ့ အကြောင်းရင်း တစ်ခု။

### 48.5 Burnout က ပတ်ဝန်းကျင် ပြဿနာ

DORA research က burnout ကို "overwork or stress ကြောင့် ရုပ်ပိုင်း၊ စိတ်ပိုင်း ပင်ပန်းနွမ်းနယ်မှု" လို့ ဖော်ပြပြီး Christina Maslach ရဲ့ အဖွဲ့အစည်းဆိုင်ရာ အန္တရာယ် အချက် ၆ ချက်ကို ကိုးကားတယ် —

1. Work overload — အလုပ် များလွန်း
2. Lack of control — ထိန်းချုပ်ခွင့် မရှိ
3. Insufficient rewards — ဆုလာဘ် မလုံလောက်
4. Breakdown of community — အဖွဲ့ စိတ် ပြိုကွဲ
5. Absence of fairness — တရားမျှတမှု မရှိ
6. Value conflicts — တန်ဖိုး ကွဲလွဲ

အဓိက စာကြောင်း — **အဖွဲ့အစည်း အများစုက "လူကို ပြင်" ဖို့ ကြိုးစားပြီး ပတ်ဝန်းကျင်ကို လျစ်လျူရှု** တယ်၊ ပတ်ဝန်းကျင်ကို ပြင်တာက အောင်မြင်ဖို့ ပိုများတယ်။ Yoga class နဲ့ meditation app ပေးတာ မဆိုးပေမဲ့ ည ၃ နာရီ page သုံးကြိမ် ဆိုတာကို မပြင်ရင် အလကားပဲ။

DORA က **deployment pain** — production ကို push တဲ့အခါ ကြောက်ရွံ့မှု — ကိုလည်း တိုင်းတယ်။ Deploy လုပ်ရ အပင်ပန်းဆုံး နေရာမှာ delivery performance အညံ့ဆုံး တွေ့ရတယ်လို့ ဆိုတယ်။ Continuous delivery practice တွေ (automated test, deploy pipeline — အခန်း ၂၄, ၂၉) က ဒီ စိုးရိမ်မှုကို လျှော့ပေးတယ်။ ဆိုလိုတာ — **safety layer ကောင်းကောင်း ရှိတာ ကိုယ်တိုင်က ပင်ပန်းမှု ကာကွယ်ရေး** ပါ။

### 48.6 လက်တွေ့ ကာကွယ်နည်း

| ပြဿနာ | စနစ်ဆိုင်ရာ ဖြေရှင်းချက် |
| --- | --- |
| ည page များ | Alert ကို actionable ဖြစ်မှ page; ကျန်တာ ticket (အခန်း ၃၄) |
| Page ပြီး နောက်နေ့ | ညဘက် page ခံရရင် နောက်နေ့ နောက်ကျ စ/အနားယူ — policy အဖြစ် |
| ပင်ပန်းချိန် destructive command | Prod terminal အရောင် ပြောင်း၊ confirm prompt, two-person rule (အခန်း ၃၅) |
| Hero | Bus factor ကို တိုင်း; hero ကို **doc ရေး/သင်ပေး** ဖို့ အချိန်ပေး; rotation ထဲ ထည့် |
| Deadline ဖိအား | "ဖြတ်လို့ မရတဲ့ layer" စာရင်း ကြိုသတ်မှတ် — gate ကို automation လုပ်ထား (အခန်း ၂၅) |
| ကာကွယ်မှု မမြင်ရ | "Incident မဖြစ်ခဲ့တဲ့ အလုပ်" ကို review မှာ ပြ — alert noise လျှော့တာ၊ toil ဖြတ်တာ |

အရေးကြီးတဲ့ ဒီဇိုင်း အချက် — **ဖိအားအောက်မှာ ဖြတ်ချလို့ မရတဲ့ layer** ကို automation လုပ်ထား။ Human review ကို deadline နေ့မှာ ကျော်လို့ ရပေမဲ့ CI gate ကို ကျော်ဖို့ ခက်တယ်။ ဖိအား မများခင် ဆုံးဖြတ်ထားတာက ဖိအားအောက် ဆုံးဖြတ်တာထက် ပိုကောင်းတယ်။

### 48.7 AI agent — ဖိအား လျှော့နိုင်၊ ပိုနိုင်

Agent က ဖိအားကို နှစ်ဘက်လုံး လှုပ်နိုင်တယ် —

**လျှော့ပေးနိုင်တာ**

- ည ၃ နာရီ log ဖတ်၊ timeline ဆွဲ၊ runbook ရှာ — ပင်ပန်းတဲ့ ဦးနှောက်ရဲ့ အလုပ်ကို ခွဲယူ
- Toil (ထပ်ခါထပ်ခါ လက်ဖြင့် လုပ်ရတာ) ကို automate
- "ဒီ command က prod ပေါ်မှာ run မှာ — သေချာလား" ဆိုတဲ့ ဒုတိယ မျက်လုံး

**ပိုပေးနိုင်တာ**

- **အရှိန်မြင့်** — Agent က code ကို မြန်မြန် ထုတ်လို့ review ရမယ့် ပမာဏ တက်; reviewer ပင်ပန်း → rubber-stamp (အခန်း ၂၃ approval fatigue)
- **"Agent ရှိတာပဲ" မျှော်လင့်ချက်** — Deadline ကို ပိုတိုစေ — "AI နဲ့ဆို နှစ်ရက်ဆို ရမှာပေါ့"
- **ညဘက် agent run** — Agent က ည တစ်ညလုံး အလုပ်လုပ်ပြီး မနက် PR ၂၀ ပုံ — ဘယ်သူ review မလဲ
- **One-man hero** — Agent ရှိလို့ "ငါ တစ်ယောက်တည်း အကုန်ရတယ်" — ဒါပေမဲ့ bus factor က 1 ပဲ

ပြင်နည်း — agent output ကို **လူရဲ့ review capacity** နဲ့ ကန့်သတ်။ ဥပမာ တစ်ရက် review လုပ်နိုင်တဲ့ PR အရေအတွက် ထက် agent ကို ပိုမဖွင့်ခိုင်း; PR တစ်ခုကို သေးသေး (အခန်း ၂၂) ထား။

### 48.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| ဖိအား အရင်းအမြစ် | Quarterly target, reorg | Runway, launch date | ကိုယ်တိုင် ချထားတဲ့ deadline, client |
| Hero | "Brent" — team ကြား ကွဲ | Founder / အစောဆုံး engineer | ကိုယ်ကိုယ်တိုင် (bus factor = 1 အမြဲ) |
| On-call | SRE လို ကန့်သတ်ချက်, rotation | Rotation သေး — အနည်းဆုံး alert ကို လျှော့ | ကိုယ်တစ်ယောက်တည်း — page level ကို **အလွန်** တင်းကျပ် |
| ပင်ပန်းချိန် guardrail | Change freeze, two-person rule | Prod access ကို ညဘက် ကန့်သတ် | "ည ၁၁ နောက် prod deploy မလုပ်" ကို ကိုယ့် script ထဲ hook |
| Agent | Agent output quota | PR size limit | Review လုပ်နိုင်သလောက်ပဲ agent ခိုင်း |

One-man team မှာ ကိုယ်တိုင်က hero ဖြစ်ပြီး on-call လည်း ကိုယ်ပဲ။ ဒါကြောင့် "ပင်ပန်းနေရင် ဆုံးဖြတ်ချက် မချနဲ့" ကို **rule ထက် guardrail** ဖြစ်အောင် — ဥပမာ deploy script က အချိန် စစ်ပြီး ညနက်ရင် extra confirm တောင်း။

## မှတ်ထားရန်

- ပင်ပန်းမှု = slip/lapse များ — ကျွမ်းကျင်မှုက မကာကွယ်။
- အချိန်ဖိအား က layer အများကို **တစ်ပြိုင်နက်** ပါးစေ — common cause။
- Hero culture = bus factor 1 + knowledge silo + root cause မပြင် + ကာကွယ်သူ မမြင်ရ။
- On-call ကို နံပါတ်နဲ့ ကန့်သတ် (SRE: ops ≤50%, shift တစ်ခု incident ≤2)။
- Burnout = ပတ်ဝန်းကျင် ပြဿနာ — လူကို မပြင်နဲ့၊ အလုပ်ကို ပြင်။
- ဖိအားအောက် ဖြတ်လို့ မရတဲ့ layer ကို ကြိုတင် automation လုပ်ထား။
- Agent က ဖိအား လျှော့နိုင်/ပိုနိုင် — output ကို review capacity နဲ့ ကန့်သတ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ပြီးခဲ့တဲ့ တစ်လ page / alert ကို ရေတွက်ပါ။ ဘယ်နှခုက တကယ် လုပ်ဆောင်ချက် လိုခဲ့လဲ။ မလိုတာတွေကို ticket level ချပါ။
2. ကိုယ့် အဖွဲ့ (ဒါမှမဟုတ် ကိုယ့် project) မှာ "ဒီ လူ မရှိရင် မဖြစ်" ဆိုတဲ့ system ကို ရှာပါ။ အဲဒီ လူကို runbook တစ်ခု ရေးဖို့ အချိန် ပေးပါ။
3. Deadline ကပ်ရင်တောင် မဖြတ်ရမယ့် layer ၃ ခုကို ရေးပါ။ အဲဒီထဲက ဘယ်ဟာ automation ဖြစ်ပြီးပြီလဲ။

## Sources

- Williamson, A. M. & Feyer, A.-M. (2000). [Moderate sleep deprivation produces impairments in cognitive and motor performance equivalent to legally prescribed levels of alcohol intoxication](https://pmc.ncbi.nlm.nih.gov/articles/PMC1739867). *Occupational and Environmental Medicine*, 57.
- Spadaccini, A. (2016). [Being On-Call](https://sre.google/sre-book/being-on-call/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- DORA. [Well-being](https://dora.dev/capabilities/well-being/) — burnout, deployment pain, rework.
- Kim, G., Behr, K. & Spafford, G. (2013). *The Phoenix Project*. IT Revolution Press. (ဝတ္ထု)
