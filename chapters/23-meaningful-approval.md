# အခန်း ၂၃ — Approval ကို အဓိပ္ပာယ်ရှိအောင် ဒီဇိုင်းဆွဲခြင်း

![Chapter 23 illustration](../assets/chapter-23-meaningful-approval.png)

> ည ၁၁ နာရီ။ ဖုန်းမှာ "Login ကို approve လုပ်မလား" notification တက်လာတယ်။ Ignore လုပ်လိုက်တယ်။ နောက်တစ်ခု တက်လာတယ်။ နောက်တစ်ခု။ နောက်တစ်ခု။
>
> တစ်နာရီလောက်ကြာတော့ အိပ်ချင်လွန်းလို့ "Approve" ကို နှိပ်လိုက်တယ်။ ဆူညံသံ ရပ်သွားတယ်။
>
> 2022 ခုနှစ် Uber ရဲ့ security incident က ဒီလို စခဲ့တာပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Prompt တွေ၊ approval တွေ များလွန်းလို့ မဖတ်တော့ဘဲ နှိပ်မိခဲ့တာ (agent permission ဖြစ်ဖြစ်၊ deploy approval ဖြစ်ဖြစ်)။ ဘာကို approve လုပ်မိခဲ့လဲ၊ နောက်မှ ဘာသိရလဲ။

## ဒီအခန်းပြီးရင်

- Approval fatigue ဘာကြောင့် ဖြစ်လဲ၊ ဘာကြောင့် အန္တရာယ်ရှိလဲ နားလည်မယ်။
- "ငါ ဘာကို approve လုပ်နေတာလဲ" ဆိုတာ ရှင်းအောင် approval ကို ဒီဇိုင်းဆွဲတတ်မယ်။
- Two-person rule ရဲ့ အားသာချက်နဲ့ အပေါက်ကို သိမယ်။
- Agent ရဲ့ permission prompt တွေကို အဓိပ္ပာယ်ရှိအောင် ပြန်စီတတ်မယ်။

### 23.1 Approval ကို ဘာလို့ ထည့်ထားတာလဲ

Approval (ခွင့်ပြုချက်) ဆိုတာ ဒီလုပ်ဆောင်ချက်ကို ဆက်မလုပ်ခင် လူတစ်ယောက်က စဉ်းစားပြီး သဘောတူကြောင်း ပြတဲ့ အလွှာပါ။ အဓိကစကားလုံးက "စဉ်းစားပြီး" ပါ။

အခန်း ၁ မှာ approval က ဘာလို့ အမှားကို လွတ်သွားစေလဲ ပြောခဲ့တယ်။ Automation bias, absence error, diffusion of responsibility။ ဒီအခန်းမှာတော့ မေးခွန်းကို ပြောင်းမေးမယ်။ ဘယ်လို ဒီဇိုင်းဆွဲရင် approval က တကယ့် စဉ်းစားမှု ဖြစ်လာမလဲ။

### 23.2 Approval fatigue

Uber ရဲ့ 2022 security update အရ attacker က contractor တစ်ယောက်ရဲ့ password ကို ရထားတယ်။ Login ဝင်ဖို့ ထပ်ခါထပ်ခါ ကြိုးစားတယ်။ ကြိုးစားတိုင်း contractor ဆီကို two-factor approval request ရောက်ပြီး အစပိုင်းမှာ ဝင်ခွင့် ပိတ်ခဲ့တယ်။ ဒါပေမဲ့ နောက်ဆုံးမှာ contractor က တစ်ခုကို လက်ခံလိုက်ပြီး attacker ဝင်သွားတယ်။

ဒါကို MFA fatigue (MFA bombing) လို့ ခေါ်တယ်။ Security အလွှာက ရှိနေတယ်၊ အလုပ်လည်း လုပ်တယ်။ ဒါပေမဲ့ လူ့စိတ်ရှည်မှုမှာ အကန့်အသတ် ရှိတယ်။

| အကြောင်းရင်း | ဥပမာ |
| --- | --- |
| အရေအတွက် များတယ် | တစ်ရက်မှာ agent permission prompt ရာချီ |
| အများစုက ဘာမှ မဖြစ်ဘူး | ၉၉% approve လုပ်ရတဲ့ prompt ကို ဘာလို့ ဖတ်မလဲ |
| အချက်အလက် မလုံလောက်ဘူး | "Run `bash`?" ဆိုရုံပဲ၊ ဘာ command လဲ၊ ဘာကို ထိမလဲ မပြ |
| ငြင်းရင် အလုပ်ရပ်တယ် | Reject လုပ်ရင် agent ရပ်သွားပြီး ပြန်စရ |
| ငြင်းရင် ကိုယ့်အပေါ် အပြစ်ကျတယ် | "မင်းကြောင့် release နောက်ကျတယ်" |

အခန်း ၁ က alert override လေ့လာချက် (van der Sijs 2006၊ ဆေးညွှန်းစနစ် alert တွေကို ၄၉ ကနေ ၉၆% အထိ override လုပ်တာ) နဲ့ အတူတူပါပဲ။ Alert နဲ့ approval များလေ တစ်ခုချင်းရဲ့ တန်ဖိုး ကျလေ။

Anthropic ကလည်း Claude Code sandboxing ရေးသားချက် (2025) မှာ ဒီပြဿနာကို တိုက်ရိုက် ဝန်ခံထားတယ်။ "Approve" ကို အမြဲနှိပ်နေရတာက အလုပ်ကို နှေးစေရုံမက user တွေ ဘာကို approve လုပ်နေလဲ သေချာ မကြည့်တော့တဲ့ approval fatigue ကို ဖြစ်စေပြီး ပိုမလုံခြုံစေတယ်တဲ့။ သူတို့ရဲ့ ဖြေရှင်းနည်းက approval ထပ်တိုးတာ မဟုတ်ဘဲ filesystem နဲ့ network နယ်နိမိတ်ရှိတဲ့ sandbox ထဲမှာ agent ကို လွတ်လပ်စွာ လုပ်ခွင့်ပေးပြီး နယ်နိမိတ်ကျော်မှ မေးတာပါ။ Internal အသုံးမှာ permission prompt ၈၄% လျော့သွားတယ်လို့ ဆိုတယ်။

သင်ခန်းစာက ရှင်းပါတယ်။ Approval နည်းနည်းပဲ ထားပါ၊ ဒါပေမဲ့ တစ်ခုချင်းက အရေးကြီးရမယ်။

### 23.3 "ငါ ဘာကို approve လုပ်နေတာလဲ"

Approval ကောင်းတစ်ခုက approver ရဲ့ မေးခွန်းငါးခုကို ဖြေပေးရမယ်။

1. ဘာဖြစ်မလဲ (လုပ်ဆောင်ချက်ကို လူ့စကားနဲ့)
2. ဘာကို ထိမလဲ (ဘယ် environment၊ ဘယ် data၊ ဘယ်နှခု)
3. ပြန်ရုပ်လို့ရလား (ခဲတံ၊ ဘောပင်၊ တက်တူး၊ အခန်း ၁၁)
4. ဘာလို့လဲ (ဘယ် task၊ ဘယ်သူ တောင်းလဲ)
5. အရင် approve လုပ်ခဲ့တာနဲ့ ဘာကွာလဲ (ပြောင်းလဲမှုကိုပဲ)

ညံ့တဲ့ approval နဲ့ ကောင်းတဲ့ approval ကို ယှဉ်ကြည့်ပါ။

| ညံ့တာ | ကောင်းတာ |
| --- | --- |
| `Run: psql -c "DELETE FROM orders WHERE ..."` [Allow] | **Production** `orders` table ကနေ row **၁၂,၄၀၀** ဖျက်မယ် (2023 မတိုင်ခင်က cancelled order တွေ)။ **ပြန်ရုပ်မရ**၊ နောက်ဆုံး backup က သုံးနာရီအရင်။ Task: data cleanup #482။ [Dry run အရင်ကြည့်မယ်] [ဖျက်မယ်] |
| "Merge this PR?" [Approve] | ဖိုင်သုံးခု၊ +၄၂/−၁၀။ Migration မပါ။ Test ၁၂ ခု pass။ Reviewer @alice approve ပြီး |
| "Login request" [Approve] | Login က **Lagos, Nigeria** ကနေ၊ device အသစ်၊ နှစ်မိနစ်အတွင်း ၁၄ ကြိမ်မြောက်။ ဖုန်း screen ပေါ်က နံပါတ်ကို ရိုက်ပါ: [ __ ] |

ကောင်းတဲ့ဘက်မှာ ဒီဇိုင်းနည်းတွေ အများကြီး ပါတယ်။ "Production" နဲ့ "12,400" လို environment နဲ့ အရေအတွက်ကို ထင်ရှားအောင် ပြထားတယ်။ ပြန်ရုပ်မရကြောင်း ထင်ရှားတယ်။ ၁၄ ကြိမ်မြောက်၊ device အသစ် ဆိုတဲ့ ပုံမှန်မဟုတ်တာကို ထုတ်ပြထားလို့ fatigue attack ကို approver ကိုယ်တိုင် မြင်ရတယ်။ နံပါတ်ရိုက်ခိုင်းတာ၊ ဖျက်မယ့် resource နာမည်ရိုက်ခိုင်းတာ (GitHub က repository ဖျက်ရင် နာမည်ရိုက်ခိုင်းသလို) လို active input တောင်းတယ်၊ button နှိပ်ရုံမဟုတ်ဘဲ ဦးနှောက် နည်းနည်း သုံးရအောင်ပါ (အခန်း ၁၇ poka-yoke)။ အန္တရာယ်နည်းတဲ့ ရွေးချယ်စရာကို default ထားတယ်၊ "Dry run အရင်" က ပထမ button ပါ။

Active input ကိုလည်း အလွန်အကျွံ မသုံးပါနဲ့။ ပုံမှန် merge တိုင်း repo နာမည် ရိုက်ခိုင်းရင် လက်က အလိုလို ရိုက်သွားပြီး fatigue အသစ် ဖြစ်လာမယ်။ တက်တူးကိစ္စအတွက်ပဲ သုံးပါ။

### 23.4 Approval ကို ဘယ်အမြင့်မှာ ထားမလဲ

Approval ကို အသေးစိတ်အဆင့် (command တိုင်း၊ ဖိုင်ရေးတိုင်း) မှာ ထားလို့ရသလို အမြင့်အဆင့် (plan တစ်ခုလုံး၊ PR တစ်ခုလုံး၊ deploy တစ်ခုလုံး) မှာလည်း ထားလို့ရတယ်။ အသေးစိတ် approval များရင် fatigue ဖြစ်တယ်။ အမြင့် approval တစ်ခုတည်းဆိုရင် အသေးစိတ်ထဲမှာ ပုန်းနေတဲ့ တက်တူးတစ်ခုကို လွတ်သွားနိုင်တယ်။

လက်တွေ့မှာ ဒီလို ပေါင်းစပ်ပါ။

```mermaid
flowchart TD
    A[လုပ်ဆောင်ချက်] --> B{Sandbox ဒါမှမဟုတ် allowlist ထဲမှာလား}
    B -- ဟုတ် --> C[မမေးဘဲ လုပ်]
    B -- မဟုတ် --> D{Deny list ထဲမှာလား}
    D -- ဟုတ် --> E[မမေးဘဲ တား]
    D -- မဟုတ် --> F{တက်တူးလား}
    F -- ဟုတ် --> G[အသေးစိတ် approval နဲ့ active input]
    F -- မဟုတ် --> H[Plan ဒါမှမဟုတ် PR အဆင့်မှာ စုပြီး approve]
```

အဓိကအချက်က ဘယ်တော့မှ approve မလုပ်သင့်တဲ့အရာကို မမေးဘဲ တားလိုက်ဖို့ပါ။ "Production database ကို drop မလား" လို့ မေးနေရင် တစ်နေ့နေ့ တစ်ယောက်ယောက် approve လုပ်မိမယ်။ အခန်း ၄၂ က rule နဲ့ guardrail ကို ကြည့်ပါ။

### 23.5 Two-person rule

Two-person rule (လူနှစ်ယောက် စည်းမျဉ်း) ဆိုတာ အရေးကြီးတဲ့ လုပ်ဆောင်ချက်ကို လူတစ်ယောက်တည်း မလုပ်နိုင်အောင် လုပ်ထားတာပါ။ US Air Force ရဲ့ Minuteman launch crew မှာ launch order ကို နှစ်ယောက်လုံး စစ်ရပြီး ဝေးဝေးထားတဲ့ သော့နှစ်ချောင်းကို တစ်ပြိုင်နက် လှည့်ရတယ်။ ဘဏ်တွေမှာ vault သော့ ဒါမှမဟုတ် combination ကို ခွဲထားပြီး ဘယ်သူမှ တစ်ခုလုံး မသိအောင် လုပ်ထားတယ်၊ ငွေလွှဲ အကြီးတွေကို လူနှစ်ယောက် approve လုပ်ရတယ်။ AWS လို cloud provider တွေမှာ multi-party approval ရှိတယ်၊ ကာကွယ်ထားတဲ့ လုပ်ဆောင်ချက်ကို သတ်မှတ်ထားတဲ့ approver အရေအတွက် approve မှ လုပ်လို့ရတယ်။ Software မှာတော့ branch protection မှာ "approve နှစ်ခုလို" လို့ ထားပြီး author ကိုယ်တိုင် approve လုပ်လို့ မရအောင် ထားတာပါ။

ဒါပေမဲ့ two-person rule မှာလည်း အပေါက်ရှိတယ်။

1. ဒုတိယလူက ပထမလူကို ယုံတယ်။ "Alice က approve လုပ်ထားပြီ၊ စစ်ပြီးသားပဲ" လို့ ထင်တယ်။ ပထမလူကလည်း "ဒုတိယလူ စစ်မှာပဲ" လို့ ထင်တယ်။ အခန်း ၁ က diffusion of responsibility ပါ။ လူနှစ်ယောက် ရှိလို့ ကိုယ့်တာဝန် တစ်ဝက်လျော့သွားတယ် ထင်တာ။
2. တူညီတဲ့ အချက်အလက်ကိုပဲ မြင်တယ်။ နှစ်ယောက်လုံး လမ်းလွဲစေတဲ့ summary တစ်ခုတည်းကို ဖတ်ရင် နှစ်ယောက်လုံး မှားမယ်။
3. အာဏာ မညီဘူး။ Senior က approve လုပ်ပြီးသားကို junior က ငြင်းဖို့ ခက်တယ်။
4. ပေါင်းကြံနိုင်တယ်။ လူနှစ်ယောက် တိုင်ပင်ရင် rule ပျက်တယ်။ Two-person rule က လူတစ်ယောက်တည်းကို ကာကွယ်ဖို့ ဒီဇိုင်းဆွဲထားတာပါ။
5. စစ်မှန်ကြောင်းနဲ့ မှန်ကန်ကြောင်း မတူဘူး။ Wikipedia ရဲ့ two-man rule စာမျက်နှာမှာ ထောက်ပြထားသလို nuclear two-person concept က order စစ်မှန်ကြောင်းကို စစ်တယ်၊ order ပေးသူရဲ့ ဆုံးဖြတ်ချက် မှန်ကြောင်းကို မစစ်ဘူး။ Software မှာလည်း approve နှစ်ခုက process ပြည့်စုံကြောင်းပဲ ပြတယ်၊ change မှန်ကြောင်း မပြဘူး။

လျှော့ချဖို့ ဒုတိယလူကို မတူတဲ့ မေးခွန်း ပေးပါ။ ပထမ reviewer ကို "code မှန်လား"၊ ဒုတိယ (owner) ကို "ဒီ system မှာ ဘေးထွက်ဆိုးကျိုး ရှိလား" လို့ မေးပါ။ ဒုတိယလူကို summary ပဲမဟုတ်ဘဲ dry run output, query result လို raw data ကြည့်ခိုင်းပါ။ Approval ကို အမည်နဲ့ တာဝန် ချိတ်ပါ။ "Approved by @bob" ဆိုတာ တာဝန်ရှိကြောင်း မှတ်တမ်းပါ။ AWS multi-party approval မှာလည်း approval တစ်ခုချင်းကို လူတစ်ယောက်ချင်းရဲ့ identity နဲ့ ချိတ်ထားတယ်။

### 23.6 Code agent ရဲ့ permission prompt များ

Agent နဲ့ အလုပ်လုပ်ရင် approval fatigue က အမြန်ဆုံး ရောက်လာတယ်။ Agent က တစ်နာရီမှာ command ရာချီ run နိုင်တယ်။ ဒါကို 23.4 က ပုံစံနဲ့ ပြန်စီပါ။

| အမျိုးအစား | ဥပမာ | ကိုင်တွယ်ပုံ |
| --- | --- | --- |
| ဖတ်ရုံ | `ls`, `cat`, `grep`, `git status` | Allowlist၊ မမေး |
| Workspace ထဲ ပြင်တာ | ဖိုင် edit၊ test run | Sandbox ထဲမှာ မမေး၊ git က ခဲတံ ဖြစ်စေတယ် |
| ပြင်ပကို ထိတာ | `git push`၊ package install၊ network | မေး၊ command အပြည့် ပြ |
| တက်တူး | Production DB၊ `rm -rf`၊ secret ထိ၊ force push | Deny ဒါမှမဟုတ် hook နဲ့ တား |

ဒါ့အပြင် command ကို မဟုတ်ဘဲ plan ကို approve လုပ်ပါ။ Agent ကို plan အရင်ပြခိုင်းပြီး plan ကို approve လုပ်ပါ (အခန်း ၁၈)။ Plan ထဲမှာ တက်တူးပါရင် အဲဒီအဆင့် ရောက်မှ ထပ်မေးခိုင်းပါ။ Agent ကို approval summary ရေးခိုင်းလို့လည်း ရတယ်။ 23.3 က မေးခွန်းငါးခုကို agent ကိုယ်တိုင် ဖြေပြီးမှ မေးခိုင်းပါ။ ဒါပေမဲ့ summary ကိုပဲ မယုံဘဲ command ကိုယ်တိုင်ကိုလည်း ကြည့်ပါ။ Summary နဲ့ command မကိုက်ရင် အဲဒါ သတိပေးချက်ပါ။ နောက်ဆုံး "always allow" ကို သတိထားပါ။ Fatigue ဖြစ်လာရင် "ဒီ session အတွက် အကုန် allow" ကို နှိပ်ချင်လာတယ်။ Sandbox မရှိဘဲ ဒါကို နှိပ်လိုက်ရင် approval အလွှာတစ်ခုလုံးကို ဖြုတ်လိုက်တာပါပဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent permission ကို allowlist, deny list, sandbox နဲ့ ပြန်စီလိုက်တော့ prompt ဘယ်လောက် လျော့သွားလဲ၊ ကျန်တဲ့ prompt တွေကို ပိုသေချာ ဖတ်ဖြစ်လာလား။

### 23.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Two-person | Branch protection မှာ approve နှစ်ခု၊ prod access မှာ multi-party | Prod migration မှာ နှစ်ယောက် | မရှိ၊ အချိန်ကို ဒုတိယလူအဖြစ် သုံး (အခန်း ၅၁) |
| Fatigue လျှော့ | Risk-based approval၊ ခဲတံကို auto-approve | ခဲတံကို auto-merge | Sandbox၊ allowlist၊ deny list |
| Approval UI | Dry run နဲ့ blast radius ပြ | Deploy summary | Agent ကို approval summary ရေးခိုင်း |
| Active input | တက်တူးမှာ resource နာမည် ရိုက်ခိုင်း | တက်တူးမှာ | Hook နဲ့ confirm ခိုင်း |

## မှတ်ထားရန်

- Approval ရဲ့ တန်ဖိုးက approver ရဲ့ စဉ်းစားမှုပါ။ Click တစ်ချက်က စဉ်းစားမှု မဟုတ်ဘူး။
- Approval များလေ တစ်ခုချင်းရဲ့ တန်ဖိုး ကျလေ။ နည်းနည်းပဲ ထားပြီး တစ်ခုချင်းကို အရေးကြီးအောင် လုပ်ပါ။
- Approval UI က ဘာဖြစ်မလဲ၊ ဘာကို ထိမလဲ၊ ပြန်ရုပ်ရလား၊ ဘာလို့လဲ၊ ဘာကွာလဲ ပြရမယ်။ ပုံမှန်မဟုတ်တာကို ထုတ်ပြပါ။
- ဘယ်တော့မှ မလုပ်သင့်တာကို မမေးပါနဲ့၊ တားပါ။
- Two-person rule မှာ ဒုတိယလူကို မတူတဲ့ မေးခွန်းနဲ့ raw data ပေးပါ။ Approve နှစ်ခုက change မှန်ကြောင်း မပြဘူး။
- Agent prompt တွေကို sandbox, allowlist, deny, approve ဆိုပြီး ခွဲပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. Agent session တစ်ခုရဲ့ permission prompt တွေကို ရေတွက်ပြီး 23.6 ဇယားနဲ့ ခွဲပါ။ ဘယ်နှခုက မမေးသင့်တာလဲ၊ ဘယ်နှခုက တားသင့်တာလဲ။
2. ကိုယ့် team ရဲ့ approval တစ်ခု (deploy, merge, access request) ကို ယူပြီး 23.3 က မေးခွန်းငါးခုကို ဖြေပေးလား စစ်ပါ။
3. Branch protection setting ကို ဖွင့်ကြည့်ပါ။ Author ကိုယ်တိုင် approve လုပ်လို့ရလား၊ admin က bypass လုပ်လို့ရလား။
## Sources

- Uber. [Security update](https://www.uber.com/newsroom/security-update/) (September 2022).
- Dworken, D. & Weller-Davies, O. (2025). [Beyond permission prompts: making Claude Code more secure and autonomous](https://www.anthropic.com/engineering/claude-code-sandboxing). Anthropic Engineering.
- van der Sijs, H. et al. (2006). Overriding of drug safety alerts in computerized physician order entry. *JAMIA*, 13(2) (ကြည့် — အခန်း ၁)။
- Wikipedia. [Two-man rule](https://en.wikipedia.org/wiki/Two-man_rule) (US Air Force Instruction 91-104 ကို ကိုးကား)။
