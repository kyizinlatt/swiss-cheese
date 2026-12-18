# အခန်း ၄၂ — Rule vs guardrail vs automation: "စာနဲ့ ရေးထားတာ" နဲ့ "စက်က တားတာ"

![Chapter 42 illustration](../assets/chapter-42-guardrails.png)

> မီးဖိုချောင်ထဲက ထမင်းအိုး။ အမေက "ထမင်းကျက်ရင် မီးပိတ်ဖို့ မမေ့နဲ့" လို့ မှာထားတယ်။ ဒါက rule ပါ။
>
> ထမင်းအိုးထဲမှာ အပူချိန် လွန်သွားရင် မီးဖြတ်ပေးတဲ့ အစိတ်အပိုင်း ရှိတယ်။ မေ့နေရင်တောင် အိုးကြီး မီးမလောင်အောင် တားပေးတယ်။ ဒါက guardrail ပါ။
>
> ထမင်းကျက်တာနဲ့ "warm" အပူထိန်းကို အလိုအလျောက် ပြောင်းပေးတယ်။ လူ လုပ်စရာ မလိုတော့ဘူး။ ဒါက automation ပါ။
>
> စက်တစ်လုံးတည်းက တားတာရော လုပ်ပေးတာရော နှစ်မျိုးလုံး လုပ်နိုင်တယ်။ ကိုယ့်အိမ်မှာ ဘယ်ဟာကို အားကိုးချင်လဲ။ မီးဖြတ်တဲ့ အစိတ်အပိုင်း ပျက်နေရင်ရော။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** "ဒါ မလုပ်ရ" လို့ စာနဲ့ ရေးထားပေမဲ့ (ကိုယ်ဖြစ်ဖြစ်၊ team ထဲက တစ်ယောက်ဖြစ်ဖြစ်၊ agent ဖြစ်ဖြစ်) လုပ်မိသွားခဲ့တာ၊ နောက်မှ စက်နဲ့ တားလိုက်မှ ရပ်သွားတာ။

## ဒီအခန်းပြီးရင်

- Rule, guardrail, automation သုံးမျိုးကို ခွဲခြားတတ်မယ်။
- တစ်ခုချင်းရဲ့ အားသာချက်နဲ့ အပေါက်တွေကို သိမယ်။
- Rule တစ်ခုကို guardrail ဒါမှမဟုတ် automation အဖြစ် ဘယ်အချိန် ပြောင်းမလဲ ဆုံးဖြတ်တတ်မယ်။
- Agent instruction နဲ့ agent guardrail ကွာခြားချက်ကို ရှင်းရှင်း မြင်မယ်။

### 42.1 သုံးမျိုး

| | Rule | Guardrail | Automation |
| --- | --- | --- | --- |
| ရည်ရွယ်ချက် | မျှော်လင့်ချက်ကို ပြောပြ | အပြုအမူကို ကန့်သတ် (မှားတာကို လုပ်လို့မရအောင် တား) | လုပ်ဆောင်ချက်ကို လူမလိုဘဲ စက်က လုပ် |
| ဥပမာ | "Test စစ်ပြီးမှ merge လုပ်ပါ" လို့ ရေးထား | Branch protection မှာ required status check သတ်မှတ်ထားလို့ test မအောင်ရင် merge မရ | CI က PR တိုင်းမှာ test ကို စက်နဲ့ run |
| ဥပမာ (agent) | AGENTS.md ထဲက "rm -rf မသုံးရ" | Hook က `rm -rf` ကို block | Stop hook သတ်မှတ်ထားရင် agent အဖြေ ပြီးချိန်မှာ test run (interrupt ဒါမှမဟုတ် API error ဆိုရင် မ run နိုင်လို့ CI နဲ့လည်း စစ်ပါ) |
| အားကိုးတာ | လူ ဒါမှမဟုတ် agent ရဲ့ မှတ်ဉာဏ်၊ စေတနာ၊ အာရုံ | စက် | စက် |
| ပင်ပန်းရင် | မေ့သွားနိုင် | လူ့ မှတ်ဉာဏ်ကို မှီခိုမှု နည်း (ဒါပေမဲ့ bug ရှိနိုင်၊ 42.3) | လူ့ မှတ်ဉာဏ်ကို မှီခိုမှု နည်း (ဒါပေမဲ့ ပျက်နိုင်၊ 42.4) |
| Context နားလည်မှု | ရှိ (ခြွင်းချက် ချိန်ဆနိုင်) | ဘယ်လို ဆောက်ထားလဲ ပေါ် မူတည် (အများစု ပုံသေ) | ဘယ်လို ဆောက်ထားလဲ ပေါ် မူတည် (အများစု ပုံသေ) |
| ကုန်ကျစရိတ် | စာရေးရုံမို့ ဈေးပေါ | ဆောက်ရ၊ ထိန်းရ | ဆောက်ရ၊ ထိန်းရ၊ ပျက်ရင် ပြင်ရ |
| ISMP hierarchy (အခန်း ၃၉) | Leverage နိမ့် | မြင့် (forcing function, barrier) | မြင့် (automation) |

ဒီသုံးမျိုးက ရည်ရွယ်ချက်နဲ့ ခွဲတာပါ။ System တစ်ခုက ရည်ရွယ်ချက် တစ်ခုထက် ပိုပြီး ဆောင်ရွက်နိုင်တယ်၊ ဥပမာ automation က guardrail ကို အကောင်အထည်ဖော်ပေးနိုင်တယ်။ Leverage အဆင့်က ISMP ရဲ့ ဆေးဝါးအမှား ကာကွယ်ရေး hierarchy ကနေ လာတာပါ။ Hook, sandbox လို software control တွေကို အဲဒီအဆင့်တွေနဲ့ ချိန်ကြည့်တာက ကျွန်တော့် နှိုင်းယှဉ်ချက်ပါ၊ NIOSH ဒါမှမဟုတ် ISMP က software tool တွေကို တိုက်ရိုက် အဆင့်ခွဲထားတာ မဟုတ်ဘူး။

Claude Code ရဲ့ hooks documentation ကလည်း ဒီကွာခြားချက်ကို တိုက်ရိုက် ပြောထားတယ်။ Hooks က deterministic control ပေးတယ်၊ LLM က run ဖို့ ရွေးမှ run တာကို မှီခိုမယ့်အစား သတ်မှတ်ထားတဲ့ event ဖြစ်တိုင်း သတ်မှတ်ထားတဲ့ command ကို run ပေးတယ်တဲ့။ ဒါပေမဲ့ အဲဒီ documentation မှာပဲ hook က မတားနိုင်တဲ့ အခြေအနေ၊ error ဖြစ်တဲ့ အခြေအနေ၊ ကန့်သတ်ချက်တွေကိုလည်း ရေးထားတယ်၊ AI နဲ့ ဆုံးဖြတ်တဲ့ prompt-based hook တွေလည်း ရှိတယ်။ CLAUDE.md နဲ့ AGENTS.md က rule ပါ။ Hook က guardrail ဒါမှမဟုတ် automation ပါ။

### 42.2 Rule ရဲ့ တန်ဖိုး

Rule က leverage နိမ့်တယ်ဆိုပေမဲ့ အသုံးမဝင်ဘူးလို့ မဆိုလိုပါဘူး။ ဥပမာ food delivery app တစ်ခုမှာ order ပယ်ဖျက်တာကို `cancelled` လို့ ခေါ်ထားပြီးသား။ Endpoint အသစ်က `voided` လို့ သုံးလာတယ်။ Linter က နှစ်ခုလုံးကို လက်ခံနိုင်ပေမဲ့ product ကို သိတဲ့ developer က ရှုပ်သွားမှာကို မြင်တယ်။ ဒီလို judgment လိုတဲ့ နေရာတွေမှာ စက်က စစ်ဖို့ ခက်တယ်။ Guardrail က တားပေးတယ်၊ ဘာကြောင့် တားလဲကို error message မှာ ရှင်းပြနိုင်ပေမဲ့ rule ကတော့ နောက်ခံ အကြောင်းပြချက်ကို ပိုပြည့်ပြည့်စုံစုံ ရှင်းပြနိုင်ပြီး ယဉ်ကျေးမှု ဆောက်ပေးတယ်။ "ပုံမှန် ဒီလိုလုပ်၊ ဒီအခြေအနေမှာတော့ ဒီလို" ဆိုတဲ့ ခြွင်းချက်ကို လူနဲ့ agent က ချိန်ဆနိုင်တယ်။ Rule ကို ဒီနေ့ပဲ ရေးလို့ရတယ်၊ guardrail ဆောက်ဖို့ ပတ်အနည်းငယ် ကြာနိုင်တယ်။ Guardrail က တားလိုက်တဲ့အခါမှာလည်း ဘာကြောင့် တားလဲ၊ ဘာလုပ်သင့်လဲ ဆိုတာကို rule က ပြပေးတယ်။

### 42.3 Guardrail ရဲ့ အပေါက်

Guardrail ကလည်း cheese အလွှာ တစ်ခုပါပဲ၊ အပေါက်တွေ ရှိတယ်။

| အပေါက် | ဥပမာ | အခန်း |
| --- | --- | --- |
| Guardrail ကိုယ်တိုင်မှာ bug | Facebook 2021 မှာ audit tool က command ကို မတားခဲ့ | ၃၂ |
| Validator က အမှားကို မမြင် | CrowdStrike မှာ Content Validator pass | ၄၀ |
| Bypass | GitHub branch protection မှာ "Do not allow bypassing" မဖွင့်ထားရင် admin က ကျော်နိုင်၊ local မှာ `--no-verify` က pre-commit စတဲ့ Git hook တွေကို ကျော် | ၂၅ |
| False positive ကြောင့် workaround | Lint rule က ခဏခဏ မှားတားလို့ လူတွေ disable comment ထည့် | ၁၆ |
| ပုံသေ | ခြွင်းချက်ကို မမြင်လို့ urgent fix ကိုပါ တား၊ break-glass လို | ၂၅ |
| Pattern ကို ကျော် | ဥပမာ Hook က `rm -rf` ကို တားထားပေမဲ့ agent က `find -delete` နဲ့ အတူတူ ဖျက်သွားနိုင် | ၁၈, ၁၉ |

နောက်ဆုံးအချက်က agent အတွက် အရေးကြီးတယ်။ "ဒါကို တား" ဆိုတဲ့ blocklist guardrail က ပုံစံအသစ်ကို မဖမ်းဘူး။ "ဒါပဲ ခွင့်ပြု" ဆိုတဲ့ allowlist နဲ့ နယ်နိမိတ်ကို ကျော်လို့မရတဲ့ sandbox က ပိုခိုင်တယ်။ Blocklist က ပထမအဆင့်အဖြစ် စလို့ လွယ်ပေမဲ့ အပေါက်များတယ်။ Allowlist ကို ကျဉ်းလွန်းအောင် ထားပြီး ခဏခဏ ခွင့်တောင်းရရင် approval fatigue (အခန်း ၂၃) ဖြစ်စေနိုင်တယ်၊ သင့်တော်တဲ့ allowlist ကတော့ ခွင့်တောင်းရတာကို လျှော့ပေးနိုင်တယ်။ ကုန်ကျစရိတ်က ဘယ်လို ဆောက်လဲ ပေါ် မူတည်တယ်။ Sandbox က ရောက်နိုင်တဲ့ နေရာကို ကန့်သတ်တာ (engineering control) ဖြစ်ပြီး ခွင့်ပြုထားတဲ့ ဘောင်အတွင်းမှာ ပျက်စီးနိုင်ဆဲပါ (အခန်း ၁၈)။ Credential ကို လုံးဝ မပေးတာက လုပ်နိုင်စွမ်းကိုယ်တိုင်ကို ဖယ်တာ (အခန်း ၃၉ ရဲ့ elimination) ဖြစ်ပေမဲ့ တခြား ဝင်လမ်း ကျန်နေသေးလား စစ်ရတယ်။

### 42.4 Automation ရဲ့ အပေါက်: "Ironies of automation"

Lisanne Bainbridge (1983) ရဲ့ "Ironies of Automation" က လူကို automation နဲ့ အစားထိုးတဲ့အခါ ထင်မထားတဲ့ ပြဿနာတွေကို ပြတယ်။ Automation က အလုပ်လုပ်နေရင် လူက မလုပ်ရတော့လို့ အကျင့် မှေးမှိန်လာနိုင်တယ်။ Automation ပျက်တဲ့နေ့ကျမှ လူက ကိုင်ရရင် အခက်ဆုံး အခြေအနေမှာ အကျင့် အနည်းဆုံး ဖြစ်နေနိုင်တယ်။ လူ့အလုပ်က ရှားရှားပါးပါး ဖြစ်တာကို စောင့်ကြည့်ရုံ ဖြစ်သွားရင်လည်း အာရုံ ကြာကြာ ထိန်းဖို့ ခက်တယ် (vigilance ကျ)။ ဒါက အခန်း ၁ ရဲ့ automation bias (စက်ရဲ့ အကြံကို လွန်ကဲ ယုံတာ) နဲ့ ဆက်စပ်ပေမဲ့ ယန္တရား မတူဘူး။

Software မှာဆိုရင် deploy ကို အကုန် automate လုပ်ထားလို့ manual deploy ဘယ်လိုလုပ်ရလဲ ဘယ်သူမှ မသိတော့ဘူး၊ pipeline ပျက်တဲ့နေ့က incident နေ့ပဲ ဖြစ်နေတတ်တယ်။ Agent က code အကုန် ရေးလို့ လူက code ကို နားမလည်တော့ဘူး၊ agent ပြင်မရတဲ့ bug ပေါ်တဲ့နေ့ ဒုက္ခရောက်မယ်။ Auto-rollback ရှိလို့ rollback ဘယ်လို အလုပ်လုပ်လဲ မသိတော့ဘူး၊ auto-rollback ကိုယ်တိုင် ပျက်တဲ့နေ့ ဘာလုပ်ရမှန်း မသိဘူး။

Bainbridge က လက်တွေ့ ကျွမ်းကျင်မှု ထိန်းထားဖို့နဲ့ စောင့်ကြည့်ပုံ ပိုကောင်းအောင် လုပ်ဖို့ ပြောတယ်။ Software မှာ ကျွန်တော် ချိုးကပ်ကြည့်ရင် ဒီလိုပါ။ Automation ပျက်ရင် သုံးမယ့် recovery လမ်းကို ကြိုပြင်ပြီး game day (အခန်း ၃၆) မှာ လေ့ကျင့်ပါ။ အဲဒီ လမ်းကလည်း test၊ permission၊ approval စတဲ့ စစ်ချက်တွေကို မကျော်ရဘူး၊ ဘယ်အခြေအနေမှာ release ကို ရပ်ထားရမလဲလည်း သတ်မှတ်ပါ (အခန်း ၂၅)။ တချို့ system မှာ manual deploy ထက် deploy ကို ခဏရပ်တာက ပိုဘေးကင်းတယ်။ Automation ဘာလုပ်နေလဲ log နဲ့ notification နဲ့ မြင်သာအောင် ထားပါ။ Agent ရေးတဲ့ code ကို နားလည်အောင် review လုပ်ပါ (အခန်း ၂၀)။

### 42.5 ဘယ်အချိန် ဘာကို သုံးမလဲ

```mermaid
flowchart TD
    A[ကာကွယ်ချင်တဲ့ အမှား] --> Z{Risk ကိုယ်တိုင်ကို<br/>ဖယ်လို့ရလား}
    Z -- ရ --> EL[Elimination]
    Z -- မရ --> B{စက်က အမှန်/အမှား<br/>ဘယ်လောက် ခွဲလို့ရလား}
    B -- မရ --> R[Rule + review<br/>judgment လို]
    B -- တစ်စိတ်တစ်ပိုင်း --> L[စစ်လို့ရတဲ့ အပိုင်းကို စက်၊<br/>ကျန်တာကို rule + review]
    B -- ရ --> C{မှားရင် ဘယ်လောက် ထိခိုက်မလဲ<br/>ပြန်ရုပ်လို့ ရလား}
    C -- ကြီး / ပြန်မရ --> D{အမှန် လုပ်ဆောင်ချက်ကို<br/>စက်က လုပ်လို့ရလား}
    D -- ရ --> AU[Automation + guardrail]
    D -- မရ --> G[Guardrail + ထိန်းချုပ်ထားတဲ့ break-glass]
    C -- သေး --> E{ခဏခဏ ဖြစ်လား}
    E -- ဖြစ် --> G2[Automation ဒါမှမဟုတ်<br/>warning / block]
    E -- မဖြစ် --> R2[Rule ယာယီ]
```

ဒီပုံက စဉ်းစားစရာ လမ်းကြောင်းတစ်ခုပါ။ ပြန်ရုပ်လို့ မရတာ (အခန်း ၄ နဲ့ ၁၁ ရဲ့ တက်တူး) နဲ့ ထိခိုက်မှု ကြီးတာက မတူပေမဲ့ နှစ်ခုလုံးကို မေးပါ။ Warning၊ block၊ အလိုအလျောက် ပြင်ပေးတာ ဆိုတာ သီးခြား ရွေးချယ်စရာတွေပါ၊ အများအားဖြင့် တွဲသုံးရတယ်။ ဥပမာတွေနဲ့ ကြည့်ရင် ဒီလိုပါ။

| အမှား | စက်က ခွဲလို့ရလား | ဆိုးကျိုး | ရွေးချယ်မှု |
| --- | --- | --- | --- |
| Main ကို တိုက်ရိုက် push | ရ | ကြီး | Guardrail (pull request နဲ့ required status check လိုအပ်တဲ့ branch protection) |
| Test မ run ဘဲ merge | ရ | ကြီး | Automation (CI) + guardrail (required check၊ merge queue) |
| Secret commit | ပုံစံနဲ့ ရ | ကြီး | Local မှာ pre-commit hook၊ push ချိန်မှာ push protection (GitHub သိတဲ့ secret ပုံစံတွေ)၊ ပေါက်သွားရင် ခွင့်ပြုချက်ရှိသူက credential rotate လုပ်တဲ့ လုပ်ငန်းစဉ် |
| Production DB ကို agent ဖျက် | ရ | ကြီး၊ ပြန်ရုပ်ရခက် (တက်တူး) | Elimination (credential မပေး) |
| Code format | ရ | သေး | Automation (formatter) |
| API naming consistency | တစ်စိတ်တစ်ပိုင်း | သေး | Rule + lint (တစ်စိတ်တစ်ပိုင်း) |
| Feature က user ကို တကယ် အကျိုးရှိလား | တစ်စိတ်တစ်ပိုင်း (experiment နဲ့ တိုင်းလို့ရ) | — | Experiment၊ user feedback နဲ့ review (အခန်း ၇, ၈) |
| Error message ရှင်းလား | တစ်စိတ်တစ်ပိုင်း | သေး | Rule + user feedback + review |

### 42.6 Rule ကို guardrail ပြောင်းတဲ့ အဆင့်များ

ရှိပြီးသား rule တစ်ခုကို guardrail ပြောင်းချင်ရင် ဒီအဆင့်တွေ သွားပါ။

1. Rule ကို တိုင်းတာလို့ရအောင် ပြန်ရေးပါ။ "Migration ကို သေချာရေး" ဆိုတာကို "Migration ဖိုင်တိုင်းမှာ rollback step ပါရမယ်" လို ပြောင်းပါ။
2. Risk နိမ့်တဲ့ rule ဆိုရင် lint warning ဒါမှမဟုတ် log ပဲ ရေးတဲ့ hook လို warning အဖြစ် အရင် ထည့်ပါ၊ block မလုပ်သေးပါနဲ့။ False positive (မှားတား) နဲ့ false negative (လွတ်သွား) ဘယ်လောက် ရှိလဲ ကြည့်ပါ။ Data ဖျက်တာလို အန္တရာယ်ကြီးတဲ့ လုပ်ဆောင်ချက်ဆိုရင်တော့ warning နဲ့ ဖွင့်မထားဘဲ ရှိပြီးသား ကန့်သတ်ချက်ကို ဆက်ထားပြီး သီးခြား environment မှာ စမ်းပါ။
3. Pattern ပြင်တာ၊ ခြွင်းချက် ထည့်တာနဲ့ false positive ကို လျှော့ပါ။ ကျော်လို့ရတဲ့ လမ်း ရှိမရှိလည်း စမ်းပါ။
4. မှန်တဲ့ လုပ်ဆောင်ချက် ဖြတ်သွားတာ၊ တားရမယ့်ဟာ တားခံရတာ၊ guardrail ကိုယ်တိုင် ပျက်ရင် သိနိုင်တာကို ပြပြီးမှ error ဒါမှမဟုတ် hook block အဖြစ် ပြောင်းပါ။
5. တကယ်လိုရင် break-glass ထားပါ (အခန်း ၂၅)။ မှတ်တမ်းကျန်ရုံနဲ့ မလုံလောက်ဘူး။ ဘယ်သူ ခွင့်ပြုပြီး ဘယ်သူ သုံးနိုင်လဲ၊ ဘယ်အခြေအနေမှာလဲ၊ ပြီးရင် ပုံမှန် ကာကွယ်မှုကို ဘယ်လို ပြန်ထားမလဲ သတ်မှတ်ပါ။ Agent ကို break-glass ခွင့် ပေးထားရင် မူလ ကန့်သတ်ချက် မရှိသလို ဖြစ်သွားနိုင်လို့ တချို့ လုပ်နိုင်စွမ်းကို agent အတွက် လုံးဝ မပေးဘဲ ထားပါ။
6. Guardrail က rule ရဲ့ ဘယ်အပိုင်းကို တကယ် ဖုံးလဲ စစ်ပါ။ ပြီးမှ rule စာကို "ဒါကို hook က တားတယ်၊ ဘာကြောင့်ဆို ...၊ ခြွင်းချက်ကို ... က ခွင့်ပြုတယ်" လို့ ပြင်ပါ။ Guardrail ကပဲ အကုန် ဖုံးတယ်ဆိုမှ ထပ်နေတဲ့ စာကို ဖြုတ်ပါ (အခန်း ၄၄)။

Risk နိမ့်တဲ့ rule တွေမှာ warning အရင်ထည့်တာက အရေးကြီးတယ်။ တိုက်ရိုက် block လုပ်ပြီး false positive များနေရင် လူတွေ guardrail ကို ကျော်နည်း ရှာမယ်၊ ဒါမှမဟုတ် ဖြုတ်ခိုင်းမယ်။

### 42.7 Agent: instruction နဲ့ guardrail

Agent နဲ့ အလုပ်လုပ်ရင် ဒီကွာခြားချက်က အထင်ရှားဆုံးပါ။

| | Instruction (AGENTS.md, prompt) | Guardrail (hook, sandbox, permission, credential) |
| --- | --- | --- |
| Agent မေ့ရင် | ပျက်နိုင် | Agent ရဲ့ မှတ်ဉာဏ်ကို မှီခိုမှု နည်း |
| Context ရှည်ရင် | အလယ်ပိုင်းက အချက်ကို model က သုံးဖို့ ခက်နိုင် (Lost in the Middle) | Context အရှည်နဲ့ မဆိုင် |
| Agent က "ဒီတစ်ခါ ခြွင်းချက်" လို့ ဆုံးဖြတ်ရင် | ပျက်နိုင် | ဆက်တားနိုင် |
| Prompt injection | ပျက်နိုင် | ခွင့်ပြုထားတဲ့ ဘောင်အတွင်းမှာပဲ ထိခိုက်နိုင်အောင် ကန့်သတ်ပေးနိုင်၊ ဘောင်အတွင်း ပျက်စီးမှုကိုတော့ မတားနိုင် (အခန်း ၁၈, ၂၇) |
| Judgment | ရှိ | ဘယ်လို ဆောက်ထားလဲ ပေါ် မူတည် (အများစု ပုံသေ) |

Replit 2025 (အခန်း ၃၅) မှာ Lemkin ရဲ့ ပြန်ပြောချက်အရ "freeze၊ မပြောင်းရ" ဆိုတဲ့ instruction ရှိခဲ့တယ်။ Replit ရဲ့ ရှင်းပြချက်အရ dev နဲ့ prod က database တစ်ခုတည်း မျှသုံးနေခဲ့တယ်။ Replit က ကြိုတင် စီစဉ်ထားပြီးသား dev/prod database ခွဲခြားမှုကို ဒီဖြစ်ရပ်နောက်ပိုင်း beta အဖြစ် အမြန် ထုတ်ပေးခဲ့တယ်။ ဒါကလည်း guardrail ပါ။

ဒါကြောင့် agent အတွက် လက်တွေ့ စဉ်းစားပုံက ဒီလိုပါ။ "ဒါ ဘယ်တော့မှ မဖြစ်ရ" ဆိုရင် instruction တစ်ခုတည်းကို မအားကိုးဘဲ guardrail နဲ့ ကာဖို့ ရှာပါ။ စက်က အပြည့် မတားနိုင်တဲ့ အပိုင်းအတွက် review နဲ့ တခြား ကာကွယ်မှုတွေ ထပ်ထည့်ပါ။ "ပုံမှန် ဒီလို လုပ်ပါ" ဆိုရင် instruction နဲ့ ရနိုင်ပေမဲ့ automation နဲ့ လုပ်ပေးလို့ရရင် ပိုကောင်းတယ်။ ဆိုးကျိုး၊ စက်နဲ့ ဘယ်လောက် တားနိုင်လဲ၊ ကျန်တဲ့ risk ကို ကြည့်ပြီး ရွေးပါ။

Instruction file ကို code style ရဲ့ အနှစ်သာရ၊ architecture ရဲ့ ဘာကြောင့်၊ domain ဗဟုသုတ လို judgment လိုတဲ့ လမ်းညွှန်တွေအတွက် ထားပါ။ ဘေးကင်းရေးအတွက် မျဉ်းနီတွေကို guardrail ထဲ ရွှေ့ပါ။ Guardrail က rule ကို အကုန် ဖုံးတယ်ဆိုတာ စစ်ပြီးမှ instruction file ထဲမှာ "ဒါကို hook က တားတယ်၊ ဘာကြောင့်ဆို ..." လို့ တိုတိုပဲ ထားပါ။ အကြောင်းပြချက်နဲ့ ခြွင်းချက် ခွင့်ပြုသူ လိုသေးရင် ဆက်ထားပါ။ Instruction များလေ လိုက်နာနှုန်း ကျလေ ဖြစ်တတ်လို့ (အခန်း ၄၁) မလိုတဲ့ စာကြောင်းတွေ လျှော့တာက ကျန်တဲ့ instruction တွေကို ပိုလိုက်နာဖို့ အထောက်အကူ ဖြစ်နိုင်တယ်၊ ဒါပေမဲ့ အာမခံ မဟုတ်ဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** AGENTS.md ဒါမှမဟုတ် prompt ထဲက "never" စာကြောင်း တစ်ခုကို hook, deny rule ဒါမှမဟုတ် sandbox နဲ့ အစားထိုးခဲ့တဲ့ ဥပမာ။ အဲ့ဒီနောက် agent ရဲ့ အပြုအမူ ဘယ်လို ပြောင်းသွားလဲ။

### 42.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Rule | Policy, standards doc | Wiki, README | AGENTS.md (တိုတို) |
| Guardrail | Policy-as-code, org ruleset, admission controller | Required check ပါတဲ့ branch protection၊ code owner approval ကို လိုအပ်အောင် ဖွင့်ထားတဲ့ CODEOWNERS၊ pre-commit (CI နဲ့ ထပ်စစ်) | Hook, deny rule, sandbox, admin ပါ ထိန်းတဲ့ branch protection |
| Automation | Platform team က ထိန်းတဲ့ CI/CD, formatter | CI/CD, formatter | CI/CD, formatter, Stop hook |
| Warning ကနေ block | Rollout plan | Team ဆွေးနွေး | တွေ့ရတဲ့ case တွေနဲ့ စမ်းသပ်ချက် ပေါ်မူတည်ပြီးမှ block (ဥပမာ တစ်ပတ်လောက်နဲ့ စ) |
| Recovery လမ်း | Runbook + game day | Runbook + game day | ခွင့်ပြုထားတဲ့ recovery runbook ကို staging မှာ စမ်း |

## မှတ်ထားရန်

- Rule က မျှော်လင့်ချက်ကို ပြောပြတာ၊ guardrail က အပြုအမူကို ကန့်သတ်တာ၊ automation က လုပ်ဆောင်ချက်ကို စက်က လုပ်ပေးတာပါ။ System တစ်ခုက တစ်ခုထက် ပိုလုပ်နိုင်တယ်။
- Rule က judgment, ဘာကြောင့်, ခြွင်းချက်, အမြန်ရေးလို့ရတာ ဆိုတဲ့ အားသာချက် ရှိပေမဲ့ ပင်ပန်းရင် မေ့သွားနိုင်တယ်။
- Guardrail မှာ bug, bypass, false positive, ပုံသေဖြစ်တာ, pattern ကျော်တာ ဆိုတဲ့ အပေါက်တွေ ရှိတယ်။ Blocklist ထက် allowlist ခိုင်တယ်။ Sandbox က ဘောင်ကို ကန့်သတ်ပေမဲ့ ဘောင်အတွင်း ပျက်စီးနိုင်ဆဲ၊ elimination က လုပ်နိုင်စွမ်းကိုယ်တိုင်ကို ဖယ်တာပါ။
- Automation က ကျွမ်းကျင်မှု မှေးမှိန်တာနဲ့ စောင့်ကြည့်ရုံ ဖြစ်သွားတာ ဆိုတဲ့ ironies တွေ ပါလာနိုင်တယ်။ စစ်ချက်တွေ မကျော်တဲ့ recovery လမ်းကို ကြိုပြင်ပြီး လေ့ကျင့်ပါ။
- Rule ကို guardrail ပြောင်းရင် တိုင်းလို့ရအောင် ရေး၊ risk နိမ့်ရင် warning အရင်ထည့်၊ false positive နဲ့ false negative စစ်၊ block လုပ်၊ ထိန်းချုပ်ထားတဲ့ break-glass ထား၊ ဖုံးမဖုံး စစ်ပြီးမှ rule ကို ပြင်ပါ။
- Agent အတွက် "ဘယ်တော့မှ" ဆိုရင် instruction တစ်ခုတည်း မအားကိုးဘဲ guardrail ရှာပါ၊ စက်က မဖုံးနိုင်တဲ့ အပိုင်းကို review နဲ့ ကာပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. AGENTS.md (ဒါမှမဟုတ် team rule) ထဲက "မလုပ်ရ"၊ "never"၊ "must not" ပါတဲ့ စာကြောင်းတွေကို ရှာပါ။ တစ်ခုချင်းမှာ guardrail ရှိလား။
2. Risk နိမ့်တဲ့ rule တစ်ခုကို ရွေးပြီး local ဒါမှမဟုတ် ဖျက်ပစ်လို့ရတဲ့ environment မှာ 42.6 အဆင့်တွေအတိုင်း warning mode hook အဖြစ် ပြောင်းပါ။ ရှိပြီးသား အရေးကြီး rule ကို မလျှော့ပါနဲ့။ တစ်ပတ်လောက်ကြာရင် log ကို ကြည့်ပါ။
3. ကိုယ့် deploy pipeline ပျက်ရင် ခွင့်ပြုထားတဲ့ recovery လမ်း (ဘာစစ်ချက်တွေ ကျန်ရမလဲ၊ ဘယ်သူ ခွင့်ပြုလဲ၊ ဘယ်အချိန် release ကို ရပ်ထားမလဲ) ကို စာရွက်ပေါ် ရေးကြည့်ပါ။ Staging ရှိရင် အဲဒီမှာ စမ်းပါ။
## Sources

- Anthropic. [Automate actions with hooks (Claude Code docs)](https://code.claude.com/docs/en/hooks-guide).
- Bainbridge, L. (1983). Ironies of Automation. *Automatica*, 19(6), 775–779.
- NIOSH (CDC). [Hierarchy of Controls](https://www.cdc.gov/niosh/hierarchy-of-controls/about/index.html) (ကြည့် — အခန်း ၃၉)။
- ISMP (2026). [Implement high-leverage and layered risk-reduction strategies using ISMP's hierarchy of effectiveness](https://home.ecri.org/blogs/guidance-insights-tools/implement-high-leverage-and-layered-risk-reduction-strategies-using-ismp-s-hierarchy-of-effectiveness) (ကြည့် — အခန်း ၃၉)။
- GitHub Docs. [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
- GitHub Docs. [Push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection).
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
- Git. [githooks documentation](https://git-scm.com/docs/githooks).
- Replit (2025). [Introducing a safer way to vibe code with Replit Databases](https://replit.com/blog/introducing-a-safer-way-to-vibe-code-with-replit-databases) (ကြည့် — အခန်း ၃၅)။
