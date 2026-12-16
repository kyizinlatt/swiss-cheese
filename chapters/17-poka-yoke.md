# အခန်း ၁၇ — Poka-yoke: အမှား လုပ်လို့ မရအောင် ဒီဇိုင်းဆွဲခြင်း

![Chapter 17 illustration](../assets/chapter-17-poka-yoke.png)

> — ကား အော်တို ဂီယာ ကို P (park) ကနေ D (drive) ကို ပြောင်းဖို့ ဘရိတ် ကို နင်းထား မှ ရတယ်။ ဘယ်သူ မှ "ဂီယာ မပြောင်းခင် ဘရိတ် နင်းပါ" လို့ သတိပေး စာ မကပ် ထားဘူး။ မနင်းရင် ဂီယာ က **ရွေ့ မရ** ပဲ။
>
> Microwave တံခါး ဖွင့်ထားရင် စက် မလည် ဘူး။ ATM က ငွေ မပေးခင် ကတ် ကို အရင် ပြန်ထုတ် ပေးတယ်။ USB-C ကြိုး က ဘယ်ဘက် လှည့် ထိုး ထိုး ရ တယ်။
>
> ဒီ ဒီဇိုင်း တွေ ကို တီထွင် ခဲ့ တဲ့ သူ တွေ က "လူ တွေ သတိ ထား ကြ ပါ" လို့ မပြော ခဲ့ ဘူး။ "လူ တွေ မေ့ မှာ ပဲ၊ မှား မှာ ပဲ" လို့ လက်ခံ ပြီး **မှား လို့ မရ အောင်** လုပ် ခဲ့ တာ။

## ဒီအခန်းပြီးရင်

- Toyota ရဲ့ **poka-yoke** (အမှား ကာကွယ် ကိရိယာ) အတွေး ကို နားလည် မယ်။
- **တားတဲ့** poka-yoke နဲ့ **သတိပေး တဲ့** poka-yoke ကွာခြား ချက် သိမယ်။
- Software, CLI, API, agent workflow ထဲ မှာ poka-yoke ကို ဘယ်လို ထည့် မလဲ ဥပမာ တွေ ရမယ်။

### 17.1 Shingo ရဲ့ အတွေး

ဂျပန် စက်မှု အင်ဂျင်နီယာ **Shigeo Shingo** က Toyota Production System မှာ **poka-yoke** (ポカヨケ) ကို 1960 ခုနှစ် များ မှာ ဖွံ့ဖြိုး စေ ခဲ့ တယ်။ "Poka" က မတော်တဆ အမှား၊ "yoke" က ရှောင်ခြင်း။ (မူလ က "baka-yoke" — "လူ မိုက် ကာကွယ်" — လို့ ခေါ် ခဲ့ ပေမဲ့ အလုပ်သမား တွေ ကို စော်ကား သလို ဖြစ် လို့ နာမည် ပြောင်း ခဲ့ တယ်။)

Shingo ရဲ့ အဓိက အချက် —

- **အမှား** (error) နဲ့ **ချို့ယွင်း ချက်** (defect) ကွာ တယ်။ အလုပ်သမား က screw တစ်ချောင်း ထည့် ဖို့ မေ့ တာ က အမှား။ Screw မပါ တဲ့ ပစ္စည်း customer ဆီ ရောက် သွား တာ က ချို့ယွင်း ချက်။
- **အမှား ကို လုံးဝ မဖြစ် အောင် မလုပ် နိုင် ဘူး** (လူ ဖြစ် လို့)။ ဒါပေမဲ့ အမှား က **ချို့ယွင်း ချက် မဖြစ် ခင်** ဖမ်း နိုင် တယ်။
- ဒါကို **စစ်ဆေး ရေး ဌာန** (နောက်ဆုံး မှ စစ်) နဲ့ မလုပ် ဘဲ **အလုပ် လုပ် တဲ့ နေရာ မှာ ပဲ** ချက်ချင်း လုပ်။

ဒါ က Swiss cheese ရဲ့ ပထမ ဆုံး ချပ် ကို ခိုင်မာ အောင် လုပ် တာ ပါ — **အမှား ကို အရင်းအမြစ် မှာ ပဲ** ဖမ်း။

### 17.2 တား သလား၊ သတိပေး သလား

Poka-yoke မှာ အဆင့် နှစ်ခု ရှိ တယ် —

| | **Control** (တား) | **Warning** (သတိပေး) |
| --- | --- | --- |
| ဘာ လုပ် လဲ | အမှား ဖြစ် ရင် ဆက် မလုပ် နိုင် | အမှား ဖြစ် ရင် အချက်ပြ (မီး, အသံ) |
| ဥပမာ | ဘရိတ် မနင်း ရင် ဂီယာ မရွေ့ | ထိုင်ခုံ ခါးပတ် မပတ် ရင် အသံ မြည် |
| အားသာ ချက် | လူ့ သတိ ကို မမှီခို | ထူးခြား တဲ့ အခြေအနေ မှာ လူ ဆုံးဖြတ် ခွင့် |
| အားနည်း ချက် | တကယ် လို တဲ့ ခြွင်းချက် ကို လည်း တား | လျစ်လျူ ရှု လို့ ရ (alert fatigue, အခန်း ၁) |

**ဘယ် ဟာ ရွေး မလဲ** — အခန်း ၁၁ ရဲ့ တံခါး နဲ့ ချိန် —

- **တစ်လမ်းသွား** (data ဖျက်, prod deploy, ငွေ) → **Control** ဦးစား ပေး။
- **နှစ်လမ်းသွား** (style, warning) → **Warning** လုံလောက် နိုင် တယ်။

ခါးပတ် သတိပေး သံ ကို လူ တွေ ဘာ လုပ် လဲ — ခါးပတ် ကို နောက် ကနေ ချိတ် ထား ပြီး အသံ ကို ပိတ် တယ်။ Warning poka-yoke ကို **ကျော်** လို့ ရ တယ်။ Violation (အခန်း ၄) ဖြစ် လာ ရင် "ဘာလို့ လူ တွေ ကျော် ချင် ရ တာ လဲ" မေး ရ မယ်။

### 17.3 Shingo ရဲ့ နည်း သုံးမျိုး

| နည်း | အဓိပ္ပာယ် | ရုပ်ပိုင်း ဥပမာ | Software ဥပမာ |
| --- | --- | --- | --- |
| **Contact** (ပုံစံ ထိ) | ပုံစံ / အရွယ် မကိုက် ရင် မဝင် | Diesel nozzle က ဓာတ်ဆီ ကား ပေါက် ထဲ မဝင် | Type system (အခန်း ၁၆) — မကိုက် တဲ့ type ကို pass မရ |
| **Fixed-value** (အရေအတွက်) | အရေအတွက် မပြည့် ရင် သိ | ပစ္စည်း တစ်ခု အတွက် screw ၄ ချောင်း ဗူး ထဲ ထည့် ထား၊ ကျန် ရင် တစ်ခုခု မေ့ | Required field, checklist item အကုန် ✓ မှ submit ရ |
| **Motion-step** (အဆင့် အစဉ်) | အဆင့် အစဉ် မှား ရင် ဆက် မရ | ATM — ကတ် ပြန်ယူ မှ ငွေ ထွက် | Migration run မှ deploy ရ, test pass မှ merge ရ |

### 17.4 Software ထဲ က poka-yoke

**Destructive action** —

| အမှား | Poka-yoke |
| --- | --- |
| မှား တဲ့ repo ကို ဖျက် | GitHub — repo နာမည် ကို ရိုက် မှ ဖျက် ရ (contact) |
| Production မှာ command မှား run | Prod shell prompt ကို အနီ ရောင် + hostname, prod မှာ `DELETE` ဆိုရင် environment နာမည် ရိုက် ခိုင်း |
| `WHERE` မပါ တဲ့ `UPDATE` / `DELETE` | Database tool က `WHERE` မပါ ရင် ငြင်း (MySQL `--safe-updates`) |
| `git push --force` main ကို | Branch protection — main ကို force push ပိတ် (control) |
| Record အများကြီး တစ်ခါ တည်း ဖျက် | Script က record ၁၀၀၀ ကျော် ရင် ရပ် ပြီး confirm (fixed-value) |

**API / code design** —

| အမှား | Poka-yoke |
| --- | --- |
| Function ကို argument အစဉ် မှား ခေါ် (`transfer(to, from, amount)`) | Named parameter / object (`transfer({from, to, amount})`), `from` နဲ့ `to` ကို type မတူ အောင် |
| ငွေ ကို float နဲ့ တွက် | `Money` type (integer cents + currency) — float လက်မခံ |
| Unit မှား (Mars Climate Orbiter, အခန်း ၁၃) | `Newtons(4.45)` vs `PoundForce(1)` — type မတူ, အလိုအလျောက် ပြောင်း |
| Config key spelling မှား | Config ကို schema နဲ့ validate — မသိ တဲ့ key ကို ငြင်း |
| Init မလုပ် ဘဲ သုံး | Constructor မှ ပဲ ဖန်တီး ရ, builder pattern |

**Workflow** —

| အမှား | Poka-yoke |
| --- | --- |
| Test fail ပေမဲ့ merge | Required status check (အခန်း ၂၅) |
| Secret ကို commit | Pre-commit hook + secret scanner (အခန်း ၂၇) |
| Environment variable အသစ် မထည့် ဘဲ deploy | App start ချိန် required config စစ်, မရှိ ရင် boot မတက် (fail fast) |
| Migration မ run ဘဲ deploy | Deploy script ထဲ migration ကို အဆင့် အဖြစ် ထည့် (motion-step) |

### 17.5 Code agent အတွက် poka-yoke

Agent ကို **instruction** ("ဒါ မလုပ် ပါ နဲ့") နဲ့ ထိန်း တာ က **warning** poka-yoke ပါ — agent က လျစ်လျူ ရှု နိုင် တယ်, context ရှည် ရင် မေ့ နိုင် တယ် (အခန်း ၄ ရဲ့ lapse)။ **Control** poka-yoke က —

| လိုချင် တာ | Warning (instruction) | Control (စက် က တား) |
| --- | --- | --- |
| Production ကို မထိ | "Prod မထိ ပါ နဲ့" | Agent ရဲ့ environment မှာ prod credential **မရှိ** |
| ဖိုင် အချို့ ကို မပြင် | "Migration ဖိုင် မပြင် ပါ နဲ့" | Hook က ဒီ path ကို write ရင် ငြင်း |
| Test ကို မဖျက် | "Test မဖျက် ပါ နဲ့" | CI က test အရေအတွက် လျော့ ရင် fail |
| `rm -rf` မ run | "အန္တရာယ်ရှိ command မ run" | Permission deny list, sandbox |
| Main ကို တိုက်ရိုက် push မလုပ် | "Branch သုံး ပါ" | Branch protection |
| Type ignore မထည့် | "Suppress မလုပ် ပါ နဲ့" | Lint rule က ban (အခန်း ၁၆) |

**စည်းမျဉ်း** — အရေးကြီး တဲ့ rule ကို instruction **တစ်ခု တည်း** နဲ့ မထိန်း နဲ့။ Control တစ်ခု ထည့်။ (ဒါကို အခန်း ၄၂ မှာ "rule vs guardrail vs automation" အဖြစ် ပြန် ကြည့် မယ်။)

### 17.6 Poka-yoke ရဲ့ ကန့်သတ်ချက်

- **ခြွင်းချက် ကို တား** — Control က တကယ် လို တဲ့ ကိစ္စ (အရေးပေါ် prod fix) ကို လည်း တား နိုင် တယ်။ **Break-glass** လမ်း (မှတ်တမ်း တင် ပြီး ကျော် နိုင် တဲ့ လမ်း) ထား — ဒါပေမဲ့ ကျော် တိုင်း မှတ်, ပြန် စစ်။
- **ကျော် ချင် စိတ်** — Poka-yoke က အလုပ် ကို နှေး စေ ရင် လူ တွေ ကျော် နည်း ရှာ မယ် (ခါးပတ် ကို နောက် က ချိတ်)။ Poka-yoke က **မှန် တဲ့ လမ်း ကို အလွယ်ဆုံး** ဖြစ် စေ ရ မယ်။
- **အမှား အားလုံး ကို မဖမ်း** — Poka-yoke က ကြိုမြင် နိုင် တဲ့ အမှား ကို ပဲ ဖမ်း တယ်။ မမြင် ဖူး တဲ့ အမှား အတွက် တခြား အလွှာ လို တယ်။
- **Poka-yoke ကို ယုံ လွန်း** — "စက် က တား မှာ ပဲ" လို့ ထင် ပြီး ပေါ့ လာ နိုင် တယ် (အခန်း ၂ ရဲ့ CrowdStrike — validator ရှိ လို့ staged rollout မလို ဘူး လို့ ထင်)။

### 17.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Destructive action | Break-glass process, audit log | Prod access ကို လူ နည်းနည်း | Agent မှာ prod credential မထား |
| Code | Domain type library, linter custom rule | Money/ID type | Agent ကို domain type သုံး ခိုင်း |
| Workflow | Branch protection, required check, deploy pipeline | Pre-commit hook, CI | Hook, permission deny list, sandbox |
| ကျော် ခြင်း | Exception ကို review, metric | "ဘာလို့ ကျော် လဲ" retro | ကိုယ် ကျော် ချင် ရင် rule ကို ပြန် စဉ်းစား |

## မှတ်ထားရန်

- **Poka-yoke** — "သတိ ထား" မဟုတ် ဘဲ **မှား လို့ မရ** အောင် ဒီဇိုင်း ဆွဲ။ အမှား ကို အရင်းအမြစ် မှာ ပဲ ဖမ်း။
- **Control** (တား) vs **warning** (သတိပေး)။ တစ်လမ်းသွား မှာ control ဦးစား ပေး။
- နည်း သုံးမျိုး — contact (ပုံစံ), fixed-value (အရေအတွက်), motion-step (အဆင့် အစဉ်)။
- Agent instruction က warning ပဲ။ အရေးကြီး တာ ကို control (credential မထား, hook, branch protection, permission) နဲ့ ထိန်း။
- Break-glass ထား၊ မှန် တဲ့ လမ်း ကို အလွယ်ဆုံး ဖြစ် အောင်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ပြီး ခဲ့ တဲ့ ၆ လ အတွင်း ကိုယ် (ဒါမှမဟုတ် agent) လုပ် ခဲ့ တဲ့ **slip / lapse** (အခန်း ၄) ၃ ခု ကို ရွေး ပါ။
2. တစ်ခု ချင်း အတွက် poka-yoke တစ်ခု ဒီဇိုင်း ဆွဲ ပါ — control ဖြစ် နိုင် ရင် control။
3. အလွယ် ဆုံး တစ်ခု ကို ဒီ အပတ် ထဲ ထည့် ပါ (prompt အရောင်, pre-commit hook, required config check, agent permission deny)။
4. ကိုယ့် agent instruction file ကို ဖတ် ပြီး "ဒီ rule ကို control နဲ့ အစားထိုး လို့ ရ လား" ဆိုတဲ့ rule ၃ ခု ကို ရွေး ပါ။

## Sources

- Shingo, S. (1986). *Zero Quality Control: Source Inspection and the Poka-yoke System*. Productivity Press.
- Wikipedia. [Poka-yoke](https://en.wikipedia.org/wiki/Poka-yoke)။
- Norman, D. (2013). *The Design of Everyday Things* (Revised ed.). Basic Books. (Forcing functions)
