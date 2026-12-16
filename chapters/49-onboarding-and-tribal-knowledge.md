# အခန်း ၄၉ — Onboarding နဲ့ tribal knowledge

![Chapter 49 illustration](../assets/chapter-49-onboarding.png)

> Engineer အသစ် ရဲ့ ပထမ အပတ်။
>
> README အတိုင်း setup လုပ်တယ်။ Test တွေ fail တယ်။ Slack မှာ မေးတော့ —
>
> "အော် အဲဒါ `.env.local` ကို ဇော်ဇော် ဆီက တောင်းရတယ်။"
> "Port 5432 မဟုတ်ဘူး၊ 5433 သုံး — README က ဟောင်းနေတာ။"
> "Billing service ကို local မှာ မ run နဲ့၊ staging ကို point လုပ်။ ဒါပေမဲ့ သောကြာနေ့ မလုပ်နဲ့။"
> "ဘာလို့လဲ ဆိုတော့… ဇော်ဇော် သိတယ်။"
>
> ဇော်ဇော် က လွန်ခဲ့တဲ့ လက ထွက်သွားပြီ။

## ဒီအခန်းပြီးရင်

- Tribal knowledge ဆိုတာ ဘာလဲ၊ ဘာလို့ safety risk ဖြစ်လဲ နားလည်မယ်။
- Bus factor ကို တိုင်းတာတတ်မယ်။
- Onboarding ကို safety layer တစ်ခု အဖြစ် ဒီဇိုင်းဆွဲတတ်မယ်။
- AI agent ကို "အမြဲ လူသစ်" အဖြစ် အသုံးချပြီး tribal knowledge ကို ရှာဖွေတတ်မယ်။

### 49.1 Tribal knowledge ဆိုတာ

**Tribal knowledge** — အဖွဲ့ထဲက လူတွေ သိပေမဲ့ **ရေးမထားတဲ့** အသိ။ Google ရဲ့ *Software Engineering at Google* စာအုပ်က tribal knowledge နဲ့ written knowledge က **တစ်ခုကို တစ်ခု ဖြည့်** တယ်လို့ ဆိုတယ် — ရေးထားတာက ပိုကျယ်ကျယ် ပြန့်နိုင်ပေမဲ့ ထိန်းရတယ်၊ လူက အခြေအနေနဲ့ ကိုက်အောင် ဖြေပေးနိုင်တယ်။

ဒါကြောင့် ပြဿနာက tribal knowledge **ရှိတာ** မဟုတ်ဘူး။ ပြဿနာက —

- **အရေးကြီးတဲ့** အသိ (safety, data, prod) က **တစ်ယောက်တည်း** ခေါင်းထဲမှာပဲ ရှိနေတာ
- **"ဘာလို့"** က ပျောက်ပြီး **"ဘာ"** ပဲ ကျန်တာ — "သောကြာနေ့ မလုပ်နဲ့" — ဘာလို့လဲ မသိ (Chesterton's fence — အခန်း ၄၄)

အပေါ်က scene ထဲက ပုံစံ —

| Tribal knowledge | အန္တရာယ် |
| --- | --- |
| `.env.local` ကို လူတစ်ယောက်ဆီက တောင်း | Secret ကို Slack/DM နဲ့ ပို့ (အခန်း ၃၂) |
| Port မှား README | Doc ဟောင်း (အခန်း ၄၅) |
| "Staging ကို point" | Local က shared environment ကို ထိ — blast radius |
| "သောကြာနေ့ မလုပ်နဲ့" | အကြောင်းရင်း မသိတဲ့ rule — ဖြုတ်ရင် ဘာဖြစ်မလဲ မသိ |

### 49.2 Bus factor (truck factor)

**Bus factor** — "ဘယ်နှယောက် ကား တိုက်ခံရရင် (ဒါမှမဟုတ် ထွက်သွားရင်) project ရပ်သွားမလဲ"။ Google ရဲ့ စာအုပ်က **single point of failure** ကို "critical information is available from only a single person" ဖြစ်တဲ့ bottleneck လို့ ဖော်ပြတယ်။

Avelino တို့ (2016) က GitHub ပေါ်က လူကြိုက်များတဲ့ project ၁၃၃ ခုကို လေ့လာပြီး **65%** မှာ truck factor ≤ 2 ဖြစ်တာ တွေ့ခဲ့တယ်။ ဆိုလိုတာ — လူကြိုက်များတဲ့ open source project တောင် အများစုက လူ တစ်ယောက်နှစ်ယောက် အပေါ် မှီခိုနေတယ်။

ကိုယ့် အဖွဲ့ရဲ့ bus factor ကို ကြမ်းကြမ်း တိုင်းနည်း —

1. System/area တစ်ခုစီ အတွက် "ဒါကို ည ၃ နာရီ ပြင်နိုင်တဲ့ လူ" ကို စာရင်းလုပ်။
2. လူ တစ်ယောက်တည်း ပဲ ရှိတဲ့ area တွေ — **အနီ**။
3. Git log ကနေ ဖိုင်/folder တစ်ခုစီရဲ့ ဆယ်ပုံ ရှစ်ပုံ ကို တစ်ယောက်တည်း ရေးထားတာ ရှာ (approximation သာ)။

Hero culture (အခန်း ၄၈) နဲ့ bus factor က ညီအစ်ကို — hero ရှိတဲ့ နေရာမှာ bus factor = 1 ဖြစ်လေ့ရှိတယ်။

### 49.3 Onboarding က safety layer

Onboarding ကို HR checklist လို့ ထင်တတ်ပေမဲ့ safety ဘက်က ကြည့်ရင် —

- **လူသစ် = အမှားလုပ်ဖို့ အလားအလာ အမြင့်ဆုံး** — context မရှိ၊ "ဘာ မလုပ်ရ" မသိ
- **လူသစ် = tribal knowledge ကို ရှာဖွေနိုင်တဲ့ အကောင်းဆုံး detector** — ဟောင်းနေတဲ့ doc, မရှင်းတဲ့ step ကို ပထမဆုံး မြင်တဲ့ လူ

ဒါကြောင့် onboarding မှာ နှစ်ဘက် ရည်ရွယ်ချက် ရှိတယ် —

| ဘက် | ရည်ရွယ်ချက် | နည်းလမ်း |
| --- | --- | --- |
| လူသစ်ကို ကာကွယ် | ပထမ ရက်တွေမှာ ကြီးတဲ့ အမှား မလုပ်မိအောင် | Prod access နောက်မှ ပေး; sandbox; "ဒါ မလုပ်ရ" စာရင်း; buddy |
| အဖွဲ့ကို ပြင် | Tribal knowledge ကို ဖော်ထုတ် | လူသစ်က တွေ့သမျှ doc bug ကို ပြင်ခိုင်း |

**"လူသစ်က onboarding doc ကို ပြင်ရမယ်"** ဆိုတဲ့ စည်းကမ်း — ဖတ်ရင်း မရှင်းတာ၊ မှားတာ တွေ့ရင် PR ဖွင့်။ နောက်လူသစ် ပိုလွယ်တယ်။ Docs-as-code (အခန်း ၄၅) ရဲ့ လက်တွေ့ အသုံးချ။

### 49.4 Mentor နဲ့ မေးရဲမှု

Google ရဲ့ စာအုပ်အရ Google မှာ လူသစ် ("Noogler") တိုင်းကို **manager, teammate, tech lead မဟုတ်တဲ့** mentor တစ်ယောက် ချိတ်ပေးတယ်။ ဘာလို့လဲ —

- Manager ကို "ငတုံး မေးခွန်း" မေးရဲဖို့ ခက်တယ် (psychological safety — အခန်း ၄၆)
- Mentor က performance review မလုပ်လို့ မေးရဲတယ်

ဒီ စာအုပ်က **"I don't know what that is; could you explain it?"** လို ပြောတာကို အားပေးပြီး အခြေခံ မေးခွန်းကို "အံ့ဩသလို ဟန်ဆောင်" တာ၊ အထင်သေးတာကို ရှောင်ဖို့ သတိပေးတယ်။

အပေါ်က scene မှာ လူသစ်က Slack မှာ မေးရဲလို့ ကံကောင်းတယ်။ မမေးရဲတဲ့ လူသစ်က README အတိုင်း port 5432 ကို သုံးပြီး… ဘာ database ကို ထိမလဲ မသိဘူး။

### 49.5 Tribal knowledge ကို ရေးချနည်း

လူ ထွက်ခါနီးမှ "အကုန် ရေးခဲ့" လို့ ခိုင်းရင် နောက်ကျပြီ။ ပုံမှန် ဖြစ်အောင် —

| နည်း | ဘယ်အချိန် | ဥပမာ |
| --- | --- | --- |
| **မေးခွန်း → doc** | Slack မှာ မေးခွန်း တစ်ခု ထပ်မေးရင် | ဖြေပြီး doc link ချ; doc မရှိရင် ရေး |
| **Incident → runbook** | Incident ပြီးတိုင်း | "ဘယ်သူ သိလို့ ပြင်နိုင်ခဲ့လဲ" — အဲဒီ အသိကို runbook ထဲ (အခန်း ၃၆, ၃၉) |
| **Rule → အကြောင်းရင်း** | Rule အသစ် ထည့်တိုင်း | "ဘာလို့" နဲ့ "ဘယ်တော့ ဖြုတ်လို့ရ" ပါ (အခန်း ၄၄) |
| **Rotation** | On-call, review | Bus factor = 1 area ကို ဒုတိယလူ rotation ထဲ ထည့် |
| **Pair / mob** | အခက်ဆုံး area | Expert နဲ့ pair — သိတာ ကူးစက် (အခန်း ၂၁) |
| **Code ထဲ ထည့်** | အကောင်းဆုံး | "Port 5433" ကို doc ထက် config ထဲ; "သောကြာ မလုပ်" ကို script check |

နောက်ဆုံး အတန်း အရေးကြီးတယ် — tribal knowledge ရဲ့ အကောင်းဆုံး နေရာက **doc ထက် code/automation** ပါ (အခန်း ၄၂)။ "Billing ကို local မှာ မ run နဲ့" ဆိုတာကို doc ထဲ ရေးတာထက် local မှာ run ရင် error ပေးပြီး ဘာလို့လဲ ရှင်းပြတဲ့ script က ပိုခိုင်တယ်။

### 49.6 Agent = အမြဲ ပထမနေ့ ရောက်တဲ့ လူသစ်

AI coding agent က session တိုင်း **memory မရှိဘဲ** စတယ် (ဒါမှမဟုတ် အကန့်အသတ်နဲ့ပဲ ရှိတယ်)။ ဆိုလိုတာ — agent က **အမြဲ ပထမနေ့ ရောက်တဲ့ လူသစ်**။

ဒါက ပြဿနာရော အခွင့်အလမ်းရော —

**ပြဿနာ** — Agent က Slack မှာ ဇော်ဇော်ကို မမေးနိုင်ဘူး။ Tribal knowledge မရှိဘူး။ README အတိုင်း port 5432 သုံးမယ်။ "သောကြာနေ့ မလုပ်နဲ့" ကို မသိဘူး။

**အခွင့်အလမ်း** — Agent က tribal knowledge ကို ရှာဖွေဖို့ **အကောင်းဆုံး tester** (အခန်း ၄၅) —

1. Agent ကို README + AGENTS.md ပဲ ပေးပြီး "clone ကနေ test pass ထိ" ခိုင်း။
2. ဘယ်မှာ ပိတ်မိလဲ မှတ်။ ပိတ်မိတဲ့ နေရာတိုင်း = ရေးမထားတဲ့ tribal knowledge။
3. အဲဒါကို doc/config/script ထဲ ထည့်။
4. ထပ် run — ရှင်းသွားလား။

ဒါကို CI ထဲ ပုံမှန် run ရင် "onboarding test" တစ်ခု ရလာတယ် — doc ဟောင်းသွားရင် ချက်ချင်း သိမယ်။

သတိ — agent က ပိတ်မိရင် **ကိုယ့်ဘာသာ ဖြေရှင်းချင်တယ်** (အခန်း ၁၉)။ Port မှားရင် ပြောင်းစမ်း၊ env မရှိရင် fake value ထည့်။ ဒါကြောင့် "ပိတ်မိရင် ရပ်ပြီး ဘာ မရှိလဲ report လုပ်" လို့ ရှင်းရှင်း ညွှန်ကြား။

**AGENTS.md က agent ရဲ့ onboarding doc** — လူသစ် onboarding doc နဲ့ အတူတူ ထိန်း (SSOT — အခန်း ၄၅)။ Agent အတွက်ပဲ ရေးပြီး လူအတွက် မရေးရင် လူသစ်က agent ထက် context နည်းသွားနိုင်တယ်။

### 49.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Tribal knowledge ပုံစံ | Team ကြား seam; reorg မှာ ပျောက် | Founder / early engineer ခေါင်းထဲ | ကိုယ့် ခေါင်းထဲ — ၆ လကြာ ကိုယ်တိုင် မေ့ |
| Bus factor | Area အလိုက် တိုင်း | Area တော်တော်များများ = 1 | အမြဲ 1 |
| Onboarding | Mentor (non-manager), formal program | Buddy + "လူသစ် doc ပြင်" | Future self + agent ကို onboarding test |
| အဓိက နည်း | Runbook, readability/review, rotation | Pair, incident → runbook | Code/script ထဲ ထည့်, AGENTS.md, agent run test |

One-man team မှာ "လူသစ်" က **၆ လကြာ ကိုယ်ကိုယ်တိုင်** ပါ။ "ဒါ ဘာလို့ ဒီလို ရေးခဲ့တာလဲ" ဆိုတဲ့ မေးခွန်းကို ကိုယ့်ကိုယ်ကို မေးရမှာ — အဖြေ ရေးထားခဲ့ရင် future self ကျေးဇူးတင်မယ်။ Agent က session တိုင်း လူသစ်ဖြစ်လို့ AGENTS.md ကို ထိန်းတာက future self အတွက်ပါ အကျိုးရှိတယ်။

## မှတ်ထားရန်

- Tribal knowledge ရှိတာ ပြဿနာ မဟုတ် — အရေးကြီးတဲ့ အသိ တစ်ယောက်တည်းဆီ ရှိတာ၊ "ဘာလို့" ပျောက်တာ ပြဿနာ။
- Bus factor — လူကြိုက်များတဲ့ GitHub project ၆၅% မှာ ≤ 2။ ကိုယ့် area တွေကို တိုင်း။
- Onboarding = safety layer + tribal knowledge detector။ လူသစ်ကို doc ပြင်ခိုင်း။
- Non-manager mentor — မေးရဲမှု။
- ရေးချ — မေးခွန်း→doc, incident→runbook, rule→အကြောင်းရင်း, rotation, pair။ အကောင်းဆုံးက code ထဲ။
- Agent = အမြဲ ပထမနေ့ လူသစ် → onboarding test အဖြစ် သုံး; ပိတ်မိရင် ရပ်ပြီး report ခိုင်း။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် အဖွဲ့ရဲ့ system ၅ ခုအတွက် "ည ၃ နာရီ ပြင်နိုင်တဲ့ လူ" စာရင်း လုပ်ပါ။ တစ်ယောက်တည်း ရှိတာ ဘယ်နှခုလဲ။
2. Slack/chat မှာ ပြီးခဲ့တဲ့ တစ်လ အတွင်း နှစ်ကြိမ်ထက် ပိုမေးခဲ့တဲ့ မေးခွန်း တစ်ခု ရှာပြီး doc (ဒါမှမဟုတ် script) ထဲ ထည့်ပါ။
3. Fresh environment မှာ agent ကို README ပဲ ပေးပြီး setup ခိုင်းပါ။ "ပိတ်မိရင် ရပ်ပြီး report လုပ်" လို့ ပြောပါ။ ပိတ်မိတဲ့ နေရာ စာရင်းက ကိုယ့် tribal knowledge စာရင်းပါ။

## Sources

- Chen, N. & Barolak, M. (2020). [Knowledge Sharing](https://abseil.io/resources/swe-book/html/ch03.html). In Winters, T., Manshreck, T. & Wright, H. (eds.), *Software Engineering at Google*, Chapter 3. O'Reilly.
- Avelino, G., Passos, L., Hora, A. & Valente, M. T. (2016). [A Novel Approach for Estimating Truck Factors](https://arxiv.org/abs/1604.06766). *ICPC 2016*. DOI: 10.1109/ICPC.2016.7503718.
