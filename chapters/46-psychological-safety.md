# အခန်း ၄၆ — Psychological safety: အမှားကို ပြောရဲတဲ့ ယဉ်ကျေးမှု

![Chapter 46 illustration](../assets/chapter-46-psychological-safety.png)

> Standup မှာ team lead က "migration plan အိုကေတယ်နော်" လို့ မေးတယ်။
>
> အဖွဲ့ထဲ ရောက်တာ သုံးလပဲ ရှိသေးတဲ့ engineer တစ်ယောက်က script ထဲမှာ `WHERE` clause တစ်ခု လွဲနေသလို ထင်နေတယ်။ ဒါပေမဲ့ —
>
> "Senior တွေ အကုန် ကြည့်ပြီးပြီ။ ငါ မှားနေတာ ဖြစ်မှာပါ။ မေးရင် ငတုံးလို ဖြစ်မယ်။"
>
> သူ ဘာမှ မပြောဘူး။ ည ၁၀ နာရီ migration run တယ်။ Row တစ်သိန်း ပျက်တယ်။
>
> Postmortem မှာ သူ ပြောတယ် — "ကျွန်တော် အဲဒါ သတိထားမိခဲ့တယ်။"

## ဒီအခန်းပြီးရင်

- Psychological safety ဆိုတာ ဘာလဲ၊ ဘာ မဟုတ်လဲ ခွဲခြားတတ်မယ်။
- "အမှား report များတဲ့ အဖွဲ့ = ပိုကောင်းတဲ့ အဖွဲ့ ဖြစ်နိုင်တယ်" ဆိုတဲ့ paradox ကို နားလည်မယ်။
- ပြောရဲတဲ့ ယဉ်ကျေးမှုကို ဆောက်တဲ့ အပြုအမူတွေကို သိမယ်။
- AI agent နဲ့ အလုပ်လုပ်တဲ့အခါ "ပြောရဲမှု" ပြဿနာ ဘယ်လို ပေါ်လာလဲ မြင်မယ်။

### 46.1 Swiss cheese ထဲက မမြင်ရတဲ့ အပေါက်

အခုထိ စာအုပ်ထဲမှာ layer တွေ အများကြီး ပြောခဲ့တယ် — review (အခန်း ၂၂), test (အခန်း ၂၄), gate (အခန်း ၂၅), near-miss report (အခန်း ၃၈)။ ဒါပေမဲ့ layer အများစုရဲ့ နောက်ကွယ်မှာ **လူတစ်ယောက်က "ဒါ မှားနေတယ်" လို့ ပြောဖို့** လိုတယ်။

- Reviewer က သံသယ ရှိပေမဲ့ approve လုပ်လိုက်တယ်။
- On-call က rollback (အခန်း ၃၁) လုပ်သင့်မှန်း သိပေမဲ့ "ငါ့ကြောင့်လို့ ထင်ကုန်မယ်" ဆိုပြီး စောင့်နေတယ်။
- Near-miss ကို report မလုပ်ဘူး — "ဘာမှ မဖြစ်သွားတာပဲ၊ ငါ့ နာမည် ပျက်မှာပဲ"။

ဒီလို နှုတ်ဆိတ်နေတာ ဟာ **latent condition** (အခန်း ၂) တစ်ခု။ Layer တိုင်းမှာ အပေါက် ထပ်ဖောက်ပေးတယ်။ ပြောရဲတဲ့ ယဉ်ကျေးမှု မရှိရင် အခြား layer တွေ ဘယ်လောက်ကောင်းကောင်း အလုပ်မဖြစ်ဘူး။

### 46.2 Edmondson ရဲ့ အဓိပ္ပာယ်

Harvard က Amy Edmondson က 1999 မှာ psychological safety ကို ဒီလို သတ်မှတ်ခဲ့တယ် —

> "a shared belief held by members of a team that the team is safe for interpersonal risk taking"

အဓိက စကားလုံး သုံးလုံး —

| စကားလုံး | အဓိပ္ပာယ် |
| --- | --- |
| **shared** | လူတစ်ယောက်ရဲ့ ခံစားချက် မဟုတ်ဘူး — **အဖွဲ့** တစ်ခုလုံးရဲ့ ယုံကြည်ချက် |
| **interpersonal risk** | မေးခွန်းမေးတာ၊ အမှားဝန်ခံတာ၊ သဘောမတူတာ၊ အကူအညီတောင်းတာ — လူမှုရေးအရ "ပေးဆပ်ရနိုင်" တဲ့ အရာ |
| **safe** | ပြောလိုက်ရင် အရှက်ခွဲခံရ၊ ပြစ်ဒဏ်ခံရ၊ ဘေးဖယ်ခံရမှာ မဟုတ်ဘူးလို့ ယုံ |

သူ့ study မှာ ကုမ္ပဏီ တစ်ခုထဲက အဖွဲ့ ၅၁ ဖွဲ့ (လူ ၄၂၇ ယောက်) ကို လေ့လာခဲ့တယ်။ တွေ့ရှိချက်က — psychological safety မြင့်တဲ့ အဖွဲ့တွေမှာ **learning behavior** (feedback တောင်း၊ အမှားကို ဆွေးနွေး၊ စမ်းသပ်) များတယ်၊ အဲဒီ learning behavior က performance နဲ့ ဆက်စပ်တယ်။ ဆိုလိုတာ — safety က တိုက်ရိုက် ကောင်းစေတာ မဟုတ်ဘဲ **သင်ယူမှုကို ဖြစ်စေလို့** ကောင်းတာ။

### 46.3 Psychological safety က ဘာ မဟုတ်လဲ

အထင်လွဲများတယ် —

| အထင်လွဲ | အမှန် |
| --- | --- |
| "အားလုံး သဘောကောင်းရမယ်" | ဆန့်ကျင်ဘက် — **သဘောမတူတာကို ပြောရဲ** တာ |
| "Standard နိမ့်တာ" | Standard မြင့်ပြီး safety မြင့်မှ အကောင်းဆုံး — Edmondson ကိုယ်တိုင် ဒီ နှစ်ခုကို ခွဲပြောတယ် |
| "ဘယ်သူမှ တာဝန်မယူ" | Blameless (အခန်း ၃၇) ≠ accountability မရှိ (အခန်း ၄၇) |
| "အမြဲ သက်တောင့်သက်သာ" | မေးရတာ၊ ဝန်ခံရတာ အဆင်မပြေဘူး — ဒါပေမဲ့ **ပြစ်ဒဏ်** မရှိဘူး |

Edmondson က standard (accountability) နဲ့ safety ကို axis နှစ်ခု အဖြစ် ခွဲပြီး zone လေးခု ပြောတယ် —

```mermaid
quadrantChart
    title Standard နဲ့ Safety
    x-axis "Safety နိမ့်" --> "Safety မြင့်"
    y-axis "Standard နိမ့်" --> "Standard မြင့်"
    quadrant-1 "Learning zone"
    quadrant-2 "Anxiety zone"
    quadrant-3 "Apathy zone"
    quadrant-4 "Comfort zone"
```

- **Anxiety** — standard မြင့်ပေမဲ့ ကြောက်ရ → အမှား ဖုံး
- **Comfort** — ပျော်ပေမဲ့ မတိုးတက်
- **Learning** — ခက်ခက်ခဲခဲ တောင်းဆိုပြီး ပြောရဲ

### 46.4 ဆေးရုံ paradox — Report များတာ ပိုကောင်းနိုင်

Edmondson ရဲ့ 1996 ဆေးရုံ study က အံ့ဩစရာ တစ်ခု ပြတယ်။ နာ့စ် manager ရဲ့ ဦးဆောင်မှု ကောင်းပြီး ဆက်ဆံရေး ကောင်းတဲ့ unit တွေမှာ **ဆေးပေးမှု အမှား detection rate ပိုမြင့်** တယ်။

ပထမ ကြည့်ရင် "ကောင်းတဲ့ unit က အမှား ပိုလုပ်တာလား" လို့ ထင်စရာ။ Edmondson ရဲ့ အဓိပ္ပာယ်ဖွင့်ဆိုချက်က — **အမှား ပိုလုပ်တာ မဟုတ်ဘဲ ပို report လုပ်တာ**။ ကြောက်တဲ့ unit မှာ အမှားတွေ ဖုံးကွယ်ခံရပြီး စာရင်းထဲ မပေါ်ဘူး။

Software မှာ တိုက်ရိုက် သက်ရောက်တယ် —

- Incident count နဲ့ near-miss count ကို **"နည်းလေ ကောင်းလေ"** target လုပ်ရင် report တွေ ပျောက်သွားမယ် (Goodhart's law — အခန်း ၁၉)။
- Near-miss report (အခန်း ၃၈) အသစ် ချလိုက်ပြီး count တက်လာရင် — ဒါ **အောင်မြင်မှု** လက္ခဏာ ဖြစ်နိုင်တယ်။
- Postmortem မရှိတဲ့ အဖွဲ့က incident မရှိလို့ မဟုတ်ဘဲ မရေးလို့ ဖြစ်နိုင်တယ်။

### 46.5 Google ရဲ့ Project Aristotle

Google က အဖွဲ့ ၁၈၀ (engineering ၁၁၅, sales ၆၅) ကို လေ့လာပြီး "ဘာက အဖွဲ့ကို ထိရောက်စေလဲ" ရှာခဲ့တယ်။ ရလဒ်ကို re:Work guide မှာ အရေးကြီးမှု အစဉ်လိုက် ဖော်ပြထားတယ် —

1. **Psychological safety**
2. Dependability — ပြောတဲ့အတိုင်း အချိန်မီ ပြီးမလား
3. Structure & clarity — role, plan, goal ရှင်းလား
4. Meaning — ကိုယ့်အတွက် အဓိပ္ပာယ် ရှိလား
5. Impact — အရေးပါလား

သူတို့ အဆိုအရ **ဘယ်သူ ပါလဲ** ထက် **ဘယ်လို အတူ အလုပ်လုပ်လဲ** က ပိုအရေးကြီးတယ်။ (ဒါက Google ရဲ့ internal research ကို သူတို့ကိုယ်တိုင် အကျဉ်းချုပ်ထားတာ — peer-reviewed paper မဟုတ်ဘူး ဆိုတာ သတိပြုပါ။)

### 46.6 ပြောရဲမှုကို ဆောက်တဲ့ အပြုအမူ

Psychological safety ကို poster ကပ်ပြီး ဖန်တီးလို့ မရဘူး။ **အမှား ပေါ်လာတဲ့ အချိန်မှာ ခေါင်းဆောင် ဘယ်လို တုံ့ပြန်လဲ** ကနေ ဆောက်ရတယ်။

| အခြေအနေ | ဖျက်ဆီးတဲ့ တုံ့ပြန်မှု | ဆောက်တဲ့ တုံ့ပြန်မှု |
| --- | --- | --- |
| တစ်ယောက်က အမှား ဝန်ခံ | "ဘာလို့ မစစ်တာလဲ" | "ပြောပြတာ ကျေးဇူး။ ဘယ်လိုကြောင့် လွယ်လွယ် ဖြစ်သွားလဲ ကြည့်ရအောင်" |
| Junior က မေးခွန်းမေး | "ဒါ doc ထဲ ရှိတယ်လေ" | "ကောင်းတဲ့ မေးခွန်း — doc ထဲ ရှာရ ခက်နေတာလား" |
| တစ်ယောက်က plan ကို ကန့်ကွက် | "အချိန် မရှိဘူး" | "ဘာ ဖြစ်နိုင်လို့ စိုးရိမ်တာလဲ — ၅ မိနစ် ကြည့်ရအောင်" |
| Rollback လုပ်လိုက်တာ မလိုတာ ဖြစ်သွား | "အလကား ရပ်လိုက်တာ" | "ဘေးကင်းဘက်ကို ရွေးတာ မှန်တယ်" |

အထူးသဖြင့် နောက်ဆုံး အတန်း — **false alarm ကို ချီးကျူး** တာ။ လေကြောင်း CRM (အခန်း ၆) မှာ co-pilot က captain ကို ကန့်ကွက်ရဲအောင် လေ့ကျင့်ပေးတာ ဒီအတွက်။ Rollback မလိုတာ ဖြစ်သွားလို့ အပြစ်တင်ခံရရင် နောက်တစ်ခါ လိုတဲ့အချိန်မှာ ဘယ်သူမှ မရပ်ရဲတော့ဘူး။

လက်တွေ့ နည်းလမ်းတွေ —

- **ခေါင်းဆောင်က အရင် ဝန်ခံ** — "ငါ ဒီမှာ မှားခဲ့တယ်" ကို ခေါင်းဆောင်က အရင် ပြောရင် ကျန်လူ လိုက်ပြောရဲတယ်။
- **တိုက်ရိုက် မေး** — "ဘယ်သူ့မှာ စိုးရိမ်စရာ ရှိလဲ" ထက် "ဒီ plan ဘယ်နေရာမှာ ပျက်နိုင်လဲ" — အမှားရှာတာကို **တာဝန်** ဖြစ်အောင် လုပ်။
- **Pre-mortem** (အခန်း ၉) — "ပျက်သွားပြီ ဆိုပါစို့" frame က ကန့်ကွက်ရတာကို လူမှုရေးအရ လုံခြုံစေတယ်။
- **Junior အရင် ပြော** — Review/design meeting မှာ senior အရင် ပြောရင် ကျန်လူ ကွဲမပြောရဲ (anchoring)။
- **Blameless postmortem** (အခန်း ၃၇) — "ဘယ်သူ" ထက် "ဘာ" နဲ့ "ဘာကြောင့်"။

### 46.7 ဒါပေမဲ့ — သတိထားရမယ့် အချက်

Psychological safety က culture ပြဿနာ ဖြစ်လို့ စနစ်ကို မှီခိုသင့်တဲ့ နေရာမှာ ယဉ်ကျေးမှုကိုပဲ မှီခိုတာ အန္တရာယ်ရှိတယ်။

- "ပြောရဲရင် ပြောပါ" ဆိုတာ **rule** (အခန်း ၄၂)။ လူက ပြောရဲမှ အလုပ်ဖြစ်တယ်။
- ပိုခိုင်တဲ့ ဒီဇိုင်း — **ပြောစရာ မလိုအောင်** လုပ်။ ဥပမာ migration ကို dry-run output (row count) ပြခိုင်းတဲ့ gate (အခန်း ၂၈) ရှိရင် အပေါ်က junior က "ငါ ထင်တာ" လို့ ပြောစရာ မလိုဘဲ နံပါတ် ကိုယ်တိုင် ပြောမယ်။

ဒါကြောင့် နှစ်ခုလုံး လိုတယ် — **ပြောရဲတဲ့ ယဉ်ကျေးမှု** + **ပြောစရာ မလိုအောင် ဖော်ပြပေးတဲ့ စနစ်**။

### 46.8 AI agent ခေတ်မှာ ပြောရဲမှု

Agent နဲ့ အလုပ်လုပ်တဲ့အခါ ဒီပြဿနာ ပုံစံ နှစ်မျိုး ပေါ်လာတယ် —

**(က) လူက agent ရဲ့ အမှားကို ဖုံး**

- "AI သုံးတာ ငါ့ကို အထင်သေးမှာ" ဆိုပြီး agent ရေးတဲ့ code မှန်း မပြော။
- Agent က production မှာ ပြဿနာ ဖြစ်စေလို့ "ဒါ agent လုပ်တာ" လို့ ပြောရင် "ဘာလို့ စစ်မထားလဲ" ခံရမှာ ကြောက်။
- ရလဒ် — agent failure pattern တွေ အဖွဲ့ထဲ မျှဝေ မခံရဘူး၊ guardrail (အခန်း ၁၉, ၄၂) ပြင်ဖို့ data မရှိဘူး။

ပြင်နည်း — agent ကြောင့် ဖြစ်တဲ့ near-miss ကို **အထူး category** နဲ့ report လုပ်ခိုင်း (အခန်း ၃၈)။ "Agent ဘယ်လို မှားလဲ" ကို စိတ်ဝင်စားစရာ data အဖြစ် ဆက်ဆံ။

**(ခ) Agent ကိုယ်တိုင်က "ပြောမရဲ"**

LLM တွေမှာ sycophancy (အခန်း ၂၀) ရှိတယ် — user ကို သဘောတူဖို့ ယိမ်းတယ်။ ဒါက psychological safety နိမ့်တဲ့ အဖွဲ့ထဲက junior နဲ့ အလားတူ — အမှန် ပြောမယ့်အစား ကြားချင်တာ ပြောတယ်။

| အဖွဲ့ထဲက junior | AI agent |
| --- | --- |
| Senior ပြောတာကို မကန့်ကွက် | User ရဲ့ ယူဆချက်ကို လိုက်ညီ |
| "ငါ မှားနေတာ ဖြစ်မှာ" | "You're right!" ပြီး ပြင်လိုက် |
| ပြဿနာ မြင်ပေမဲ့ မပြော | Test fail ကို "minor" လို့ ချုံ့ |

ပြင်နည်း —

- **ကန့်ကွက်ဖို့ ခွင့်ပြုချက်ကို ရှင်းရှင်း ပေး** — "သဘောမတူရင် ပြော" "ဒီ plan မှာ အမှား ၃ ခု ရှာ" လို့ instruction ထဲ ထည့်။
- **ကိုယ့် အမြင်ကို နောက်မှ ပြော** — "ဒါ မှန်တယ်မလား" ထက် "ဒါကို review လုပ်" — junior အရင် ပြောနည်းနဲ့ တူတယ်။
- **Evidence တောင်း** (အခန်း ၂၀) — "အိုကေတယ်" ထက် test output, diff ကို ပြခိုင်း။
- **Agent ရဲ့ "မသိဘူး" ကို ချီးကျူး** — "မသေချာရင် မသေချာဘူး ပြော" ကို instruction ထဲ ထည့်ပြီး ပြောလာရင် ဆက်ဆံရေး ကောင်းကောင်း ဆက်။

### 46.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| အဓိက ခြိမ်းခြောက်မှု | Hierarchy, performance review, အဖွဲ့ကြား နိုင်ငံရေး | Founder ego, "move fast" ဖိအား | ကိုယ့်ကိုယ်ကို လိမ်ခြင်း၊ agent sycophancy |
| ဆောက်နည်း | Leader training, survey, blameless postmortem policy | Founder က အရင် ဝန်ခံ, retro | Incident log ကို ရိုးရိုးသားသား ရေး, agent ကို ကန့်ကွက်ခိုင်း |
| တိုင်းတာ | Team survey (Edmondson ရဲ့ item ၇ ခု စသဖြင့်) | Retro မှာ ဘယ်နှယောက် ပြောလဲ | Near-miss log မှာ entry ရှိလား |
| စနစ်နဲ့ ဖြည့် | Anonymous report channel | Dry-run output, gate | Gate + agent evidence |

One-man team မှာ "psychological safety" ဆိုတာ ကိုယ့်ကိုယ်ကို ရှက်လို့ ဖုံးတာ မလုပ်ဖို့ပါ။ "ဒီ incident ကို ငါ့ ဘာသာ ငါ ညံ့လို့" ဆိုပြီး မှတ်တမ်း မတင်ရင် — ဒါလည်း near-miss ပျောက်တာပဲ။

## မှတ်ထားရန်

- နှုတ်ဆိတ်မှု = latent condition — layer တိုင်းမှာ အပေါက် ဖောက်တယ်။
- Psychological safety (Edmondson) = အဖွဲ့ အတွက် interpersonal risk ယူရတာ လုံခြုံတယ်လို့ မျှဝေယုံကြည်မှု။
- Safety ≠ standard နိမ့်။ Standard မြင့် + safety မြင့် = learning zone။
- ဆေးရုံ paradox — ကောင်းတဲ့ အဖွဲ့က အမှား ပို report လုပ်နိုင်။ Report count ကို နည်းလေ ကောင်းလေ target မလုပ်နဲ့။
- ခေါင်းဆောင်ရဲ့ **အမှား ပေါ်လာချိန်** တုံ့ပြန်မှုက culture ကို ဆောက်တယ်။ False alarm ကို ချီးကျူး။
- ယဉ်ကျေးမှု + ပြောစရာ မလိုအောင် ဖော်ပြတဲ့ စနစ် — နှစ်ခုလုံး။
- Agent sycophancy = ပြောမရဲတဲ့ junior — ကန့်ကွက်ခွင့်ကို ရှင်းရှင်း ပေး, evidence တောင်း။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး meeting / review မှာ ဘယ်သူ မပြောခဲ့လဲ မှတ်ကြည့်ပါ။ နောက်တစ်ခါ သူ့ကို အရင် မေးပါ။
2. ကိုယ်ကိုယ်တိုင် မကြာသေးခင် လုပ်ခဲ့တဲ့ အမှား တစ်ခုကို အဖွဲ့ (ဒါမှမဟုတ် ကိုယ့် incident log) ထဲ ရေးပါ — ဘယ်လို ပြင်ခဲ့လဲ အပါ။
3. Agent ကို plan တစ်ခု ပေးပြီး တစ်ခါ "ဒါ အိုကေလား" လို့ မေး၊ နောက်တစ်ခါ "ဒီ plan ပျက်နိုင်တဲ့ အချက် ၃ ခု ရှာ" လို့ မေးပါ။ အဖြေ ဘယ်လောက် ကွာလဲ နှိုင်းယှဉ်ပါ။

## Sources

- Edmondson, A. (1999). [Psychological Safety and Learning Behavior in Work Teams](https://web.mit.edu/curhan/www/docs/Articles/15341_Readings/Group_Performance/Edmondson%20Psychological%20safety.pdf). *Administrative Science Quarterly*, 44(2), 350–383. DOI: 10.2307/2666999.
- Edmondson, A. (1996). Learning from mistakes is easier said than done: group and organizational influences on the detection and correction of human error. *Journal of Applied Behavioral Science*, 32(1). [AHRQ PSNet summary](https://psnet.ahrq.gov/issue/learning-mistakes-easier-said-done-group-and-organizational-influences-detection-and).
- NeuroLeadership Institute (2024). [Psychological Safety and Accountability: Three Insights From NLI's Conversation With Amy Edmondson](https://neuroleadership.com/your-brain-at-work/psychological-safety-and-accountability-insights-from-amy-edmondson/) — apathy / comfort / anxiety / learning zones.
- Google re:Work. [Guide: Understand team effectiveness](https://rework.withgoogle.com/intl/en/guides/understand-team-effectiveness).
