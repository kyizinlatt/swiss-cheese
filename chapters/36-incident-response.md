# အခန်း ၃၆ — Incident response: on-call, incident commander, runbook

![Chapter 36 illustration](../assets/chapter-36-incident-response.png)

> ည ၂ နာရီ။ Alert တက်တယ်။ Slack channel ထဲ လူ ၁၂ ယောက် ဝင်လာတယ်။
>
> လူ ၄ ယောက်က log ကို ကိုယ့်ဘာသာ ရှာနေတယ်။ ၂ ယောက်က server restart လုပ်ဖို့ အကြံပြုတယ်။ တစ်ယောက်က ပြောပြီးတာနဲ့ restart လုပ်လိုက်တယ် — ဘယ်သူ့ကိုမှ မပြောဘဲ။ တခြား တစ်ယောက်က config ကို ပြင်နေတယ် — ဘယ်သူ့ကိုမှ မပြောဘဲ။ Manager က "ဘယ်လောက် ကြာဦးမလဲ" လို့ ၅ မိနစ်တိုင်း မေးတယ်။ Customer support က ဘာပြောရမလဲ မသိဘူး။
>
> ပြဿနာ ပြေသွားတော့ — ဘယ်ဟာက ပြေစေလဲ ဘယ်သူမှ မသိဘူး။

## ဒီအခန်းပြီးရင်

- Incident ကို "စီမံမထားရင်" ဘာ ပုံစံတွေ ပျက်လဲ သိမယ်။
- Incident commander နဲ့ role ခွဲခြားမှုကို နားလည်မယ်။
- Runbook ကောင်း ရေးတတ်မယ်။
- On-call ကို ရေရှည် ထိန်းနိုင်အောင် ဒီဇိုင်းဆွဲတတ်မယ်။
- One-man team အတွက် incident response ကို ချုံ့တတ်မယ်။

### 36.1 Incident ဆိုတာ ဘာလဲ၊ ဘယ်အချိန် ကြေညာမလဲ

Incident ဆိုတာ ပုံမှန် လုပ်ငန်းစဉ်နဲ့ မဖြေရှင်းနိုင်တဲ့၊ **ညှိနှိုင်း တုံ့ပြန်ဖို့** လိုတဲ့ ပြဿနာ။ Google SRE စာအုပ်ရဲ့ "Managing Incidents" အခန်းက ဒီအချက်တွေထဲက **တစ်ခုခု** ရှိရင် incident ကြေညာဖို့ အကြံပြုတယ် —

- ပြင်ဖို့ **ဒုတိယ team** ပါဝင်ရမယ်
- Outage ကို **customer မြင်ရ** တယ်
- အာရုံစိုက် ခွဲခြမ်းစိတ်ဖြာ **တစ်နာရီ** ကြာတာတောင် မပြေသေး

အရေးကြီးတာ — **ကြေညာဖို့ မကြောက်ရ**။ Incident ကြေညာပြီး သေးသေးလေး ဖြစ်သွားရင် ပိတ်ရုံပဲ။ မကြေညာဘဲ ကြီးသွားရင် နောက်ကျပြီ။ ကြေညာတာကို "အရှုံးပေး" လို့ မမြင်စေရ (အခန်း ၄၆)။

### 36.2 စီမံမထားတဲ့ incident ရဲ့ ပုံစံများ

SRE စာအုပ်က စီမံမထားတဲ့ incident ရဲ့ ပုံစံ သုံးမျိုးကို ဖော်ပြတယ် — ပွဲဦး scene မှာ အကုန် ပါတယ် —

| ပုံစံ | ဖော်ပြချက် | ပွဲဦး scene |
| --- | --- | --- |
| **Sharp technical focus** | Engineer တွေ fix ထဲ နစ်မြုပ်ပြီး mitigation နဲ့ ပုံကြီးကို မမြင် | လူ ၄ ယောက် log ရှာ — rollback ကို ဘယ်သူမှ မစဉ်းစား (အခန်း ၃၁) |
| **Poor communication** | ဘယ်သူ ဘာလုပ်နေလဲ မသိ၊ stakeholder ကို မစီမံ | Manager ၅ မိနစ်တိုင်း မေး, support မသိ |
| **Freelancing** | ညှိနှိုင်းမှု မရှိဘဲ ကိုယ့်ဘာသာ ပြောင်း — ပိုဆိုးစေနိုင် | Restart, config ပြင် — မပြောဘဲ |

Freelancing က အထူး အန္တရာယ်ရှိတယ် — incident အတွင်း ပြောင်းလဲမှု တစ်ခုချင်းက **ဒုတိယ incident** ကို ဖြစ်စေနိုင်တယ်၊ ပြီးတော့ ဘာက ပြေစေလဲ မသိရလို့ postmortem (အခန်း ၃၇) မှာ သင်ခန်းစာ မရဘူး။

### 36.3 Role ခွဲခြားမှု — Incident Command System

Google ရဲ့ incident စနစ်က **Incident Command System** (ICS) ကို အခြေခံတယ် — မီးသတ်, ကယ်ဆယ်ရေး အဖွဲ့တွေ အသုံးပြုတဲ့ စနစ်၊ ရှင်းလင်းမှုနဲ့ အရွယ်အစား ချဲ့နိုင်မှုကြောင့် လူသိများ။ SRE စာအုပ်ရဲ့ role လေးခု —

| Role | တာဝန် |
| --- | --- |
| **Incident Commander (IC)** | အခြေအနေ အမြင့်ကို ကိုင်, အလုပ် ခွဲပေး, အတားအဆီး ဖယ်။ မခွဲပေးရသေးတဲ့ role အားလုံးကို ကိုင် |
| **Operations** | System ကို တကယ် ပြင်။ **Incident အတွင်း system ကို ပြောင်းခွင့် ဒီအုပ်စုပဲ ရှိ** |
| **Communication** | အပြင်ကို မျက်နှာ — ပုံမှန် update, incident document ကို ခေတ်မီအောင် |
| **Planning** | ရေရှည် — bug file, handoff စီစဉ်, ပြောင်းလဲမှုတွေ မှတ် (နောက်မှ ပြန်ရုတ်ဖို့) |

"System ကို ပြောင်းခွင့် operations ပဲ ရှိ" — ဒါက freelancing ကို တားတဲ့ စည်းမျဉ်းပါ။ ပွဲဦး scene ရဲ့ restart နဲ့ config ပြင်တာ ဒီစည်းမျဉ်း ရှိရင် မဖြစ်ဘူး။

**IC က ပြင်တဲ့သူ မဟုတ်ဘူး**။ ဒါ အရေးကြီးတယ် — အကျွမ်းကျင်ဆုံး engineer က IC လုပ်ရင် သူက log ထဲ နစ်သွားပြီး coordination ပျောက်မယ် (sharp technical focus)။ IC ရဲ့ အလုပ်က **မေးခွန်း မေးဖို့** — "mitigation ရွေးချယ်စရာ ဘာတွေ ရှိလဲ"၊ "rollback စဉ်းစားပြီးပြီလား"၊ "ဘယ်သူ ဘာလုပ်နေလဲ"။

**ရှင်းလင်းတဲ့ handoff** — IC ပြောင်းရင် တရားဝင် လွှဲ၊ IC ဟောင်းက IC အသစ် **အတည်ပြုမှ** ထွက်၊ လူတိုင်းကို ကြေညာ။ ပင်ပန်းလာရင် handoff လုပ်တာ အားနည်းချက် မဟုတ်ဘူး (အခန်း ၄၈)။

**Incident document** — IC က လူတိုင်း တစ်ပြိုင်နက် ပြင်လို့ရတဲ့ document တစ်ခု ထားတယ်။ အပေါ်ဆုံးမှာ အဓိက အချက် (လက်ရှိ အခြေအနေ, IC ဘယ်သူ, နောက် update ဘယ်တော့)၊ အောက်မှာ timeline။ Postmortem အတွက် သိမ်းထား။

### 36.4 Runbook

Runbook (playbook) — သိပြီးသား ပြဿနာ အမျိုးအစားအတွက် **ကြိုတင် ရေးထားတဲ့ လုပ်ဆောင်ချက်**။ SRE စာအုပ်ရဲ့ ဆိုချက် — လူ လိုအပ်တဲ့ နေရာမှာ best practice ကို playbook မှာ ကြိုတင် မှတ်ထားတာက "**ကိုယ့်ဘာသာ ကြံဖန်**" တာနဲ့ ယှဉ်ရင် MTTR (ပြန်ကောင်းချိန်) ကို **~၃ ဆ** ကောင်းစေတယ်။

ဘာကြောင့်လဲ — ည ၂ နာရီ, ဖိအား, အိပ်ချင် — ဒါ အခန်း ၄ ရဲ့ slip နဲ့ lapse ဖြစ်ဖို့ အလွယ်ဆုံး အခြေအနေ။ Runbook က **ခေါင်းထဲ မှတ်ထားစရာ မလိုအောင်** လုပ်ပေးတယ် — အခန်း ၆ ရဲ့ checklist။

Runbook ကောင်း —

```markdown
# Checkout error rate မြင့်

## လက္ခဏာ
Alert: checkout_5xx_rate > 5% for 5m

## ချက်ချင်း (mitigate first)
1. နောက်ဆုံး ၁ နာရီအတွင်း deploy ရှိလား → ရှိရင် rollback: `./deploy rollback checkout`
2. Payment provider status: <link>
   → Down ဆိုရင် kill switch: flag `payment_provider_b = on`
3. DB connection saturation: <dashboard link>

## စစ်ဆေး
- Error log: <link + query>
- Trace: <link>

## Escalate
- Payment team: <on-call link>
- ၁၅ မိနစ်အတွင်း မပြေရင် incident ကြေညာ

## နောက်ဆုံး update: 2026-11 (ဘယ်သူ)
```

ဂုဏ်သတ္တိ —

- **Mitigation ပထမ** — rollback, kill switch (အခန်း ၃၀, ၃၁)။ Root cause ရှာတာ နောက်မှ။
- **Copy-paste လုပ်လို့ရတဲ့ command** — ဖိအားအောက်မှာ ရိုက်ရ နည်းအောင်။
- **Link တိုက်ရိုက်** — dashboard, log query။ ရှာစရာ မလို။
- **Alert ကနေ link** — Alert တိုင်းမှာ runbook link (အခန်း ၃၄)။
- **ခေတ်မီ** — နောက်ဆုံး update ရက်။ ဟောင်းနေတဲ့ runbook က မရှိတာထက် ဆိုးနိုင်တယ် — မှားတဲ့ command ကို ယုံကြည်မှု အပြည့်နဲ့ run။

Runbook ထဲက လုပ်ဆောင်ချက်က ခဏခဏ တူတူ ဆိုရင် — **automate** လုပ်ပါ။ SRE ရဲ့ alert စည်းကမ်း — "စက်ရုပ်လို တုံ့ပြန်ရုံ လုံလောက်ရင် page မဖြစ်သင့်" (အခန်း ၃၄)။

### 36.5 On-call ကို ရေရှည် ထိန်းခြင်း

On-call (ခေါ်ရင် တုံ့ပြန်ရမယ့် တာဝန်) က incident response ရဲ့ အခြေခံ။ ဒါပေမဲ့ ပင်ပန်းတဲ့ on-call က **အမှား ပိုလုပ်** တယ် (အခန်း ၄၈)။

SRE စာအုပ်က on-call shift (၈–၁၂ နာရီ) တစ်ခုမှာ event **အများဆုံး နှစ်ခု** ကို ပန်းတိုင် ထားတယ် — ပြဿနာ တစ်ခုကို သေချာ ကိုင်တွယ်, postmortem ရေးဖို့ အချိန် ရှိအောင်။

On-call ကောင်းရဲ့ လက္ခဏာ —

- **Rotation** — တစ်ယောက်တည်း အမြဲ မဟုတ်။ အနည်းဆုံး primary + secondary။
- **Alert အရည်အသွေး** — Page တိုင်း actionable (အခန်း ၃၄)။ ဆူညံ alert ကို ပုံမှန် ဖယ်။
- **Escalation ရှင်း** — ဘယ်အချိန် ဘယ်သူ့ကို ခေါ်ရမလဲ — runbook မှာ။
- **အနားယူချိန်** — ည incident ပြီးရင် နောက်နေ့ နောက်ကျ ဝင်ခွင့်။
- **လေ့ကျင့်** — **Game day / wheel of misfortune** — ပြဿနာ အတုနဲ့ incident response ကို လေ့ကျင့်။ Kill switch (အခန်း ၃၀), rollback (အခန်း ၃၁), restore (အခန်း ၂၈) ကို တကယ် စမ်းဖို့ အချိန်ကောင်း။

### 36.6 Code agent နဲ့ incident response

Agent က incident ထဲမှာ အသုံးဝင်တယ် — ဒါပေမဲ့ freelancer အသစ် တစ်ယောက်လည်း ဖြစ်နိုင်တယ်။

**အသုံးဝင်** —
- Log ထောင်ချီ ခွဲခြမ်း — "ဒီ ၁၅ မိနစ်ရဲ့ error တွေ pattern ဘာလဲ"
- "နောက်ဆုံး ၂၄ နာရီ ဘာ deploy/config/flag ပြောင်းလဲ" — စုစည်း
- Timeline ရေးပေး — Slack/incident doc ကနေ postmortem draft
- Runbook ကို ရှာပြီး ဆိုင်တဲ့ အဆင့် ပြ

**အန္တရာယ်** —
- **Agent = freelancer** — Agent ကို production ကို ပြောင်းခွင့် ပေးထားရင် ညှိနှိုင်းမှု မပါဘဲ ပြောင်းမယ်။ Incident အတွင်း agent ကို **read-only** ပဲ — operations role ကို လူက ကိုင်။
- **Agent ရဲ့ "root cause" ကို ယုံ** — Agent က ယုံကြည်မှု အပြည့်နဲ့ မှားတဲ့ hypothesis ပေးနိုင်တယ် — sharp technical focus ကို ပိုဆိုးစေ။ IC က "mitigation ဘာလဲ" ကို အရင် မေးဆဲ။
- **Agent ရဲ့ fix ကို ချက်ချင်း deploy** — အခန်း ၃၁ — ဖိအားအောက်က မစမ်းရသေးတဲ့ code။
- **Incident data ထဲ ကိုယ်ရေး data/secret** — Agent ကို ပေးမယ့် log ကို သတိ (အခန်း ၃၅)။

### 36.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| ကြေညာ | Severity level + tool | Slack `/incident` | "Incident mode" — note ဖိုင် ဖွင့် |
| Role | IC, ops, comms, planning | IC + ops (comms ကို IC ကိုင်) | ကိုယ်က အကုန် — ဒါကြောင့် **checklist** ပိုလို |
| Runbook | Alert တိုင်း | Critical alert | Alert ၃–၅ ခု အတွက် တစ်မျက်နှာစီ |
| On-call | Rotation, primary/secondary | Rotation (၃–၅ ယောက်) | ကိုယ် — alert နည်းနည်း, platform status page subscribe |
| လေ့ကျင့် | Game day | Quarter တစ်ခါ | Rollback + restore ကို တစ်ခါ စမ်း |
| Agent | Read-only analyst | Read-only | Read-only, log ခွဲ, timeline ရေး |

One-man team မှာ role လေးခုလုံးကို ကိုယ်ပဲ ကိုင်ရတယ်။ ဒါကြောင့် **ခေါင်းထဲ ထည့်စရာ နည်းအောင်** ပိုလုပ်ရမယ် —

```markdown
# Incident checklist (တစ်ယောက်တည်း)
- [ ] အချိန် မှတ်: စ __:__
- [ ] Mitigate first — နောက်ဆုံး deploy rollback? kill switch?
- [ ] User ကို ပြော (status page / banner) — "ပြဿနာ သိပါပြီ"
- [ ] လုပ်တဲ့ action တိုင်း note ထဲ ချ (အချိန် + ဘာ)
- [ ] ပြေပြီ — ဘယ် action က ပြေစေလဲ
- [ ] မနက်ဖြန် postmortem (အခန်း ၃၇)
```

"လုပ်တဲ့ action တိုင်း note ထဲ ချ" က တစ်ယောက်တည်းရဲ့ freelancing ကို တားတယ် — ကိုယ်က ကိုယ့်ရဲ့ planning role ကို ကိုင်တာပါ။

## မှတ်ထားရန်

- ကြေညာ — ဒုတိယ team, customer မြင်, ၁ နာရီ မပြေ။ ကြေညာဖို့ မကြောက်ရ။
- စီမံမထားရင် — sharp technical focus, poor communication, freelancing။
- Role — IC (ပြင်သူ မဟုတ်), operations (ပြောင်းခွင့် ဒီမှာပဲ), communication, planning။ Handoff ရှင်း။
- Runbook — mitigation ပထမ, copy-paste command, link, ခေတ်မီ။ ~၃ ဆ ကောင်း။ ထပ်နေရင် automate။
- On-call — shift တစ်ခု event ≤ ၂, rotation, alert အရည်အသွေး, လေ့ကျင့်။
- Agent = read-only analyst။ Operations ကို လူ ကိုင်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. အရေးကြီးဆုံး alert တစ်ခုအတွက် §36.4 ပုံစံ runbook ရေးပါ။ Alert ထဲ link ထည့်ပါ။
2. နောက်ဆုံး incident ကို ပြန်စဉ်းစားပါ — §36.2 ပုံစံ သုံးခုထဲက ဘယ်ဟာ ဖြစ်ခဲ့လဲ။
3. Staging မှာ ပြဿနာ အတု တစ်ခု ဖန်တီးပြီး ကိုယ့် runbook နဲ့ ဖြေရှင်းကြည့်ပါ (game day အသေး)။ Runbook ထဲ ဘာ လိုနေလဲ။

## Sources

- Stribblehill, A. (2016). [Managing Incidents](https://sre.google/sre-book/managing-incidents/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- Beyer, B. et al. (eds.) (2016). [Site Reliability Engineering, Introduction](https://sre.google/sre-book/introduction/). O'Reilly.
