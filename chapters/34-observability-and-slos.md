# အခန်း ၃၄ — Observability: logs, metrics, traces, alerts, SLO နဲ့ error budget

![Chapter 34 illustration](../assets/chapter-34-observability.png)

> ကားမောင်းနေတုန်း dashboard မှာ မီးလုံး ၄၀ ရှိတယ်။ တစ်ခုခုကတော့ အမြဲလိုလို လင်းနေတာပဲ။ "အဲ့ဟာ ခဏခဏ လင်းတတ်တာ" ဆိုပြီး လျစ်လျူရှုထားတယ်။
>
> တစ်နေ့ engine အပူချိန် မီး လင်းလာတယ်။ ဘယ်သူမှ သတိမထားမိဘူး။ တခြားမီး ၃ လုံးလည်း လင်းနေလို့ပါ။
>
> Dashboard ရှိတာနဲ့ သိတာနဲ့ မတူဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ပြဿနာကို monitoring က မဟုတ်ဘဲ user ဒါမှမဟုတ် customer က အရင် လာပြောမှ သိခဲ့ရတဲ့ အချိန်၊ ဒါမှမဟုတ် alert တွေ များလွန်းလို့ တကယ့် alert ကို လွတ်သွားခဲ့တဲ့ အတွေ့အကြုံ။

## ဒီအခန်းပြီးရင်

- Observability ကို Swiss cheese ရဲ့ နောက်ဆုံး အလွှာအဖြစ် နားလည်မယ်။
- Logs, metrics, traces တစ်ခုချင်း ဘာကို ဖြေပေးလဲ ခွဲသိမယ်။
- Alert ကောင်းနဲ့ ဆိုး ခွဲတတ်ပြီး alert fatigue ကို လျှော့တတ်မယ်။
- SLO နဲ့ error budget က speed နဲ့ safety ကို ဘယ်လို ချိန်ညှိပေးလဲ နားလည်မယ်။

### 34.1 နောက်ဆုံး အလွှာ

အခန်း ၂ ရဲ့ Swiss cheese မှာ review, test, gate, canary အကုန်လုံးကို ဖြတ်ပြီး ရောက်လာတဲ့ အမှားကို ဘယ်သူ ဖမ်းမလဲ။ Observability (စောင့်ကြည့်နိုင်မှု) ပါ။ ဒါက ကာကွယ်တဲ့ အလွှာ မဟုတ်ဘဲ ရှာဖွေတဲ့ အလွှာပါ။ ဒါပေမဲ့ တခြားအလွှာတွေက ဒီအလွှာပေါ် မှီခိုနေတယ်။ အခန်း ၂၉ ရဲ့ canary ကို observability မရှိရင် ဆုံးဖြတ်လို့ မရဘူး။ အခန်း ၃၁ ရဲ့ mitigate first ကလည်း ပြဿနာကို သိမှ စလို့ရတယ်။ Equifax (အခန်း ၂၇) က traffic စစ်တဲ့ observability layer ပျက်နေလို့ လ ၂ လကျော် မသိခဲ့ဘူး။

ပြဿနာကို ရှာတွေ့ဖို့ ကြာချိန် (time to detect) က user ထိခိုက်မှုရဲ့ အဓိက အစိတ်အပိုင်း ဖြစ်တယ်။

### 34.2 Logs, metrics, traces

| | မေးခွန်း | အားသာချက် | အားနည်းချက် |
| --- | --- | --- | --- |
| Metrics | ဘယ်လောက်လဲ (error rate, latency, request/s) | ဈေးပေါ၊ ကြာကြာ သိမ်းလို့ရ၊ alert လုပ်လွယ် | ဘာကြောင့်လဲ မပြော |
| Logs | ဘာဖြစ်ခဲ့လဲ (event တစ်ခုချင်း) | အသေးစိတ် | ဈေးကြီး၊ ရှာရခက်၊ secret ပါတတ် |
| Traces | ဘယ်မှာလဲ (request တစ်ခု service တွေကို ဖြတ်သွားပုံ) | Service ကြားမှာ နှေးတာ၊ fail တာ ရှာလို့ရ | တပ်ဆင်ရ ခက် |

လက်တွေ့မှာ metric က သတိပေးတယ်၊ trace က နေရာပြတယ်၊ log က အသေးစိတ် ပြတယ်။

Google SRE စာအုပ်က monitoring က မေးခွန်း နှစ်ခုကို ဖြေရမယ်လို့ ဆိုတယ်။ ဘာပျက်နေလဲ (symptom) နဲ့ ဘာကြောင့်လဲ (cause) ပါ။ ဒီခွဲခြားမှုကို ကောင်းမွန်တဲ့ monitoring ရဲ့ အရေးကြီးဆုံး ခွဲခြားမှု တစ်ခုလို့ ခေါ်တယ်။

### 34.3 Golden signals: ဘာကို အရင် တိုင်းမလဲ

SRE စာအုပ်မှာ four golden signals လို့ခေါ်တဲ့ အချက်လေးချက် ရှိတယ်။

| Signal | ဘာလဲ | ဥပမာ |
| --- | --- | --- |
| Latency | Request တစ်ခု ဆောင်ရွက်ဖို့ ကြာချိန် | p50, p99 response time၊ fail တဲ့ request ကို သီးခြားတိုင်း |
| Traffic | System အပေါ် ဝယ်လိုအား | Request/s, active user |
| Errors | Fail တဲ့ request နှုန်း | 5xx rate၊ 200 ပြန်ပေမဲ့ အကြောင်းအရာ မှားနေတာ |
| Saturation | System ဘယ်လောက် ပြည့်နေလဲ | CPU, memory, queue length, DB connection |

One-man team မှာ ဘာမှ မရှိသေးရင် ဒီလေးခုကနေ စပါ။ Errors ထဲမှာ အလွယ်ဆုံး လွတ်တတ်တာက HTTP 200 ပြန်ပေမဲ့ တကယ်က မှားနေတာပါ။ List ဗလာ ပြန်တာ၊ default တန်ဖိုး ပြန်တာ၊ "error" ပါတဲ့ JSON ပြန်တာမျိုးပေါ့။ ဒါကို ဖမ်းဖို့ black-box monitoring လိုတယ်။ User တစ်ယောက်လို အပြင်ကနေ login လုပ်ကြည့်၊ checkout လုပ်ကြည့်တဲ့ synthetic check မျိုးပါ။

SRE စာအုပ်က system အတွင်းက metric နဲ့ log ကို သုံးတဲ့ white-box monitoring ကို အများကြီး သုံးပြီး black-box ကို နည်းနည်း၊ ဒါပေမဲ့ အရေးပါတဲ့ နေရာမှာ သုံးဖို့ ပြောတယ်။ Black-box က တကယ် ပျက်နေပြီဆိုတဲ့ symptom ကို ပြတယ်။ White-box က ပျက်ခါနီးနေတာကို ကြိုပြနိုင်တယ်။

### 34.4 Alert ဆိုတာ လူကို နှိုးတဲ့ အရာ

Alert က observability ရဲ့ ထိပ်ဆုံးပါ။ လူကို ည ၃ နာရီ နှိုးတဲ့ အရာပါ။ SRE စာအုပ်ရဲ့ စည်းကမ်းအရ page တိုင်းက လုပ်ဆောင်လို့ရ (actionable) ရမယ်။ Page တိုင်းကို တုံ့ပြန်ဖို့ ဉာဏ်လိုရမယ်၊ စက်ရုပ်လို တုံ့ပြန်ရုံနဲ့ ရတယ်ဆိုရင် page မဖြစ်သင့်ဘူး။ Page က ပြဿနာအသစ် ဒါမှမဟုတ် အရင် မမြင်ဖူးတဲ့ ဖြစ်ရပ်အကြောင်း ဖြစ်သင့်တယ်။

ဒါ အခန်း ၂၃ ရဲ့ approval fatigue နဲ့ အတူတူပါပဲ။ Alert များလေ တစ်ခုချင်းရဲ့ တန်ဖိုး ကျလေပါ။ အခန်းအစက dashboard မီးလုံး ၄၀၊ အခန်း ၁ က alert override ၄၉ ကနေ ၉၆% ဆိုတာတွေ အဲ့ဒါပါပဲ။

| Alert ဆိုး | Alert ကောင်း |
| --- | --- |
| "CPU 80% ကျော်" (cause) | "Checkout error rate ၅% ကျော်တာ ၅ မိနစ်" (user ထိနေတဲ့ symptom) |
| ခဏခဏ ထပ်လာပြီး အလိုလို ပျောက် | ဆက်ရှိနေပြီး လူဝင်ကိုင်မှ ပြေ |
| အမြဲတမ်း "Restart လုပ်ပါ" ပဲ | Restart ကို automate လုပ်ပြီး alert မဖြစ်စေနဲ့ |
| Runbook link မပါ | Runbook link နဲ့ dashboard link ပါ (အခန်း ၃၆) |
| ဘယ်သူ့ ကိစ္စလဲ မရှင်း | Owner ရှင်း |

CPU, disk လို cause တွေကို dashboard ဒါမှမဟုတ် ticket မှာပဲ ထားပြီး user ခံစားရတဲ့ symptom ကိုပဲ page လုပ်ပါ။ CPU 95% ဖြစ်နေပေမဲ့ user အဆင်ပြေနေရင် ည ၃ နာရီ နှိုးစရာ မလိုဘူး။

Alert တွေကို ပုံမှန် ရှင်းလင်းပါ။ လစဉ် ပြန်ကြည့်ပြီး "ဒီ alert က ဘာ action ဖြစ်စေခဲ့လဲ" မေးပါ။ Action မရှိခဲ့ရင် ဖျက်ပါ ဒါမှမဟုတ် threshold ပြင်ပါ။

### 34.5 SLO နဲ့ error budget

SLI (Service Level Indicator) ဆိုတာ တိုင်းတဲ့ အရာပါ။ ဥပမာ အောင်မြင်တဲ့ request အရေအတွက်ကို request စုစုပေါင်းနဲ့ စားတာပေါ့။ SLO (Service Level Objective) က ပန်းတိုင်ပါ၊ ဥပမာ "၂၈ ရက်အတွင်း ၉၉.၉%"။ Error budget က `100% − SLO` ပါ။ ၉၉.၉% ဆိုရင် ၀.၁% ကျန်တယ်၊ ၂၈ ရက်မှာ မိနစ် ၄၀ လောက် ပျက်ခွင့်ရှိတယ်။

SLO ရဲ့ အဓိက အယူအဆက ၁၀၀% ဟာ ပန်းတိုင် မဟုတ်ဘူး ဆိုတာပါ။ User က ၉၉.၉% နဲ့ ၉၉.၉၉% ကွာခြားမှုကို မသိနိုင်လောက်ရင် အဲ့ဒီ ကွာခြားချက်အတွက် feature speed ကို စွန့်စရာ မလိုဘူး။

Error budget က speed နဲ့ safety ကို data နဲ့ ဆုံးဖြတ်ပေးတယ် (အခန်း ၅၂)။ Budget ကျန်သေးရင် feature ထုတ်၊ risk ယူ၊ experiment လုပ်လို့ရတယ်။ Budget ကုန်သွားရင် reliability ကို ဦးစားပေးရမယ်။

SRE Workbook ရဲ့ ဥပမာ error budget policy မှာ ပြီးခဲ့တဲ့ ၄ ပတ်အတွင်း budget ကုန်သွားရင် P0 issue နဲ့ security fix မှလွဲပြီး ပြောင်းလဲမှုနဲ့ release အားလုံးကို SLO ပြန်ရောက်တဲ့အထိ ရပ်ထားတယ်။ Incident တစ်ခုတည်းက ၄ ပတ်စာ budget ရဲ့ ၂၀% ကျော် သုံးသွားရင် postmortem လုပ်ပြီး P0 action item အနည်းဆုံး တစ်ခု ထုတ်ရတယ်။ Policy က အပြစ်ပေးဖို့ မဟုတ်ဘူးလို့ ရေးထားတယ်။ User ကို SLO ထပ်ခါထပ်ခါ မမီတာကနေ ကာကွယ်ဖို့နဲ့ reliability နဲ့ feature ကြား ချိန်ညှိဖို့ မက်လုံးပေးတာပါ။ Budget တွက်ပုံ ဒါမှမဟုတ် လုပ်ရမယ့် action အပေါ် အငြင်းပွားရင် CTO ဆီ escalate လုပ်တယ်။

ဒါက အခန်း ၃၃ ရဲ့ change freeze ကို data အပေါ် အခြေခံပြီး ကြိုသဘောတူထားတဲ့ ပုံစံ ပြောင်းထားတာပါ။ ပြက္ခဒိန်ပေါ်က ပွဲတော်ကြောင့် မဟုတ်ဘဲ တကယ့် reliability ကြောင့် ရပ်တာပါ။

### 34.6 Observability ကိုယ်တိုင်ရဲ့ အပေါက်

Monitoring system ကိုယ်တိုင်က ပျက်နေတဲ့ system ပေါ် မှီခိုနေတတ်တယ်။ Cloudflare 2019 နဲ့ Facebook 2021 (အခန်း ၃၀, ၃၂) လို incident ဖြစ်ရင် monitoring ပါ ပျက်သွားတယ်။ ပြင်ပ provider ကနေ black-box check တစ်ခု ထားပါ။

Alert ပို့တဲ့ လမ်းကြောင်း ပျက်နေတတ်တယ်။ GitLab 2017 (အခန်း ၂၈) မှာ backup fail email ကို DMARC ကြောင့် ငြင်းခံခဲ့ရတယ်။ Test alert ပို့ပြီး လမ်းကြောင်းကို ပုံမှန် စမ်းပါ။

အသံတိတ်နေတာက အဆင်ပြေတယ်လို့ မဆိုလိုဘူး။ Service ပျက်လို့ metric မပို့တော့ရင် alert မတက်ဘူး။ Data မရှိတာကိုလည်း alert လုပ်ပါ။

စုပေါင်းကိန်းက ပြဿနာကို ဖုံးတတ်တယ်။ Canary ၅% ရဲ့ error ကို စုစုပေါင်းမှာ ၁% လို့ပဲ ပြနေတတ်တယ် (အခန်း ၂၉)။ User အုပ်စု၊ region၊ ဗားရှင်း အလိုက် ခွဲကြည့်ပါ။

နောက်ဆုံးအနေနဲ့ log ထဲမှာ secret နဲ့ ကိုယ်ရေး data ပါသွားရင် observability ကိုယ်တိုင်က data ပေါက်ကြားမှု လမ်းကြောင်း ဖြစ်သွားတယ် (အခန်း ၃၂)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Monitoring ပြနေတာက "အားလုံးအဆင်ပြေ" ဖြစ်နေပေမဲ့ တကယ်တော့ metric မပို့တော့တာ၊ alert email ရောက်မလာတာ၊ ဒါမှမဟုတ် 200 ပြန်ပြီး မှားနေတာမျိုး တွေ့ခဲ့ဖူးလား။

### 34.7 Code agent နဲ့ observability

Agent ရေးတဲ့ code ထဲမှာ observability ပါအောင် ခိုင်းပါ။ Instruction ထဲမှာ "Feature အသစ်မှာ error ကို log နဲ့ metric ထုတ်ပါ၊ error ကို မျိုမထားပါနဲ့" လို့ ရေးထားပါ။ Agent တွေက error ကို မမြင်ရအောင် ဖုံးတဲ့ `try/except: pass` ကို ရေးတတ်တယ် (အခန်း ၁၉)။

Agent ကို incident data ဖတ်ခိုင်းတာလည်း အသုံးဝင်တယ်။ Log ထောင်ချီကို ကြည့်ပြီး pattern ရှာတာ agent တော်တယ်။ ဒါပေမဲ့ log ထဲမှာ secret နဲ့ ကိုယ်ရေး data ပါနိုင်လို့ (အခန်း ၃၅) agent ကို ပေးမယ့် data ကို အရင်စစ်ပါ။

Alert ရှင်းလင်းတာကိုလည်း agent ကို ခိုင်းလို့ရတယ်။ "ပြီးခဲ့တဲ့လ alert တွေထဲက ဘယ်ဟာက action မဖြစ်ခဲ့လဲ၊ ဘယ်ဟာ ထပ်နေလဲ" ဆိုတာ စက်ပိုင်းဆိုင်ရာ ခွဲခြမ်းစိတ်ဖြာမှုပါ။ Agent က deploy လုပ်ပြီးရင်လည်း error rate ကို ဗားရှင်းဟောင်းနဲ့ နှိုင်းယှဉ်ပြီး evidence ပြခိုင်းပါ (အခန်း ၂၀, ၂၉)။

### 34.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Signals | Service တိုင်းမှာ metrics + logs + traces | Metrics + logs၊ critical trace | Platform metrics + Sentry လို error tracker |
| Black-box | Region အများမှာ synthetic check | Uptime check + critical flow | ပြင်ပ uptime check + login/checkout synthetic |
| Alert | Symptom-based, runbook, လစဉ် review | Symptom-based, Slack + page | Alert ၃ ကနေ ၅ ခုပဲ၊ ဖုန်းကို ပို့ |
| SLO | Service တိုင်း၊ error budget policy | Critical service ၁ ခု ၂ ခု | ဆုံးဖြတ်ချက်ချဖို့ "Checkout ၉၉.၅%" လို တစ်ခု |
| Data မရှိရင် alert | ရှိ | ရှိ | Uptime check က ဖြည့်ပေး |

One-man team အတွက် alert ၃ ကနေ ၅ ခုထက် မများပါစေနဲ့။ တစ်ယောက်တည်းမှာ alert fatigue က အမြန်ဆုံး ရောက်လာတယ်၊ ပြီးတော့ ကိုယ့်နေရာ ဝင်ကြည့်ပေးမယ့် ဒုတိယလူ မရှိဘူး။

## မှတ်ထားရန်

- Observability က နောက်ဆုံး အလွှာ၊ ရှာဖွေတဲ့ အလွှာပါ။ Time to detect က user ထိခိုက်မှုရဲ့ အဓိက အပိုင်းပါ။
- Metric က သတိပေး၊ trace က နေရာပြ၊ log က အသေးစိတ်ပြ။ ဘာပျက်လဲ (symptom) နဲ့ ဘာကြောင့်လဲ (cause) ကို ခွဲပါ။
- Latency, traffic, errors, saturation ကနေ စပါ။ "200 ပြန်ပေမဲ့ မှား" တာကို black-box နဲ့ ဖမ်းပါ။
- Page တိုင်း actionable ဖြစ်ပြီး ဉာဏ်လိုရမယ်။ Symptom ကို page လုပ်၊ cause ကို dashboard မှာ ထား။ Alert ကို လစဉ် ရှင်းပါ။
- SLO နဲ့ error budget က speed နဲ့ safety ကို data နဲ့၊ ကြိုသဘောတူ policy နဲ့ ချိန်ပေးတယ်။ အပြစ်ပေးဖို့ မဟုတ်ဘူး။
- Monitoring ကိုယ်တိုင်မှာလည်း မှီခိုမှု၊ alert လမ်းကြောင်း၊ အသံတိတ်နေတာ၊ စုပေါင်းကိန်း၊ secret ဆိုတဲ့ အပေါက်တွေ ရှိတယ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ပြီးခဲ့တဲ့လ alert နဲ့ page တွေကို စာရင်းလုပ်ပါ။ တစ်ခုချင်းက action ဖြစ်ခဲ့လား၊ ဉာဏ်လိုခဲ့လား။ မလိုခဲ့ရင် ဖျက်ပါ။
2. Staging မှာ service ကို တမင် ရပ်ကြည့်ပြီး ဘယ်လောက်ကြာမှ ဘယ်လမ်းကြောင်းကနေ သိလဲ စမ်းပါ။ Metric ရပ်သွားရင် alert တက်လား။
3. အရေးကြီးဆုံး user flow တစ်ခုအတွက် SLI တစ်ခု သတ်မှတ်ပြီး ပြီးခဲ့တဲ့ ၂၈ ရက်ရဲ့ တန်ဖိုးကို တွက်ကြည့်ပါ။
## Sources

- Ewaschuk, R. (2016). [Monitoring Distributed Systems](https://sre.google/sre-book/monitoring-distributed-systems/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook: Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/). O'Reilly.
- Beyer, B. et al. (eds.) (2016). [Service Level Objectives](https://sre.google/sre-book/service-level-objectives/). In *Site Reliability Engineering*. O'Reilly.
