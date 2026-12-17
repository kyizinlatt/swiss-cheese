# အခန်း ၃၆ — Incident response: on-call, incident commander, runbook

![Chapter 36 illustration](../assets/chapter-36-incident-response.png)

> ည ၂ နာရီ။ Alert တက်တယ်။ Slack channel ထဲ လူ ၁၂ ယောက် ဝင်လာတယ်။
>
> လူ ၄ ယောက်က log ကို ကိုယ့်ဘာသာ ရှာနေတယ်။ ၂ ယောက်က server restart လုပ်ဖို့ အကြံပြုတယ်။ တစ်ယောက်က ပြောပြီးတာနဲ့ ဘယ်သူ့ကိုမှ မပြောဘဲ restart လုပ်လိုက်တယ်။ နောက်တစ်ယောက်က ဘယ်သူ့ကိုမှ မပြောဘဲ config ပြင်နေတယ်။ Manager က "ဘယ်လောက် ကြာဦးမလဲ" လို့ ၅ မိနစ်တိုင်း မေးတယ်။ Customer support က customer ကို ဘာပြောရမလဲ မသိဘူး။
>
> ပြဿနာ ပြေသွားတော့ ဘယ်ဟာက ပြေစေလဲ ဘယ်သူမှ မသိဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ညသန်းခေါင် ဒါမှမဟုတ် အချိန်မတော် incident တစ်ခုမှာ လူတွေ (ဒါမှမဟုတ် ကိုယ်တစ်ယောက်တည်း) ရှုပ်ယှက်ခတ်ပြီး ဘာက ပြေစေလဲ နောက်မှ မသိခဲ့ရတဲ့ အတွေ့အကြုံ။

## ဒီအခန်းပြီးရင်

- Incident ကို မစီမံထားရင် ဘယ်လို ပုံစံတွေနဲ့ ပျက်လဲ သိမယ်။
- Incident commander နဲ့ role ခွဲခြားမှုကို နားလည်မယ်။
- Runbook ကောင်း ရေးတတ်မယ်။
- On-call ကို ရေရှည် ထိန်းနိုင်အောင် ဒီဇိုင်းဆွဲတတ်မယ်။
- One-man team အတွက် incident response ကို ချုံ့တတ်မယ်။

### 36.1 Incident ဆိုတာ ဘာလဲ၊ ဘယ်အချိန် ကြေညာမလဲ

Incident ဆိုတာ ပုံမှန်လုပ်ငန်းစဉ်နဲ့ မဖြေရှင်းနိုင်ဘဲ ညှိနှိုင်းပြီး တုံ့ပြန်ဖို့ လိုတဲ့ ပြဿနာပါ။ Google SRE စာအုပ်ရဲ့ "Managing Incidents" အခန်းက ဒီအချက်တွေထဲက တစ်ခုခု ရှိရင် incident ကြေညာဖို့ အကြံပြုတယ်။ ပြင်ဖို့ ဒုတိယ team တစ်ခု ပါဝင်ရမယ်ဆိုရင်၊ outage ကို customer မြင်ရရင်၊ ဒါမှမဟုတ် အာရုံစိုက် ခွဲခြမ်းစိတ်ဖြာတာ တစ်နာရီ ကြာတာတောင် မပြေသေးရင်ပါ။

အရေးကြီးတာက ကြေညာဖို့ မကြောက်ရဘူး။ ကြေညာပြီးမှ သေးသေးလေး ဖြစ်သွားရင် ပိတ်လိုက်ရုံပဲ။ မကြေညာဘဲ ကြီးသွားရင်တော့ နောက်ကျသွားပြီ။ ကြေညာတာကို အရှုံးပေးတာလို့ မမြင်ပါစေနဲ့ (အခန်း ၄၆)။

### 36.2 မစီမံထားတဲ့ incident ရဲ့ ပုံစံများ

SRE စာအုပ်က မစီမံထားတဲ့ incident ရဲ့ ပုံစံ သုံးမျိုးကို ဖော်ပြတယ်။ အခန်းအစက ဇာတ်လမ်းထဲမှာ သုံးမျိုးလုံး ပါတယ်။

| ပုံစံ | ဖော်ပြချက် | အခန်းအစက ဇာတ်လမ်း |
| --- | --- | --- |
| Sharp technical focus | Engineer တွေ fix ထဲ နစ်မြုပ်ပြီး mitigation နဲ့ ပုံကြီးကို မမြင် | လူ ၄ ယောက် log ရှာနေ၊ rollback ကို ဘယ်သူမှ မစဉ်းစား (အခန်း ၃၁) |
| Poor communication | ဘယ်သူ ဘာလုပ်နေလဲ မသိ၊ stakeholder ကို မစီမံ | Manager ၅ မိနစ်တိုင်း မေး၊ support မသိ |
| Freelancing | ညှိနှိုင်းမှု မရှိဘဲ ကိုယ့်ဘာသာ ပြောင်း၊ ပိုဆိုးစေနိုင် | မပြောဘဲ restart၊ config ပြင် |

Freelancing က အထူး အန္တရာယ်ရှိတယ်။ Incident အတွင်း ပြောင်းလဲမှု တစ်ခုချင်းက ဒုတိယ incident ကို ဖြစ်စေနိုင်တယ်။ ပြီးတော့ ဘာက ပြေစေလဲ မသိရတော့ postmortem (အခန်း ၃၇) မှာ ဘာသင်ခန်းစာမှ မရဘူး။

### 36.3 Role ခွဲခြားမှု: Incident Command System

Google ရဲ့ incident စနစ်က Incident Command System (ICS) ကို အခြေခံတယ်။ မီးသတ်နဲ့ ကယ်ဆယ်ရေး အဖွဲ့တွေ သုံးတဲ့ စနစ်ပါ၊ ရှင်းလင်းတာနဲ့ အရွယ်အစား ချဲ့လို့ရတာကြောင့် လူသိများတယ်။ SRE စာအုပ်မှာ role လေးခု ရှိတယ်။

| Role | တာဝန် |
| --- | --- |
| Incident Commander (IC) | အခြေအနေကို အပေါ်စီးက ကိုင်၊ အလုပ်ခွဲပေး၊ အတားအဆီး ဖယ်။ မခွဲပေးရသေးတဲ့ role အားလုံးကို ကိုယ်တိုင် ကိုင် |
| Operations | System ကို တကယ် ပြင်တယ်။ Incident အတွင်း system ကို ပြောင်းခွင့် ဒီအုပ်စုမှာပဲ ရှိ |
| Communication | အပြင်ကို မျက်နှာစာ၊ ပုံမှန် update ပေး၊ incident document ကို ခေတ်မီအောင် ထား |
| Planning | ရေရှည်ကိစ္စ၊ bug file လုပ်၊ handoff စီစဉ်၊ နောက်မှ ပြန်ရုပ်နိုင်အောင် ပြောင်းလဲမှုတွေ မှတ် |

System ကို ပြောင်းခွင့် operations မှာပဲ ရှိတယ် ဆိုတာက freelancing ကို တားတဲ့ စည်းမျဉ်းပါ။ ဒီစည်းမျဉ်း ရှိရင် အခန်းအစက restart နဲ့ config ပြင်တာ မဖြစ်ဘူး။

IC က ပြင်တဲ့သူ မဟုတ်ဘူး။ ဒါ အရေးကြီးတယ်။ အကျွမ်းကျင်ဆုံး engineer က IC လုပ်ရင် log ထဲ နစ်သွားပြီး coordination ပျောက်သွားမယ်။ IC ရဲ့ အလုပ်က "mitigation ရွေးစရာ ဘာတွေ ရှိလဲ"၊ "rollback စဉ်းစားပြီးပြီလား"၊ "ဘယ်သူ ဘာလုပ်နေလဲ" ဆိုတဲ့ မေးခွန်းတွေ မေးဖို့ပါ။

IC ပြောင်းရင် handoff ကို ရှင်းရှင်း လုပ်ရမယ်။ IC ဟောင်းက IC အသစ် လက်ခံကြောင်း အတည်ပြုမှ ထွက်ပြီး လူတိုင်းကို ကြေညာရမယ်။ ပင်ပန်းလာလို့ handoff လုပ်တာ အားနည်းချက် မဟုတ်ဘူး (အခန်း ၄၈)။

IC က လူတိုင်း တစ်ပြိုင်နက် ပြင်လို့ရတဲ့ incident document တစ်ခု ထားတယ်။ အပေါ်ဆုံးမှာ လက်ရှိ အခြေအနေ၊ IC ဘယ်သူလဲ၊ နောက် update ဘယ်တော့လဲ ဆိုတဲ့ အဓိကအချက်တွေ၊ အောက်မှာ timeline ထားတယ်။ Postmortem အတွက် သိမ်းထားပါ။

### 36.4 Runbook

Runbook (playbook လို့လည်း ခေါ်တယ်) ဆိုတာ သိပြီးသား ပြဿနာ အမျိုးအစားတွေအတွက် ကြိုရေးထားတဲ့ လုပ်ဆောင်ချက်တွေပါ။ SRE စာအုပ်အရ လူလိုတဲ့ နေရာမှာ best practice ကို playbook ထဲ ကြိုမှတ်ထားတာက ကိုယ့်ဘာသာ ကြံဖန်တာနဲ့ ယှဉ်ရင် MTTR (ပြန်ကောင်းချိန်) ကို ၃ ဆလောက် ကောင်းစေတယ်။

ဘာကြောင့်လဲ ဆိုတော့ ည ၂ နာရီ၊ ဖိအားများ၊ အိပ်ချင်နေတဲ့ အခြေအနေက အခန်း ၄ ရဲ့ slip နဲ့ lapse ဖြစ်ဖို့ အလွယ်ဆုံးပါ။ Runbook က ခေါင်းထဲ မှတ်ထားစရာ မလိုအောင် လုပ်ပေးတယ်၊ အခန်း ၆ ရဲ့ checklist လိုပါပဲ။

Runbook ကောင်း တစ်ခုရဲ့ ပုံစံက ဒီလိုပါ။

```markdown
# Checkout error rate မြင့်

## လက္ခဏာ
Alert: checkout_5xx_rate > 5% for 5m

## ချက်ချင်း (mitigate first)
1. နောက်ဆုံး ၁ နာရီအတွင်း deploy ရှိလား။ ရှိရင် rollback: `./deploy rollback checkout`
2. Payment provider status: <link>
   Down နေရင် kill switch: flag `payment_provider_b = on`
3. DB connection saturation: <dashboard link>

## စစ်ဆေး
- Error log: <link + query>
- Trace: <link>

## Escalate
- Payment team: <on-call link>
- ၁၅ မိနစ်အတွင်း မပြေရင် incident ကြေညာ

## နောက်ဆုံး update: 2026-11 (ဘယ်သူ)
```

ဒီ runbook မှာ mitigation က ပထမပါ။ Rollback နဲ့ kill switch (အခန်း ၃၀, ၃၁) ကို အရင်လုပ်ပြီး root cause ရှာတာ နောက်မှ။ Command တွေက ဖိအားအောက်မှာ ရိုက်စရာ နည်းအောင် copy-paste လုပ်လို့ရတယ်။ Dashboard နဲ့ log query ကို တိုက်ရိုက် link ထားလို့ ရှာစရာ မလိုဘူး။ Alert တိုင်းကနေလည်း runbook ကို link ထားရမယ် (အခန်း ၃၄)။ နောက်ဆုံး update ရက်ကို ထည့်ထားပါ။ ဟောင်းနေတဲ့ runbook က မရှိတာထက် ဆိုးနိုင်တယ်။ မှားနေတဲ့ command ကို ယုံကြည်မှု အပြည့်နဲ့ run မိမှာမို့လို့ပါ။

Runbook ထဲက လုပ်ဆောင်ချက်က အမြဲတမ်း တူတူပဲ ဆိုရင် automate လုပ်ပါ။ SRE ရဲ့ alert စည်းကမ်းအရ စက်ရုပ်လို တုံ့ပြန်ရုံနဲ့ ရတယ်ဆိုရင် page မဖြစ်သင့်ဘူး (အခန်း ၃၄)။

### 36.5 On-call ကို ရေရှည် ထိန်းခြင်း

On-call (ခေါ်ရင် တုံ့ပြန်ရမယ့် တာဝန်) က incident response ရဲ့ အခြေခံပါ။ ဒါပေမဲ့ ပင်ပန်းနေတဲ့ on-call က အမှား ပိုလုပ်တယ် (အခန်း ၄၈)။

SRE စာအုပ်က ၈ နာရီကနေ ၁၂ နာရီ on-call shift တစ်ခုမှာ event အများဆုံး နှစ်ခုကို ပန်းတိုင် ထားတယ်။ ပြဿနာ တစ်ခုကို သေချာ ကိုင်တွယ်ပြီး postmortem ရေးဖို့ အချိန် ရှိအောင်ပါ။

On-call ကောင်းမှာ တစ်ယောက်တည်း အမြဲ မဟုတ်ဘဲ rotation ရှိတယ်၊ အနည်းဆုံး primary နဲ့ secondary ရှိတယ်။ Page တိုင်း actionable ဖြစ်ပြီး (အခန်း ၃၄) ဆူညံတဲ့ alert တွေကို ပုံမှန် ဖယ်တယ်။ ဘယ်အချိန် ဘယ်သူ့ကို ခေါ်ရမလဲ ဆိုတဲ့ escalation က runbook ထဲမှာ ရှင်းတယ်။ ည incident ပြီးရင် နောက်နေ့ နောက်ကျ ဝင်ခွင့် ရှိတယ်။ Game day ဒါမှမဟုတ် wheel of misfortune လို့ ခေါ်တဲ့ ပြဿနာအတုနဲ့ လေ့ကျင့်ခန်းတွေ လုပ်တယ်။ Kill switch (အခန်း ၃၀)၊ rollback (အခန်း ၃၁)၊ restore (အခန်း ၂၈) တွေကို တကယ် စမ်းဖို့ အကောင်းဆုံး အချိန်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Runbook ဒါမှမဟုတ် checklist ရှိခဲ့လို့ ဖိအားအောက်မှာ မြန်မြန် ဖြေရှင်းနိုင်ခဲ့တာ၊ ဒါမှမဟုတ် ဟောင်းနေတဲ့ runbook ကို ယုံပြီး မှားတဲ့ command run မိခဲ့တာ။

### 36.6 Code agent နဲ့ incident response

Agent က incident ထဲမှာ အသုံးဝင်တယ်။ ဒါပေမဲ့ freelancer အသစ် တစ်ယောက်လည်း ဖြစ်လာနိုင်တယ်။

အသုံးဝင်တဲ့ဘက်က log ထောင်ချီကို ခွဲခြမ်းပြီး "ဒီ ၁၅ မိနစ်ရဲ့ error တွေမှာ ဘာ pattern ရှိလဲ" ရှာခိုင်းလို့ရတယ်။ နောက်ဆုံး ၂၄ နာရီအတွင်း ဘာ deploy, config, flag ပြောင်းခဲ့လဲ စုခိုင်းလို့ရတယ်။ Slack နဲ့ incident doc ကနေ timeline ထုတ်ပြီး postmortem draft ရေးခိုင်းလို့ရတယ်။ Runbook ထဲက ဆိုင်တဲ့ အဆင့်ကို ရှာပြခိုင်းလို့ရတယ်။

အန္တရာယ်ဘက်ကတော့ agent ကို production ပြောင်းခွင့် ပေးထားရင် ညှိနှိုင်းမှု မပါဘဲ ပြောင်းမှာပဲ။ Freelancer ပါပဲ။ ဒါကြောင့် incident အတွင်း agent ကို read-only ပဲ ပေးပြီး operations role ကို လူက ကိုင်ပါ။ Agent က ယုံကြည်မှု အပြည့်နဲ့ မှားတဲ့ root cause hypothesis ပေးနိုင်တယ်၊ ဒါက sharp technical focus ကို ပိုဆိုးစေတယ်။ IC က "mitigation ဘာလဲ" ကို အရင်မေးနေဆဲ ဖြစ်ရမယ်။ Agent ရဲ့ fix ကို ချက်ချင်း deploy မလုပ်ပါနဲ့၊ အခန်း ၃၁ မှာ ပြောခဲ့တဲ့ ဖိအားအောက်က မစမ်းရသေးတဲ့ code ပါ။ Agent ကို ပေးမယ့် log ထဲမှာ ကိုယ်ရေး data နဲ့ secret ပါနိုင်တာကိုလည်း သတိထားပါ (အခန်း ၃၅)။

### 36.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| ကြေညာ | Severity level + tool | Slack `/incident` | "Incident mode"၊ note ဖိုင် ဖွင့် |
| Role | IC, ops, comms, planning | IC + ops (comms ကို IC ကိုင်) | ကိုယ်က အကုန်၊ ဒါကြောင့် checklist ပိုလို |
| Runbook | Alert တိုင်း | Critical alert | Alert ၃ ကနေ ၅ ခုအတွက် တစ်မျက်နှာစီ |
| On-call | Rotation, primary/secondary | Rotation (၃ ကနေ ၅ ယောက်) | ကိုယ်တိုင်၊ alert နည်းနည်း၊ platform status page subscribe |
| လေ့ကျင့် | Game day | Quarter တစ်ခါ | Rollback နဲ့ restore ကို တစ်ခါ စမ်း |
| Agent | Read-only analyst | Read-only | Read-only၊ log ခွဲ၊ timeline ရေး |

One-man team မှာ role လေးခုလုံးကို ကိုယ်တစ်ယောက်တည်း ကိုင်ရတယ်။ ဒါကြောင့် ခေါင်းထဲ ထည့်ထားစရာ နည်းအောင် ပိုလုပ်ရမယ်။

```markdown
# Incident checklist (တစ်ယောက်တည်း)
- [ ] စတဲ့အချိန် မှတ်: __:__
- [ ] Mitigate first: နောက်ဆုံး deploy ကို rollback လုပ်ရမလား၊ kill switch ရှိလား
- [ ] User ကို status page ဒါမှမဟုတ် banner နဲ့ "ပြဿနာ သိပါပြီ" လို့ ပြော
- [ ] လုပ်တဲ့ action တိုင်း အချိန်နဲ့အတူ note ထဲ ချ
- [ ] ပြေပြီဆိုရင် ဘယ် action က ပြေစေလဲ မှတ်
- [ ] မနက်ဖြန် postmortem ရေး (အခန်း ၃၇)
```

လုပ်တဲ့ action တိုင်း note ထဲ ချတာက တစ်ယောက်တည်းရဲ့ freelancing ကို တားပေးတယ်။ ကိုယ်က ကိုယ့်ရဲ့ planning role ကို ကိုင်ထားတာပါ။

## မှတ်ထားရန်

- ဒုတိယ team လိုရင်၊ customer မြင်ရရင်၊ ၁ နာရီ မပြေရင် incident ကြေညာပါ။ ကြေညာဖို့ မကြောက်ပါနဲ့။
- မစီမံထားရင် sharp technical focus, poor communication, freelancing ဆိုတဲ့ ပုံစံသုံးမျိုး ဖြစ်တတ်တယ်။
- IC (ပြင်သူ မဟုတ်)၊ operations (ပြောင်းခွင့် ဒီမှာပဲ)၊ communication၊ planning ဆိုပြီး role ခွဲပါ။ Handoff ကို ရှင်းရှင်း လုပ်ပါ။
- Runbook မှာ mitigation ပထမ၊ copy-paste command၊ link တိုက်ရိုက်၊ ခေတ်မီ ဖြစ်ရမယ်။ MTTR ကို ၃ ဆလောက် ကောင်းစေတယ်။ ထပ်နေရင် automate လုပ်ပါ။
- On-call shift တစ်ခုမှာ event နှစ်ခုထက် မများအောင်၊ rotation ရှိအောင်၊ alert ကောင်းအောင်၊ လေ့ကျင့်ထားအောင် လုပ်ပါ။
- Agent ကို read-only analyst အဖြစ်ပဲ သုံးပြီး operations ကို လူက ကိုင်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. အရေးကြီးဆုံး alert တစ်ခုအတွက် 36.4 ပုံစံ runbook တစ်ခု ရေးပြီး alert ထဲ link ထည့်ပါ။
2. နောက်ဆုံး incident ကို ပြန်စဉ်းစားပါ။ 36.2 ပုံစံ သုံးခုထဲက ဘယ်ဟာ ဖြစ်ခဲ့လဲ။
3. Staging မှာ ပြဿနာအတု တစ်ခု ဖန်တီးပြီး ကိုယ့် runbook နဲ့ ဖြေရှင်းကြည့်ပါ (game day အသေးစား)။ Runbook ထဲ ဘာလိုနေလဲ။
## Sources

- Stribblehill, A. (2016). [Managing Incidents](https://sre.google/sre-book/managing-incidents/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- Beyer, B. et al. (eds.) (2016). [Site Reliability Engineering, Introduction](https://sre.google/sre-book/introduction/). O'Reilly.
