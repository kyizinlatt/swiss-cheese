# အခန်း ၃၁ — Rollback နဲ့ roll-forward: "၅ မိနစ်နဲ့ ပြန်ရုတ်လို့ ရလား"

![Chapter 31 illustration](../assets/chapter-31-rollback.png)

> Deploy ပြီး ၁၀ မိနစ်။ Error rate တက်နေတယ်။
>
> Engineer A: "ဘာကြောင့်လဲ ငါ ရှာလိုက်မယ်။ Log ကြည့်လိုက်ဦးမယ်။ Fix က ၁၅ မိနစ်လောက်ပဲ ကြာမှာ။"
>
> Engineer B: "Rollback အရင် လုပ်။ ရှာတာ နောက်မှ။"
>
> A ရဲ့ fix က တကယ်တော့ ၁၅ မိနစ် မဟုတ်ဘဲ နှစ်နာရီ ကြာသွားတယ် — ပထမ fix မှားလို့၊ ဒုတိယ fix ကို deploy လုပ်ရင်း နောက်ထပ် ပြဿနာ ပေါ်လို့။ အဲ့ဒီ နှစ်နာရီလုံး user တွေ error ကို ခံစားခဲ့ရတယ်။

## ဒီအခန်းပြီးရင်

- "Mitigate first" (ပြင်တာထက် သက်သာအောင် အရင်) ဆိုတာကို နားလည်မယ်။
- Rollback နဲ့ roll-forward ဘယ်အချိန် ဘယ်ဟာ ရွေးမလဲ သိမယ်။
- Rollback ကို **ပျက်စေတတ်တဲ့** အရာတွေကို သိမယ်။
- "၅ မိနစ်နဲ့ ပြန်ရုတ်လို့ ရလား" ကို ကိုယ့် system မှာ စစ်တတ်မယ်။

### 31.1 Mitigate first

Google SRE ရဲ့ Jennifer Mace (2020) က **generic mitigation** ဆိုတဲ့ အယူအဆကို ရှင်းတယ် — outage အမျိုးမျိုးအတွက် သက်ရောက်မှုကို လျှော့ပေးနိုင်တဲ့ လုပ်ဆောင်ချက်။ သူ့စကားနဲ့ — "Outage ကို အပြည့်အဝ **နားလည်စရာ မလိုဘဲ** သုံးလို့ရတယ်"။

ဥပမာ generic mitigation တွေ —

| Mitigation | ဘာလုပ်လဲ |
| --- | --- |
| **Rollback** | Service (အများအားဖြင့် binary) ကို ကောင်းခဲ့တဲ့ ဗားရှင်း ပြန်တင် |
| **Data rollback** | Data ကိုပဲ ပြန်ရုတ် |
| **Degrade** | အလုပ် နည်းနည်း လုပ်ပြီး service ကို ဆက်ရှင်အောင် (kill switch — အခန်း ၃၀) |
| **Upsize** | Replica ထပ်ထည့် |
| **Block list** | ပြဿနာ ဖြစ်စေတဲ့ query/user ကို ပိတ် |
| **Drain** | Traffic ကို တခြား နေရာ ရွှေ့ |
| **Quarantine** | ပျက်နေတဲ့ အပိုင်း (row, traffic stream) ကို သီးခြား ထား |

Mace ရဲ့ အဓိက အငြင်းအခုံ — incident အောင်မြင်မှုကို "**fix အချိန်**" မဟုတ်ဘဲ "**mitigate အချိန်**" နဲ့ တိုင်း။ User ထိခိုက်မှုက အဈေးကြီးဆုံး အပိုင်းဖြစ်လို့။ ပြီးတော့ — "root cause ရှာတာကို မြန်အောင် လုပ်တာထက် နေရာစုံမှာ သုံးလို့ရတဲ့ mitigation ကို ဆောက်တာက အများကြီး ပိုလွယ်တယ်"။

ပွဲဦး scene ရဲ့ Engineer A က **အကြောင်းရင်း သိချင်တဲ့ စိတ်** (curiosity) ကို လိုက်တယ်။ Engineer B က **user ကို အရင် ကယ်** တယ်။ နှစ်ခုလုံး လိုတယ် — ဒါပေမဲ့ **အစီအစဉ်** က အရေးကြီးတယ်။

### 31.2 Rollback vs roll-forward

| | Rollback (နောက်ပြန်) | Roll-forward (ရှေ့ဆက် fix) |
| --- | --- | --- |
| ဘာလဲ | ဗားရှင်း ဟောင်း ပြန်တင် | Fix အသစ် ရေးပြီး deploy |
| မြန်နှုန်း | သိပြီးသား ဗားရှင်း — မြန် | Fix ရေး + review + test + deploy |
| အန္တရာယ် | ဗားရှင်း ဟောင်းက **ကောင်းခဲ့ကြောင်း သိ** | Fix အသစ်က **မစမ်းရသေး** — ဖိအားအောက်မှာ ရေးတာ |
| ဘယ်အချိန် မရ | Schema/data ပြောင်းပြီး ဗားရှင်း ဟောင်းနဲ့ မကိုက် (§31.4) | — |

**Default က rollback**။ Roll-forward ကို ရွေးမယ်ဆိုရင် အကြောင်းပြချက် လိုတယ် —

- Rollback လုပ်လို့ မရ (data/schema ကြောင့်)
- Rollback လုပ်ရင် ပိုဆိုး (security fix ကို ပြန်ဖြုတ်ရမယ်)
- Fix က **တကယ်** သေးပြီး ရှင်း (config တန်ဖိုး တစ်ခု) — ဒါတောင် "ငါ့ fix မှန်တယ်" ဆိုတဲ့ ယုံကြည်မှုကို သတိထား (အခန်း ၃ overconfidence)

Google SRE ရဲ့ "Lessons Learned from Twenty Years of SRE" ကလည်း **mitigation ရဲ့ အန္တရာယ်ကို outage ရဲ့ ပြင်းထန်မှုနဲ့ ချိန်** ဖို့ ပြောတယ် — အန္တရာယ်ရှိတဲ့ mitigation က မှားပြီး outage ကို ပိုရှည်စေနိုင်တယ်။ ပွဲဦး scene ရဲ့ "ဖိအားအောက်က fix" က အဲ့ဒီလို အန္တရာယ်ရှိတဲ့ mitigation ပါ။

### 31.3 "၅ မိနစ်" မေးခွန်း

ကိုယ့် system ကို မေးပါ —

> **ဒီ deploy ကို ၅ မိနစ်အတွင်း ပြန်ရုတ်လို့ ရလား**

"ရ" လို့ ဖြေဖို့ လိုတာ —

1. **ဘယ်ဗားရှင်း ပြန်တင်ရမလဲ သိ** — ယခင် artifact (အခန်း ၂၉ build once) သိမ်းထား၊ tag ပါ။
2. **Command/button တစ်ခု** — Runbook (အခန်း ၃၆) မှာ ရေးထား၊ ဒါမှမဟုတ် platform ရဲ့ "rollback" button။ ဖိအားအောက်မှာ shell command ၁၀ ကြောင်း ရိုက်ရရင် slip (အခန်း ၄) ဖြစ်မယ်။
3. **Pipeline ကို ကျော်လို့ရ** — Rollback က canary ၃၀ မိနစ် စောင့်ရရင် ၅ မိနစ် မဟုတ်တော့ဘူး။ Rollback အတွက် **အမြန် လမ်းကြောင်း** ရှိရမယ် — ကောင်းခဲ့ကြောင်း သိပြီးသား ဗားရှင်းမို့ လက်ခံနိုင်တယ်။
4. **Schema/data က ဗားရှင်း ဟောင်းနဲ့ ကိုက်** — §31.4။
5. **စမ်းဖူး** — SRE ရဲ့ သင်ခန်းစာ — "**Recovery mechanism တွေကို အရေးပေါ် မဖြစ်ခင် အပြည့်အဝ စမ်းထား**"။ Outage က အန္တရာယ်ရှိတဲ့ လုပ်ငန်းစဉ်ကို ပထမဆုံး အကြိမ် စမ်းဖို့ မကောင်းတဲ့ အချိန်ပါ။

SRE ရဲ့ "**Big Red Button**" သင်ခန်းစာကလည်း ဒါပါ — အန္တရာယ်ရှိတဲ့ ပြောင်းလဲမှုကို ရုတ်သိမ်းဖို့ ရိုးရှင်းပြီး နှိပ်ရလွယ်တဲ့ လုပ်ဆောင်ချက်၊ ပြီးတော့ အရေးကြီးတာ — **ပြောင်းလဲမှုကို မတင်ခင်** အဲ့ဒီ button ကို ရှာထားရမယ်။

### 31.4 Rollback ကို ပျက်စေတတ်တဲ့ အရာများ

| အကြောင်း | ဥပမာ | ကာကွယ်နည်း |
| --- | --- | --- |
| **Schema ပြောင်း** | Column ဖျက်ပြီးပြီ — ဗားရှင်း ဟောင်းက ရှာ | Expand-contract (အခန်း ၂၈) |
| **Data format ပြောင်း** | ဗားရှင်း အသစ်က data ကို format အသစ်နဲ့ ရေးပြီးပြီ — ဗားရှင်း ဟောင်း မဖတ်တတ် | ဗားရှင်း ဟောင်းက format အသစ်ကို ဖတ်တတ်အောင် **အရင်** deploy |
| **ပြင်ပ side effect** | Email ပို့ပြီးပြီ၊ ငွေ ချပြီးပြီ၊ partner API ကို ခေါ်ပြီးပြီ | Rollback လို့ မရ — compensating action (refund, ပြင်ဆင်ချက် email) |
| **Config/secret ပြောင်း** | Key rotate ပြီး ဗားရှင်း ဟောင်းက key ဟောင်း သုံး | Key နှစ်ခု တစ်ပြိုင်နက် လက်ခံ ကာလ |
| **Dependency ပြောင်း** | ဗားရှင်း အသစ်နဲ့ အတူ cache/queue ပုံစံ ပြောင်း | Cache key မှာ ဗားရှင်း ထည့် |
| **Deploy အများ ပေါင်း** | Deploy ၃ ခုက ပြဿနာ ပေါ်လာ — ဘယ်ဟာ ရုတ်ရမလဲ | Small batch (အခန်း ၁၅) |

အဓိက စည်းမျဉ်း — **deploy တိုင်းက ဗားရှင်း ဟောင်းနဲ့ အတူ ရှင်သန်နိုင်ရမယ်**။ ဒါကို N-1 compatibility လို့ ခေါ်တယ်။ ဗားရှင်း N က ဗားရှင်း N-1 ရဲ့ data, schema, message ကို ကိုင်တွယ်နိုင်ရမယ် — ပြီးတော့ N-1 ကလည်း N ရေးထားတဲ့ data ကို ကိုင်တွယ်နိုင်ရမယ် (rollback အတွက်)။

### 31.5 Rollback ဆုံးဖြတ်ချက်ကို လွယ်အောင်

Incident အတွင်း rollback လုပ်ဖို့ **စိတ်ပိုင်းဆိုင်ရာ အတားအဆီး** တွေ ရှိတယ် —

- "ငါ့ feature ပါ — ဖြုတ်ချင်ဘူး" (sunk cost — အခန်း ၃)
- "Rollback လုပ်ရင် ငါ မှားတယ်လို့ ဝန်ခံတာ" (psychological safety — အခန်း ၄၆)
- "ငါ့ deploy ကြောင့် မဟုတ်လောက်ဘူး" (confirmation bias)
- "Rollback လုပ်ဖို့ manager ကို မေးရမလား" (ခွင့်ပြုချက် မရှင်း)

လျှော့ချနည်း —

- **"သံသယ ရှိရင် rollback"** ကို team စည်းကမ်း အဖြစ် ရေးထား။ Rollback က အပြစ် မဟုတ်ဘူး — **ပုံမှန် လုပ်ငန်း** ဖြစ်ရမယ်။
- On-call ကို ခွင့်ပြုချက် မစောင့်ဘဲ rollback ခွင့် **ကြိုတင် ပေးထား**။
- Rollback ပြီးလို့ ပြဿနာ မပြေရင် — ဒါလည်း **အချက်အလက်** ပါ ("deploy ကြောင့် မဟုတ်ဘူး")။ မှားတဲ့ rollback ရဲ့ ကုန်ကျစရိတ်က နည်းတယ် — ဗားရှင်း အသစ်ကို ပြန်တင်ရုံ။
- **အလိုအလျောက် rollback** — Canary metric threshold ကျော်ရင် (အခန်း ၂၉)။ SRE သင်ခန်းစာ — mitigation ကို automate လုပ်ပြီး root cause ကို user ထိခိုက်မှု ရှောင်ပြီးမှ ရှာ။

### 31.6 DORA metric — recovery time

DORA (DevOps Research and Assessment) က delivery performance ကို metric ငါးခုနဲ့ တိုင်းတယ်။ ဒီအခန်းနဲ့ ဆိုင်တာ —

- **Failed deployment recovery time** — deploy ပျက်ပြီး ချက်ချင်း ဝင်ရောက်ဖို့ လိုတဲ့အခါ ပြန်ကောင်းဖို့ ကြာချိန်။
- **Change fail rate** — deploy တွေထဲက ချက်ချင်း ဝင်ရောက်ဖို့ လိုတဲ့ (rollback ဒါမှမဟုတ် hotfix) အချိုး။

DORA ရဲ့ သုတေသနက "**speed နဲ့ stability က trade-off မဟုတ်ဘူး**" လို့ ထပ်ခါ ထပ်ခါ ပြထားတယ် — team အများစုမှာ metric တွေ ဆက်စပ်နေတယ်၊ ထိပ်တန်း team တွေက အကုန် ကောင်းတယ်။ ဒါရဲ့ အကြောင်း တစ်ခုက ဒီအခန်းပါ — **ပြန်ရုတ်ရ လွယ်ရင် deploy လုပ်ရတာ မကြောက်ဘူး**၊ deploy ခဏခဏ လုပ်ရင် batch သေးတယ်၊ batch သေးရင် rollback လွယ်တယ်။ စက်ဝိုင်း ကောင်း။

### 31.7 Code agent နဲ့ rollback

- **Agent ကို incident အတွင်း "fix" ခိုင်းဖို့ ဆွဲဆောင်မှု** — Agent က မြန်တယ်၊ ဒါကြောင့် roll-forward က "မြန်မယ်" ထင်ရတယ်။ ဒါပေမဲ့ agent ရဲ့ fix ကလည်း **မစမ်းရသေးတဲ့ code** ပါ — ဖိအားအောက်မှာ review ကျော်ပြီး deploy ရင် ပိုဆိုး။ **Rollback အရင်၊ agent ကို root cause ရှာ ခိုင်းတာ နောက်မှ**။
- **Agent ကို N-1 compatibility စစ်ခိုင်း** — PR တိုင်း "ဒီ ပြောင်းလဲမှုကို rollback လုပ်ရင် ဘာဖြစ်မလဲ — schema, data format, side effect" ကို description မှာ ရေးခိုင်း (အခန်း ၂၂)။
- **Agent ရဲ့ ပြောင်းလဲမှုကို ပြန်ရုတ်ရလွယ်အောင်** — commit သေးသေး၊ flag နောက်မှာ (အခန်း ၃၀)။ `git revert` တစ်ခါနဲ့ ပြန်ရုတ်လို့ရရမယ်။

### 31.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Rollback နည်း | Automated, canary-triggered | Platform button / script | Platform "redeploy previous" |
| ၅ မိနစ် စစ် | Game day မှာ လေ့ကျင့် | Quarter တစ်ခါ စမ်း | **တစ်ခါ တကယ် စမ်း** |
| N-1 | Contract test + schema review | Migration review | Agent ကို PR မှာ ရေးခိုင်း |
| ခွင့်ပြုချက် | On-call ကြိုတင် ခွင့်ပြု | အကုန် rollback လုပ်ခွင့် | ကိုယ်ပဲ |
| တိုင်းတာ | DORA dashboard | Incident log | Incident note |

## မှတ်ထားရန်

- **Mitigate first** — user ကို အရင် ကယ်၊ root cause နောက်မှ။ "Fix အချိန်" မဟုတ်ဘဲ "mitigate အချိန်" ကို တိုင်း။
- Default = rollback။ Roll-forward ကို ရွေးရင် အကြောင်းပြချက် လို။ ဖိအားအောက်က fix = မစမ်းရသေးတဲ့ code။
- "၅ မိနစ်" — artifact, button တစ်ခု, pipeline အမြန်လမ်း, schema ကိုက်, **စမ်းဖူး**။
- N-1 compatibility — schema, data format, side effect, key။
- "သံသယ ရှိရင် rollback" ကို စည်းကမ်း လုပ်။ ခွင့်ပြုချက် ကြိုပေး။
- Speed နဲ့ stability — trade-off မဟုတ်။ ပြန်ရုတ်ရ လွယ်ရင် deploy မကြောက်ဘူး။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. Staging မှာ နောက်ဆုံး deploy ကို rollback လုပ်ကြည့်ပြီး stopwatch နဲ့ တိုင်းပါ။ ၅ မိနစ် အတွင်းလား။ ဘယ်အဆင့်က အကြာဆုံးလဲ။
2. နောက်ဆုံး PR ၅ ခုကို "rollback လုပ်ရင် ဘာ ပျက်မလဲ" ဆိုတဲ့ §31.4 ဇယားနဲ့ စစ်ပါ။
3. Team (ဒါမှမဟုတ် ကိုယ့် runbook) မှာ "သံသယ ရှိရင် rollback — ခွင့်ပြုချက် မလို" ကို စာနဲ့ ရေးထားပါ။

## Sources

- Mace, J. (2020). [Generic mitigations](https://www.oreilly.com/content/generic-mitigations/). O'Reilly.
- Google SRE. [Lessons Learned from Twenty Years of Site Reliability Engineering](https://sre.google/resources/practices-and-processes/twenty-years-of-sre-lessons-learned/).
- DORA. [DORA's software delivery metrics: the four keys](https://dora.dev/guides/dora-metrics-four-keys/).
