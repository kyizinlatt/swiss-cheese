# အခန်း ၃၄ — Observability: logs, metrics, traces, alerts, SLO နဲ့ error budget

![Chapter 34 illustration](../assets/chapter-34-observability.png)

> ကားမောင်းနေတုန်း dashboard မှာ မီးလုံး ၄၀ ရှိတယ်။ တစ်ခုခု လင်းနေတာ အမြဲလိုလို။ "အဲ့ဟာ ခဏခဏ လင်းတတ်တာ" ဆိုပြီး လျစ်လျူရှု ထားတယ်။
>
> တစ်နေ့ engine အပူချိန် မီး လင်းတယ်။ ဘယ်သူမှ မမြင်ဘူး — တခြား မီး ၃ လုံးလည်း လင်းနေလို့။
>
> Dashboard ရှိတာနဲ့ **သိတာ** မတူဘူး။

## ဒီအခန်းပြီးရင်

- Observability ကို Swiss cheese ရဲ့ **နောက်ဆုံး အလွှာ** အဖြစ် နားလည်မယ်။
- Logs, metrics, traces တစ်ခုချင်း ဘာကို ဖြေလဲ ခွဲသိမယ်။
- Alert ကောင်း/ဆိုး ခွဲတတ်ပြီး alert fatigue ကို လျှော့တတ်မယ်။
- SLO နဲ့ error budget က speed vs safety ကို ဘယ်လို ချိန်ညှိလဲ နားလည်မယ်။

### 34.1 နောက်ဆုံး အလွှာ

အခန်း ၂ ရဲ့ Swiss cheese မှာ review, test, gate, canary တွေ အကုန် ဖြတ်ပြီး ရောက်လာတဲ့ အမှားကို ဘယ်သူ ဖမ်းလဲ — **observability** (စောင့်ကြည့်နိုင်မှု)။ ဒါက ကာကွယ်တဲ့ အလွှာ မဟုတ်ဘဲ **ရှာဖွေတဲ့** အလွှာပါ။ ဒါပေမဲ့ —

- အခန်း ၂၉ ရဲ့ canary ကို observability မရှိရင် ဆုံးဖြတ်လို့ မရ။
- အခန်း ၃၁ ရဲ့ "mitigate first" က ပြဿနာကို **သိမှ** စလို့ရ။
- Equifax (အခန်း ၂၇) က လ ၂ လကျော် မသိခဲ့ — observability layer (traffic စစ်ဆေး) ပျက်နေလို့။

ပြဿနာကို ရှာတွေ့ဖို့ ကြာချိန် (time to detect) က user ထိခိုက်မှုရဲ့ အဓိက အစိတ်အပိုင်း ဖြစ်တယ်။

### 34.2 Logs, metrics, traces

| | မေးခွန်း | အားသာချက် | အားနည်းချက် |
| --- | --- | --- | --- |
| **Metrics** | **ဘယ်လောက်** — error rate, latency, request/s | ဈေးပေါ, အချိန်ကြာ သိမ်း, alert လုပ်လွယ် | "ဘာကြောင့်" မပြော |
| **Logs** | **ဘာဖြစ်ခဲ့လဲ** — event တစ်ခုချင်း | အသေးစိတ် | ဈေးကြီး, ရှာရခက်, secret ပါတတ် |
| **Traces** | **ဘယ်မှာ** — request တစ်ခုက service တွေကို ဖြတ်သွားပုံ | Service ကြား နှေးတာ/fail တာ ရှာ | တပ်ဆင်ရ ခက် |

လက်တွေ့ အစီအစဉ် — **metric က သတိပေး → trace က နေရာ ပြ → log က အသေးစိတ်**။

Google SRE စာအုပ်က monitoring က မေးခွန်း နှစ်ခု ဖြေရမယ်လို့ ဆိုတယ် — "**ဘာ ပျက်နေလဲ** (symptom) နဲ့ **ဘာကြောင့်လဲ** (cause)"။ ဒီ ခွဲခြားမှုကို ကောင်းမွန်တဲ့ monitoring ရဲ့ "အရေးကြီးဆုံး ခွဲခြားမှု တစ်ခု" လို့ ခေါ်တယ်။

### 34.3 Golden signals — ဘာကို အရင် တိုင်းမလဲ

SRE စာအုပ်ရဲ့ **four golden signals** —

| Signal | ဘာလဲ | ဥပမာ |
| --- | --- | --- |
| **Latency** | Request ကို ဆောင်ရွက်ဖို့ ကြာချိန် | p50, p99 response time — **fail တဲ့ request ကို သီးခြား** |
| **Traffic** | System အပေါ် ဝယ်လိုအား | Request/s, active user |
| **Errors** | Fail တဲ့ request နှုန်း | 5xx rate, "200 ပြန်ပေမဲ့ အကြောင်းအရာ မှား" |
| **Saturation** | System ဘယ်လောက် "ပြည့်" နေလဲ | CPU, memory, queue length, DB connection |

One-man team က ဘာမှ မရှိသေးရင် ဒီ လေးခုကနေ စပါ။ "Errors" ထဲမှာ အလွယ်ဆုံး လွတ်တတ်တာ — **HTTP 200 ပြန်ပေမဲ့ အမှား** (ဗလာ list, default တန်ဖိုး, "error" ဆိုတဲ့ JSON)။ ဒါကို ဖမ်းဖို့ **black-box** monitoring လိုတယ် — user တစ်ယောက်လို အပြင်ကနေ စစ်တာ (synthetic check — login လုပ်, checkout လုပ်ကြည့်)။

SRE စာအုပ်က white-box (system အတွင်း metric, log) ကို အများကြီး သုံးပြီး black-box ကို အနည်းငယ် ဒါပေမဲ့ **အရေးပါပါ** သုံးတာကို ပေါင်းစပ်တယ်။ Black-box က symptom ကို ပြတယ် (တကယ် ပျက်နေပြီ)၊ white-box က ပျက်ခါနီးကို ပြနိုင်တယ်။

### 34.4 Alert — လူကို နှိုးတဲ့ အရာ

Alert က observability ရဲ့ **ထိပ်ဆုံး** — လူကို ည ၃ နာရီ နှိုးတဲ့ အရာ။ SRE စာအုပ်ရဲ့ စည်းကမ်း —

- "**Page တိုင်းက လုပ်ဆောင်လို့ရ (actionable) ရမယ်**"
- "**Page တုံ့ပြန်မှု တိုင်းမှာ ဉာဏ် လိုရမယ်။** စက်ရုပ်လို တုံ့ပြန်ရုံ လုံလောက်ရင် page မဖြစ်သင့်ဘူး"
- Page က ပြဿနာ **အသစ်** ဒါမှမဟုတ် အရင် မမြင်ဖူးတဲ့ ဖြစ်ရပ်အကြောင်း ဖြစ်သင့်တယ်

ဒါ အခန်း ၂၃ ရဲ့ approval fatigue နဲ့ အတူတူပါပဲ — alert များလေ တစ်ခုချင်း တန်ဖိုး ကျလေ။ ပွဲဦး scene ရဲ့ dashboard မီးလုံး ၄၀။ အခန်း ၁ ရဲ့ alert override ၄၉–၉၆%။

| Alert ဆိုး | Alert ကောင်း |
| --- | --- |
| "CPU 80% ကျော်" (cause) | "Checkout error rate ၅% ကျော် ၅ မိနစ်" (symptom — user ထိ) |
| ခဏခဏ ထပ်လာ, အလိုလို ပျောက် | ဆက်ရှိနေ, လူ ဝင်ရောက်မှ ပြေ |
| "Restart လုပ်ပါ" — အမြဲ တူ | Restart ကို automate, alert မဖြစ်စေနဲ့ |
| Runbook link မပါ | Runbook link + dashboard link (အခန်း ၃၆) |
| ဘယ်သူ့ ကိစ္စလဲ မရှင်း | Owner ရှင်း |

**Cause** (CPU, disk) ကို dashboard/ticket မှာ ထား၊ **symptom** (user ခံစားရတာ) ကိုပဲ page လုပ်။ CPU 95% ဖြစ်ပေမဲ့ user အဆင်ပြေရင် ည ၃ နာရီ နှိုးစရာ မလိုဘူး။

**Alert ကို ပုံမှန် ရှင်းလင်း** — လစဉ် alert တွေကို ပြန်ကြည့် — "ဒီ alert က ဘာ action ဖြစ်စေခဲ့လဲ"။ Action မရှိခဲ့ရင် ဖျက် ဒါမှမဟုတ် threshold ပြင်။

### 34.5 SLO နဲ့ error budget

**SLI** (Service Level Indicator) — တိုင်းတဲ့ အရာ။ ဥပမာ "အောင်မြင်တဲ့ request / request စုစုပေါင်း"။
**SLO** (Service Level Objective) — ပန်းတိုင်။ ဥပမာ "၂၈ ရက်အတွင်း ၉၉.၉%"။
**Error budget** — `100% − SLO`။ ၉၉.၉% ဆိုရင် ၀.၁% — ၂၈ ရက်မှာ ~၄၀ မိနစ်လောက် "ပျက်ခွင့်"။

SLO ရဲ့ အဓိက အယူအဆက **၁၀၀% က ပန်းတိုင် မဟုတ်ဘူး** — user က ၉၉.၉% နဲ့ ၉၉.၉၉% ကွာခြားမှုကို မသိနိုင်လောက်ရင် အဲ့ဒီ ကွာခြားချက်အတွက် feature speed ကို စွန့်လွှတ်စရာ မလိုဘူး။

Error budget က **speed vs safety** ကို ဒေတာနဲ့ ဆုံးဖြတ်ပေးတယ် (အခန်း ၅၂) —

- Budget **ကျန်ရင်** → feature ထုတ်, risk ယူ, experiment လုပ်
- Budget **ကုန်ရင်** → reliability ကို ဦးစားပေး

SRE Workbook ရဲ့ ဥပမာ error budget policy —

- ပြီးခဲ့တဲ့ ၄ ပတ်မှာ budget ကုန်သွားရင် **P0 issue နဲ့ security fix မှလွဲ ပြောင်းလဲမှု/release အားလုံး ရပ်** — SLO ပြန်ရောက်မှ ပြန်စ။
- Incident တစ်ခုတည်းက ၄ ပတ် budget ရဲ့ **၂၀% ကျော်** သုံးရင် postmortem + P0 action item အနည်းဆုံး တစ်ခု။
- Policy က **အပြစ်ပေးခြင်း မဟုတ်** — user ကို ထပ်ခါ ထပ်ခါ SLO မမီတာကနေ ကာကွယ်ပြီး reliability နဲ့ feature ကြား ချိန်ညှိဖို့ မက်လုံးပေးတာ။
- Budget တွက်ချက်မှု ဒါမှမဟုတ် လုပ်ရမယ့် action အငြင်းပွားရင် CTO ဆီ escalate။

ဒါက အခန်း ၃၃ ရဲ့ change freeze ကို **data ပေါ် အခြေခံပြီး၊ ကြိုတင် သဘောတူထားတဲ့** ပုံစံ ပြောင်းထားတာပါ — ပြက္ခဒိန် (ပွဲတော်) ကြောင့် မဟုတ်ဘဲ တကယ့် reliability ကြောင့် ရပ်တာ။

### 34.6 Observability ကိုယ်တိုင်ရဲ့ အပေါက်

- **Monitoring system က ပျက်နေတဲ့ system ပေါ် မှီခို** — Cloudflare 2019, Facebook 2021 (အခန်း ၃၀, ၃၂) လို — incident ဖြစ်ရင် monitoring ပါ ပျက်။ အပြင်က (ပြင်ပ provider က) black-box check တစ်ခု ထား။
- **Alert ပို့တဲ့ လမ်းကြောင်း ပျက်** — GitLab 2017 (အခန်း ၂၈) — backup fail email ကို DMARC ကြောင့် ငြင်း။ Alert လမ်းကြောင်းကို ပုံမှန် စမ်း (test alert)။
- **"အသံတိတ်" က "အဆင်ပြေ" မဟုတ်** — Metric ရပ်သွားရင် (service ပျက်လို့ metric မပို့တော့) alert မတက်ဘူး — "data မရှိ" ကိုလည်း alert လုပ်။
- **Aggregate က ဖုံး** — Canary ၅% ရဲ့ error ကို စုစုပေါင်း ၁% လို့ ပြ (အခန်း ၂၉)။ User အုပ်စု, region, ဗားရှင်း အလိုက် ခွဲကြည့်။
- **Log ထဲ secret/ကိုယ်ရေး data** — Observability က data ပေါက်ကြားမှု လမ်းကြောင်း ဖြစ်နိုင်တယ် (အခန်း ၃၂)။

### 34.7 Code agent နဲ့ observability

- **Agent ရဲ့ code မှာ observability ပါခိုင်း** — Instruction: "Feature အသစ်မှာ error ကို log/metric ထုတ်, error ကို မျိုမချ"။ Agent တွေ `try/except: pass` ရေးတတ်တယ် (အခန်း ၁၉) — error ကို **မမြင်ရအောင်** ဖုံးတာ။
- **Agent ကို incident data ဖတ်ခိုင်း** — Log ထောင်ချီ ကြည့်ပြီး pattern ရှာတာ agent ကောင်းတယ်။ ဒါပေမဲ့ — log ထဲ secret ရှိနိုင်, ကိုယ်ရေး data ရှိနိုင် (အခန်း ၃၅)။ Agent ကို ပေးမယ့် data ကို စစ်။
- **Agent ကို alert ရှင်းလင်းခိုင်း** — "ပြီးခဲ့တဲ့ လ alert တွေ — ဘယ်ဟာ action မရှိခဲ့လဲ, ဘယ်ဟာ ထပ်နေလဲ" — စက်ပိုင်းဆိုင်ရာ ခွဲခြမ်းစိတ်ဖြာ။
- **Agent ရဲ့ deploy ပြီး verify** — "Deploy ပြီး error rate ကို ဗားရှင်း ဟောင်းနဲ့ နှိုင်းယှဉ် evidence ပြ" (အခန်း ၂၀, ၂၉)။

### 34.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Signals | Metrics + logs + traces, service တိုင်း | Metrics + logs, critical trace | Platform metrics + error tracker (Sentry လို) |
| Black-box | Synthetic check region အများ | Uptime check + critical flow | ပြင်ပ uptime check + login/checkout synthetic |
| Alert | Symptom-based, runbook, လစဉ် review | Symptom-based, Slack + page | **Alert ၃–၅ ခုပဲ**, ဖုန်းကို |
| SLO | Service တိုင်း, error budget policy | Critical service ၁–၂ ခု | "Checkout ၉၉.၅%" လို တစ်ခု — ဆုံးဖြတ်ချက် အတွက် |
| "Data မရှိ" alert | ✅ | ✅ | Uptime check က ဖြည့် |

One-man team အတွက် — alert ၃–၅ ခုထက် မများပါစေနဲ့။ တစ်ယောက်တည်းမှာ alert fatigue က အမြန်ဆုံး ရောက်တယ်၊ ပြီးတော့ ဖုံးပေးမယ့် ဒုတိယလူ မရှိဘူး။

## မှတ်ထားရန်

- Observability = နောက်ဆုံး အလွှာ — ရှာဖွေတဲ့ အလွှာ။ Time to detect က user ထိခိုက်မှုရဲ့ အဓိက အပိုင်း။
- Metric → trace → log။ "ဘာပျက်လဲ" (symptom) နဲ့ "ဘာကြောင့်လဲ" (cause) ခွဲ။
- Golden signals — latency, traffic, errors, saturation။ "200 ပေမဲ့ မှား" ကို black-box နဲ့ ဖမ်း။
- Page တိုင်း actionable, ဉာဏ်လို။ Symptom ကို page, cause ကို dashboard။ Alert ကို လစဉ် ရှင်း။
- SLO + error budget — speed vs safety ကို data နဲ့, ကြိုတင် သဘောတူ policy နဲ့။ အပြစ်ပေးခြင်း မဟုတ်။
- Monitoring ကိုယ်တိုင်ရဲ့ အပေါက် — မှီခို, alert လမ်းကြောင်း, အသံတိတ်, aggregate, secret။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ပြီးခဲ့တဲ့ လ alert/page တွေကို စာရင်းလုပ်ပါ။ တစ်ခုချင်း — action ဖြစ်ခဲ့လား, ဉာဏ် လိုခဲ့လား။ မလိုခဲ့ရင် ဖျက်ပါ။
2. Service ကို တမင် ရပ်ပြီး (staging) ဘယ်လောက်ကြာမှ ဘယ်လမ်းကြောင်းနဲ့ သိလဲ စမ်းပါ။ Metric ရပ်သွားရင် alert တက်လား။
3. အရေးကြီးဆုံး user flow တစ်ခုအတွက် SLI တစ်ခု သတ်မှတ်ပြီး ပြီးခဲ့တဲ့ ၂၈ ရက်ရဲ့ တန်ဖိုးကို တွက်ပါ။

## Sources

- Ewaschuk, R. (2016). [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook: Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/). O'Reilly.
- Beyer, B. et al. (eds.) (2016). [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/). In *Site Reliability Engineering*. O'Reilly.
