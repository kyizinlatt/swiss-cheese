# အခန်း ၂၉ — Deploy pipeline: staging, canary, blue-green, progressive rollout

![Chapter 29 illustration](../assets/chapter-29-progressive-rollout.png)

> ထမင်းဟင်း အိုး အကြီးကြီး ချက်ပြီးရင် ဧည့်သည် ၁၀၀ ကို မကျွေးခင် ဇွန်း တစ်ဇွန်း မြည်းကြည့်တယ်။
>
> မြည်းတာ ကိုယ့်လျှာ တစ်ခုတည်းဆိုရင် ငံလွန်းတာကို သိမယ်။ ဒါပေမဲ့ ဧည့်သည် တစ်ယောက်က ပဲ မစားနိုင်တာကို မသိဘူး။
>
> ပိုကောင်းတဲ့ နည်း — ဧည့်သည် ငါးယောက်ကို အရင် ကျွေး။ မျက်နှာ ကြည့်။ အဆင်ပြေရင် နောက် ၂၀။ ပြီးမှ အကုန်။

## ဒီအခန်းပြီးရင်

- Deploy ဘာကြောင့် incident ရဲ့ အဓိက အစပျိုးချက် ဖြစ်လဲ သိမယ်။
- Staging, canary, blue-green, progressive rollout တစ်ခုချင်းက ဘယ် အပေါက်ကို ပိတ်လဲ နားလည်မယ်။
- Canary ကို ဘယ်လို အဓိပ္ပာယ်ရှိအောင် စစ်ရမလဲ သိမယ်။
- One-man team အတွက် အလွယ်ဆုံး progressive rollout ကို ရွေးတတ်မယ်။

### 29.1 ပြောင်းလဲမှုက incident ရဲ့ အဓိက အစ

Google ရဲ့ *Site Reliability Engineering* စာအုပ်က "SRE အဖွဲ့ရဲ့ တွေ့ရှိချက်အရ outage တွေရဲ့ **၇၀% ခန့်** က live system ကို ပြောင်းလဲမှုကြောင့်" လို့ ဆိုတယ်။ SRE Workbook ရဲ့ postmortem ခွဲခြမ်းစိတ်ဖြာချက် (2010–2017) မှာ outage အစပျိုးချက် ထိပ်ဆုံး နှစ်ခုက —

| အစပျိုးချက် | % |
| --- | --- |
| Binary push (code deploy) | ၃၇% |
| Configuration push | ၃၁% |
| User behavior ပြောင်း | ၉% |
| Processing pipeline | ၆% |
| တခြား (service provider, performance, capacity, hardware) | ကျန် |

Code နဲ့ config push ပေါင်းရင် ~၆၈%။ ဆိုလိုတာက — **deploy ကို ဘယ်လို လုပ်လဲ** ဆိုတာ safety ရဲ့ အကြီးဆုံး လီဗာ တစ်ခုပါ။

SRE စာအုပ်က ပြောင်းလဲမှု စီမံခန့်ခွဲမှုအတွက် automation သုံးခု အကြံပြုတယ် —

1. **Progressive rollout** — တစ်ဖြည်းဖြည်း ဖြန့်
2. **ပြဿနာကို မြန်မြန် တိကျစွာ ရှာ** — observability (အခန်း ၃၄)
3. **လုံခြုံစွာ ပြန်ရုတ်** — rollback (အခန်း ၃၁)

ဒီအခန်းက ပထမ အချက်ပါ။

### 29.2 Pipeline ရဲ့ အလွှာများ

```mermaid
flowchart LR
    A[Merge] --> B[Build artifact တစ်ခု]
    B --> C[Staging]
    C --> D[Canary ~1–5%]
    D --> E[Progressive 10% → 50%]
    E --> F[100%]
    D -. ပြဿနာ .-> R[Rollback]
    E -. ပြဿနာ .-> R
```

| အလွှာ | ဘာ ဖမ်းလဲ | ဘာ မဖမ်းလဲ |
| --- | --- | --- |
| **Build once** | "Staging မှာ စမ်းတာနဲ့ production ကို တင်တာ မတူ" ပြဿနာ | — |
| **Staging** | Deploy ကိုယ်တိုင် အလုပ်ဖြစ်လား, config, migration, ပြင်ပ service ချိတ်ဆက် | တကယ့် traffic, data အရွယ်, user အပြုအမူ |
| **Canary** | တကယ့် traffic မှာသာ ပေါ်တဲ့ ပြဿနာ — user အနည်းငယ်ပဲ ထိ | Canary မှာ မရောက်တဲ့ user အမျိုးအစား, အချိန်ကြာမှ ပေါ်တဲ့ ပြဿနာ |
| **Progressive** | Load များမှ ပေါ်တဲ့ ပြဿနာ — blast radius ကို အဆင့်လိုက် ထိန်း | — |

**Build once, deploy many** — artifact (container image, binary) ကို တစ်ခါပဲ build ပြီး staging, canary, production အကုန် **တူညီတဲ့ artifact** ကို သုံး။ Environment တစ်ခုချင်းအတွက် ပြန် build ရင် staging မှာ စမ်းခဲ့တာနဲ့ production ကို ရောက်တာ မတူနိုင်တော့ဘူး။

### 29.3 Staging ရဲ့ ကန့်သတ်ချက်

Staging က အသုံးဝင်တယ်၊ ဒါပေမဲ့ **production မဟုတ်ဘူး**။ ကွာခြားချက်တွေ —

- Data အရွယ်အစား — row ၁,၀၀၀ vs သန်း ၁၀၀ (အခန်း ၂၈ lock)
- Traffic ပုံစံ — တစ်ယောက်တည်း click vs တစ်စက္ကန့် ထောင်ချီ
- Config — feature flag, secret, limit တွေ မတူ (အခန်း ၃၂)
- ပြင်ပ service — sandbox API vs တကယ့် API

Staging မှာ အောင်ရင် "deploy လုပ်လို့ ရပြီ" မဟုတ်ဘဲ **"canary ကို စလို့ ရပြီ"** လို့ နားလည်ပါ။

### 29.4 Canary

Google SRE Workbook က canary ကို "service တစ်ခုမှာ ပြောင်းလဲမှုကို **တစ်စိတ်တစ်ပိုင်း၊ အချိန်ကန့်သတ်** ပြီး deploy လုပ်ကာ အကဲဖြတ်ခြင်း" လို့ အဓိပ္ပာယ် ဖွင့်တယ်။ ပြောင်းလဲမှု ရတဲ့ အပိုင်းက **canary**၊ ကျန်တာက **control**။

Canary ကို အဓိပ္ပာယ်ရှိအောင် —

**၁။ Canary နဲ့ control ကို သီးခြား နှိုင်းယှဉ်** — Aggregate (စုစုပေါင်း) monitoring က canary ရဲ့ error ကို ဖုံးထားနိုင်တယ်။ Workbook ရဲ့ ဥပမာ — traffic ၅% ရတဲ့ canary မှာ error ၂၀% ဖြစ်နေရင် စုစုပေါင်းမှာ ~၁% ပဲ မြင်ရမယ်။ Dashboard က "အဆင်ပြေ" လို့ ပြနေမယ်။

**၂။ Metric ရွေး** — SLI (အခန်း ၃၄) ကနေ စ — HTTP status code, latency။ CPU လို ဆူညံတဲ့ metric ကို ရှောင် (canary ကို flaky ဖြစ်စေ)။ အရေးကြီးဆုံး အနည်းငယ် — "ဒါဇင် တစ်ခုထက် မပို" လောက်။ 400-level code တွေက user အပြုအမူကြောင့် ဖြစ်နိုင်လို့ ဖယ်ထားဖို့ စဉ်းစား။

**၃။ အချိန်** — Release ကြိမ်နှုန်းနဲ့ ကိုက်ရမယ် (နေ့စဉ် release ရင် တစ်ပတ် canary မဖြစ်နိုင်)။ ကိုယ်စားပြုနိုင်လောက်အောင် ကြာရမယ်။ Load အမြင့်ဆုံး အချိန် ပါရင် ပိုကောင်း — performance ပြဿနာက load များမှ ပေါ်တတ်တယ်။

**၄။ အဆင့်လိုက်** — အသေးကနေ စပြီး ရှင်းလင်းဆုံး signal (crash, request fail) ကို ကြည့်။ အောင်မှ ပိုကြီးတဲ့ အုပ်စု။ Canary တစ်ခုပဲ တစ်ချိန်တည်း run။

**၅။ Before/after နှိုင်းယှဉ်ခြင်းကို ရှောင်** — "deploy မတိုင်ခင် ၁ နာရီ vs ပြီးနောက် ၁ နာရီ" က နေ့ရဲ့ အချိန်၊ ရက်သတ္တပတ်ရဲ့ နေ့ ကြောင့် ဆူညံတယ်။ **တစ်ချိန်တည်း** canary vs control က ပိုယုံရတယ်။

### 29.5 Blue-green

Martin Fowler (2010) ရဲ့ ဖော်ပြချက် — production environment **နှစ်ခု** (blue, green) ထား။ တစ်ခု live။ ဗားရှင်း အသစ်ကို ကျန်တစ်ခုမှာ တင်ပြီး စမ်း။ Router ကို ပြောင်းပြီး traffic လွှဲ။

| အားသာချက် | အားနည်းချက် |
| --- | --- |
| Rollback = router ပြန်ပြောင်း — စက္ကန့်ပိုင်း | Environment နှစ်ခု — ကုန်ကျစရိတ် နှစ်ဆ (ခဏ) |
| တကယ့် production infrastructure မှာ စမ်းပြီးမှ လွှဲ | 0% → 100% တစ်ခါတည်း — canary လို အဆင့်လိုက် မဟုတ် |
| ဗားရှင်း နှစ်ခု ရောမနေ | Database က မျှဝေ — schema က နှစ်ခုလုံးကို ထောက်ပံ့ရ |

Fowler ကိုယ်တိုင် database ကို စိန်ခေါ်မှုအဖြစ် ထောက်ပြတယ် — database refactoring ကို အရင် တင် (ဗားရှင်း နှစ်ခုလုံး ထောက်ပံ့)၊ ပြီးမှ app — အခန်း ၂၈ ရဲ့ expand-contract နဲ့ အတူတူ။ ပြီးတော့ ဗားရှင်း အသစ် live ဖြစ်နေတုန်း ဖြစ်ခဲ့တဲ့ transaction တွေကို rollback လုပ်ရင် ဘယ်လို ကိုင်တွယ်မလဲ စဉ်းစားရတယ်။

Blue-green နဲ့ canary ကို ပေါင်းသုံးလို့ ရတယ် — green ကို traffic ၅% ပဲ အရင် ပို့။

### 29.6 Progressive rollout — code မဟုတ်တာတွေပါ

Progressive rollout ကို **code deploy တစ်ခုတည်း** မှာ မဟုတ်ဘဲ **production ကို ပြောင်းတဲ့ အရာ အားလုံး** မှာ သုံးဖို့ လိုတယ် —

- Config ပြောင်းလဲမှု (အခန်း ၃၂) — SRE ဇယားမှာ ၃၁%
- Feature flag ဖွင့်ခြင်း (အခန်း ၃၀) — 1% → 10% → 100%
- Data/content update — antivirus signature, ML model, rule file
- Infrastructure ပြောင်းလဲမှု — region တစ်ခုချင်း

2024 ဇူလိုင် CrowdStrike incident (အခန်း ၂, ၄၀) က ဒါကို ပြတယ်။ Code မဟုတ်ဘဲ **content update** (configuration ဖိုင်) က Windows စက် သန်းချီကို တစ်ပြိုင်နက် ပျက်စေခဲ့တယ်။ CrowdStrike ရဲ့ Preliminary Post Incident Review မှာ နောက်ပိုင်း ဒီ content တွေကို canary deployment နဲ့ အဆင့်လိုက် ဖြန့်မယ်လို့ ကတိပြုခဲ့တယ်။

"ဒါက code မဟုတ်ဘူး၊ data ပဲ" ဆိုတာ progressive rollout ကို ကျော်ဖို့ အကြောင်းပြချက် မဖြစ်သင့်ဘူး။ **Production ရဲ့ အပြုအမူကို ပြောင်းနိုင်ရင် — progressive rollout လို**။

### 29.7 အလိုအလျောက် ရပ်ခြင်း

Canary ကို လူက dashboard ကြည့်ပြီး ဆုံးဖြတ်ရင် —

- ည ၂ နာရီ deploy မှာ လူ မကြည့်နိုင်ဘူး။
- "နည်းနည်း မြင့်နေတာ ပုံမှန်ပဲ" — automation bias ရဲ့ ပြောင်းပြန် — optimism။
- Deploy ၁၀ ခုမြောက်မှာ dashboard ကို ကြည့်တော့တာ မဟုတ်ဘူး (fatigue)။

ပိုကောင်းတာ — **canary analysis ကို အလိုအလျောက်**။ Error rate/latency က control ထက် threshold ကျော်ရင် rollout ရပ်ပြီး rollback။ လူက **ဆက်ဖို့** ဆုံးဖြတ်တယ်၊ ရပ်ဖို့ မဟုတ်ဘူး — ရပ်တာ default။

SRE စာအုပ်ကလည်း လူကို loop ထဲက ဖယ်ခြင်းက ထပ်ခါထပ်ခါ အလုပ်မှာ ပင်ပန်းမှုနဲ့ အာရုံ မစိုက်မှုကို ရှောင်ပြီး release မြန်နှုန်းနဲ့ safety **နှစ်ခုလုံး** တိုးစေတယ်လို့ ဆိုတယ်။

### 29.8 Code agent နဲ့ deploy

- **Agent ကို production deploy ခွင့် မပေးနဲ့** (ဒါမှမဟုတ် pipeline ကနေပဲ)။ Agent က merge လုပ်ရင် pipeline က canary → progressive ကို ကိုင်တွယ်။ Agent က `kubectl apply` ကို production context မှာ တိုက်ရိုက် run တာ — pipeline ရဲ့ အလွှာ အားလုံးကို ကျော်တာပါ။
- **Agent ကို deploy ရလဒ် စစ်ခိုင်း** — "Deploy ပြီးရင် canary error rate ကို control နဲ့ နှိုင်းယှဉ်ပြီး evidence နဲ့ ပြော" (အခန်း ၂၀)။
- **Agent ကို pipeline ပြင်ခိုင်းရင်** — canary step ကို "မြန်အောင်" ဖြုတ်တာ မဖြစ်ရ။ `.github/workflows/deploy*` ကို CODEOWNERS (အခန်း ၂၂)။

### 29.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Staging | Production-like, anonymized data | Staging environment | Preview deploy (PR တိုင်း) |
| Canary | Automated canary analysis, region အလိုက် | Platform ရဲ့ traffic split | Platform ရဲ့ gradual rollout (ရှိရင်) သို့မဟုတ် feature flag % |
| Blue-green | ✅ | Platform ပေးရင် | Platform ရဲ့ instant rollback |
| Config/data | Code နဲ့ အတူ progressive | Flag နဲ့ | Flag နဲ့ |
| အလိုအလျောက် ရပ် | ✅ | Alert + manual | Alert + **deploy ပြီး ၁၅ မိနစ် ကြည့်** |

One-man team အတွက် အလွယ်ဆုံး progressive rollout က **feature flag ကို % နဲ့ ဖွင့်** တာပါ (အခန်း ၃၀)။ Deploy infrastructure ရှုပ်ရှုပ်ထွေးထွေး မလိုဘဲ "user ၅% ကိုပဲ ပြ" လို့ရတယ်။ ပြီးတော့ deploy ကို ကိုယ် **ကြည့်နိုင်တဲ့ အချိန်** မှာပဲ လုပ်ပါ — ည အိပ်ခါနီး၊ ခရီး မထွက်ခင် မဟုတ်ဘဲ။

## မှတ်ထားရန်

- Outage ~၇၀% က ပြောင်းလဲမှုကြောင့်။ Code + config push ~၆၈%။
- Build once, deploy many — တူညီတဲ့ artifact။
- Staging အောင် = canary စလို့ရပြီ။ Production မဟုတ်ဘူး။
- Canary — control နဲ့ သီးခြား နှိုင်းယှဉ်, SLI metric, load ပါတဲ့ အချိန်, အဆင့်လိုက်။ Aggregate က canary error ကို ဖုံးတယ်။
- Blue-green — rollback မြန်၊ database က နှစ်ခုလုံး ထောက်ပံ့ရ။
- Config, flag, data, content — **production ကို ပြောင်းရင် progressive**။
- ရပ်ခြင်း = default (အလိုအလျောက်)။ ဆက်ခြင်း = လူ ဆုံးဖြတ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် deploy pipeline ကို §29.2 ဇယားနဲ့ ကြည့်ပါ။ ဘယ်အလွှာ မရှိလဲ။
2. နောက်ဆုံး config ပြောင်းလဲမှု သုံးခုက progressive ဖြစ်ခဲ့လား၊ တစ်ခါတည်း 100% လား။
3. Monitoring dashboard ကို ဖွင့်ပြီး "ဒီ deploy ရဲ့ error rate" ကို "ဗားရှင်း ဟောင်းရဲ့ error rate" နဲ့ **သီးခြား** ကြည့်လို့ရလား စစ်ပါ။

## Sources

- Beyer, B., Jones, C., Petoff, J. & Murphy, N. R. (eds.) (2016). [Site Reliability Engineering, Introduction](https://sre.google/sre-book/introduction/). O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Appendix C: Results of Postmortem Analysis](https://sre.google/workbook/postmortem-analysis). O'Reilly.
- Beyer, B. et al. (eds.) (2018). [The Site Reliability Workbook, Chapter 16: Canarying Releases](https://sre.google/workbook/canarying-releases/). O'Reilly.
- Fowler, M. (2010). [BlueGreenDeployment](https://martinfowler.com/bliki/BlueGreenDeployment.html). martinfowler.com.
- CrowdStrike (2024). [Falcon Content Update Preliminary Post Incident Report](https://www.crowdstrike.com/en-us/blog/falcon-content-update-preliminary-post-incident-report/).
