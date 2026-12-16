# အခန်း ၁၄ — Scope creep နဲ့ prior art ရှာခြင်း

![Chapter 14 illustration](../assets/chapter-14-prior-art.png)

> — Task က "Login page မှာ 'Password မေ့သွားပြီ' link ထည့်ပါ"။
>
> Agent က link ထည့်တယ်။ ပြီးတော့ "ကူညီချင်လို့" password reset email template အသစ် ရေးတယ်၊ email ပို့တဲ့ service ကို refactor လုပ်တယ်၊ rate limiting ထည့်တယ်၊ password strength meter ထည့်တယ်၊ နောက် dependency သုံးခု ထည့်တယ်။ Diff က ဖိုင် ၂၃ ခု။
>
> Review လုပ်တဲ့ သူ က ပင်ပန်းပြီး "looks good" နှိပ်တယ် (အခန်း ၁)။ နောက် တစ်ပတ် ကြာမှ သိရတာ — codebase ထဲ မှာ password reset flow က **ရှိပြီးသား** ပါ။ Settings page အောက် မှာ။ Link တစ်ခု ပဲ လိုခဲ့တာ။ အခု reset flow နှစ်ခု ရှိနေပြီ၊ email template နှစ်ခု၊ rate limit logic နှစ်ခု။

## ဒီအခန်းပြီးရင်

- **Scope creep** (အလုပ် နယ်ပယ် တဖြည်းဖြည်း ကျယ်လာခြင်း) က ဘယ်လို အမှား တွေ ဖြစ်စေလဲ မြင်မယ်။
- **Prior art** (ရှိပြီးသား အဖြေ) ကို မဆောက်ခင် ရှာဖို့ ဘာလို့ အရေးကြီးလဲ နားလည်မယ်။
- Code agent ခေတ် မှာ ဒီ ပြဿနာ နှစ်ခု ပို ဆိုးလာ ပုံ နဲ့ ကာကွယ်နည်း သိမယ်။

### 14.1 Scope creep — တစ်ခု ပဲ ထပ်ထည့်မယ်

**Scope creep** ဆိုတာ project ရဲ့ နယ်ပယ် က **တရားဝင် ဆုံးဖြတ်ချက် မရှိဘဲ** တဖြည်းဖြည်း ကျယ်လာတာ။

အိမ် ပြင်တဲ့ အခါ ဥပမာ — မီးဖိုချောင် ကြမ်းပြင် ပြင်မယ်။ ကြမ်းပြင် ပြင်ရင်း "ဒီ ကြိုး ဟောင်း တွေ လည်း လဲလိုက်မယ်"။ ကြိုး လဲရင်း "နံရံ ကို လည်း ဆေးသုတ်မယ်"။ ဆေးသုတ်ရင်း "ဗီရို ကို လည်း ပြောင်းမယ်"။ တစ်ပတ် အလုပ် က နှစ်လ ဖြစ်သွားတယ်၊ ဘတ်ဂျက် သုံးဆ။

ဆုံးဖြတ်ချက် **တစ်ခုချင်း** က ဆီလျော် ပါတယ်။ ပြဿနာ က **စုစုပေါင်း** ကို ဘယ်သူ မှ မဆုံးဖြတ် ခဲ့ဘူး။

**ဘာလို့ အမှား ဖြစ်စေလဲ** —

| Scope ကျယ်ရင် | အမှား နဲ့ ဆက်စပ်ပုံ |
| --- | --- |
| Diff ကြီး | Review အရည်အသွေး ကျ (အခန်း ၁ — ၅၀၀ စာကြောင်း "looks good") |
| ပြောင်းလဲမှု များ | အပြန်အလှန် သက်ရောက်မှု များ၊ blast radius ကြီး (အခန်း ၄) |
| Plan မှာ မပါ | Design review, pre-mortem မဖြတ် ခဲ့ (အခန်း ၉–၁၀) |
| Test မှာ မပါ | Acceptance criteria မှာ မပါ ဆိုတော့ test လည်း မရှိ (အခန်း ၁၃) |
| ပြန်ရုတ် ရ ခက် | အသေး ၁၀ ခု ရောနေရင် တစ်ခု ကို ပဲ ပြန်ရုတ် ဖို့ ခက် |
| အချိန် ကုန် | Deadline နီး → ပင်ပန်း (အခန်း ၃) → violation (အခန်း ၄) |

### 14.2 Scope creep ရဲ့ ပုံစံ တွေ

- **"ကျွန်တော် ဒီ နား ရောက်နေတုန်း"** — ဖိုင် တစ်ခု ပြင်ရင်း ဘေးက code ကို "သန့်ရှင်း" လုပ်တယ်။ Refactor + feature + bug fix ကို PR တစ်ခု ထဲ ရော။
- **"Customer က ဒါ လည်း လိုချင် မှာ"** — မတောင်းဘဲ ကြိုတင် ဆောက်။ (YAGNI — "You Aren't Gonna Need It"။)
- **"Second-system effect"** — Fred Brooks က *The Mythical Man-Month* (1975) မှာ ဖော်ပြ ခဲ့တယ်။ ပထမ system ကို သတိ ထား ပြီး ရိုးရှင်း အောင် ဆောက်တယ်။ ဒုတိယ system ကျ ပထမ တုန်း က ချန်ထား ခဲ့တဲ့ idea အားလုံး ကို ထည့်ပြီး ရှုပ်ထွေး လွန်း သွားတယ်။
- **Gold plating** — လိုအပ် တာ ထက် ပို ပြီးပြည့်စုံ အောင် လုပ်။ Edge case ရာချီ ကို handle လုပ် ပေမဲ့ user တစ်ယောက် မှ မကြုံ ဘူး။

### 14.3 Agent နဲ့ scope creep

Code agent တွေ က scope creep ကို **အထူး** ဖြစ်စေ တတ်တယ် —

- **"ကူညီ" ချင်တယ်** — Agent တွေ ကို "helpful" ဖြစ်အောင် train ထားလို့ မတောင်း တာ ကို ထပ်လုပ် ပေးတတ်တယ်။
- **ကုန်ကျ စရိတ် မခံစား ရ** — လူ developer က ဖိုင် ၂၃ ခု ပြင် ရင် ပင်ပန်း တယ်၊ "ဒါ လို လို့လား" လို့ အလိုလို မေးမိ တယ်။ Agent အတွက် ဖိုင် ၂ ခု နဲ့ ၂၃ ခု ကွာ မှု နည်း တယ်။
- **Codebase ကို အပြည့် မသိ** — ရှိပြီးသား feature ကို မတွေ့ ဘဲ အသစ် ဆောက် (ပွဲဦး scene)။
- **Test pass ဖို့ နယ်ပယ် ကျော်** — Test fail ရင် test ရဲ့ ဘေးက code ကို ပြင်တယ်၊ အဲဒီ ကနေ ဆက်ပြင်တယ်… (အခန်း ၁၉)

**ကာကွယ်နည်း** —

1. **Non-goals ကို ရှင်းရှင်း ပေး** (အခန်း ၇) — "Link ကို ပဲ ထည့်ပါ။ Email, rate limit, password policy ကို မထိပါနဲ့"။
2. **ထိခွင့် ရှိတဲ့ ဖိုင် ကို ကန့်သတ်** — "ဒီ ဖိုင် နှစ်ခု ပဲ ပြင်ခွင့် ရှိတယ်။ တခြား ဖိုင် ပြင်ဖို့ လိုရင် ရပ်ပြီး မေးပါ"။
3. **Diff size ကို စစ်** — Agent ပြီးတာ နဲ့ `git diff --stat` ကြည့်။ မျှော်လင့် ထား တာ ထက် ဖိုင် များ နေရင် ဘာ ကြောင့် လဲ မေး။
4. **"ရှာတွေ့ ခဲ့ပေမဲ့ မပြင် ခဲ့တာ" ကို ရေး ခိုင်း** — Agent က ဘေးက ပြဿနာ တွေ့ ရင် ပြင် မယ့် အစား စာရင်း ပေး ခိုင်း။ ကိုယ် က ticket သီးခြား ဖွင့်။
5. **တစ်ခု ပြီး တစ်ခု** — Feature, refactor, bug fix ကို PR / commit သီးခြား။ အခန်း ၁၅ ရဲ့ small batches။

### 14.4 Prior art — ရှိပြီးသား ကို အရင် ရှာ

**Prior art** ဆိုတာ patent ဥပဒေ က စကား — တီထွင်မှု မတိုင်ခင် ရှိပြီးသား အရာ။ Software မှာ —

- **Codebase အတွင်း** — ဒီ function / feature / pattern ရှိပြီး သား လား။
- **Organization အတွင်း** — တခြား team က ဆောက် ပြီး သား လား။ (အခန်း ၁၀ ရဲ့ RFC process က ဒါ ကို ဖမ်းတယ်။)
- **Ecosystem** — Library, framework feature, platform service ရှိပြီး သား လား။
- **ကိုယ့် ရာဇဝင်** — ဒါကို အရင်က ကြိုးစား ပြီး **တမင် ဖယ်ရှား** ခဲ့ ဖူး လား။

နောက်ဆုံး တစ်ခု က အရေး အကြီးဆုံး ပါ။ ကိုယ် (ဒါမှမဟုတ် ကိုယ့် team) က တစ်ခု ကို ဆောက်ပြီး ပြဿနာ ရှိလို့ ဖြုတ် ခဲ့ ရင် — ၆ လ နောက် developer အသစ် (ဒါမှမဟုတ် agent) က "ဒါ မရှိ ဘူး၊ ဆောက် လိုက်မယ်" လို့ ပြန်ဆောက် နိုင်တယ်။ ဒါကြောင့် **do-not-rebuild list** (ပြန်မဆောက်ရ စာရင်း) — ဘာ ကို ဘာလို့ ဖြုတ် ခဲ့ လဲ — ကို မြင်သာ တဲ့ နေရာ မှာ ထား။ (ADR ရဲ့ Superseded status လည်း ဒီ အလုပ် လုပ်တယ်။)

### 14.5 Chesterton ရဲ့ ခြံစည်းရိုး

စာရေးဆရာ G. K. Chesterton (1929) ရဲ့ ပုံပြင် —

> လမ်း ပေါ် မှာ ခြံစည်းရိုး တစ်ခု ရှိတယ်။ ပြုပြင် ရေး သမား တစ်ယောက် က "ဒါ ဘာ အသုံး မှ မဝင် ဘူး၊ ဖြုတ် လိုက်မယ်" ဆိုတယ်။ ပညာရှိ ပြုပြင် ရေး သမား က ပြောတယ် — "ဒါ ဘာ အတွက် ထား လဲ မသိ ရင် မဖြုတ် ပါနဲ့။ သွား ရှာ ပါ။ ဘာ အတွက် လဲ သိ ပြီး မှ ဖြုတ် ချင် သေး ရင် ဖြုတ် လို့ ရ တယ်"။

ဒါက prior art ရဲ့ ပြောင်းပြန် ပါ — **ရှိပြီး သား ကို မသိ ဘဲ ဖြုတ်** တာ။ အခန်း ၁၀ ရဲ့ ပွဲဦး scene (queue ကို ဖြုတ် လိုက် တာ) က Chesterton ရဲ့ ခြံစည်းရိုး ပါ။

ပွဲဦး scene နဲ့ ပေါင်း ကြည့်ရင် အမှား နှစ်မျိုး —

| | ရှိပြီး သား ကို မသိ | |
| --- | --- | --- |
| **ထပ်ဆောက်** | Prior art မရှာ — duplicate | Password reset flow နှစ်ခု |
| **ဖြုတ်** | Chesterton's fence — အကြောင်း မသိ | Queue ဖြုတ် လို့ database ပြို |

နှစ်ခု လုံး ရဲ့ ဖြေရှင်း နည်း က **မလုပ်ခင် ရှာ**။

### 14.6 ဘယ်လို ရှာမလဲ

| ရှာ ရမယ့် နေရာ | နည်း |
| --- | --- |
| Codebase | Keyword search (`grep`, IDE search) — feature နာမည်, UI text, route, table နာမည် |
| Plan / ADR / shipped index | "ဒါ ဆောက် ပြီး ပြီ လား၊ ဖြုတ် ခဲ့ ဖူး လား" |
| Git history | `git log -S "keyword"` — ဒီ code ဘယ်တုန်း က ပေါ်/ပျောက် လဲ |
| Docs | Framework / platform documentation — built-in feature ရှိ လား |
| Package registry | ရှိပြီး သား library (ဒါပေမဲ့ dependency ရဲ့ ကုန်ကျ စရိတ် ကို ချိန်) |
| လူ | "ဒါ ကို ဘယ်သူ သိ လဲ" — Slack, team |

**Agent ကို အရင် ရှာ ခိုင်း** —

```text
Code မရေး ခင် —
1. ဒီ feature (ဒါမှမဟုတ် ဆင်တူ) codebase ထဲ ရှိပြီး သား လား ရှာ ပါ။
2. docs/ နဲ့ plan ထဲ မှာ ဒါ နဲ့ ဆိုင် တဲ့ ဆုံးဖြတ်ချက် (ADR, do-not-rebuild) ရှိ လား ကြည့် ပါ။
3. တွေ့ ခဲ့ တာ နဲ့ ဘယ် ဖိုင် တွေ ပြင်မယ် ဆိုတာ ကို အရင် ပြော ပါ။
```

Agent တွေ က codebase ရှာ တဲ့ အလုပ် ကို ကောင်းကောင်း လုပ် နိုင် တယ် — **ခိုင်း မှ** ပဲ။ မခိုင်း ရင် ချက်ချင်း ရေး တော့ တာ ပဲ။

### 14.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Scope ထိန်း | Change request process, PM | Non-goals, "v2 မှ" list | Non-goals ကို prompt ထဲ, ထိခွင့် ရှိ ဖိုင် ကန့်သတ် |
| Prior art | Internal catalog, RFC, architecture review | Tech lead က သိ | Agent ကို အရင် ရှာ ခိုင်း, shipped index |
| Do-not-rebuild | ADR superseded, deprecation docs | README မှာ | Plan file ထိပ် မှာ (agent မြင် အောင်) |
| အန္တရာယ် | Team ကြား duplicate | အမြန် လို့ မရှာ | Agent က မရှာ ဘဲ ဆောက် |

## မှတ်ထားရန်

- **Scope creep** — ဆုံးဖြတ်ချက် တစ်ခုချင်း ဆီလျော် ပေမဲ့ စုစုပေါင်း ကို ဘယ်သူ မှ မဆုံးဖြတ်။ Diff ကြီး၊ review ညံ့၊ blast radius ကြီး။
- Agent က "ကူညီ" ချင် လို့ scope ကျော် တတ်တယ်။ Non-goals, ဖိုင် ကန့်သတ်, diff stat စစ်, "တွေ့ ပေမဲ့ မပြင်" စာရင်း။
- **Prior art** — codebase, organization, ecosystem, ကိုယ့် ရာဇဝင် ကို မဆောက် ခင် ရှာ။
- **Do-not-rebuild list** — တမင် ဖြုတ် ခဲ့ တာ ကို မြင်သာ တဲ့ နေရာ မှာ ထား။
- **Chesterton's fence** — ဘာ အတွက် လဲ မသိ ရင် မဖြုတ် နဲ့။
- Agent ကို code မရေး ခင် ရှာ ခိုင်း။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် နောက်ဆုံး PR (ဒါမှမဟုတ် agent ရဲ့ change) ၅ ခု ကို ဖွင့် ပါ။ တစ်ခုချင်း မှာ "မူလ task နဲ့ မဆိုင် တဲ့ change" ဘယ် ရာခိုင်နှုန်း ပါ လဲ ခန့်မှန်း ပါ။
2. Codebase ထဲ မှာ **duplicate** ဖြစ်နေ နိုင် တဲ့ feature တစ်ခု ရှာ ပါ (ဥပမာ date format လုပ်တဲ့ function, email ပို့ တဲ့ code)။ Agent ကို "ဒီ codebase ထဲ မှာ လုပ်ဆောင်ချက် တူ တဲ့ code ရှာ ပေး" လို့ ခိုင်း ကြည့် ပါ။
3. ကိုယ့် project ရဲ့ **do-not-rebuild list** ကို စ ရေး ပါ — ဖြုတ် ခဲ့ ဖူး တဲ့ feature/approach တစ်ခု နဲ့ ဘာလို့ လဲ။ Agent instruction file က ဒီ list ကို ညွှန်း အောင် လုပ် ပါ။

## Sources

- Brooks, F. P. (1975). *The Mythical Man-Month: Essays on Software Engineering*. Addison-Wesley. (Second-system effect)
- Chesterton, G. K. (1929). *The Thing: Why I Am a Catholic* ("The Drift from Domesticity" — the fence)။
- Fowler, M. [Yagni](https://martinfowler.com/bliki/Yagni.html)။
