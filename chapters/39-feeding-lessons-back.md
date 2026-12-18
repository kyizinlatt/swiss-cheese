# အခန်း ၃၉ — သင်ခန်းစာကို စနစ်ထဲ ပြန်ထည့်ခြင်း: rule အသစ် vs automation vs design ပြောင်းခြင်း

![Chapter 39 illustration](../assets/chapter-39-systemic-learning.png)

> Postmortem ပြီးတော့ action item ငါးခု ထွက်လာတယ်။
>
> ၁။ Wiki မှာ "production database ကို ထိမယ်ဆိုရင် သတိထားပါ" ထည့်ရန်
> ၂။ Team meeting မှာ ဒီ incident ကို ပြန်ပြောပြရန်
> ၃။ Onboarding doc မှာ စာပိုဒ် တစ်ပိုဒ် ထည့်ရန်
> ၄။ AGENTS.md မှာ "production ကို မထိရ" စာကြောင်း ထည့်ရန်
> ၅။ Deploy checklist မှာ အချက် တစ်ချက် ထည့်ရန်
>
> ငါးခုလုံး ပြီးသွားတယ်။ ငါးခုလုံးက စာတွေချည်းပါ။ ဘယ်ဟာကမှ စက်နဲ့ မတားဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Incident ဒါမှမဟုတ် agent အမှား တစ်ခုပြီးတိုင်း wiki, README ဒါမှမဟုတ် AGENTS.md ထဲ စာကြောင်း ထပ်ထည့်ခဲ့ပေမဲ့ အမှားမျိုး ထပ်ဖြစ်ခဲ့တဲ့ အတွေ့အကြုံ။

## ဒီအခန်းပြီးရင်

- သင်ခန်းစာကို ပြန်ထည့်နည်း အမျိုးအစားတွေကို ထိရောက်မှု အစီအစဉ်နဲ့ ခွဲသိမယ်။
- "ပိုသတိထား" ဆိုတာ ဘာကြောင့် action item မဟုတ်လဲ နားလည်မယ်။
- Action item တစ်ခုကို အဆင့်မြှင့်တတ်မယ်။
- Code agent အတွက် သင်ခန်းစာ ပြန်ထည့်နည်းကို ရွေးတတ်မယ်။

### 39.1 ထိရောက်မှု အစီအစဉ်: hierarchy of controls

လက်ဖက်ရည်ဆိုင်မှာ ရေပိုက်ယိုပြီး ကြမ်းပြင် ချော်လို့ လူတွေ လဲတတ်တယ် ဆိုပါစို့။ "ချော်တတ်သည်" ဆိုင်းဘုတ် တပ်လို့ ရတယ်။ အဲဒီနေရာကို လူမလျှောက်အောင် ယာယီ ကာထားလို့လည်း ရတယ်။ ရေပိုက်ကို ပြင်လိုက်ရင်တော့ ရေယိုလို့ ချော်လဲမယ့် ပြဿနာကို အရင်းကနေ ဖြေရှင်းပြီးသား ဖြစ်သွားတယ်။ နည်း သုံးမျိုးလုံး အကူအညီ ဖြစ်ပေမဲ့ ထိရောက်မှု မတူဘူး။

လုပ်ငန်းခွင် ဘေးကင်းရေးမှာ ဒါကို hierarchy of controls (ထိန်းချုပ်မှု အဆင့်ဆင့်) လို့ ခေါ်တယ်။ အမေရိကန် NIOSH ရဲ့ ပုံစံမှာ ယေဘုယျအားဖြင့် ပိုထိရောက်တဲ့ နည်းကနေ အစဉ်လိုက် ဦးစားပေးထားတဲ့ ငါးဆင့် ရှိတယ်။ အောက်ပိုင်း အဆင့်တွေလည်း ထိရောက်နိုင်ပါတယ်၊ ဒါပေမဲ့ လူရဲ့ လုပ်ရပ်ပေါ် ပိုမှီခိုတယ်။

1. Elimination: အန္တရာယ်ကို အရင်းကနေ ဖယ်ရှား
2. Substitution: ပိုဘေးကင်းတဲ့ အရာနဲ့ အစားထိုး
3. Engineering controls: အကာအရံ၊ လေဝင်လေထွက် လို စက်နဲ့ ပတ်ဝန်းကျင်ကို ပြောင်းပြီး အန္တရာယ်နဲ့ ထိတွေ့မှုကို ကာကွယ်
4. Administrative controls: training, အလှည့်ကျ, အနားယူချိန် လို အလုပ်လုပ်ပုံ စည်းမျဉ်း
5. PPE (personal protective equipment): လက်အိတ်၊ မျက်မှန် လို ကိုယ်ပေါ် ဝတ်ဆင်တဲ့ ကာကွယ်ပစ္စည်း

ဆေးဝါး အမှား ကာကွယ်ရေးမှာတော့ ISMP (Institute for Safe Medication Practices) ရဲ့ hierarchy of effectiveness က strategy တွေကို leverage (ဘယ်လောက် အားကောင်းကောင်း သက်ရောက်လဲ) အလိုက် အုပ်စုခွဲတယ်။ ဥပမာ forcing function ဆိုတာ ဆေးထိုးပြွန်ရဲ့ connector ကို မှားတဲ့ port နဲ့ ရုပ်ပိုင်းအရ တပ်လို့ မရအောင် ဒီဇိုင်းဆွဲထားတာမျိုးပါ။ လူ သတိမထားမိလည်း မှားတပ်လို့ မရဘူး။

| Leverage | Strategy |
| --- | --- |
| မြင့် (system) | Forcing function၊ barrier နဲ့ fail-safe၊ automation နဲ့ computerization |
| အလယ် (system reliability / system + လူ) | Standardization, protocol၊ redundancy၊ warning, alert, reminder, checklist |
| နိမ့် (လူ) | Rule နဲ့ policy၊ education၊ အချက်အလက် ရနိုင်မှု၊ "ပိုသတိထား" ဆိုတဲ့ အကြံ |

ISMP အရ education က system ကို အဓိကထားတဲ့ strategy တွေထက် ထိရောက်မှု နည်းတယ်။ Education တစ်ခုတည်းနဲ့ လိုချင်တဲ့ ဘေးကင်းမှု အဆင့်ကို မရနိုင်ဘူးတဲ့။ Rule နဲ့ policy က အရေးကြီးပေမဲ့ စည်းကမ်း တစ်ခုတည်းကို အားကိုးထားရင် လူက မေ့တာ၊ မလိုက်နာမိတာ ရှိနိုင်တယ်၊ ပိုအားကောင်းတဲ့ strategy တွေနဲ့ ပေါင်းသုံးမှ ပိုအသုံးဝင်တယ်။ ပြီးတော့ strategy တစ်ခုတည်းနဲ့ လုံလောက်တာ ရှားတယ်၊ layer တွေ ပေါင်းရမယ်လို့ ဆိုတယ်။

အခန်းအစက action item ငါးခုထဲမှာ စာရေးတာနဲ့ အသိပညာပေးတာ လေးခုက ISMP ဇယားရဲ့ အောက်ဆုံး အဆင့်မှာ ရှိတယ်။ Checklist ကတော့ အလယ်အဆင့်ပါ။ ဘယ်ဟာမှ မြင့်တဲ့ အဆင့်မှာ မရှိဘူး။

### 39.2 Software ဗားရှင်း

ဒီ hierarchy ကို software နဲ့ agent ဘက် ဘာသာပြန်ရင် ဒီလိုပါ။ ဒီဇယားက NIOSH ဒါမှမဟုတ် ISMP က ပေးထားတာ မဟုတ်ဘဲ ဒီစာအုပ်က software အတွက် ညှိထားတဲ့ ပုံစံပါ။ Mechanism တစ်ခုက အဆင့် တစ်ခုထက် ပိုပြီး ကျနိုင်တယ် (pipeline က substitution လည်း ဟုတ်၊ automation လည်း ဟုတ်)။ အရေးကြီးတာက အဆင့်နာမည် မဟုတ်ဘဲ ဒီ mechanism က သတ်မှတ်ထားတဲ့ အန္တရာယ်ကို ဖယ်ရှားလား၊ တားလား၊ ဖမ်းလား၊ ဖြစ်ပြီးမှ ဆိုးကျိုး လျှော့ရုံလား ဆိုတာပါ။ ဥပမာ auto-rollback က အမှား ဖြစ်ပြီးမှ ဆိုးကျိုး လျှော့တာပါ။

| အဆင့် | Software ဥပမာ | Agent ဥပမာ | အခန်း |
| --- | --- | --- | --- |
| Elimination | Production DB ကို laptop ကနေ ချိတ်လို့ မရ၊ hard delete API မရှိ | Agent ရဲ့ environment ကနေ production ကို တိုက်ရိုက်ရော သွယ်ဝိုက်ပြီးပါ ရေးလို့ရတဲ့ လမ်း မရှိ (credential တစ်ခု ဖယ်ရုံ မဟုတ်) | ၃၅ |
| Substitution | Hard delete အစား soft delete (မှားဖျက်မိရင် ပြန်ယူလို့ရ)၊ manual deploy အစား pipeline | Agent ကို shell အစား scope ကျဉ်းတဲ့ tool ပေး (ဥပမာ DB ထဲမှာ ဘာမဆို လုပ်လို့ရတဲ့ tool အစား စမ်းသပ် data ကို ဖတ်ရုံပဲ ရတဲ့ tool) | ၃၅, ၂၉, ၁၈ (18.5–18.6) |
| Engineering (forcing function, barrier) | Branch protection, required check, type system, migration linter | Sandbox၊ deny rule၊ hook က `rm -rf` ကို တား (hook က ဖြည့်စွက် စစ်ချက်ပါ၊ `find -delete` လို ကျော်နည်း ရှိတယ်) | ၁၆, ၁၇, ၁၈, ၂၅, ၂၈ |
| Automation | Auto-rollback, cert auto-renew, dependency auto-PR | Stop hook က regression test run ခိုင်း၊ အရင် bug ကို ပြန်ဖြစ်စေတဲ့ code ဆိုရင် test fail ပြီး CI က merge ခွင့် မပေး | ၂၇, ၂၉, ၃၁, ၃၂, ၁၈ (18.4) |
| Standardization | PR template, runbook, config schema | Handoff ပုံစံ | ၂၀, ၂၂, ၃၆ |
| Warning / checklist | Lint warning, deploy checklist, confirm dialog | Permission prompt | ၂၃ |
| Rule / policy | Wiki "production ကို သတိ" | AGENTS.md "production မထိရ" | ၁၈, ၄၁ |
| Education | Team meeting, onboarding | — | ၄၉ |
| "ပိုသတိထား" | — | — | ၃၇ |

သတိထားစရာက agent instruction file (AGENTS.md, CLAUDE.md) ထဲ စာကြောင်း ထည့်တာဟာ rule/policy အဆင့်ပဲ ဖြစ်တယ် ဆိုတာပါ။ Agent က instruction ကို လိုက်မနာတာ ဖြစ်နိုင်တယ် (အခန်း ၁၉)။ အခန်း ၃၅ က Replit ဖြစ်ရပ်မှာ Jason Lemkin ပြောတာအရ code freeze လုပ်ထားပါလျက် agent က production data ကို ဖျက်ခဲ့တယ်၊ Replit CEO ကလည်း ဖြစ်ရပ်ကို အတည်ပြုခဲ့တယ်။ ဘာကြောင့် လိုက်မနာလဲ ဆိုတာကတော့ မသေချာဘူး။ ဒါကြောင့် agent အတွက်လည်း hook, sandbox, credential ဖယ်တာ လို engineering နဲ့ elimination အဆင့်က ပိုခိုင်တယ်။

### 39.3 Action item ကို အဆင့်မြှင့်

Postmortem action item တစ်ခု ရေးပြီးတိုင်း "ဒါကို တစ်ဆင့် အပေါ် ရွှေ့လို့ ရလား" လို့ မေးပါ။

အခန်းအစက action item တွေကို မြှင့်ကြည့်ရအောင်။

| မူလ (rule/education) | မြှင့်ပြီး |
| --- | --- |
| Wiki "production DB ကို သတိ" | Engineering: Production DB credential ကို default မပေး၊ လိုတဲ့ အလုပ်အတွက်ပဲ ယာယီ access + audit |
| Team meeting မှာ ပြန်ပြော | Education ကို ထားလို့ရပေမဲ့ အပိုအဖြစ်ပဲ |
| Onboarding doc | Standardization: "production access" runbook နဲ့ tool |
| AGENTS.md "production မထိရ" | Elimination: Agent environment မှာ production URL/credential မထား၊ sandbox နဲ့ network ကနေလည်း မရောက်နိုင်။ ဖြည့်စွက်: production hostname ပါတဲ့ command ကို hook က တား (alias, IP, SDK call နဲ့ ကျော်နိုင်လို့ အဓိက အကာ မဟုတ်၊ အခန်း ၁၈ ရဲ့ 18.4–18.5) |
| Deploy checklist | Automation: စက်က စစ်လို့ရတဲ့ အချက်ကို CI check အဖြစ် ပြောင်း (ဥပမာ release config ထဲမှာ development DB URL ပါရင် pipeline က ငြင်း)။ လူ့ ဆုံးဖြတ်ချက် လိုတဲ့ အချက်တွေကတော့ checklist မှာ ဆက်ထား |

မြှင့်ပြီးတဲ့ action တစ်ခုချင်းမှာ ဘာ ပျက်ခဲ့လဲ၊ ဘာ ပြောင်းမလဲ၊ ပြောင်းတာ အလုပ်ဖြစ်ကြောင်း ဘယ်လို စစ်မလဲ ဆိုတာ ရေးထားပါ။ ဥပမာ development environment ကနေ production ကို ရေးဖို့ ကြိုးစားကြည့်တဲ့အခါ တကယ် ငြင်းခံရရမယ်။ Runbook ဆိုတာလည်း tool နဲ့ မချိတ်ရင် စာရွက်ပေါ်က လမ်းညွှန်ပဲ ဖြစ်နေနိုင်တယ်။

ကုန်ကျစရိတ် များလွန်းလို့၊ အချိန်မရလို့၊ နည်းပညာအရ မဖြစ်နိုင်လို့ မြှင့်လို့ မရတာလည်း ရှိမယ်။ အဲ့ဒီအခါ နိမ့်တဲ့ အဆင့်ကို ယာယီ သုံးပါ။ Rule ကို ယာယီ ထည့်ပြီး engineering fix အတွက် ticket ဖွင့်ပါ။ Rule ဘေးမှာ "ယာယီ၊ #ticket ရဲ့ guardrail အလုပ်ဖြစ်ကြောင်း စစ်ပြီးရင် ဖြုတ်ရန်" လို့ မှတ်ထားပါ (အခန်း ၄၄ ရဲ့ rule debt)။ Ticket ပိတ်တာ တစ်ခုတည်းက သက်သေ မဟုတ်ဘူး။ Guardrail အသစ်ကို မူလ အန္တရာယ်၊ မျှော်လင့်ထားတဲ့ ခြွင်းချက်နဲ့ ကျော်နိုင်တဲ့ လမ်းတွေနဲ့ စစ်ပြီးမှ rule ကို ဖြုတ် ဒါမှမဟုတ် တိုအောင် ပြင်ပါ (အခန်း ၄၂ ရဲ့ 42.6၊ အခန်း ၄၄ ရဲ့ 44.4)။ ဘာကြောင့် ဒီနယ်နိမိတ် ရှိလဲ ဆိုတဲ့ context ကိုတော့ လိုသလောက် ချန်ထားပါ။ ISMP ပြောသလို strategy တစ်ခုတည်း မလုံလောက်လို့ checklist (အလယ်) နဲ့ education (နိမ့်) ကို ပေါင်းသုံးပါ။

### 39.4 Design ပြောင်းခြင်း: အကောင်းဆုံး၊ ဒါပေမဲ့ အခက်ဆုံး

Elimination (design ပြောင်းတာ) က ယေဘုယျအားဖြင့် ထိရောက်ဆုံးပါ။ ဒါပေမဲ့ လက်တွေ့မှာ လုပ်ရ ခက်နိုင်တယ်။ "Database access model ကို ပြန်ဒီဇိုင်းဆွဲ" ဆိုတာ sprint တစ်ခုစာနဲ့ မပြီးနိုင်တဲ့ အလုပ် ဖြစ်နိုင်တယ်။ Incident ကြုံခဲ့တဲ့ team က design ကို မပိုင်တာလည်း ရှိနိုင်တယ်။ "ဒီတစ်ခါပဲ ဖြစ်တာပါ၊ incident တစ်ခုအတွက် design ကြီး ပြောင်းဖို့ တန်လို့လား" ဆိုတဲ့ မေးခွန်းလည်း ပေါ်လာတယ်။

ဒါကြောင့် near miss (အခန်း ၃၈) နဲ့ incident တွေကို စုကြည့်ပါ။ ပုံစံတူ incident တွေ စုလာရင် "ဒီတစ်ခါပဲ" မဟုတ်တော့ဘူး၊ design ပြောင်းဖို့ အကြောင်းပြချက် ခိုင်လာတယ်။ ဒါပေမဲ့ ထပ်ဖြစ်တာကို စောင့်စရာ မလိုတဲ့ အခါလည်း ရှိတယ်။ ဆိုးကျိုး ပြင်းထန်နိုင်တဲ့ incident ဒါမှမဟုတ် near miss တစ်ခုတည်းကလည်း design ပြောင်းဖို့ လုံလောက်နိုင်တယ်။ ဖြစ်နိုင်ခဲ့တဲ့ ဆိုးကျိုး၊ ထပ်ဖြစ်နိုင်ခြေနဲ့ အရေအတွက်ကို အတူ ကြည့်ပါ (အခန်း ၃၈)။ Google SRE Workbook ရဲ့ ဥပမာ error budget policy (အခန်း ၃၄) လိုမျိုး policy က reliability အလုပ်ကို ဦးစားပေးဖို့ အကြောင်းပြချက် ပေးနိုင်တယ်၊ ဒါပေမဲ့ budget ကုန်တိုင်း design ပြောင်းဖို့ အချိန် အလိုအလျောက် ရတာ မဟုတ်ဘူး။ SRE စာအုပ်ရဲ့ postmortem အခန်းမှာလည်း ခဏခဏ page တက်နေတဲ့ ပြဿနာကို backend system တစ်ခုလုံး ပြန်ရေးတာက တားနိုင်မလား စဉ်းစားတဲ့ ဥပမာ ပါတယ်။ Design အဆင့်ရဲ့ ဥပမာပါ။

### 39.5 Action item တကယ် ပြီးဖို့

ထိရောက်တဲ့ action item ရေးထားပြီး မလုပ်ဖြစ်ရင် ဘာမှ မပြောင်းဘူး။ Action item တွေ ပျောက်သွားတတ်တာက owner က "team" လို့ပဲ ရေးထားလို့၊ ရက် မရှိလို့၊ ticket မဖွင့်ဘဲ postmortem doc ထဲမှာပဲ ရှိနေလို့၊ feature အလုပ်နဲ့ ယှဉ်ပြိုင်ရပြီး ရှုံးတတ်လို့ပါ။

ကာကွယ်ဖို့ postmortem template (အခန်း ၃၇) မှာ owner တစ်ယောက်၊ ရက်၊ ticket ကို မဖြစ်မနေ ထည့်ခိုင်းပါ။ Priority ကို incident ပြင်းထန်မှုနဲ့ ချိတ်ပါ။ SRE Workbook ရဲ့ ဥပမာ error budget policy မှာ incident တစ်ခုက လေးပတ်စာ error budget ရဲ့ ၂၀% ကျော် သုံးသွားရင် postmortem ရေးရပြီး root cause ကို ဖြေရှင်းဖို့ အမြင့်ဆုံး ဦးစားပေး P0 action item အနည်းဆုံး တစ်ခု ထည့်ရသလိုပါ (အခန်း ၃၄)။ ဖွင့်ထားတဲ့ postmortem action item တွေကို လစဉ် ပြန်ကြည့်ပါ။ Action item တစ်ခု "ပြီး" တယ် ဆိုတာ ticket ပိတ်တာ မဟုတ်ဘဲ ပြောင်းလဲမှု အလုပ်ဖြစ်ကြောင်း သက်သေ ရှိတာပါ။ "မလုပ်တော့ဘူး" ဆိုတာကိုလည်း ဆုံးဖြတ်ချက် တစ်ခုအဖြစ် လက်ခံပါ။ ဒါပေမဲ့ "ကုန်ကျစရိတ် များလို့" ဆိုတဲ့ စာကြောင်း တစ်ကြောင်းနဲ့ မပိတ်ပါနဲ့။ ဘယ်သူ ဆုံးဖြတ်လဲ၊ ကျန်နေတဲ့ risk က ဘာလဲ၊ ဘာကြောင့် လက်ခံလဲ၊ ဘယ်တော့ ပြန်သုံးသပ်မလဲ ရေးထားပါ။ ဒါဆိုရင် ရိုးသားတဲ့ ဆုံးဖြတ်ချက်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** စာတစ်ကြောင်း ရေးထားရုံနဲ့ မရခဲ့တာကို hook, lint, CI check, permission ဖယ်တာ လို စက်ပိုင်းဆိုင်ရာ နည်းတစ်ခုနဲ့ အစားထိုးလိုက်လို့ အမှား တကယ် ရပ်သွားခဲ့တဲ့ ဥပမာ။

### 39.6 Rule ထပ်ထည့်တာရဲ့ ကုန်ကျစရိတ်

Rule အသစ် ထည့်တာ အခမဲ့ မဟုတ်ဘူး။ Rule တိုင်းက ဖတ်ရမယ့် စာ တစ်ကြောင်း ထပ်တိုးတယ်၊ တခြား rule နဲ့ ဆန့်ကျင်နိုင်တယ်၊ ပြီးတော့ ပြန်မဖြုတ်ဖြစ်တာ များတယ်။

Rule တွေ စုလာရင် ဘယ်သူမှ မဖတ်တော့တဲ့ rule စာအုပ် ဖြစ်သွားတယ် (အခန်း ၄၁)။ Agent instruction file မှာ ပိုဆိုးတယ်။ အခန်း ၁၈ က IFScale လေ့လာချက်မှာ ညွှန်ကြားချက် အရေအတွက် များလာတဲ့အခါ စမ်းသပ်ထားတဲ့ model တွေရဲ့ လိုက်နာနိုင်မှု ကျဆင်းတာ တွေ့ရတယ်။ အဲဒီ လေ့လာချက်က report ရေးတဲ့ task မှာ keyword ထည့်တာကို စမ်းတာမို့ coding agent ရဲ့ AGENTS.md နဲ့ တိုက်ရိုက် မဟုတ်ပေမဲ့ သတိပေးချက် ကောင်းတစ်ခုပါ။

Postmortem တိုင်းက rule တစ်ခုစီ ထပ်ထည့်ပြီး ဘာမှ မဖြုတ်ရင် rule တွေ တဖြည်းဖြည်း စုပုံလာမယ်။ ဒါကြောင့် rule မထည့်ခင် မေးခွန်း သုံးခု မေးပါ။ ဒါကို စက်က တားလို့ ရလား၊ ရရင် guardrail ကို အဓိက အကာ လုပ်ပါ။ ဘာကြောင့် ဒီနယ်နိမိတ် ရှိလဲ ရှင်းပြတဲ့ စာ တိုတိုလေးကတော့ ဆက်ထားနိုင်တယ်၊ ဆုံးဖြတ်ချက် လိုတဲ့ အခြေအနေတွေကို rule က ကိုင်ပေးတယ် (အခန်း ၄၂ ရဲ့ 42.2)။ Rule ထည့်ရမယ်ဆိုရင် ဘယ် rule ကို ဖြုတ်လို့ ရလဲ။ ဒီ rule မှာ သက်တမ်း ရှိလား၊ ယာယီ rule လား။

### 39.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Hierarchy | Postmortem template မှာ action အမျိုးအစား column | Review မှာ "တစ်ဆင့် မြှင့်လို့ရလား" မေး | Rule ထည့်ခါနီး "hook/sandbox နဲ့ ရလား" မေး |
| Design ပြောင်း | Error budget + quarterly planning | ပုံစံတူ incident စုလာရင် ဒါမှမဟုတ် ပြင်းထန်တဲ့ တစ်ခု ဖြစ်ရင် | Startup နဲ့ အတူတူ (အရေအတွက်က နမူနာ စမှတ်ပဲ၊ ပြင်းထန်မှုက ပိုအရေးကြီး) |
| Tracking | Action item dashboard | Ticket + လစဉ် review | Issue + လစဉ် ပြန်ဖတ် |
| Rule cost | Rule review board | Rule ထည့်ရင် တစ်ခု ဖြုတ် | AGENTS.md ကို တိုတိုထား |

One-man team မှာ အထူးသတိထားရမှာက agent မှားတိုင်း AGENTS.md ထဲ စာကြောင်း ထပ်ထည့်ချင်စိတ်ပါ။ အဲ့ဒါ ISMP ရဲ့ rule/policy အဆင့်ပဲ ရှိတယ်။ မထည့်ခင် hook, deny rule, sandbox, credential ဖယ်တာ နဲ့ ရလား အရင် မေးပါ။

အခန်းအစက production data မှားဖျက်တဲ့ ပြဿနာ တစ်ခုတည်းကို အရွယ်အစား သုံးမျိုးမှာ ကြည့်ရင် ကုမ္ပဏီကြီးက database access ကို ဗဟိုကနေ ခွဲထားနိုင်တယ်၊ startup က deploy credential ကို သီးခြား ခွဲနိုင်တယ်၊ one-man team က agent ရဲ့ environment ကနေ production access ကို ဖယ်နိုင်တယ်။ ဘယ်အရွယ်မှာ ဖြစ်ဖြစ် layer ပေါင်းတာ အတူတူပါ။ Access ကန့်သတ်ချက်က လုပ်ရပ်ကို တားတယ်၊ instruction ထဲက စာ တိုတိုက နယ်နိမိတ်ရဲ့ အကြောင်းကို ရှင်းပြတယ်၊ hook log ဒါမှမဟုတ် monitoring က မမျှော်လင့်တဲ့ ကြိုးစားမှုကို ဖမ်းတယ်။

## မှတ်ထားရန်

- ဒီစာအုပ်ရဲ့ software ပုံစံမှာ ထိရောက်မှု အစီအစဉ်က elimination, substitution, engineering/forcing function, automation, standardization, warning/checklist, rule/policy, education, "ပိုသတိထား" ဆိုပြီး ယေဘုယျအားဖြင့် အပေါ်ကနေ အောက် ဆင်းသွားတယ်။ အဆင့်တွေ ထပ်နေနိုင်တယ်။
- "ပိုသတိထား" က action item မဟုတ်ဘူး။ Rule နဲ့ education က leverage နိမ့်တယ်။
- AGENTS.md ထဲက စာကြောင်းဟာ rule အဆင့်ပါ။ Sandbox နဲ့ credential ဖယ်တာက engineering နဲ့ elimination အဆင့်ပါ။ Hook က ဖြည့်စွက် စစ်ချက်ပါ။
- Action item တိုင်းမှာ "တစ်ဆင့် မြှင့်လို့ ရလား" မေးပါ။ မရရင် ယာယီ rule ထည့်ပြီး engineering ticket ဖွင့်ပါ။ Rule ကို guardrail အလုပ်ဖြစ်ကြောင်း စစ်ပြီးမှ ဖြုတ်ပါ။
- Strategy တစ်ခုတည်း မလုံလောက်ဘူး၊ layer တွေ ပေါင်းပါ။
- Owner, ရက်, ticket, အလုပ်ဖြစ်ကြောင်း စစ်နည်း ထားပြီး လစဉ် ပြန်ကြည့်ပါ။ Risk လက်ခံရင် ဘယ်သူ၊ ဘာကြောင့်၊ ဘယ်တော့ ပြန်သုံးသပ်မလဲ ရေးပါ။ Rule ထည့်တာမှာ ကုန်ကျစရိတ် ရှိတာမို့ ဖြုတ်ဖို့လည်း စဉ်းစားပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး postmortem ၃ ခုရဲ့ action item တွေကို 39.2 ဇယားရဲ့ အဆင့်တွေနဲ့ ခွဲပါ။ ဘယ်နှခုက rule နဲ့ education အဆင့်လဲ။
2. Rule ဒါမှမဟုတ် education action item တစ်ခုကို ယူပြီး engineering ဒါမှမဟုတ် elimination အဖြစ် ပြန်ရေးကြည့်ပါ။
3. ကိုယ့် AGENTS.md (ဒါမှမဟုတ် agent instruction) ထဲက စာကြောင်း တစ်ခုကို hook ဒါမှမဟုတ် deny rule အဖြစ် ပြောင်းပါ။ မူလ အန္တရာယ်နဲ့ ကျော်နိုင်တဲ့ လမ်းတွေကို စမ်းပြီး guardrail အလုပ်ဖြစ်မှ အဲ့ဒီ စာကြောင်းကို ဖြုတ် ဒါမှမဟုတ် တိုအောင် ပြင်ပါ။
## Sources

- NIOSH (CDC). [About Hierarchy of Controls](https://www.cdc.gov/niosh/hierarchy-of-controls/about/index.html).
- ISMP (2026). [Implement high-leverage and layered risk-reduction strategies using ISMP's hierarchy of effectiveness](https://home.ecri.org/blogs/ismp-alerts-and-articles-library/implement-high-leverage-and-layered-risk-reduction-strategies-using-ismp-s-hierarchy-of-effectiveness). *ISMP Medication Safety Alert! Acute Care*, 31(1).
- Lunney, J. & Lueder, S. (2016). [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/). In *Site Reliability Engineering*. O'Reilly.
- Google SRE Workbook. [Example Error Budget Policy](https://sre.google/workbook/error-budget-policy/).
- Jaroslawicz, D. et al. (2025). [How Many Instructions Can LLMs Follow at Once?](https://arxiv.org/abs/2507.11538) arXiv:2507.11538.
- Nolan, B. (2025). [An AI-powered coding tool wiped out a software company's database, then apologized for a 'catastrophic failure on my part'](https://fortune.com/2025/07/23/ai-coding-tool-replit-wiped-database-called-it-a-catastrophic-failure/). Fortune.
