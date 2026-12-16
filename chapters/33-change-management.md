# အခန်း ၃၃ — Change management: change freeze နဲ့ CAB ရဲ့ အားနည်းချက်

![Chapter 33 illustration](../assets/chapter-33-change-management.png)

> အင်္ဂါနေ့ ညနေ ၄ နာရီ — Change Advisory Board (CAB) အစည်းအဝေး။
>
> Agenda မှာ change request ၂၃ ခု။ အစည်းအဝေး တစ်နာရီ။ တစ်ခုကို ၂ မိနစ်ခွဲ။
>
> CAB member အများစုက ဒီ system တွေကို တစ်ခါမှ code မဖတ်ဖူးဘူး။ "Rollback plan ရှိလား" — "ရှိပါတယ်"။ "Test လုပ်ပြီးပြီလား" — "လုပ်ပြီးပါပြီ"။ Approve။
>
> Change ၂၃ ခုလုံး approve ရတယ်။ ပြီးတော့ ကြာသာပတေးနေ့ deploy window မှာ အကုန် တစ်ပြိုင်နက် ထွက်တယ်။

## ဒီအခန်းပြီးရင်

- Change management ရဲ့ ရည်ရွယ်ချက်ကို နားလည်မယ်။
- CAB နဲ့ change freeze က ဘာကြောင့် ထင်သလောက် မကာကွယ်လဲ သိမယ်။
- ပိုထိရောက်တဲ့ အစားထိုး နည်းတွေကို ရွေးတတ်မယ်။
- Change freeze ကို ဘယ်အချိန် အဓိပ္ပာယ်ရှိရှိ သုံးမလဲ သိမယ်။

### 33.1 Change management ရဲ့ ရည်ရွယ်ချက်

Change management ဆိုတာ production ကို ပြောင်းလဲမှုတွေကို **မြင်သာ၊ ထိန်းချုပ်၊ မှတ်တမ်းတင်** ဖို့ လုပ်ငန်းစဉ်ပါ။ ရည်ရွယ်ချက် ကောင်းတွေ ရှိတယ် —

- **ဘာပြောင်းလဲ သိ** — Incident ဖြစ်ရင် "နောက်ဆုံး ဘာပြောင်းလဲ" ဖြေနိုင် (အခန်း ၃၆)
- **တိုက်မိမှု ရှောင်** — Team နှစ်ခု တစ်ချိန်တည်း database ကို ပြောင်းတာ မဖြစ်အောင်
- **အန္တရာယ်ကို ကြိုစဉ်းစား** — Rollback plan, blast radius
- **တာဝန်ခွဲ (segregation of duties)** — ရေးသူ တစ်ယောက်တည်း production ကို မပြောင်းနိုင်အောင် (ငွေကြေး, ကျန်းမာရေး လုပ်ငန်းတွေမှာ စည်းမျဉ်း လိုအပ်ချက်)

ပြဿနာက ရည်ရွယ်ချက် မဟုတ်ဘဲ **နည်းလမ်း** ပါ။

### 33.2 CAB — သုတေသနက ဘာပြောလဲ

DORA (DevOps Research and Assessment) ရဲ့ သုတေသနက CAB ဒါမှမဟုတ် အကြီးတန်း manager sign-off လို **heavyweight** (လေးလံတဲ့) approval တွေကို လေ့လာခဲ့တယ် —

- Software delivery performance အပေါ် **အပျက်သဘော သက်ရောက်မှု** ရှိတယ်။
- ပိုတရားဝင်တဲ့ ပြင်ပ review က **change fail rate နိမ့်တာနဲ့ ဆက်စပ်ကြောင်း အထောက်အထား မတွေ့ဘူး**။
- Heavyweight approach က delivery ကို နှေးစေပြီး **ပိုကြီး ပိုရှားတဲ့ release** ကို ဖြစ်စေတယ် — ဒါက အန္တရာယ် ပိုမြင့်ပြီး change fail rate ပိုမြင့်နိုင်တယ်လို့ ယူဆချက်ကို data က ထောက်ခံတယ်။

ဆိုလိုတာက — CAB က **ထင်ထားတဲ့ အကျိုး (fail နည်း) ကို မပေးဘဲ** ဘေးထွက် ဆိုးကျိုး (batch ကြီး) ကို ပေးတယ်။

ဘာကြောင့်လဲ — ဒီစာအုပ်ရဲ့ အယူအဆတွေနဲ့ ကြည့်ရင် —

| CAB ရဲ့ ပြဿနာ | အခန်း |
| --- | --- |
| Reviewer က code/system ကို မသိ — "ရှိပါတယ်" ကို ယုံ | ၁ (claim vs evidence), ၂၀ |
| ၂ မိနစ်ခွဲ — approval fatigue | ၂၃ |
| လူများလေ တာဝန် ပျံ့လေ — "CAB approve ပြီးပြီ" | ၁ (diffusion of responsibility) |
| အပတ်စဉ် window — change တွေ စုပြီး batch ကြီး | ၁၅ |
| Change ၂၃ ခု တစ်ပြိုင်နက် — ပြဿနာ ပေါ်ရင် ဘယ်ဟာလဲ | ၃၁ |
| ဝေးတဲ့ approver — "ငါ approve ပြီးပြီ" ဆိုတာ ကာကွယ်မှု ခံစားချက် | ၂ (layer ထင်ရပေမဲ့ အပေါက်ကြီး) |

### 33.3 Change freeze

Change freeze — ကာလ တစ်ခု (ပွဲတော်ရက်, black friday, နှစ်ကုန်) အတွင်း production ကို မပြောင်းရ။

**ကောင်းတဲ့ဘက်** —
- Traffic အမြင့်ဆုံး ကာလမှာ မသိတဲ့ ပြောင်းလဲမှု မရှိ
- On-call လူ နည်းတဲ့ ကာလ (ပိတ်ရက်) မှာ incident အလားအလာ လျော့

**အန္တရာယ်ဘက်** —
- **Freeze မတိုင်ခင် အလုအယက်** — "freeze မစခင် ထုတ်ရမယ်" → နောက်ဆုံးရက်တွေမှာ change တွေ စုပြုံ၊ review ပေါ့။
- **Freeze ပြီးနောက် ရေလျှံ** — ပတ်အနည်းငယ်စာ change တွေ တစ်ပြိုင်နက် — batch အကြီးဆုံး။
- **Freeze အတွင်း emergency change** — ပုံမှန် pipeline ကို မသုံးဘဲ "အရေးပေါ်" လမ်းကြောင်း — အလွှာ နည်း။
- **ကျွမ်းကျင်မှု မှေးမှိန်** — Deploy မလုပ်တာ ကြာရင် deploy လုပ်နည်း မေ့၊ pipeline ပျက်နေတာ မသိ။

```mermaid
flowchart LR
    A[ပုံမှန်] --> B[Freeze မတိုင်ခင်: အလုအယက်]
    B --> C[Freeze: emergency change ပဲ]
    C --> D[Freeze ပြီး: change ရေလျှံ]
    D --> A
```

DORA ရဲ့ trunk-based development လက္ခဏာ (အခန်း ၁၅) ထဲမှာ "code freeze မရှိ" ပါတယ်။ ဒါက freeze ကို **လုံးဝ** ဖယ်ရမယ်လို့ ဆိုလိုတာ မဟုတ်ပါဘူး — freeze ကို **မလိုအောင်** ပုံမှန် ပြောင်းလဲမှုကို လုံခြုံအောင် လုပ်ဖို့ပါ။

### 33.4 ပိုထိရောက်တဲ့ အစားထိုးများ

DORA ရဲ့ အကြံပြုချက် —

1. **Peer review** နဲ့ segregation of duties — approval ကို development platform (PR) ထဲမှာ မှတ်တမ်းတင်။
2. **Continuous testing, CI, monitoring** — ပြောင်းလဲမှု ဆိုးကို စောစော ရှာပြီး ပြင်။
3. **Platform ကို product လို** — developer ကို feedback မြန်မြန် ပေး။
4. ပုံမှန် change process ကို **emergency change ကိုပါ ကိုင်တွယ်နိုင်လောက်အောင် မြန်ပြီး ယုံကြည်ရ** အောင်။

နောက်ဆုံး အချက်က စိတ်ဝင်စားစရာ — emergency လမ်းကြောင်း သီးသန့် မလိုအောင် ပုံမှန် လမ်းကြောင်းကို မြန်အောင်။ ဒါဆိုရင် emergency မှာလည်း အလွှာ အကုန် ရှိတယ်။

CAB ကို **အစားထိုး** တဲ့ ပုံစံ —

| CAB လုပ်တာ | အစားထိုး | အခန်း |
| --- | --- | --- |
| "Test လုပ်ပြီးပြီလား" မေး | CI required check — evidence အလိုအလျောက် | ၂၅ |
| "Rollback plan ရှိလား" မေး | Rollback ကို pipeline မှာ ပါပြီးသား, ၅ မိနစ် | ၃၁ |
| "Risk ဘယ်လောက်လဲ" မေး | Risk-based routing — path/label နဲ့ review အဆင့် | ၂၂ |
| ရေးသူ ≠ approver | PR approve + branch protection | ၂၃, ၂၅ |
| ဘာပြောင်းလဲ မှတ်တမ်း | Deploy log + flag/config audit log အလိုအလျောက် | ၃၀, ၃၂ |
| Change တိုက်မိမှု | Merge queue, deploy lock | ၂၅ |
| Blast radius ထိန်း | Canary, progressive rollout | ၂၉ |

CAB ကို လုံးဝ ဖျက်ရမယ်လို့ မဟုတ်ပါဘူး — **ခဲတံ/ဘောပင် ပြောင်းလဲမှုတွေကို CAB ကနေ ဖယ်ပြီး** တက်တူး (အခန်း ၁၁) — data center ပြောင်းရွှေ့, vendor ပြောင်း, အဖွဲ့ အများကြီး ထိတဲ့ architecture ပြောင်းလဲမှု — အတွက်ပဲ ထား။ အဲ့ဒီမှာတော့ **ကျွမ်းကျင်တဲ့ လူ** (code ကို တကယ် သိတဲ့သူ) နဲ့ **အချိန် အလုံအလောက်** ပေးပါ — ၂ မိနစ်ခွဲ မဟုတ်ဘဲ။

### 33.5 Freeze ကို ဘယ်လို အဓိပ္ပာယ်ရှိအောင် သုံးမလဲ

Freeze လိုသေးရင် —

- **ကျဉ်းကျဉ်း** — "production အကုန်" မဟုတ်ဘဲ "checkout service နဲ့ payment" ပဲ။
- **တိုတို** — ရက်အနည်းငယ်။ ပတ်ချီ မဟုတ်ဘဲ။
- **Freeze မတိုင်ခင် ပြင်ဆင်ချိန်** — Freeze မစခင် ၁ ပတ်ကို "feature အသစ် မထုတ်ဘဲ bug fix, monitoring, runbook" ပတ်အဖြစ်။ အလုအယက် မဖြစ်အောင်။
- **Freeze ပြီးနောက် တဖြည်းဖြည်း** — စုထားတဲ့ change တွေကို တစ်ပြိုင်နက် မထုတ်ဘဲ ရက်အနည်းငယ် ခွဲ။
- **Emergency လမ်းကြောင်းကို ပုံမှန် pipeline ပဲ** — freeze override = approval တစ်ခု ထပ်ပေါင်း, pipeline ကို မကျော်။
- **Freeze အတွင်း kill switch/rollback ကို ခွင့်ပြု** — Mitigation (အခန်း ၃၁) က freeze ထဲ မပါ။

### 33.6 Code agent နဲ့ change management

Agent တွေ ဝင်လာရင် change အရေအတွက် **များလာတယ်**။ တစ်ယောက်တည်း တစ်ရက် PR ၂ ခု ကနေ ၁၀ ခု။ CAB ပုံစံ approval က လုံးဝ မမီတော့ဘူး — ဒါကြောင့် DORA ရဲ့ automated approach က ပိုအရေးကြီးလာတယ်။

- **Agent ရဲ့ change တိုင်း PR ကနေ** — Agent က production ကို တိုက်ရိုက် မပြောင်း (အခန်း ၂၉)။ PR = change record အလိုအလျောက်။
- **Agent change ကို label** — `agent-authored` label — incident ဖြစ်ရင် "agent change တွေ ဘာတွေ ရှိလဲ" ရှာရလွယ်။
- **Freeze ကို agent ကိုလည်း ပြော** — Agent instruction/hook — "freeze ကာလမှာ deploy/merge မလုပ်ရ"။ ဒါမှမဟုတ် branch protection မှာ ယာယီ rule။
- **Agent က "urgent" ကို နားမလည်** — Agent က freeze ကို ကျော်ဖို့ ဆင်ခြေ မရှာပေမဲ့ instruction မသိရင် ပုံမှန်အတိုင်း လုပ်မယ်။ စက်က တားရမယ် (အခန်း ၄၂)။

### 33.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Approval | PR peer review + risk-based; CAB = တက်တူး ပဲ | PR review | PR + ကိုယ် (နောက်နေ့) |
| မှတ်တမ်း | Deploy/flag/config audit အလိုအလျောက် | Deploy log | Git + platform deploy log |
| Freeze | ကျဉ်း, တို, service အလိုက် | Launch/ပွဲတော် ပတ် | ခရီးထွက်, ဖုန်းမကိုင်နိုင်တဲ့ ရက် |
| Emergency | ပုံမှန် pipeline + extra approval | ပုံမှန် pipeline | ပုံမှန် pipeline |

One-man team ရဲ့ "freeze" က အရေးကြီးတယ် — **ကိုယ် မကြည့်နိုင်တဲ့ အချိန်** (ခရီး, ပိတ်ရက်, အိပ်ခါနီး) မှာ deploy မလုပ်နဲ့၊ agent ကိုလည်း merge/deploy မခိုင်းနဲ့။ On-call က ကိုယ်တစ်ယောက်တည်း ဖြစ်လို့။

## မှတ်ထားရန်

- Change management ရဲ့ ရည်ရွယ်ချက် ကောင်းတယ် — မြင်သာ, တိုက်မိမှု ရှောင်, အန္တရာယ် စဉ်းစား, တာဝန်ခွဲ။
- DORA — heavyweight approval (CAB) က performance ကို ထိခိုက်, change fail rate ကို လျော့ကြောင်း အထောက်အထား မရှိ, batch ကြီးစေ။
- Freeze — အလုအယက်, ရေလျှံ, emergency လမ်းကြောင်း, ကျွမ်းကျင်မှု မှေးမှိန်။
- အစားထိုး — peer review, CI, automated evidence, risk-based routing, canary, rollback။
- CAB ကို တက်တူး အတွက်ပဲ, ကျွမ်းကျင်သူ နဲ့ အချိန် အလုံအလောက်။
- Freeze — ကျဉ်း, တို, ကြိုပြင်, တဖြည်းဖြည်း ပြန်ဖွင့်, mitigation ကို ခွင့်ပြု။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် အဖွဲ့ရဲ့ approval လုပ်ငန်းစဉ်ကို §33.4 ဇယားနဲ့ ကြည့်ပါ။ ဘယ်မေးခွန်းကို လူက မေးနေပြီး စက်က ဖြေနိုင်လဲ။
2. နောက်ဆုံး freeze (ရှိခဲ့ရင်) မတိုင်ခင်/ပြီးနောက် ၁ ပတ်ရဲ့ deploy အရေအတွက်နဲ့ incident ကို ကြည့်ပါ။
3. "Freeze ကာလမှာ agent က merge လုပ်လို့ရလား" — စမ်းကြည့်ပါ။

## Sources

- DORA. [Capabilities: Streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/).
- Forsgren, N., Humble, J. & Kim, G. (2018). *Accelerate: The Science of Lean Software and DevOps*. IT Revolution.
- DORA. [Capabilities: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/) (ကြည့် — အခန်း ၁၅)။
