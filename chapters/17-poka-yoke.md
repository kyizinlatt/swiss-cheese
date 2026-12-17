# အခန်း ၁၇ — Poka-yoke: အမှားလုပ်လို့ မရအောင် ဒီဇိုင်းဆွဲခြင်း

![Chapter 17 illustration](../assets/chapter-17-poka-yoke.png)

> Auto ကားမှာ ဂီယာကို P (park) ကနေ D (drive) ပြောင်းချင်ရင် ဘရိတ်နင်းထားမှ ရတယ်။ "ဂီယာ မပြောင်းခင် ဘရိတ်နင်းပါ" ဆိုတဲ့ သတိပေးစာ ဘယ်သူမှ ကပ်မထားဘူး။ မနင်းရင် ဂီယာက ရွေ့ကို မရွေ့ဘူး။
>
> Microwave တံခါးဖွင့်ထားရင် စက်မလည်ဘူး။ ATM က ငွေမပေးခင် ကတ်ကို အရင်ပြန်ထုတ်ပေးတယ်။ USB-C ကြိုးက ဘယ်ဘက်လှည့်ထိုးထိုး ဝင်တယ်။
>
> ဒီဒီဇိုင်းတွေကို တီထွင်ခဲ့သူတွေက "လူတွေ သတိထားကြပါ" လို့ မပြောခဲ့ဘူး။ လူတွေ မေ့မှာပဲ၊ မှားမှာပဲ ဆိုတာ လက်ခံပြီး မှားလို့ကို မရအောင် လုပ်ခဲ့တာ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** "သတိထားပါ" လို့ ရေးထားပေမဲ့ ခဏခဏ မှားနေခဲ့တဲ့ အလုပ်တစ်ခုကို စက်နဲ့ တားလိုက်မှ လုံးဝ မဖြစ်တော့တာ။ ဘာအမှားလဲ၊ ဘာနဲ့ တားလိုက်လဲ။

## ဒီအခန်းပြီးရင်

- Toyota ရဲ့ poka-yoke (အမှားကာကွယ်တဲ့ ကိရိယာ) အတွေးကို နားလည်မယ်။
- တားတဲ့ poka-yoke နဲ့ သတိပေးတဲ့ poka-yoke ဘာကွာလဲ သိမယ်။
- Software, CLI, API, agent workflow တွေထဲမှာ poka-yoke ကို ဘယ်လိုထည့်မလဲ ဥပမာတွေ ရမယ်။

### 17.1 Shingo ရဲ့ အတွေး

ဂျပန် စက်မှုအင်ဂျင်နီယာ Shigeo Shingo က 1960 ခုနှစ်တွေမှာ Toyota Production System ထဲမှာ poka-yoke (ポカヨケ) ကို ဖွံ့ဖြိုးစေခဲ့တယ်။ "Poka" က မတော်တဆအမှား၊ "yoke" က ရှောင်တာ။ မူလက "baka-yoke" (လူမိုက်ကာကွယ်) လို့ ခေါ်ခဲ့ပေမဲ့ အလုပ်သမားတွေကို စော်ကားသလို ဖြစ်လို့ နာမည်ပြောင်းခဲ့တယ်။

Shingo ရဲ့ အဓိကအချက်က အမှား (error) နဲ့ ချို့ယွင်းချက် (defect) မတူဘူး ဆိုတာပါ။ အလုပ်သမားက screw တစ်ချောင်း ထည့်ဖို့ မေ့တာက အမှား။ Screw မပါတဲ့ ပစ္စည်း customer လက်ထဲ ရောက်သွားတာက ချို့ယွင်းချက်။ လူဖြစ်တဲ့အတွက် အမှားကို လုံးဝ မဖြစ်အောင် မလုပ်နိုင်ဘူး။ ဒါပေမဲ့ အမှားကို ချို့ယွင်းချက် မဖြစ်ခင် ဖမ်းနိုင်တယ်။ အဲဒါကိုလည်း နောက်ဆုံးမှ စစ်တဲ့ စစ်ဆေးရေးဌာနနဲ့ မလုပ်ဘဲ အလုပ်လုပ်တဲ့ နေရာမှာပဲ ချက်ချင်း လုပ်ရမယ်။

Swiss cheese နဲ့ပြောရရင် ပထမဆုံး ချပ်ကို ခိုင်မာအောင် လုပ်တာပါ။ အမှားကို အရင်းအမြစ်မှာပဲ ဖမ်းတာ။

### 17.2 တားသလား၊ သတိပေးသလား

Poka-yoke မှာ အဆင့်နှစ်ခု ရှိတယ်။

| | Control (တား) | Warning (သတိပေး) |
| --- | --- | --- |
| ဘာလုပ်လဲ | အမှားဖြစ်ရင် ဆက်လုပ်လို့ မရ | အမှားဖြစ်ရင် မီး ဒါမှမဟုတ် အသံနဲ့ အချက်ပြ |
| ဥပမာ | ဘရိတ်မနင်းရင် ဂီယာမရွေ့ | ခါးပတ်မပတ်ရင် အသံမြည် |
| အားသာချက် | လူ့သတိကို မမှီခို | ထူးခြားတဲ့ အခြေအနေမှာ လူ ဆုံးဖြတ်ခွင့်ရှိ |
| အားနည်းချက် | တကယ်လိုတဲ့ ခြွင်းချက်ကိုပါ တား | လျစ်လျူရှုလို့ရ (alert fatigue၊ အခန်း ၁) |

ဘယ်ဟာ ရွေးမလဲ ဆိုတာ အခန်း ၁၁ က တံခါးနဲ့ ချိန်ပါ။ Data ဖျက်တာ၊ prod deploy၊ ငွေ လို တစ်လမ်းသွားကိစ္စမှာ control ကို ဦးစားပေးပါ။ Style, warning လို နှစ်လမ်းသွားကိစ္စမှာ warning နဲ့ လုံလောက်နိုင်တယ်။

ခါးပတ်သတိပေးသံကို လူတွေ ဘာလုပ်လဲ။ ခါးပတ်ကို နောက်ကနေ ချိတ်ထားပြီး အသံကို ပိတ်ကြတယ်။ Warning poka-yoke ကို ကျော်လို့ရတယ်။ ကျော်တာ (violation၊ အခန်း ၄) တွေ့လာရင် "လူတွေ ဘာလို့ ကျော်ချင်ရတာလဲ" လို့ မေးရမယ်။

### 17.3 Shingo ရဲ့ နည်းသုံးမျိုး

| နည်း | အဓိပ္ပာယ် | ရုပ်ပိုင်းဥပမာ | Software ဥပမာ |
| --- | --- | --- | --- |
| Contact (ပုံစံထိ) | ပုံစံ ဒါမှမဟုတ် အရွယ် မကိုက်ရင် မဝင် | Diesel nozzle က ဓာတ်ဆီကားရဲ့ ဆီပေါက်ထဲ မဝင် | Type system (အခန်း ၁၆)၊ type မကိုက်ရင် pass မရ |
| Fixed-value (အရေအတွက်) | အရေအတွက် မပြည့်ရင် သိ | ပစ္စည်းတစ်ခုအတွက် screw လေးချောင်း ဗူးထဲထည့်ထား၊ ကျန်ရင် တစ်ခုခု မေ့ထား | Required field တွေ၊ checklist item အကုန် ပြည့်မှ submit ရ |
| Motion-step (အဆင့်အစဉ်) | အဆင့်အစဉ် မှားရင် ဆက်မရ | ATM မှာ ကတ်ပြန်ယူမှ ငွေထွက် | Migration run မှ deploy ရ၊ test pass မှ merge ရ |

### 17.4 Software ထဲက poka-yoke

ဖျက်ဆီးနိုင်တဲ့ action တွေအတွက်။

| အမှား | Poka-yoke |
| --- | --- |
| မှားတဲ့ repo ကို ဖျက်မိတာ | GitHub မှာ repo နာမည် ရိုက်မှ ဖျက်ရ (contact) |
| Production မှာ command မှား run မိတာ | Prod shell prompt ကို အနီရောင်နဲ့ hostname ပြ၊ prod မှာ `DELETE` လုပ်ရင် environment နာမည် ရိုက်ခိုင်း |
| `WHERE` မပါတဲ့ `UPDATE` ဒါမှမဟုတ် `DELETE` | `WHERE` မပါရင် database tool က ငြင်း (MySQL `--safe-updates`) |
| Main ကို `git push --force` လုပ်မိတာ | Branch protection နဲ့ main ကို force push ပိတ် (control) |
| Record အများကြီး တစ်ခါတည်း ဖျက်မိတာ | Record ၁,၀၀၀ ကျော်ရင် script က ရပ်ပြီး confirm တောင်း (fixed-value) |

API နဲ့ code design အတွက်။

| အမှား | Poka-yoke |
| --- | --- |
| Argument အစဉ်မှား ခေါ်တာ (`transfer(to, from, amount)`) | Named parameter ဒါမှမဟုတ် object (`transfer({from, to, amount})`)၊ `from` နဲ့ `to` ကို type မတူအောင် |
| ငွေကို float နဲ့ တွက်တာ | `Money` type (integer cents နဲ့ currency)၊ float လက်မခံ |
| Unit မှားတာ (Mars Climate Orbiter၊ အခန်း ၁၃) | `Newtons(4.45)` နဲ့ `PoundForce(1)` ကို type မတူအောင်ထားပြီး ပြောင်းတာကို အလိုအလျောက် |
| Config key spelling မှားတာ | Config ကို schema နဲ့ validate၊ မသိတဲ့ key ကို ငြင်း |
| Init မလုပ်ဘဲ သုံးတာ | Constructor ကနေပဲ ဖန်တီးလို့ရ၊ builder pattern |

Workflow အတွက်။

| အမှား | Poka-yoke |
| --- | --- |
| Test fail နေပေမဲ့ merge လုပ်တာ | Required status check (အခန်း ၂၅) |
| Secret ကို commit လုပ်မိတာ | Pre-commit hook နဲ့ secret scanner (အခန်း ၂၇) |
| Environment variable အသစ် မထည့်ဘဲ deploy လုပ်တာ | App စတက်ချိန် required config စစ်၊ မရှိရင် boot မတက် (fail fast) |
| Migration မ run ဘဲ deploy လုပ်တာ | Deploy script ထဲမှာ migration ကို အဆင့်တစ်ခုအဖြစ် ထည့် (motion-step) |

### 17.5 Code agent အတွက် poka-yoke

Agent ကို "ဒါ မလုပ်ပါနဲ့" ဆိုတဲ့ instruction နဲ့ ထိန်းတာက warning poka-yoke ပါ။ Agent က လျစ်လျူရှုနိုင်တယ်၊ context ရှည်လာရင် မေ့နိုင်တယ် (အခန်း ၄ က lapse)။ Control poka-yoke ကတော့ ဒီလိုပါ။

| လိုချင်တာ | Warning (instruction) | Control (စက်က တား) |
| --- | --- | --- |
| Production ကို မထိစေချင် | "Prod မထိပါနဲ့" | Agent ရဲ့ environment မှာ prod credential မရှိ |
| ဖိုင်တချို့ကို မပြင်စေချင် | "Migration ဖိုင် မပြင်ပါနဲ့" | ဒီ path ကို write လုပ်ရင် hook က ငြင်း |
| Test ကို မဖျက်စေချင် | "Test မဖျက်ပါနဲ့" | Test အရေအတွက် လျော့ရင် CI fail |
| `rm -rf` မ run စေချင် | "အန္တရာယ်ရှိတဲ့ command မ run ပါနဲ့" | Permission deny list၊ sandbox |
| Main ကို တိုက်ရိုက် push မလုပ်စေချင် | "Branch သုံးပါ" | Branch protection |
| Type ignore မထည့်စေချင် | "Suppress မလုပ်ပါနဲ့" | Lint rule နဲ့ ban (အခန်း ၁၆) |

စည်းမျဉ်းက ရိုးရိုးလေးပါ။ အရေးကြီးတဲ့ rule ကို instruction တစ်ခုတည်းနဲ့ မထိန်းပါနဲ့၊ control တစ်ခု ထည့်ပါ။ (ဒါကို အခန်း ၄၂ မှာ rule, guardrail, automation ဆိုပြီး ပြန်ကြည့်ပါမယ်။)

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent instruction ထဲမှာ ရေးထားပေမဲ့ agent က ချိုးသွားတဲ့ rule တစ်ခု၊ ပြီးမှ hook ဒါမှမဟုတ် permission နဲ့ ပြောင်းတားလိုက်တာ။ ဘာ rule လဲ၊ control ကို ဘယ်လို ထည့်လိုက်လဲ။

### 17.6 Poka-yoke ရဲ့ ကန့်သတ်ချက်

Control က တကယ်လိုတဲ့ ကိစ္စ (အရေးပေါ် prod fix လို) ကိုပါ တားနိုင်တယ်။ ဒါကြောင့် break-glass လမ်း (မှတ်တမ်းတင်ပြီး ကျော်လို့ရတဲ့လမ်း) ထားပါ။ ဒါပေမဲ့ ကျော်တိုင်း မှတ်ထားပြီး ပြန်စစ်ပါ။

Poka-yoke က အလုပ်ကို နှေးစေရင် လူတွေ ကျော်နည်း ရှာကြမယ် (ခါးပတ်ကို နောက်ကနေ ချိတ်သလို)။ မှန်တဲ့လမ်းက အလွယ်ဆုံးလမ်း ဖြစ်နေရမယ်။

Poka-yoke က ကြိုမြင်နိုင်တဲ့ အမှားကိုပဲ ဖမ်းတယ်။ မမြင်ဖူးတဲ့ အမှားအတွက် တခြားအလွှာ လိုတယ်။

နောက်ဆုံး poka-yoke ကို ယုံလွန်းရင် "စက်က တားမှာပဲ" ဆိုပြီး ပေါ့လာနိုင်တယ်။ အခန်း ၂ က CrowdStrike မှာ validator ရှိလို့ staged rollout မလိုဘူးလို့ ထင်ခဲ့တာ ဒီလိုပါပဲ။

### 17.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| ဖျက်ဆီးနိုင်တဲ့ action | Break-glass process၊ audit log | Prod access ကို လူနည်းနည်းပဲ | Agent မှာ prod credential မထား |
| Code | Domain type library၊ linter custom rule | Money, ID type | Agent ကို domain type သုံးခိုင်း |
| Workflow | Branch protection၊ required check၊ deploy pipeline | Pre-commit hook၊ CI | Hook၊ permission deny list၊ sandbox |
| ကျော်တာ | Exception ကို review၊ metric နဲ့ ကြည့် | Retro မှာ "ဘာလို့ ကျော်လဲ" | ကိုယ်တိုင် ကျော်ချင်လာရင် rule ကို ပြန်စဉ်းစား |

## မှတ်ထားရန်

- Poka-yoke ဆိုတာ "သတိထား" လို့ မပြောဘဲ မှားလို့မရအောင် ဒီဇိုင်းဆွဲတာပါ။ အမှားကို အရင်းအမြစ်မှာပဲ ဖမ်းပါ။
- Control (တား) နဲ့ warning (သတိပေး) ရှိတယ်။ တစ်လမ်းသွားကိစ္စမှာ control ကို ဦးစားပေးပါ။
- နည်းသုံးမျိုးက contact (ပုံစံ)၊ fixed-value (အရေအတွက်)၊ motion-step (အဆင့်အစဉ်)။
- Agent instruction က warning သာ ဖြစ်တယ်။ အရေးကြီးတာကို credential မထားတာ၊ hook၊ branch protection၊ permission လို control နဲ့ ထိန်းပါ။
- Break-glass လမ်း ထားပါ။ မှန်တဲ့လမ်းကို အလွယ်ဆုံး ဖြစ်အောင် လုပ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ပြီးခဲ့တဲ့ ခြောက်လအတွင်း ကိုယ် (ဒါမှမဟုတ် agent) လုပ်ခဲ့တဲ့ slip ဒါမှမဟုတ် lapse (အခန်း ၄) သုံးခု ရွေးပါ။
2. တစ်ခုချင်းအတွက် poka-yoke တစ်ခု ဒီဇိုင်းဆွဲပါ။ Control ဖြစ်နိုင်ရင် control ကို ရွေးပါ။
3. အလွယ်ဆုံး တစ်ခုကို ဒီအပတ်ထဲ ထည့်ပါ (prompt အရောင်၊ pre-commit hook၊ required config check၊ agent permission deny)။
4. ကိုယ့် agent instruction file ကို ဖတ်ပြီး control နဲ့ အစားထိုးလို့ရမယ့် rule သုံးခု ရွေးပါ။
## Sources

- Shingo, S. (1986). *Zero Quality Control: Source Inspection and the Poka-yoke System*. Productivity Press.
- Wikipedia. [Poka-yoke](https://en.wikipedia.org/wiki/Poka-yoke)။
- Norman, D. (2013). *The Design of Everyday Things* (Revised ed.). Basic Books. (Forcing functions)
