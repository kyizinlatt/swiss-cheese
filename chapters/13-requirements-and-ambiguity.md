# အခန်း ၁၃ — Requirements မှားခြင်း: လူက တောင်းတာ ≠ လိုချင်တာ

![Chapter 13 illustration](../assets/chapter-13-requirements.png)

> — "User ကို ၃၀ ရက် ကြာရင် logout လုပ်ပါ" လို့ ticket မှာ ရေးထားတယ်။
>
> Developer A က ဖတ်တယ် — login ဝင်ပြီး ၃၀ ရက် ပြည့်ရင် logout။ Developer B (code review) က ဖတ်တယ် — နောက်ဆုံး သုံးပြီး ၃၀ ရက် မသုံးရင် logout။ Product manager က ရေးတုန်း စိတ်ထဲ မှာ — ၃၀ ရက် မသုံးရင်။ Security team က — ဘာပဲ ဖြစ်ဖြစ် ၃၀ ရက် ထက် မကျော်ရ။
>
> လူ လေးယောက်၊ စကားလုံး ၇ လုံး၊ အဓိပ္ပာယ် သုံးမျိုး။ Code review က pass တယ်၊ ဘာလို့လဲ ဆိုတော့ code က ticket နဲ့ ကိုက်တယ် — ticket ရဲ့ **ဘယ် အဓိပ္ပာယ်** နဲ့ ကိုက်လဲ ဆိုတာ ဘယ်သူ မှ မမေးခဲ့ဘူး။

## ဒီအခန်းပြီးရင်

- Requirement တွေ ဘာလို့ နားလည်မှု လွဲ တတ်လဲ (ambiguity) မြင်မယ်။
- နားလည်မှု လွဲ တာ ကို code မရေးခင် ဖမ်းနည်း တွေ — **ဥပမာ နဲ့ သတ်မှတ်ခြင်း**, acceptance criteria, ပြန်ပြောခိုင်း ခြင်း — သိမယ်။
- Code agent က ambiguity ကို ဘယ်လို ကိုင်တွယ် တတ်လဲ၊ ဘယ်လို ပြင်မလဲ သိမယ်။

### 13.1 စကား က ရှင်းသလို ထင်ရတယ်

အခန်း ၇ က **မှားတဲ့ ပြဿနာ** ကို ဖြေရှင်းတာ (XY problem)။ ဒီ အခန်း က **ပြဿနာ မှန်ပေမဲ့ ဖော်ပြပုံ မရှင်း** တာ။

လူ့ ဘာသာစကား က ambiguous (အဓိပ္ပာယ် တစ်မျိုး ထက် ပို ဖြစ်နိုင်) ဖြစ်တယ်။ နေ့စဉ် ဘဝ မှာ ပြဿနာ မရှိဘူး — context, လေသံ, မျက်နှာ အမူအရာ, "ဟုတ်ပြီ ဟုတ်ပြီ" ဆိုပြီး ပြန်မေး တာ တွေ က ဖြည့်ပေးတယ်။ Ticket၊ spec၊ agent prompt မှာ ဒါတွေ မရှိဘူး။

ပုံမှန် ambiguity တွေ —

| စကား | ဖြစ်နိုင်တဲ့ အဓိပ္ပာယ် |
| --- | --- |
| "၃၀ ရက် ကြာရင်" | Login ကနေ? နောက်ဆုံး သုံးတာ ကနေ? Calendar ရက်? အလုပ် ရက်? |
| "User တွေ ကို ပြပါ" | User အားလုံး? Active user? Admin က ပဲ မြင်? Pagination? |
| "ဖျက်ပါ" | Hard delete? Soft delete? Related data ပါ? |
| "မြန်မြန်" | ၁ စက္ကန့်? ၁၀၀ ms? ဘယ် network? ဘယ် data ပမာဏ? |
| "ငွေ" | ဘယ် currency? ဒသမ ဘယ်နှစ်နေရာ? Rounding? |
| "ဒီနေ့" | ဘယ် timezone? Server? User? |
| "Email ပို့ပါ" | ချက်ချင်း? Batch? Fail ရင် retry? ဘယ်နှခါ? |

**ဘာလို့ အန္တရာယ် များလဲ** — Ambiguity ရှိတဲ့ requirement က **လူ တိုင်း "ရှင်းပါတယ်" လို့ ထင်** တယ်။ ကိုယ့် အဓိပ္ပာယ် က တစ်ခု တည်း ဖြစ်တယ် ထင်တယ် (အခန်း ၁ ရဲ့ WYSIATI — မြင်ရတာ အကုန် လို့ ထင်)။ ဒါကြောင့် မေးခွန်း မပေါ်ဘူး။ Requirement → code → test → review အားလုံး ဖြတ်သွားပြီး **production မှာ user ကျမှ** ပေါ်တယ်။

### 13.2 တကယ့် ဥပမာ — Mars Climate Orbiter

1999 စက်တင်ဘာ မှာ NASA ရဲ့ Mars Climate Orbiter ဂြိုဟ်တု က အင်္ဂါ ဂြိုဟ် ကို ရောက်ခါနီး ပျောက်သွားတယ်။ အကြောင်းရင်း —

- Lockheed Martin ရဲ့ engineer တွေ က thruster (ဦးတည်ရာ ပြင်တဲ့ အင်ဂျင် လေး) ရဲ့ အား data ကို **pound-force** (အင်္ဂလိပ် ယူနစ်) နဲ့ ပေးတယ်။
- JPL ရဲ့ navigation software က **newton** (မက်ထရစ် ယူနစ်) ကို မျှော်လင့် တယ်။
- တန်ဖိုး က **၄.၄၅ ဆ** လွဲ ပြီး ဂြိုဟ်တု ရဲ့ တည်နေရာ ခန့်မှန်းချက် က ကီလိုမီတာ ရာချီ လွဲ သွားတယ်။

"Thruster data ပေးပါ" ဆိုတဲ့ requirement မှာ **ယူနစ်** ကို ရှင်းရှင်း မသတ်မှတ် (ဒါမှမဟုတ် interface spec မှာ ရှိပေမဲ့ စစ်တဲ့ အလွှာ မရှိ) ခဲ့ဘူး။

ပိုစိတ်ဝင်စား စရာ က IEEE Spectrum ရဲ့ ဆောင်းပါး အရ — navigation team က **တစ်ခုခု မှားနေ** မှန်း ခံစား မိခဲ့တယ်၊ "မရေမရာ စိုးရိမ်" မှု memo လည်း ရှိခဲ့တယ်။ ဒါပေမဲ့ —

- တရားဝင် incident form မဖြည့် ခဲ့လို့ management က မတုံ့ပြန် ခဲ့ဘူး။
- သံသယ ရှိသူ တွေ ကို "**မှားနေကြောင်း သက်သေ ပြ**" ခိုင်းခဲ့တယ် — safety principle အရ "**မှန်နေကြောင်း သက်သေ ပြ**" ခိုင်း ရမှာ။
- End-to-end test ကို ကျော်ခဲ့ တယ်၊ navigation team က mission သုံးခု ကို တစ်ပြိုင်နက် ကိုင် ရတယ်။

Ambiguity တစ်ခု (active failure) က latent condition တွေ (အခန်း ၂) နဲ့ တန်းသွား တာ ပါ။ (အခန်း ၁၂ ရဲ့ authentic dissent ကို နားမထောင် တာ လည်း ပါတယ်။)

### 13.3 ဥပမာ နဲ့ သတ်မှတ်

Ambiguity ကို ဖမ်းဖို့ အထိရောက်ဆုံး နည်း တစ်ခု က **ဥပမာ တိကျ တိကျ** ပေးတာ ပါ။ စကား က ambiguous ဖြစ်ပေမဲ့ ဥပမာ က ambiguous ဖြစ်ဖို့ ခက်တယ်။

"၃၀ ရက် ကြာရင် logout" ကို ဥပမာ နဲ့ —

| User | Login | နောက်ဆုံး သုံး | ဒီနေ့ | Logout ဖြစ်ရမလား |
| --- | --- | --- | --- | --- |
| A | ဇန်နဝါရီ ၁ | ဇန်နဝါရီ ၁ | ဇန်နဝါရီ ၃၁ | ? |
| B | ဇန်နဝါရီ ၁ | ဇန်နဝါရီ ၂၅ | ဇန်နဝါရီ ၃၁ | ? |
| C | ဇန်နဝါရီ ၁ | ဇန်နဝါရီ ၃၀ | ဖေဖော်ဝါရီ ၁၅ | ? |

ဒီ ဇယား ကို product manager ကို ဖြည့်ခိုင်း လိုက်ရင် ambiguity က **ချက်ချင်း ပေါ်** တယ်။ User B က "logout မဖြစ်" (inactivity) လား "ဖြစ်" (absolute) လား — ဖြေရင်း ကိုယ် ဘာ ဆိုလို ခဲ့လဲ ကို ကိုယ်တိုင် သိလာတယ်။

ဒါကို **Specification by Example** လို့ ခေါ်တယ်။ ပုံမှန် ပုံစံ တစ်ခု က **Given–When–Then** —

```gherkin
Given user က ဇန်နဝါရီ ၁ မှာ login ဝင်ခဲ့ပြီး ဇန်နဝါရီ ၂၅ မှာ နောက်ဆုံး သုံးခဲ့တယ်
When ဇန်နဝါရီ ၃၁ မှာ app ကို ဖွင့်တယ်
Then login ဝင်ထားဆဲ ဖြစ်ရမယ်

Given user က ဇန်နဝါရီ ၁ မှာ နောက်ဆုံး သုံးခဲ့တယ်
When ဖေဖော်ဝါရီ ၁ မှာ app ကို ဖွင့်တယ်
Then login page ကို ပြရမယ်
```

ဒီ ပုံစံ ရဲ့ အကျိုး —

- **လူ တိုင်း ဖတ်နိုင်** — Product, QA, developer, agent။
- **Test ဖြစ်လာ** — ဒီ ဥပမာ တွေ က တိုက်ရိုက် automated test ဖြစ်နိုင်တယ်။ Requirement နဲ့ test က **တစ်ခု တည်း** ဖြစ်သွားလို့ လွဲ ဖို့ ခက်တယ်။
- **Edge case ပေါ်** — ဥပမာ ရေးရင်း "ရက် ၃၀ တိတိ ဆိုရင်ကော"၊ "timezone ကွဲ ရင်ကော" လို မေးခွန်း တွေ အလိုလို ပေါ်လာတယ်။

### 13.4 Acceptance criteria

**Acceptance criteria** (လက်ခံ နိုင်တဲ့ စံ) — Feature "ပြီးပြီ" လို့ ပြောဖို့ ဘာ ဖြစ်ရမလဲ။ ကောင်းတဲ့ acceptance criteria —

| ညံ့ | ကောင်း |
| --- | --- |
| "Logout အလုပ် လုပ်ရမယ်" | "၃၀ ရက် မသုံးရင် နောက်တစ်ခါ ဖွင့်တာ နဲ့ login page ပြ" |
| "မြန်ရမယ်" | "Product ၁၀,၀၀၀ ရှိတဲ့ list ကို 4G မှာ ၂ စက္ကန့် အတွင်း ပြ" |
| "Error ကို handle လုပ်" | "Payment fail ရင် user ကို ဘာ ကြောင့်လဲ ပြ၊ cart ကို မဖျက်၊ ငွေ မဖြတ်" |
| "Tested" | "§13.3 ရဲ့ ဥပမာ ၆ ခု automated test အဖြစ် pass" |

စည်းမျဉ်း — **တခြား သူ တစ်ယောက် စစ်နိုင်** ရမယ်။ "Works", "done", "tested" က စစ်လို့ မရဘူး။

### 13.5 ပြန်ပြောခိုင်း

ရိုးရှင်း ပေမဲ့ ထိရောက်တဲ့ နည်း — requirement ကို လက်ခံ တဲ့ သူ က **ကိုယ့် စကား နဲ့ ပြန်ပြော** (read-back)။

လေကြောင်း ထိန်းချုပ်ရေး မှာ pilot က controller ရဲ့ ညွှန်ကြားချက် ကို **ပြန်ဖတ်** ရတယ် ("Climb and maintain flight level three-five-zero")။ Controller က ကြားပြီး မှန်လား စစ်တယ်။ ဒီ အဆင့် ကြောင့် "၃၅၀" နဲ့ "၂၅၀" လွဲ တာ ကို ဖမ်းနိုင် တယ်။

Software မှာ —

- Ticket လက်ခံ ရင် "ကျွန်တော် နားလည် တာ က …" လို့ ticket comment မှာ ရေး။
- **Agent ကို code မရေးခင် plan ပြန်ရေး ခိုင်း** — "ဒီ task ကို ဘယ်လို နားလည် လဲ၊ ဘာ ကို ပြောင်းမလဲ၊ ဘာ ကို **မ** ပြောင်းဘူးလဲ၊ မသေချာ တာ ဘာလဲ"။ ပြီးမှ ခွင့်ပြု။

### 13.6 Code agent နဲ့ ambiguity

လူ developer က ambiguous requirement ကို တွေ့ ရင် ပုံမှန် **မေး** တယ် (ဒါမှမဟုတ် အနည်းဆုံး မသေချာ ဘူး လို့ ခံစား ရတယ်)။ Code agent တွေ က —

- **မမေး ဘဲ ရွေး** တတ်တယ် — အဓိပ္ပာယ် တစ်ခု ကို ရွေးပြီး ယုံကြည်မှု အပြည့် နဲ့ ဆောက် တယ်။ ဘယ် အဓိပ္ပာယ် ကို ရွေးလဲ မပြော ဘူး။
- **အဖြစ်အများ ဆုံး ကို ရွေး** တတ်တယ် — Training data ထဲ အများဆုံး တွေ့ ရတဲ့ ပုံစံ။ ကိုယ့် product ရဲ့ ထူးခြား ချက် နဲ့ မကိုက် နိုင်ဘူး။
- **ကိုယ့် ambiguity ကို ကူး** တယ် — Prompt မရှင်း ရင် ရလဒ် လည်း မရှင်း၊ ဒါပေမဲ့ code က ရှင်းရှင်း လင်းလင်း ကြည့် ကောင်း နေတော့ (automation bias, အခန်း ၁) မသိ လိုက် ဘူး။

**ဖြေရှင်း နည်း** —

1. **Instruction ထဲ မှာ မေးခွင့် ပေး** — "Requirement မှာ အဓိပ္ပာယ် တစ်ခု ထက် ပို ဖြစ်နိုင်ရင် code မရေး ခင် မေးပါ။ ရွေး ရမယ် ဆိုရင် ဘာ ရွေး ခဲ့လဲ၊ ဘာ လို့လဲ ရှင်းရှင်း ပြောပါ"။
2. **Ambiguity ရှာ ခိုင်း** — Code မရေးခိုင်း ခင် "ဒီ requirement မှာ ambiguous ဖြစ်တဲ့ နေရာ တွေ နဲ့ ဖြစ်နိုင်တဲ့ အဓိပ္ပာယ် တွေ ကို စာရင်း ပြုစု" လို့ အရင် ခိုင်း။ Agent က ဒီ အလုပ် ကို ကောင်းကောင်း လုပ်တယ်။
3. **ဥပမာ ပေး** — Given–When–Then ဥပမာ ၃–၅ ခု ပေးရင် agent ရဲ့ ရလဒ် က အများကြီး ပို တိကျ တယ်။ ဥပမာ တွေ ကို test အဖြစ် ရေးခိုင်း ပြီးမှ code ရေး ခိုင်း (test-first)။
4. **ယူဆချက် ကို ရေး ခိုင်း** — PR description မှာ "ယူဆ ခဲ့တာ တွေ" အပိုင်း။ Reviewer က ဒီ အပိုင်း ကို အရင် ဖတ်။

### 13.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Requirement ရေး | Spec template, BA / PM | Ticket + ဥပမာ | Plan file ထဲ ဥပမာ ဇယား |
| Ambiguity ဖမ်း | Three Amigos (product + dev + QA ဆွေးနွေး), spec review | Kickoff မှာ ဥပမာ ဆွေးနွေး | Agent ကို ambiguity ရှာ ခိုင်း |
| Acceptance | Given–When–Then, automated acceptance test | Checklist | Exit gate — စစ်နိုင်တဲ့ condition ၂–၆ ခု |
| Read-back | Ticket refinement | Slack မှာ "နားလည်တာ က…" | Agent plan ကို ဖတ်ပြီးမှ ခွင့်ပြု |

## မှတ်ထားရန်

- Ambiguous requirement ကို **လူ တိုင်း ရှင်းတယ်** လို့ ထင်လို့ မေးခွန်း မပေါ်ဘူး။ Requirement → code → test → review အားလုံး ဖြတ်သွား တယ်။
- **ဥပမာ** က စကား ထက် ambiguity နည်းတယ်။ Given–When–Then နဲ့ ရေးရင် requirement နဲ့ test တစ်ခု တည်း ဖြစ်တယ်။
- **Acceptance criteria** — တခြား သူ စစ်နိုင် ရမယ်။ "Works / done / tested" မဟုတ်ဘူး။
- **Read-back** — ကိုယ့် စကား နဲ့ ပြန်ပြော၊ agent ကို plan ပြန်ရေး ခိုင်း။
- Agent က မမေး ဘဲ ရွေး တတ်တယ်။ မေးခွင့် ပေး၊ ambiguity ရှာ ခိုင်း၊ ဥပမာ ပေး၊ ယူဆချက် ရေး ခိုင်း။
- သံသယ ရှိရင် "မှားကြောင်း သက်သေ ပြ" မဟုတ်ဘဲ "မှန်ကြောင်း သက်သေ ပြ"။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

လက်ရှိ ticket (ဒါမှမဟုတ် agent ကို ပေးမယ့် task) တစ်ခု ကို ယူပါ။

1. Agent ကို "ဒီ requirement ကို **code မရေးပါနဲ့**။ Ambiguous ဖြစ်တဲ့ နေရာ တွေ နဲ့ ဖြစ်နိုင်တဲ့ အဓိပ္ပာယ် တွေ ကို စာရင်း ပြုစု ပါ" လို့ ခိုင်းပါ။
2. စာရင်း ထဲက ကိုယ် မစဉ်းစား မိခဲ့ တာ ဘယ်နှခု လဲ ရေတွက် ပါ။
3. Given–When–Then ဥပမာ ၅ ခု ရေးပါ — ၂ ခု က ပုံမှန်၊ ၃ ခု က edge case။
4. ဒီ ဥပမာ တွေ ကို ticket ထဲ ထည့်ပါ။ နောက် ticket တွေ မှာ ဒီ အလေ့ ကို ဆက်လုပ် ရင် "ပြီးပြီ ဆိုပေမဲ့ မဟုတ် ဘူး" ဆိုတဲ့ bug ဘယ်လောက် လျော့ လဲ မှတ် ကြည့်ပါ။

## Sources

- Oberg, J. (1999). [Why the Mars Probe Went Off Course](https://spectrum.ieee.org/why-the-mars-probe-went-off-course). *IEEE Spectrum*.
- NASA (1999). Mars Climate Orbiter Mishap Investigation Board Phase I Report.
- Adzic, G. (2011). *Specification by Example*. Manning.
- Fowler, M. [Given When Then](https://martinfowler.com/bliki/GivenWhenThen.html)။
- North, D. (2006). Introducing BDD. *Better Software* magazine.
