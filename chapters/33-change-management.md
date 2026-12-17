# အခန်း ၃၃ — Change management: change freeze နဲ့ CAB ရဲ့ အားနည်းချက်

![Chapter 33 illustration](../assets/chapter-33-change-management.png)

> အင်္ဂါနေ့ ညနေ ၄ နာရီ၊ Change Advisory Board (CAB) အစည်းအဝေး။
>
> Agenda ထဲမှာ change request ၂၃ ခု။ အစည်းအဝေးက တစ်နာရီ။ တစ်ခုကို ၂ မိနစ်ခွဲ ရတယ်။
>
> CAB member အများစုက ဒီ system တွေရဲ့ code ကို တစ်ခါမှ မဖတ်ဖူးဘူး။ "Rollback plan ရှိလား။" "ရှိပါတယ်။" "Test လုပ်ပြီးပြီလား။" "လုပ်ပြီးပါပြီ။" Approve။
>
> Change ၂၃ ခုလုံး approve ရတယ်။ ပြီးတော့ ကြာသပတေးနေ့ deploy window မှာ အကုန် တစ်ပြိုင်နက် ထွက်သွားတယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Approval လုပ်ငန်းစဉ် (CAB, manager sign-off, ticket) ကို ဖြတ်ပြီးသွားပေမဲ့ production မှာ ပြဿနာ တက်ခဲ့တဲ့ change၊ ဒါမှမဟုတ် approval စောင့်ရလို့ change တွေ စုပုံပြီး ကြီးသွားခဲ့တဲ့ အတွေ့အကြုံ။

## ဒီအခန်းပြီးရင်

- Change management ရဲ့ ရည်ရွယ်ချက်ကို နားလည်မယ်။
- CAB နဲ့ change freeze က ဘာကြောင့် ထင်သလောက် မကာကွယ်လဲ သိမယ်။
- ပိုထိရောက်တဲ့ အစားထိုးနည်းတွေကို ရွေးတတ်မယ်။
- Change freeze ကို ဘယ်အချိန် အဓိပ္ပာယ်ရှိရှိ သုံးမလဲ သိမယ်။

### 33.1 Change management ရဲ့ ရည်ရွယ်ချက်

Change management ဆိုတာ production ပြောင်းလဲမှုတွေကို မြင်သာအောင်၊ ထိန်းချုပ်နိုင်အောင်၊ မှတ်တမ်းတင်ထားအောင် လုပ်တဲ့ လုပ်ငန်းစဉ်ပါ။ ရည်ရွယ်ချက်တွေက ကောင်းပါတယ်။ Incident ဖြစ်ရင် "နောက်ဆုံး ဘာပြောင်းခဲ့လဲ" ဖြေနိုင်ဖို့ (အခန်း ၃၆)။ Team နှစ်ခု တစ်ချိန်တည်း database ကို ပြောင်းပြီး တိုက်မိတာ မဖြစ်ဖို့။ Rollback plan နဲ့ blast radius လို အန္တရာယ်တွေကို ကြိုစဉ်းစားဖို့။ ရေးသူ တစ်ယောက်တည်း production ကို မပြောင်းနိုင်အောင် တာဝန်ခွဲဖို့ (segregation of duties)၊ ဒါက ငွေကြေးနဲ့ ကျန်းမာရေး လုပ်ငန်းတွေမှာ စည်းမျဉ်းအရ လိုအပ်တယ်။

ပြဿနာက ရည်ရွယ်ချက်မှာ မဟုတ်ဘဲ နည်းလမ်းမှာပါ။

### 33.2 CAB အကြောင်း သုတေသနက ဘာပြောလဲ

DORA (DevOps Research and Assessment) ရဲ့ သုတေသနက CAB ဒါမှမဟုတ် အကြီးတန်း manager sign-off လို heavyweight (လေးလံတဲ့) approval တွေကို လေ့လာခဲ့တယ်။ တွေ့ရှိချက်က software delivery performance အပေါ် အပျက်သဘော သက်ရောက်မှု ရှိတယ်။ ပိုတရားဝင်တဲ့ ပြင်ပ review က change fail rate နိမ့်တာနဲ့ ဆက်စပ်ကြောင်း အထောက်အထား မတွေ့ဘူး။ Heavyweight approach က delivery ကို နှေးစေပြီး ပိုကြီး ပိုရှားတဲ့ release တွေ ဖြစ်လာစေတယ်၊ အဲ့ဒီ release တွေက အန္တရာယ် ပိုမြင့်ပြီး change fail rate ပိုမြင့်နိုင်တယ် ဆိုတဲ့ ယူဆချက်ကို data က ထောက်ခံတယ်။

ဆိုလိုတာက CAB က ထင်ထားတဲ့ အကျိုး (fail နည်းတာ) ကို မပေးဘဲ batch ကြီးလာတဲ့ ဘေးထွက်ဆိုးကျိုးကို ပေးနေတယ်။

ဒီစာအုပ်ရဲ့ အယူအဆတွေနဲ့ ကြည့်ရင် အကြောင်းရင်းတွေ မြင်ရတယ်။

| CAB ရဲ့ ပြဿနာ | အခန်း |
| --- | --- |
| Reviewer က code နဲ့ system ကို မသိလို့ "ရှိပါတယ်" ကို ယုံရ | ၁ (claim နဲ့ evidence), ၂၀ |
| တစ်ခုကို ၂ မိနစ်ခွဲ၊ approval fatigue | ၂၃ |
| လူများလေ တာဝန်ပျံ့လေ၊ "CAB approve ပြီးပြီ" | ၁ (diffusion of responsibility) |
| အပတ်စဉ် window ကြောင့် change တွေ စုပြီး batch ကြီး | ၁၅ |
| Change ၂၃ ခု တစ်ပြိုင်နက်၊ ပြဿနာပေါ်ရင် ဘယ်ဟာလဲ မသိ | ၃၁ |
| ဝေးတဲ့ approver ရဲ့ "approve ပြီးပြီ" က ကာကွယ်ထားသလို ခံစားရ | ၂ (layer လို့ ထင်ရပေမဲ့ အပေါက်ကြီး) |

### 33.3 Change freeze

Change freeze ဆိုတာ ပွဲတော်ရက်၊ Black Friday၊ နှစ်ကုန် လို ကာလ တစ်ခုအတွင်း production ကို မပြောင်းရဘူးလို့ သတ်မှတ်တာပါ။

ကောင်းတဲ့ဘက်က traffic အမြင့်ဆုံး ကာလမှာ မသိတဲ့ ပြောင်းလဲမှု မရှိတော့ဘူး။ On-call လူနည်းတဲ့ ပိတ်ရက်တွေမှာ incident ဖြစ်နိုင်ခြေလည်း လျော့တယ်။

အန္တရာယ်ဘက်ကတော့ လေးချက် ရှိတယ်။ ပထမက freeze မတိုင်ခင် အလုအယက်ပါ။ "Freeze မစခင် ထုတ်ရမယ်" ဆိုပြီး နောက်ဆုံးရက်တွေမှာ change တွေ စုပြုံလာပြီး review ပေါ့သွားတယ်။ ဒုတိယက freeze ပြီးနောက် ရေလျှံသလို ဖြစ်တာပါ။ ပတ်အနည်းငယ်စာ change တွေ တစ်ပြိုင်နက် ထွက်လာပြီး batch အကြီးဆုံး ဖြစ်တယ်။ တတိယက freeze အတွင်း emergency change တွေက ပုံမှန် pipeline ကို မသုံးဘဲ "အရေးပေါ်" လမ်းကြောင်းက သွားလို့ အလွှာနည်းတယ်။ စတုတ္ထက deploy မလုပ်တာ ကြာရင် deploy လုပ်နည်း မေ့သွားတယ်၊ pipeline ပျက်နေတာကိုလည်း မသိဘူး။

```mermaid
flowchart LR
    A[ပုံမှန်] --> B[Freeze မတိုင်ခင်: အလုအယက်]
    B --> C[Freeze: emergency change ပဲ]
    C --> D[Freeze ပြီး: change ရေလျှံ]
    D --> A
```

DORA ရဲ့ trunk-based development လက္ခဏာတွေ (အခန်း ၁၅) ထဲမှာ "code freeze မရှိ" ဆိုတာ ပါတယ်။ ဒါက freeze ကို လုံးဝ ဖယ်ပစ်ရမယ်လို့ ဆိုလိုတာ မဟုတ်ပါဘူး။ ပုံမှန် ပြောင်းလဲမှုတွေကို လုံခြုံအောင်လုပ်ပြီး freeze မလိုတော့အောင် လုပ်ဖို့ပါ။

### 33.4 ပိုထိရောက်တဲ့ အစားထိုးများ

DORA ရဲ့ အကြံပြုချက်တွေက ဒီလိုပါ။

1. Peer review နဲ့ segregation of duties ကို သုံးပြီး approval ကို development platform (PR) ထဲမှာ မှတ်တမ်းတင်ပါ။
2. Continuous testing, CI, monitoring နဲ့ ပြောင်းလဲမှု ဆိုးတွေကို စောစောရှာပြီး ပြင်ပါ။
3. Platform ကို product တစ်ခုလို ဆက်ဆံပြီး developer တွေကို feedback မြန်မြန် ပေးပါ။
4. ပုံမှန် change process ကို emergency change တွေကိုပါ ကိုင်တွယ်နိုင်လောက်အောင် မြန်ပြီး ယုံကြည်ရအောင် လုပ်ပါ။

နောက်ဆုံးအချက်က စိတ်ဝင်စားစရာပါ။ Emergency လမ်းကြောင်း သီးသန့် မလိုအောင် ပုံမှန်လမ်းကြောင်းကို မြန်အောင် လုပ်ရင် emergency မှာလည်း အလွှာအကုန် ရှိနေမယ်။

CAB လုပ်နေတာတွေကို ဒီလို အစားထိုးလို့ရတယ်။

| CAB လုပ်တာ | အစားထိုး | အခန်း |
| --- | --- | --- |
| "Test လုပ်ပြီးပြီလား" မေး | CI required check က evidence ကို အလိုအလျောက် ပြ | ၂၅ |
| "Rollback plan ရှိလား" မေး | Rollback က pipeline ထဲ ပါပြီးသား၊ ၅ မိနစ် | ၃၁ |
| "Risk ဘယ်လောက်လဲ" မေး | Path/label အလိုက် review အဆင့် ခွဲတဲ့ risk-based routing | ၂၂ |
| ရေးသူနဲ့ approver မတူရ | PR approve + branch protection | ၂၃, ၂၅ |
| ဘာပြောင်းလဲ မှတ်တမ်း | Deploy log နဲ့ flag/config audit log အလိုအလျောက် | ၃၀, ၃၂ |
| Change တိုက်မိမှု | Merge queue, deploy lock | ၂၅ |
| Blast radius ထိန်း | Canary, progressive rollout | ၂၉ |

CAB ကို လုံးဝ ဖျက်ရမယ်လို့ ပြောတာ မဟုတ်ပါဘူး။ ခဲတံ၊ ဘောပင် အဆင့် ပြောင်းလဲမှုတွေကို CAB ကနေ ဖယ်ထုတ်ပြီး data center ရွှေ့တာ၊ vendor ပြောင်းတာ၊ အဖွဲ့အများကြီး ထိတဲ့ architecture ပြောင်းတာ လို တက်တူး အဆင့် (အခန်း ၁၁) ပြောင်းလဲမှုတွေအတွက်ပဲ ထားပါ။ အဲ့ဒီမှာလည်း code ကို တကယ်သိတဲ့ ကျွမ်းကျင်သူနဲ့ ၂ မိနစ်ခွဲ မဟုတ်ဘဲ အချိန် အလုံအလောက် ပေးပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Approval ပိုလုပ်ရုံနဲ့ မဟုတ်ဘဲ CI check, canary, rollback လို စက်ပိုင်းဆိုင်ရာ အလွှာ တစ်ခု ထည့်လိုက်လို့ ပိုစိတ်ချရလာခဲ့တဲ့ (ဒါမှမဟုတ် approval အဆင့် ဖြုတ်လိုက်တော့ ပိုမြန်ပြီး ပိုမပျက်တော့တဲ့) အတွေ့အကြုံ။

### 33.5 Freeze ကို အဓိပ္ပာယ်ရှိရှိ သုံးနည်း

Freeze လိုသေးတယ်ဆိုရင် production တစ်ခုလုံး မဟုတ်ဘဲ checkout service နဲ့ payment လို ကျဉ်းကျဉ်းလေးပဲ ထားပါ။ ပတ်ချီ မဟုတ်ဘဲ ရက်အနည်းငယ်ပဲ တိုတိုထားပါ။ Freeze မစခင် ၁ ပတ်ကို feature အသစ် မထုတ်ဘဲ bug fix, monitoring, runbook လုပ်တဲ့ ပတ်အဖြစ် ထားရင် အလုအယက် မဖြစ်တော့ဘူး။ Freeze ပြီးရင် စုထားတဲ့ change တွေကို တစ်ပြိုင်နက် မထုတ်ဘဲ ရက်အနည်းငယ် ခွဲထုတ်ပါ။ Emergency change ကိုလည်း ပုံမှန် pipeline ကပဲ ဖြတ်ခိုင်းပါ။ Freeze override ဆိုတာ approval တစ်ခု ထပ်ပေါင်းတာ ဖြစ်ရမယ်၊ pipeline ကို ကျော်တာ မဖြစ်ရဘူး။ Kill switch နဲ့ rollback လို mitigation (အခန်း ၃၁) တွေကိုတော့ freeze အတွင်းမှာလည်း ခွင့်ပြုထားပါ။

### 33.6 Code agent နဲ့ change management

Agent တွေ ဝင်လာတော့ change အရေအတွက် များလာတယ်။ တစ်ယောက်တည်း တစ်ရက် PR ၂ ခုကနေ ၁၀ ခု ဖြစ်လာတယ်။ CAB ပုံစံ approval က လုံးဝ မမီတော့ဘူး။ ဒါကြောင့် DORA ရဲ့ automated approach က ပိုအရေးကြီးလာတယ်။

Agent ရဲ့ change တိုင်း PR ကနေ ဖြတ်ရမယ်၊ production ကို တိုက်ရိုက် မပြောင်းရဘူး (အခန်း ၂၉)။ ဒါဆိုရင် PR ကိုယ်တိုင်က change record ဖြစ်သွားတယ်။ Agent ရေးတဲ့ PR တွေကို `agent-authored` လို label တပ်ထားရင် incident ဖြစ်တဲ့အခါ agent change တွေကို ရှာရလွယ်တယ်။ Freeze ကာလကိုလည်း agent ကို သိအောင် instruction ဒါမှမဟုတ် hook နဲ့ ပြောထားပါ၊ ဒါမှမဟုတ် branch protection မှာ ယာယီ rule ထည့်ပါ။ Agent က freeze ကို ကျော်ဖို့ ဆင်ခြေ မရှာပေမဲ့ မသိရင်တော့ ပုံမှန်အတိုင်း ဆက်လုပ်နေမှာပဲ။ ဒါကြောင့် စက်က တားပေးရမယ် (အခန်း ၄၂)။

### 33.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Approval | PR peer review + risk-based၊ CAB ကို တက်တူးအတွက်ပဲ | PR review | PR + နောက်နေ့ ကိုယ်တိုင် ပြန်ကြည့် |
| မှတ်တမ်း | Deploy/flag/config audit အလိုအလျောက် | Deploy log | Git + platform deploy log |
| Freeze | ကျဉ်း၊ တို၊ service အလိုက် | Launch နဲ့ ပွဲတော် ပတ် | ခရီးထွက်ရက်၊ ဖုန်းမကိုင်နိုင်တဲ့ ရက် |
| Emergency | ပုံမှန် pipeline + approval ထပ် | ပုံမှန် pipeline | ပုံမှန် pipeline |

One-man team အတွက် freeze က တကယ် အရေးကြီးတယ်။ ခရီးထွက်နေတာ၊ ပိတ်ရက်၊ အိပ်ခါနီး လို ကိုယ်ကြည့်မနိုင်တဲ့ အချိန်မှာ deploy မလုပ်ပါနဲ့၊ agent ကိုလည်း merge ဒါမှမဟုတ် deploy မခိုင်းပါနဲ့။ On-call က ကိုယ်တစ်ယောက်တည်းမို့လို့ပါ။

## မှတ်ထားရန်

- Change management ရဲ့ ရည်ရွယ်ချက် ကောင်းတယ်။ မြင်သာဖို့၊ တိုက်မိမှု ရှောင်ဖို့၊ အန္တရာယ် ကြိုစဉ်းစားဖို့၊ တာဝန်ခွဲဖို့ပါ။
- DORA အရ CAB လို heavyweight approval က performance ကို ထိခိုက်ပြီး change fail rate ကို လျော့ကြောင်း အထောက်အထား မရှိဘူး၊ batch ကြီးစေတယ်။
- Freeze မှာ အလုအယက်၊ ရေလျှံ၊ emergency လမ်းကြောင်း၊ ကျွမ်းကျင်မှု မှေးမှိန်တာ ဆိုတဲ့ အန္တရာယ်တွေ ပါလာတယ်။
- Peer review, CI, automated evidence, risk-based routing, canary, rollback တွေနဲ့ အစားထိုးပါ။
- CAB ကို တက်တူးအဆင့် change တွေအတွက်ပဲ ထားပြီး ကျွမ်းကျင်သူနဲ့ အချိန် အလုံအလောက် ပေးပါ။
- Freeze လိုရင် ကျဉ်းကျဉ်း၊ တိုတို ထားပါ။ ကြိုပြင်ပါ၊ တဖြည်းဖြည်း ပြန်ဖွင့်ပါ၊ mitigation ကို ခွင့်ပြုပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့်အဖွဲ့ရဲ့ approval လုပ်ငန်းစဉ်ကို 33.4 ဇယားနဲ့ တိုက်ကြည့်ပါ။ လူက မေးနေပေမဲ့ စက်က ဖြေပေးနိုင်တဲ့ မေးခွန်း ဘယ်နှခု ရှိလဲ။
2. နောက်ဆုံး freeze (ရှိခဲ့ရင်) မတိုင်ခင် ၁ ပတ်နဲ့ ပြီးနောက် ၁ ပတ်ရဲ့ deploy အရေအတွက်နဲ့ incident တွေကို ကြည့်ပါ။
3. Freeze ကာလမှာ agent က merge လုပ်လို့ ရနေလား စမ်းကြည့်ပါ။
## Sources

- DORA. [Capabilities: Streamlining change approval](https://dora.dev/capabilities/streamlining-change-approval/).
- Forsgren, N., Humble, J. & Kim, G. (2018). *Accelerate: The Science of Lean Software and DevOps*. IT Revolution.
- DORA. [Capabilities: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/) (ကြည့် — အခန်း ၁၅)။
