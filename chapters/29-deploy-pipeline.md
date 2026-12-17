# အခန်း ၂၉ — Deploy pipeline: staging, canary, blue-green, progressive rollout

![Chapter 29 illustration](../assets/chapter-29-progressive-rollout.png)

> ဟင်းအိုး အကြီးကြီး ချက်ပြီးရင် ဧည့်သည် တစ်ရာကို မကျွေးခင် ဇွန်းတစ်ဇွန်း မြည်းကြည့်တယ်။
>
> ကိုယ့်လျှာ တစ်ခုတည်းနဲ့ မြည်းရင် ငံလွန်းတာကို သိမယ်။ ဒါပေမဲ့ ဧည့်သည်တစ်ယောက်က ပဲ မစားနိုင်တာကိုတော့ မသိဘူး။
>
> ပိုကောင်းတဲ့နည်းက ဧည့်သည် ငါးယောက်ကို အရင်ကျွေးပြီး မျက်နှာကြည့်တာပါ။ အဆင်ပြေရင် နောက်ထပ် နှစ်ဆယ်။ ပြီးမှ အကုန်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Staging မှာ အဆင်ပြေပေမဲ့ production မှာမှ ပေါ်လာတဲ့ ပြဿနာ၊ ဒါမှမဟုတ် user အကုန်ကို တစ်ခါတည်း ဖြန့်လိုက်လို့ အကုန်လုံး ထိခိုက်ခဲ့တာ။ အဆင့်လိုက် ဖြန့်ခဲ့ရင် ဘယ်လောက် သက်သာမလဲ။

## ဒီအခန်းပြီးရင်

- Deploy က ဘာကြောင့် incident ရဲ့ အဓိကအစ ဖြစ်လဲ သိမယ်။
- Staging, canary, blue-green, progressive rollout တစ်ခုချင်းက ဘယ်အပေါက်ကို ပိတ်လဲ နားလည်မယ်။
- Canary ကို ဘယ်လို အဓိပ္ပာယ်ရှိအောင် စစ်ရမလဲ သိမယ်။
- One-man team အတွက် အလွယ်ဆုံး progressive rollout ကို ရွေးတတ်မယ်။

### 29.1 ပြောင်းလဲမှုက incident ရဲ့ အဓိကအစ

Google ရဲ့ *Site Reliability Engineering* စာအုပ်က SRE အဖွဲ့ တွေ့ရှိချက်အရ outage တွေရဲ့ ၇၀% လောက်က live system ကို ပြောင်းလဲမှုကြောင့်လို့ ဆိုတယ်။ SRE Workbook ရဲ့ postmortem ခွဲခြမ်းစိတ်ဖြာချက် (2010–2017) မှာ outage အစပျိုးချက်တွေက ဒီလိုပါ။

| အစပျိုးချက် | % |
| --- | --- |
| Binary push (code deploy) | ၃၇% |
| Configuration push | ၃၁% |
| User behavior ပြောင်းတာ | ၉% |
| Processing pipeline | ၆% |
| တခြား (service provider, performance, capacity, hardware) | ကျန်တာ |

Code နဲ့ config push ပေါင်းရင် ၆၈% လောက်ရှိတယ်။ ဆိုလိုတာက deploy ကို ဘယ်လို လုပ်လဲ ဆိုတာ safety ရဲ့ အကြီးဆုံး လီဗာတစ်ခုပါ။

SRE စာအုပ်က ပြောင်းလဲမှု စီမံခန့်ခွဲဖို့ automation သုံးခု အကြံပြုတယ်။ တစ်ဖြည်းဖြည်း ဖြန့်တာ (progressive rollout)၊ ပြဿနာကို မြန်မြန်နဲ့ တိကျစွာ ရှာတာ (observability၊ အခန်း ၃၄)၊ လုံခြုံစွာ ပြန်ရုပ်တာ (rollback၊ အခန်း ၃၁)။ ဒီအခန်းက ပထမအချက်ပါ။

### 29.2 Pipeline ရဲ့ အလွှာများ

```mermaid
flowchart LR
    A[Merge] --> B[Artifact တစ်ခုပဲ build]
    B --> C[Staging]
    C --> D[Canary ~1–5%]
    D --> E[Progressive 10% → 50%]
    E --> F[100%]
    D -. ပြဿနာ .-> R[Rollback]
    E -. ပြဿနာ .-> R
```

| အလွှာ | ဘာဖမ်းလဲ | ဘာမဖမ်းလဲ |
| --- | --- | --- |
| Build once | "Staging မှာ စမ်းခဲ့တာနဲ့ production ကို တင်တာ မတူ" ဆိုတဲ့ ပြဿနာ | |
| Staging | Deploy ကိုယ်တိုင် အလုပ်ဖြစ်လား၊ config, migration, ပြင်ပ service ချိတ်ဆက်မှု | တကယ့် traffic၊ data အရွယ်၊ user အပြုအမူ |
| Canary | တကယ့် traffic မှာမှ ပေါ်တဲ့ ပြဿနာ၊ user အနည်းငယ်ပဲ ထိ | Canary ဆီ မရောက်တဲ့ user အမျိုးအစား၊ အချိန်ကြာမှ ပေါ်တဲ့ ပြဿနာ |
| Progressive | Load များမှ ပေါ်တဲ့ ပြဿနာ၊ blast radius ကို အဆင့်လိုက် ထိန်း | |

Build once, deploy many ဆိုတာ artifact (container image, binary) ကို တစ်ခါပဲ build ပြီး staging, canary, production အကုန်မှာ တူညီတဲ့ artifact ကို သုံးတာပါ။ Environment တစ်ခုချင်းအတွက် ပြန် build ရင် staging မှာ စမ်းခဲ့တာနဲ့ production ရောက်တာ မတူနိုင်တော့ဘူး။

### 29.3 Staging ရဲ့ ကန့်သတ်ချက်

Staging က အသုံးဝင်တယ်၊ ဒါပေမဲ့ production မဟုတ်ဘူး။ Data အရွယ်အစား မတူဘူး (row ၁,၀၀၀ နဲ့ သန်း ၁၀၀၊ အခန်း ၂၈ lock)။ Traffic ပုံစံ မတူဘူး (တစ်ယောက်တည်း click တာနဲ့ တစ်စက္ကန့် ထောင်ချီ)။ Feature flag, secret, limit လို config တွေ မတူဘူး (အခန်း ၃၂)။ ပြင်ပ service ကလည်း sandbox API နဲ့ တကယ့် API ကွာတယ်။

Staging မှာ အောင်ရင် "deploy လုပ်လို့ရပြီ" လို့ မဟုတ်ဘဲ "canary စလို့ရပြီ" လို့ နားလည်ပါ။

### 29.4 Canary

Google SRE Workbook က canary ကို service တစ်ခုမှာ ပြောင်းလဲမှုကို တစ်စိတ်တစ်ပိုင်း၊ အချိန်ကန့်သတ်ပြီး deploy လုပ်ကာ အကဲဖြတ်တာလို့ အဓိပ္ပာယ်ဖွင့်တယ်။ ပြောင်းလဲမှု ရတဲ့အပိုင်းက canary၊ ကျန်တာက control ပါ။

Canary ကို အဓိပ္ပာယ်ရှိအောင် လုပ်ဖို့ အချက်ငါးချက် ရှိတယ်။

ပထမ၊ canary နဲ့ control ကို သီးခြား နှိုင်းယှဉ်ပါ။ စုစုပေါင်း (aggregate) monitoring က canary ရဲ့ error ကို ဖုံးထားနိုင်တယ်။ Workbook ရဲ့ ဥပမာအရ traffic ၅% ရတဲ့ canary မှာ error ၂၀% ဖြစ်နေရင် စုစုပေါင်းမှာ ၁% လောက်ပဲ မြင်ရမယ်။ Dashboard က "အဆင်ပြေတယ်" လို့ ပြနေမယ်။

ဒုတိယ၊ metric ကို သေချာရွေးပါ။ HTTP status code, latency လို SLI (အခန်း ၃၄) တွေကနေ စပါ။ CPU လို ဆူညံတဲ့ metric ကို ရှောင်ပါ၊ canary ကို flaky ဖြစ်စေတယ်။ အရေးကြီးဆုံး အနည်းငယ်ကိုပဲ ရွေးပါ၊ ဒါဇင်တစ်ခုထက် မပိုပါစေနဲ့။ 400-level code တွေက user အပြုအမူကြောင့် ဖြစ်နိုင်လို့ ဖယ်ထားဖို့ စဉ်းစားပါ။

တတိယ၊ အချိန်ကို ချိန်ပါ။ Release ကြိမ်နှုန်းနဲ့ ကိုက်ရမယ်၊ နေ့စဉ် release လုပ်ရင် တစ်ပတ် canary ထားလို့ မဖြစ်ဘူး။ ကိုယ်စားပြုနိုင်လောက်အောင် ကြာရမယ်။ Performance ပြဿနာက load များမှ ပေါ်တတ်လို့ load အမြင့်ဆုံး အချိန်ပါရင် ပိုကောင်းတယ်။

စတုတ္ထ၊ အဆင့်လိုက် သွားပါ။ အသေးကနေစပြီး crash, request fail လို ရှင်းလင်းဆုံး signal ကို ကြည့်ပါ။ အောင်မှ ပိုကြီးတဲ့ အုပ်စုကို ဖြန့်ပါ။ တစ်ချိန်မှာ canary တစ်ခုပဲ run ပါ။

ပဉ္စမ၊ before/after နှိုင်းယှဉ်တာကို ရှောင်ပါ။ Deploy မတိုင်ခင် တစ်နာရီနဲ့ ပြီးနောက် တစ်နာရီကို နှိုင်းယှဉ်ရင် နေ့ရဲ့ အချိန်၊ ရက်သတ္တပတ်ရဲ့ နေ့ ကြောင့် ဆူညံတယ်။ တစ်ချိန်တည်းမှာ canary နဲ့ control ကို နှိုင်းယှဉ်တာက ပိုယုံရတယ်။

### 29.5 Blue-green

Martin Fowler (2010) ဖော်ပြတဲ့ blue-green မှာ production environment နှစ်ခု (blue, green) ထားတယ်။ တစ်ခုက live ဖြစ်နေတယ်။ ဗားရှင်းအသစ်ကို ကျန်တစ်ခုမှာ တင်ပြီး စမ်းတယ်။ Router ကို ပြောင်းပြီး traffic လွှဲတယ်။

| အားသာချက် | အားနည်းချက် |
| --- | --- |
| Rollback ဆိုတာ router ပြန်ပြောင်းရုံ၊ စက္ကန့်ပိုင်း | Environment နှစ်ခုမို့ ခဏတာ ကုန်ကျစရိတ် နှစ်ဆ |
| တကယ့် production infrastructure မှာ စမ်းပြီးမှ လွှဲ | 0% ကနေ 100% တစ်ခါတည်း၊ canary လို အဆင့်လိုက် မဟုတ် |
| ဗားရှင်းနှစ်ခု ရောမနေ | Database ကို မျှဝေသုံးလို့ schema က နှစ်ခုလုံးကို ထောက်ပံ့ရ |

Fowler ကိုယ်တိုင် database ကို စိန်ခေါ်မှုအဖြစ် ထောက်ပြတယ်။ Database refactoring ကို အရင်တင်ပြီး ဗားရှင်းနှစ်ခုလုံး ထောက်ပံ့အောင်လုပ်၊ ပြီးမှ app ကို တင်ရတယ်။ အခန်း ၂၈ က expand-contract နဲ့ အတူတူပါပဲ။ ဗားရှင်းအသစ် live ဖြစ်နေတုန်း ဖြစ်ခဲ့တဲ့ transaction တွေကို rollback လုပ်ရင် ဘယ်လို ကိုင်တွယ်မလဲ ဆိုတာလည်း စဉ်းစားရတယ်။

Blue-green နဲ့ canary ကို ပေါင်းသုံးလို့လည်း ရတယ်။ Green ကို traffic ၅% ပဲ အရင်ပို့တာမျိုးပါ။

### 29.6 Progressive rollout: code မဟုတ်တာတွေပါ

Progressive rollout ကို code deploy မှာတင် မဟုတ်ဘဲ production ကို ပြောင်းတဲ့ အရာအားလုံးမှာ သုံးဖို့ လိုတယ်။ Config ပြောင်းလဲမှု (အခန်း ၃၂၊ SRE ဇယားမှာ ၃၁%)၊ feature flag ဖွင့်တာ (အခန်း ၃၀၊ 1% ကနေ 10%၊ 100%)၊ antivirus signature, ML model, rule file လို data နဲ့ content update၊ region တစ်ခုချင်း ပြောင်းတဲ့ infrastructure ပြောင်းလဲမှု အကုန်ပါ။

2024 ဇူလိုင် CrowdStrike incident (အခန်း ၂, ၄၀) က ဒါကို ပြတယ်။ Code မဟုတ်ဘဲ content update (configuration ဖိုင်) တစ်ခုက Windows စက် သန်းချီကို တစ်ပြိုင်နက် ပျက်စေခဲ့တယ်။ CrowdStrike ရဲ့ Preliminary Post Incident Review မှာ နောက်ပိုင်း ဒီ content တွေကို canary deployment နဲ့ အဆင့်လိုက် ဖြန့်မယ်လို့ ကတိပြုခဲ့တယ်။

"ဒါ code မဟုတ်ဘူး၊ data ပဲ" ဆိုတာ progressive rollout ကို ကျော်ဖို့ အကြောင်းပြချက် မဖြစ်သင့်ဘူး။ Production ရဲ့ အပြုအမူကို ပြောင်းနိုင်ရင် progressive rollout လိုတယ်။

### 29.7 အလိုအလျောက် ရပ်ခြင်း

Canary ကို လူက dashboard ကြည့်ပြီး ဆုံးဖြတ်ရင် ပြဿနာတွေ ရှိတယ်။ ည ၂ နာရီ deploy မှာ လူ မကြည့်နိုင်ဘူး။ "နည်းနည်း မြင့်နေတာ ပုံမှန်ပါပဲ" ဆိုပြီး အကောင်းမြင်လွန်းတတ်တယ်။ Deploy ဆယ်ခုမြောက်လောက်ကျရင် dashboard ကို တကယ် ကြည့်တော့တာ မဟုတ်ဘူး (fatigue)။

ပိုကောင်းတာက canary analysis ကို အလိုအလျောက် လုပ်တာပါ။ Error rate ဒါမှမဟုတ် latency က control ထက် threshold ကျော်ရင် rollout ရပ်ပြီး rollback လုပ်ပါစေ။ လူက ဆက်ဖို့ကို ဆုံးဖြတ်တယ်၊ ရပ်ဖို့ကို မဟုတ်ဘူး။ ရပ်တာက default ပါ။

SRE စာအုပ်ကလည်း ထပ်ခါထပ်ခါ လုပ်ရတဲ့ အလုပ်မှာ လူကို loop ထဲက ဖယ်လိုက်တာက ပင်ပန်းမှုနဲ့ အာရုံမစိုက်မှုကို ရှောင်ပြီး release မြန်နှုန်းနဲ့ safety နှစ်ခုလုံးကို တိုးစေတယ်လို့ ဆိုတယ်။

### 29.8 Code agent နဲ့ deploy

Agent ကို production deploy ခွင့် မပေးပါနဲ့၊ ပေးရင်တောင် pipeline ကနေပဲ ပေးပါ။ Agent က merge လုပ်ရင် pipeline က canary နဲ့ progressive ကို ကိုင်တွယ်ပါစေ။ Agent က production context မှာ `kubectl apply` ကို တိုက်ရိုက် run တာဟာ pipeline ရဲ့ အလွှာအားလုံးကို ကျော်တာပါ။

Agent ကို deploy ရလဒ် စစ်ခိုင်းလို့တော့ ရတယ်။ "Deploy ပြီးရင် canary error rate ကို control နဲ့ နှိုင်းယှဉ်ပြီး evidence နဲ့ ပြောပါ" (အခန်း ၂၀)။

Agent ကို pipeline ပြင်ခိုင်းရင် "မြန်အောင်" ဆိုပြီး canary step ကို ဖြုတ်တာ မဖြစ်ပါစေနဲ့။ `.github/workflows/deploy*` ကို CODEOWNERS (အခန်း ၂၂) နဲ့ ထိန်းပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Feature flag ကို % နဲ့ တဖြည်းဖြည်း ဖွင့်လိုက်လို့ ပြဿနာကို user နည်းနည်းပဲ ထိတုန်း မိခဲ့တာ၊ ဒါမှမဟုတ် config ကို တစ်ခါတည်း အကုန် ပြောင်းလိုက်လို့ အကုန် ထိခဲ့တာ။

### 29.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Staging | Production နဲ့ ဆင်တူ၊ anonymized data | Staging environment | PR တိုင်းအတွက် preview deploy |
| Canary | Automated canary analysis၊ region အလိုက် | Platform ရဲ့ traffic split | Platform ရဲ့ gradual rollout (ရှိရင်) ဒါမှမဟုတ် feature flag % |
| Blue-green | သုံး | Platform ပေးရင် | Platform ရဲ့ instant rollback |
| Config နဲ့ data | Code နဲ့ အတူ progressive | Flag နဲ့ | Flag နဲ့ |
| အလိုအလျောက် ရပ် | သုံး | Alert နဲ့ manual | Alert ထား၊ deploy ပြီး မိနစ် ၁၅ စောင့်ကြည့် |

One-man team အတွက် အလွယ်ဆုံး progressive rollout က feature flag ကို % နဲ့ ဖွင့်တာပါ (အခန်း ၃၀)။ Deploy infrastructure ရှုပ်ရှုပ်ထွေးထွေး မလိုဘဲ "user ၅% ကိုပဲ ပြ" လို့ ရတယ်။ ပြီးတော့ deploy ကို ကိုယ်ကြည့်နိုင်တဲ့ အချိန်မှာပဲ လုပ်ပါ။ ည အိပ်ခါနီး၊ ခရီးမထွက်ခင် မလုပ်ပါနဲ့။

## မှတ်ထားရန်

- Outage ၇၀% လောက်က ပြောင်းလဲမှုကြောင့် ဖြစ်တယ်။ Code နဲ့ config push ပေါင်းရင် ၆၈% လောက်။
- Build once, deploy many။ နေရာတိုင်းမှာ artifact တူတူကို သုံးပါ။
- Staging အောင်ရင် canary စလို့ရပြီလို့ပဲ ဆိုလိုတယ်။ Production မဟုတ်ဘူး။
- Canary ကို control နဲ့ သီးခြား နှိုင်းယှဉ်ပါ။ SLI metric သုံး၊ load ပါတဲ့ အချိန်ရွေး၊ အဆင့်လိုက် သွားပါ။ စုစုပေါင်း metric က canary error ကို ဖုံးတယ်။
- Blue-green က rollback မြန်တယ်၊ ဒါပေမဲ့ database က ဗားရှင်းနှစ်ခုလုံးကို ထောက်ပံ့ရမယ်။
- Config, flag, data, content ဘာပဲဖြစ်ဖြစ် production ကို ပြောင်းရင် progressive လုပ်ပါ။
- ရပ်တာကို default (အလိုအလျောက်) ထားပါ။ ဆက်ဖို့ကိုပဲ လူက ဆုံးဖြတ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် deploy pipeline ကို 29.2 ဇယားနဲ့ ကြည့်ပါ။ ဘယ်အလွှာ မရှိလဲ။
2. နောက်ဆုံး config ပြောင်းလဲမှု သုံးခုက progressive ဖြစ်ခဲ့လား၊ တစ်ခါတည်း 100% လား။
3. Monitoring dashboard ကို ဖွင့်ပြီး ဒီ deploy ရဲ့ error rate ကို ဗားရှင်းဟောင်းရဲ့ error rate နဲ့ သီးခြား ကြည့်လို့ရလား စစ်ပါ။
## Sources

- Beyer, B., Jones, C., Petoff, J. & Murphy, N. R. (eds.) (2016). [Site Reliability Engineering, Introduction](https://sre.google/sre-book/introduction/). O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Appendix C: Results of Postmortem Analysis](https://sre.google/workbook/postmortem-analysis). O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Chapter 16: Canarying Releases](https://sre.google/workbook/canarying-releases/). O'Reilly.
- Fowler, M. (2010). [BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html). martinfowler.com.
- CrowdStrike (2024). [Falcon Content Update Preliminary Post Incident Report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/).
