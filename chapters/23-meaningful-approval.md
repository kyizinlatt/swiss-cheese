# အခန်း ၂၃ — Approval ကို အဓိပ္ပာယ်ရှိအောင် ဒီဇိုင်းဆွဲခြင်း

![Chapter 23 illustration](../assets/chapter-23-meaningful-approval.png)

> စိတ်ကူးကြည့်ပါ။ ည ၁၁ နာရီ။ ဖုန်းမှာ "Login ကို approve လုပ်မလား" notification တက်လာတယ်။ Ignore လုပ်လိုက်တယ်။ နောက်တစ်ခု တက်လာတယ်။ နောက်တစ်ခု။ နောက်တစ်ခု။
>
> တစ်နာရီလောက်ကြာတော့ အိပ်ချင်လွန်းလို့ "Approve" ကို နှိပ်လိုက်တယ်။ ဆူညံသံ ရပ်သွားတယ်။
>
> 2022 ခုနှစ် Uber ရဲ့ security incident မှာလည်း ဒီလို ထပ်ခါထပ်ခါ တောင်းတဲ့ approval ကို နောက်ဆုံး လက်ခံလိုက်တာ ပါခဲ့တယ်။ (အချိန်နဲ့ ခံစားချက်တွေက စိတ်ကူးပါ။ Uber ရဲ့ တရားဝင် ဖော်ပြချက်ကို 23.2 မှာ ကြည့်ပါ။)

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Prompt တွေ၊ approval တွေ များလွန်းလို့ မဖတ်တော့ဘဲ နှိပ်မိခဲ့တာ (agent permission ဖြစ်ဖြစ်၊ deploy approval ဖြစ်ဖြစ်)။ ဘာကို approve လုပ်မိခဲ့လဲ၊ နောက်မှ ဘာသိရလဲ။

## ဒီအခန်းပြီးရင်

- Approval fatigue ဘာကြောင့် ဖြစ်လဲ၊ ဘာကြောင့် အန္တရာယ်ရှိလဲ နားလည်မယ်။
- "ငါ ဘာကို approve လုပ်နေတာလဲ" ဆိုတာ ရှင်းအောင် approval ကို ဒီဇိုင်းဆွဲတတ်မယ်။
- Two-person rule ရဲ့ အားသာချက်နဲ့ အပေါက်ကို သိမယ်။
- Agent ရဲ့ permission prompt တွေကို အဓိပ္ပာယ်ရှိအောင် ပြန်စီတတ်မယ်။

### 23.1 Approval ကို ဘာလို့ ထည့်ထားတာလဲ

Approval (ခွင့်ပြုချက်) ဆိုတာ ဒီလုပ်ဆောင်ချက်ကို ဆက်မလုပ်ခင် လူတစ်ယောက်က ခွင့်ပြုကြောင်း မှတ်တမ်းတင်တဲ့ အလွှာပါ။ မဖတ်ဘဲ ခွင့်ပြုလို့လည်း ရတယ်၊ ဒီအခန်းရဲ့ ပြဿနာက အဲဒါပါ။ Approval ကို ဒီဇိုင်းဆွဲတဲ့ ရည်ရွယ်ချက်က approver ကို တကယ် စစ်ပြီး ဆုံးဖြတ်ခွင့် ရအောင် လုပ်ပေးဖို့ပါ။

အခန်း ၁ မှာ approval က ဘာလို့ အမှားကို လွတ်သွားစေလဲ ပြောခဲ့တယ်။ Automation bias, absence error, diffusion of responsibility။ ဒီအခန်းမှာတော့ မေးခွန်းကို ပြောင်းမေးမယ်။ ဘယ်လို ဒီဇိုင်းဆွဲရင် approval က တကယ့် စဉ်းစားမှု ဖြစ်လာမလဲ။

### 23.2 Approval fatigue

Uber ရဲ့ 2022 security update အရ attacker က contractor တစ်ယောက်ရဲ့ password ကို ရထားတယ်။ Login ဝင်ဖို့ ထပ်ခါထပ်ခါ ကြိုးစားတယ်။ ကြိုးစားတိုင်း contractor ဆီကို two-factor approval request ရောက်ပြီး အစပိုင်းမှာ ဝင်ခွင့် ပိတ်ခဲ့တယ်။ ဒါပေမဲ့ နောက်ဆုံးမှာ contractor က တစ်ခုကို လက်ခံလိုက်ပြီး attacker ဝင်သွားတယ်။ Contractor ဘာကြောင့် လက်ခံလိုက်လဲ ဆိုတာတော့ ဖော်ပြမထားဘူး။

Uber ကိုယ်တိုင်က နည်းပညာနာမည် မတပ်ထားပေမဲ့ CISA က ဒီလို မတောင်းဘဲ ထပ်ခါထပ်ခါ ပို့တဲ့ push request နည်းကို MFA fatigue (push bombing) လို့ ခေါ်တယ်။ နည်းက prompt တွေ ပို့တာ၊ အသုံးချတာက လူ့အာရုံ လျော့လာတာပါ။ Security အလွှာက ရှိနေတယ်၊ အလုပ်လည်း လုပ်တယ်။ ဒါပေမဲ့ လူ့စိတ်ရှည်မှုမှာ အကန့်အသတ် ရှိတယ်။

| အကြောင်းရင်း | ဥပမာ (စိတ်ကူး) |
| --- | --- |
| အရေအတွက် များတယ် | တစ်ရက်မှာ agent permission prompt အများကြီး |
| အများစုက ဘာမှ မဖြစ်ဘူး | အမြဲလိုလို approve လုပ်ရတဲ့ prompt ကို ဘာလို့ ဖတ်မလဲ |
| အချက်အလက် မလုံလောက်ဘူး | "Run `bash`?" ဆိုရုံပဲ၊ ဘာ command လဲ၊ ဘာကို ထိမလဲ မပြ |
| ငြင်းရင် အလုပ်ရပ်တယ် | Reject လုပ်ရင် agent ရပ်သွားပြီး ပြန်စရ |
| ငြင်းရင် ကိုယ့်အပေါ် အပြစ်ကျတယ် | "မင်းကြောင့် release နောက်ကျတယ်" |

အခန်း ၁ က alert override လေ့လာချက်နဲ့ ဆင်တယ်။ van der Sijs တို့ရဲ့ 2006 သုံးသပ်ချက်မှာ ဆေးညွှန်းစနစ်ရဲ့ ဆေးဘေးကင်းရေး သတိပေးချက်ကို ကျော်ပြီး ဆက်လုပ်တဲ့နှုန်းက လေ့လာမှုအလိုက် ၄၉% ကနေ ၉၆% အထိ ရှိတယ်။ ကျော်တာ တချို့မှာ အကြောင်းပြချက် ခိုင်လုံတယ်လို့လည်း စာရေးသူတွေက ဆိုတယ်။ Agent prompt ကို တိုက်ရိုက် တိုင်းထားတာ မဟုတ်ပေမဲ့ သင်ခန်းစာ ဆင်တယ်။ အသုံးမဝင်တဲ့ alert နဲ့ approval တွေ များလာရင် အရေးကြီးတဲ့ တစ်ခုကိုပါ ကျော်မိဖို့ လွယ်လာတယ်။

Anthropic ကလည်း Claude Code sandboxing ရေးသားချက် (2025 အောက်တိုဘာ) မှာ ဒီပြဿနာကို သတိပေးထားတယ်။ "Approve" ကို အမြဲနှိပ်နေရတာက အလုပ်ကို နှေးစေရုံမက user တွေ ဘာကို approve လုပ်နေလဲ သေချာ မကြည့်တော့တဲ့ approval fatigue ကို ဖြစ်စေနိုင်ပြီး လုံခြုံရေး လျော့စေနိုင်တယ်တဲ့။ သူတို့ရဲ့ ဖြေရှင်းနည်းက approval ထပ်တိုးတာ မဟုတ်ဘဲ ဥပမာ bash command တွေကို filesystem နဲ့ network နယ်နိမိတ်ရှိတဲ့ sandbox ထဲမှာ run ခွင့်ပေးပြီး နယ်နိမိတ်ကျော်ဖို့ ကြိုးစားမှ မေးတာ ဒါမှမဟုတ် တားတာပါ။ Internal အသုံးမှာ permission prompt ၈၄% လျော့သွားတယ်လို့ ဆိုတယ်။

သင်ခန်းစာက ရှင်းပါတယ်။ Approval နည်းနည်းပဲ ထားပါ၊ ဒါပေမဲ့ တစ်ခုချင်းက အရေးကြီးရမယ်။

### 23.3 "ငါ ဘာကို approve လုပ်နေတာလဲ"

Approval ကောင်းတစ်ခုက approver ရဲ့ မေးခွန်းငါးခုကို ဖြေပေးရမယ် (မသက်ဆိုင်တဲ့ မေးခွန်းဆိုရင် မသက်ဆိုင်ကြောင်း ပြပါ)။

1. ဘာဖြစ်မလဲ (လုပ်ဆောင်ချက်ကို လူ့စကားနဲ့)
2. ဘာကို ထိမလဲ (ဘယ် environment၊ ဘယ် data၊ ဘယ်နှခု)
3. ပြန်ရုပ်လို့ရလား (ခဲတံ၊ ဘောပင်၊ တက်တူး၊ အခန်း ၁၁)
4. ဘာလို့လဲ (ဘယ် task၊ ဘယ်သူ တောင်းလဲ)
5. အရင် approve လုပ်ခဲ့တာနဲ့ ဘာကွာလဲ (ဘယ် revision ကနေ ဘာပြောင်းလဲ၊ ပြီးတော့ ဒီပြောင်းလဲမှုက ဘာကို ထိခိုက်နိုင်လဲ)

ညံ့တဲ့ approval နဲ့ ကောင်းတဲ့ approval ကို ယှဉ်ကြည့်ပါ။ ပထမ ဥပမာက ခွင့်ရထားတဲ့ operator (agent မဟုတ်) လုပ်မယ့် production data cleanup ပါ။

| ညံ့တာ | ကောင်းတာ |
| --- | --- |
| `Run: psql -c "DELETE FROM orders WHERE ..."` [Allow] | **Production** `orders` table ကနေ row **၁၂,၄၀၀** ဖျက်မယ် (2023 မတိုင်ခင်က cancelled order တွေ)။ **တစ်ချက်နှိပ်ပြီး ပြန်ယူလို့ မရပါ**။ နောက်ဆုံး backup က သုံးနာရီအရင်က၊ ဒီ row တွေကို သီးသန့် ပြန်ယူလို့ရမရ မစမ်းရသေးပါ။ Task: data cleanup #482၊ ops team က တောင်းထား။ [Dry run ကြည့်မယ်] (dry run ကြည့်ပြီးမှ [ဖျက်မယ်] ဖွင့်မယ်) |
| "Merge this PR?" [Approve] | ဘာလို့: checkout မှာ ပို့ခ တွက်ပုံ ပြင်ဖို့ (#311)။ ဖိုင်သုံးခု၊ +၄၂/−၁၀။ Migration မပါ။ အရင် approve လုပ်ခဲ့တဲ့ revision ကနေ test တစ်ခုပဲ ထပ်ထည့်ထားတယ်။ Test ၁၂ ခု pass။ Reviewer @alice approve ပြီး |
| "Login request" [Approve] | ကိုယ် login ဝင်နေတာ မဟုတ်တဲ့ အချိန်မှာ **device အသစ်** ကနေ တောင်းလာတယ်၊ နှစ်မိနစ်အတွင်း **၁၄ ကြိမ်မြောက်**။ ကိုယ်ဖွင့်ထားတဲ့ login screen ပေါ်က နံပါတ်ကို ဒီမှာ ရိုက်ပါ: [ __ ] [ကိုယ်ဝင်တာ မဟုတ်ပါ၊ report လုပ်မယ်] |

ကောင်းတဲ့ဘက်မှာ ဒီဇိုင်းနည်းတွေ အများကြီး ပါတယ်။ "Production" နဲ့ "12,400" လို environment နဲ့ အရေအတွက်ကို ထင်ရှားအောင် ပြထားတယ်။ ချက်ချင်း undo မရတာနဲ့ backup ကနေ ပြန်ယူနိုင်မနိုင် မသေချာတာကို ခွဲပြထားတယ်။ Backup ရှိရုံနဲ့ ဒီ row တွေ ပြန်ရမလား၊ restore လုပ်ရင် နောက်ပိုင်း ဝင်လာတဲ့ data ဘာပျောက်မလဲ ဆိုတာ မသိရဘူး (အခန်း ၃၅)။ ၁၄ ကြိမ်မြောက်၊ device အသစ် ဆိုတဲ့ ပုံမှန်မဟုတ်တာကို ထုတ်ပြထားလို့ fatigue attack ကို approver ကိုယ်တိုင် မြင်ရတယ်၊ ငြင်းဖို့ လမ်းလည်း ထင်ထင်ရှားရှား ရှိတယ်။ Active input နှစ်မျိုး ပါတယ်၊ ဖြေရှင်းတဲ့ ပြဿနာ မတူဘူး။ Number matching က ကိုယ်ဖွင့်ထားတဲ့ login screen ပေါ်က နံပါတ်ကို ဖုန်းမှာ ရိုက်ရတာမို့ ကိုယ်မစတဲ့ login ကို approve လုပ်မိဖို့ ခက်စေတယ်။ ဖျက်မယ့် resource နာမည်ရိုက်ခိုင်းတာ (GitHub က repository ဖျက်ရင် နာမည်ရိုက်ခိုင်းသလို) ကတော့ ဘာကို ဖျက်နေလဲ သေချာ ဖတ်မိအောင် လုပ်တာပါ (အခန်း ၁၇ poka-yoke)။ အန္တရာယ်နည်းတဲ့ လမ်းကို မဖြစ်မနေ ဖြတ်ရအောင် လုပ်ထားတယ်၊ dry run မကြည့်ရသေးရင် ဖျက်တဲ့ button မဖွင့်ဘူး။

Active input ကိုလည်း အလွန်အကျွံ မသုံးပါနဲ့။ ပုံမှန် merge တိုင်း repo နာမည် ရိုက်ခိုင်းရင် လက်က အလိုလို ရိုက်သွားပြီး fatigue အသစ် ဖြစ်လာမယ်။ တက်တူးကိစ္စအတွက်ပဲ သုံးပါ။

### 23.4 Approval ကို ဘယ်အမြင့်မှာ ထားမလဲ

Approval ကို အသေးစိတ်အဆင့် (command တိုင်း၊ ဖိုင်ရေးတိုင်း) မှာ ထားလို့ရသလို အမြင့်အဆင့် (plan တစ်ခုလုံး၊ PR တစ်ခုလုံး၊ deploy တစ်ခုလုံး) မှာလည်း ထားလို့ရတယ်။ အသေးစိတ် approval များရင် fatigue ဖြစ်တယ်။ အမြင့် approval တစ်ခုတည်းဆိုရင် အသေးစိတ်ထဲမှာ ပုန်းနေတဲ့ တက်တူးတစ်ခုကို လွတ်သွားနိုင်တယ်။

လက်တွေ့မှာ ဒီလို ပေါင်းစပ်ပါ။

```mermaid
flowchart TD
    A[လုပ်ဆောင်ချက်] --> D{Deny list ထဲမှာလား}
    D -- ဟုတ် --> E[မမေးဘဲ တား]
    D -- မဟုတ် --> B{Sandbox နယ်နိမိတ်နဲ့ permission policy နှစ်ခုလုံးက ခွင့်ပြုလား}
    B -- ဟုတ် --> C[မမေးဘဲ လုပ်]
    B -- မဟုတ် --> F{တက်တူးလား}
    F -- ဟုတ် --> G[အသေးစိတ် approval နဲ့ active input]
    F -- မဟုတ် --> H[Plan ဒါမှမဟုတ် PR အဆင့်မှာ စုပြီး approve]
```

တားရမယ့်အရာကို အရင်ဆုံး စစ်ပါ။ မဟုတ်ရင် allowlist ကျယ်လွန်းတဲ့အခါ တားရမယ့် command က "မမေးဘဲ လုပ်" လမ်းကနေ လွတ်သွားနိုင်တယ်။

အဓိကအချက်က ဘယ်တော့မှ approve မလုပ်သင့်တဲ့အရာကို မမေးဘဲ တားလိုက်ဖို့ပါ။ "Production database ကို drop မလား" လို့ agent က မေးနေရင် တစ်နေ့နေ့ တစ်ယောက်ယောက် approve လုပ်မိမယ်။ ဘယ်နေရာမှာ တားလဲ ဆိုတာလည်း အရေးကြီးတယ်။ အခိုင်မာဆုံးက agent မှာ production database credential၊ ချိတ်ဆက်လမ်း မရှိတာပါ။ Command pattern နဲ့ တားတဲ့ hook ဒါမှမဟုတ် deny list က အပို အလွှာပဲ၊ ရေးပုံ ပြောင်းရင် လွတ်နိုင်တယ် (အခန်း ၁၈၊ ၄၂)။ Agent က ဘယ်တော့မှ မလုပ်ရတာနဲ့ ခွင့်ရထားတဲ့ လူ operator က action တစ်ခုချင်း approval နဲ့ လုပ်လို့ရတာကို ခွဲထားပါ။

### 23.5 Two-person rule

Two-person rule (လူနှစ်ယောက် စည်းမျဉ်း) ဆိုတာ အရေးကြီးတဲ့ လုပ်ဆောင်ချက်ကို လူတစ်ယောက်တည်း မလုပ်နိုင်အောင် လုပ်ထားတာပါ။ Cold War ခေတ် US Minuteman missile စနစ်မှာ launch crew ထဲက လူတစ်ယောက်တည်း launch မလုပ်နိုင်အောင် ဒီဇိုင်းဆွဲထားတယ်။ ဘဏ်တွေမှာ vault ထဲက အပ်နှံပစ္စည်းကို လူနှစ်ယောက် တွဲထိန်းတဲ့ dual control ကို US OCC လမ်းညွှန်က ဖော်ပြတယ်။ AWS Backup ရဲ့ multi-party approval မှာ ကာကွယ်ထားတဲ့ vault လုပ်ဆောင်ချက်တချို့ကို သတ်မှတ်ထားတဲ့ approver အရေအတွက် approve မှ လုပ်လို့ရတယ်။ Software မှာတော့ GitHub branch protection မှာ merge မတိုင်ခင် approve လုပ်ရမယ့် reviewer အရေအတွက် (ဥပမာ နှစ်ယောက်) သတ်မှတ်လို့ရတယ်။ GitHub က PR author ကို ကိုယ့် PR ကို ကိုယ်တိုင် approve လုပ်ခွင့် မပေးဘူး။ Admin က အဲဒီ gate ကို ကျော်နိုင်မနိုင်ကတော့ သီးသန့် setting ပါ။

ဒါပေမဲ့ two-person rule မှာလည်း အပေါက်ရှိတယ်။

1. ဒုတိယလူက ပထမလူကို ယုံတယ်။ "Alice က approve လုပ်ထားပြီ၊ စစ်ပြီးသားပဲ" လို့ ထင်တယ်။ ပထမလူကလည်း "ဒုတိယလူ စစ်မှာပဲ" လို့ ထင်တယ်။ အခန်း ၁ က diffusion of responsibility ပါ။ လူနှစ်ယောက် ရှိလို့ ကိုယ့်တာဝန် တစ်ဝက်လျော့သွားတယ် ထင်မိနိုင်တယ်။
2. တူညီတဲ့ အချက်အလက်ကိုပဲ မြင်တယ်။ နှစ်ယောက်လုံး လမ်းလွဲစေတဲ့ summary တစ်ခုတည်းကို ဖတ်ရင် နှစ်ယောက်စလုံး လွဲသွားနိုင်တယ်။ တစ်ယောက်က summary ကို သီးခြား မှတ်တမ်းနဲ့ တိုက်စစ်ရင်တော့ မိနိုင်တယ်။
3. အာဏာ မညီဘူး။ Senior က approve လုပ်ပြီးသားကို junior က ငြင်းဖို့ ခက်တယ်။
4. ပေါင်းကြံနိုင်တယ်။ လူနှစ်ယောက် တိုင်ပင်ရင် rule ပျက်တယ်။ Two-person rule က လူတစ်ယောက်တည်းကို ကာကွယ်ဖို့ ဒီဇိုင်းဆွဲထားတာပါ။
5. စစ်မှန်ကြောင်းနဲ့ မှန်ကန်ကြောင်း မတူဘူး။ Minuteman crew ရဲ့ authentication အဆင့်က order က တကယ် ခွင့်ရှိသူဆီက လာကြောင်း စစ်တာပါ (NPS)။ Order ရဲ့ ဆုံးဖြတ်ချက် ကောင်းမကောင်းကို အဲဒီအဆင့်က စစ်တာ မဟုတ်ဘူး။ Software မှာလည်း ဒီလိုပဲလို့ ကျွန်တော် မြင်တယ်။ Approve နှစ်ခုက process ပြည့်စုံကြောင်းပဲ ပြတယ်၊ change မှန်ကြောင်း မပြဘူး။

လျှော့ချဖို့ ဒုတိယလူကို မတူတဲ့ မေးခွန်းနဲ့ မတူတဲ့ အထောက်အထား ပေးပါ။ ပထမ reviewer ကို "code မှန်လား"၊ ဒုတိယ (owner) ကို "ဒီ system မှာ ဘေးထွက်ဆိုးကျိုး ရှိလား" လို့ မေးပါ။ ဒုတိယလူကို summary ပဲမဟုတ်ဘဲ dry run output လို မူရင်း ရလဒ်ကို ကြည့်ခိုင်းပါ၊ ဒါပေမဲ့ သူ့မေးခွန်းနဲ့ မဆိုင်တဲ့ ကိုယ်ရေး data တွေကို ဖုံးထားတဲ့ preview နဲ့ပါ။ Approval ကို အမည်နဲ့ တာဝန် ချိတ်ပါ။ "Approved by @bob" ဆိုတာ ဘယ်သူ approve လုပ်လဲ မှတ်တမ်းပဲ၊ ဘာကို စစ်ခဲ့လဲ မပြဘူး။ ဒါကြောင့် ဘယ် version ကို၊ ဘာစစ်ပြီး၊ ဘာဆုံးဖြတ်လဲ ပါ မှတ်ပါ။ AWS ရဲ့ multi-party approval မှတ်တမ်း (CloudTrail) မှာလည်း approve လုပ်သူ တစ်ယောက်ချင်းကို မှတ်ထားတယ်။

### 23.6 Code agent ရဲ့ permission prompt များ

Agent နဲ့ အလုပ်လုပ်ရင် approval fatigue က မြန်မြန် ရောက်လာနိုင်တယ်။ Agent က command များများ run လေ၊ prompt တစ်ခုချင်းမှာ ဘာထိမလဲ မပြလေ ဖတ်ချင်စိတ် လျော့လေပါ။ ဒါကို 23.4 က ပုံစံနဲ့ ပြန်စီပါ။

| အမျိုးအစား | ဥပမာ | ကိုင်တွယ်ပုံ |
| --- | --- | --- |
| ဖတ်ရုံ | Project folder ထဲက `ls`, `cat`, `grep`, `git status` | ခွင့်ပြုထားတဲ့ ဖိုင်တွေအတွက် allowlist၊ မမေး (secret ဖိုင်တွေ မပါ) |
| Workspace ထဲ ပြင်တာ | ဖိုင် edit၊ test run | ပြင်ပ service နဲ့ secret မရောက်တဲ့ sandbox ထဲမှာ မမေး။ Git က commit လုပ်ထားတဲ့ version ကိုပဲ ပြန်ယူပေးနိုင်တယ်၊ track မလုပ်ထားတဲ့ ဖိုင်ကို မကာကွယ်ဘူး |
| ပြင်ပကို ထိတာ | `git push`၊ package install၊ network | မေး၊ command အပြည့်နဲ့ ဘာကို ထိမလဲ ပြ |
| တက်တူး | Production DB၊ `rm -rf`၊ secret ထိ၊ force push | Agent မှာ access မပေးထား (credential မရှိ)၊ hook နဲ့ deny list က အပို အလွှာ |

ဒါ့အပြင် command ကို မဟုတ်ဘဲ plan ကို approve လုပ်ပါ။ Agent ကို plan အရင်ပြခိုင်းပြီး plan ကို approve လုပ်ပါ (23.4)။ Action တစ်ခုချင်းရဲ့ permission ကတော့ အခန်း ၁၈.၆ မှာ ရှိတယ်။ Plan ထဲမှာ တက်တူးပါရင် အဲဒီအဆင့် ရောက်မှ ထပ်မေးခိုင်းပါ။ Plan ပြောင်းပြီး target ဒါမှမဟုတ် အကျိုးသက်ရောက်မှု အသစ် ပါလာရင် ဆုံးဖြတ်ချက် အသစ် လိုတယ်။ Agent ကို approval summary ရေးခိုင်းလို့လည်း ရတယ်။ 23.3 က မေးခွန်းငါးခုကို agent ကိုယ်တိုင် ဖြေပြီးမှ မေးခိုင်းပါ။ ဒါပေမဲ့ summary ကိုပဲ မယုံဘဲ command ကိုယ်တိုင်ကိုလည်း ကြည့်ပါ။ Command က script နာမည်ပဲ ပြရင် script က ဘာလုပ်လဲ မသိရဘူး၊ တကယ်ထိမယ့် target နဲ့ အကျိုးသက်ရောက်မှုကိုပါ ပြခိုင်းပါ။ Summary နဲ့ command မကိုက်ရင် အဲဒါ သတိပေးချက်ပါ။ နောက်ဆုံး "always allow" ကို သတိထားပါ။ Fatigue ဖြစ်လာရင် နှိပ်ချင်လာတယ်။ "Always allow" က rule တစ်ခု၊ tool တစ်ခု၊ project တစ်ခု ဒါမှမဟုတ် session တစ်ခုလုံးအတွက် ဖြစ်နိုင်လို့ ဘယ် action၊ ဘယ် target တွေ ပါလဲ၊ ဘယ်လောက်ကြာလဲ၊ ဘယ်လို ပြန်ရုပ်သိမ်းမလဲ သိပြီးမှ နှိပ်ပါ။ Sandbox ရှိရင်တောင် နယ်နိမိတ်ထဲမှာ အရေးကြီးတဲ့ action တွေ လုပ်လို့ ရနေနိုင်သေးတယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent permission ကို allowlist, deny list, sandbox နဲ့ ပြန်စီလိုက်တော့ prompt ဘယ်လောက် လျော့သွားလဲ၊ ကျန်တဲ့ prompt တွေကို ပိုသေချာ ဖတ်ဖြစ်လာလား။

### 23.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Two-person | Branch protection မှာ approve နှစ်ခု၊ prod access ကို လူနှစ်ယောက် approve မှ ပေးတဲ့ policy | Prod migration မှာ နှစ်ယောက် | မရှိ။ နောက်နေ့ ကိုယ်တိုင် ပြန်စစ်ပါ၊ ဒါပေမဲ့ ဒါက သီးခြား ခွင့်ပြုချက် မဟုတ်ဘူး။ ပြန်ရုတ်မရတဲ့ အဆင့်ဆို ပြင်ပလူ ခေါ်ပါ (အခန်း ၅၁) |
| Fatigue လျှော့ | Risk-based approval၊ ခဲတံကို auto-approve | ခဲတံကို auto-merge (merge အတွက် လိုတဲ့ check တွေ ပြည့်မှ) | Sandbox၊ allowlist၊ deny list |
| Approval UI | Dry run နဲ့ blast radius ပြ | Deploy summary | Agent ကို approval summary ရေးခိုင်း |
| Active input | တက်တူးမှာ resource နာမည် ရိုက်ခိုင်း | တက်တူးမှာ | Hook နဲ့ confirm ခိုင်း (ကိုယ့်ကိုယ်ကို သတိပေးတာ၊ သီးခြား ခွင့်ပြုချက် မဟုတ်) |

## မှတ်ထားရန်

- Approval က ခွင့်ပြုချက် မှတ်တမ်းပါ။ တန်ဖိုးရှိဖို့ approver က တကယ် စစ်ပြီး ဆုံးဖြတ်နိုင်အောင် ဒီဇိုင်းဆွဲရမယ်။ Click တစ်ချက်က စဉ်းစားမှု မဟုတ်ဘူး။
- Approval များလေ တစ်ခုချင်းရဲ့ တန်ဖိုး ကျလေ။ နည်းနည်းပဲ ထားပြီး တစ်ခုချင်းကို အရေးကြီးအောင် လုပ်ပါ။
- Approval UI က ဘာဖြစ်မလဲ၊ ဘာကို ထိမလဲ၊ ပြန်ရုပ်ရလား၊ ဘာလို့လဲ၊ ဘာကွာလဲ ပြရမယ်။ ပုံမှန်မဟုတ်တာကို ထုတ်ပြပါ။
- ဘယ်တော့မှ မလုပ်သင့်တာကို မမေးပါနဲ့၊ တားပါ။ အခိုင်မာဆုံးက access မပေးထားတာပါ၊ hook နဲ့ deny list က အပို အလွှာ။
- Two-person rule မှာ ဒုတိယလူကို မတူတဲ့ မေးခွန်းနဲ့ raw data ပေးပါ။ Approve နှစ်ခုက change မှန်ကြောင်း မပြဘူး။
- Agent prompt တွေကို sandbox, allowlist, deny, approve ဆိုပြီး ခွဲပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. Agent session တစ်ခုရဲ့ permission prompt တွေကို ရေတွက်ပြီး 23.6 ဇယားနဲ့ ခွဲပါ။ ဘယ်နှခုက မမေးသင့်တာလဲ၊ ဘယ်နှခုက တားသင့်တာလဲ။
2. ကိုယ့် team ရဲ့ approval တစ်ခု (deploy, merge, access request) ကို ယူပြီး 23.3 က မေးခွန်းငါးခုကို ဖြေပေးလား စစ်ပါ။
3. Branch protection setting ကို ဖွင့်ကြည့်ပါ။ Merge မတိုင်ခင် approve ဘယ်နှခု လိုလဲ၊ admin က အဲဒီ gate ကို bypass လုပ်လို့ရလား (author ကိုယ်တိုင် approve လုပ်လို့ မရတာကတော့ GitHub ရဲ့ ပုံမှန် စည်းမျဉ်းပါ)။

## Sources

- Uber. [Security update](https://www.uber.com/newsroom/security-update/) (September 2022).
- Dworken, D. & Weller-Davies, O. (2025). [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing). Anthropic Engineering.
- van der Sijs, H. et al. (2006). Overriding of drug safety alerts in computerized physician order entry. *JAMIA*, 13(2) (ကြည့် — အခန်း ၁)။
- Wikipedia. [Two-man rule](https://en.wikipedia.org/wiki/Two-man_rule) (US Air Force Instruction 91-104 ကို ကိုးကား)။
- National Park Service. [Minuteman Missile National Historic Site: Protecting a Legacy of the Cold War](https://www.nps.gov/articles/minuteman-missile-national-historic-site-protecting-a-legacy-of-the-cold-war-teaching-with-historic-places.htm) (Reading 2)။
- CISA. [Implementing Number Matching in MFA Applications](https://www.cisa.gov/sites/default/files/publications/fact-sheet-implement-number-matching-in-mfa-applications-508c.pdf)။
- OCC. [Comptroller's Handbook: Custody Services](https://occ.treas.gov/publications-and-resources/publications/comptrollers-handbook/files/custody-services/pub-ch-custody-services.pdf) (Safekeeping of Custody Assets)။
- AWS. [Multi-party approval for AWS Backup](https://docs.aws.amazon.com/aws-backup/latest/devguide/multipartyapproval.html)၊ [Logging Multi-party approval with AWS CloudTrail](https://docs.aws.amazon.com/mpa/latest/userguide/logging-using-cloudtrail.html)။
- GitHub Docs. [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches)။
