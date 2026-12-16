# အခန်း ၄၇ — Ownership နဲ့ accountability: RACI, DRI

![Chapter 47 illustration](../assets/chapter-47-ownership.png)

> Alert channel ထဲမှာ "disk 92%" ဆိုတဲ့ warning တစ်ခု သုံးရက် တက်နေတယ်။
>
> Channel ထဲမှာ လူ ၄၀ ရှိတယ်။ တချို့က 👀 emoji ပေးတယ်။ တစ်ယောက်က "ဒါ ဘယ်သူ့ service လဲ" လို့ မေးတယ်။ ဘယ်သူမှ မဖြေဘူး။
>
> စတုတ္ထနေ့ မနက်မှာ disk ပြည့်ပြီး database ရပ်သွားတယ်။
>
> Postmortem မှာ အဖြေက "အားလုံး မြင်တယ်၊ ဘယ်သူမှ ပိုင်ရှင် မဟုတ်ဘူး"။

## ဒီအခန်းပြီးရင်

- "အားလုံးရဲ့ တာဝန် = ဘယ်သူ့မှ တာဝန် မဟုတ်" ဖြစ်ရတဲ့ အကြောင်းကို နားလည်မယ်။
- RACI နဲ့ DRI ကို လက်တွေ့ သုံးတတ်မယ်။
- Accountability နဲ့ blame ကို ခွဲခြားတတ်မယ်။
- AI agent ပါတဲ့ workflow မှာ ownership ဘယ်မှာ ရှိရမလဲ သတ်မှတ်တတ်မယ်။

### 47.1 လူများလေ လုပ်ဖို့ နည်းလေ

Social psychology မှာ **diffusion of responsibility** လို့ ခေါ်တဲ့ အယူအဆ ရှိတယ်။ Darley နဲ့ Latané (1968) ရဲ့ စမ်းသပ်ချက်မှာ intercom ကနေ တစ်ယောက်ယောက် ရောဂါ ထဖောက်နေတာကို ကြားရတဲ့ participant တွေထဲက —

| ကြားနေတယ်လို့ ထင်တဲ့ လူ | အကူအညီ တောင်းပေးတဲ့ အချိုး (ခန့်မှန်း) |
| --- | --- |
| ကိုယ်တစ်ယောက်တည်း | ~85% |
| နောက်တစ်ယောက် ရှိ | ~62% |
| နောက် လေးယောက် ရှိ | ~31% |

"တခြားလူ လုပ်ပေးမှာပါ" ဆိုတဲ့ ယူဆချက်က တာဝန်ကို ပါးသွားစေတယ်။

(ဒီ သုတေသနနဲ့ ဆက်စပ်ပြီး မကြာခဏ ပြောကြတဲ့ 1964 Kitty Genovese ဖြစ်ရပ် — "သက်သေ ၃၈ ယောက် ဘာမှ မလုပ်" ဆိုတာ — 2016 မှာ New York Times ကိုယ်တိုင်က သက်သေ အရေအတွက်နဲ့ သူတို့ သိမြင်ခဲ့တာကို "grossly exaggerated" လို့ ပြန်ဝန်ခံခဲ့တဲ့ **အငြင်းပွားဖွယ် ဇာတ်လမ်း** ပါ။ ဒါကြောင့် ဒီမှာ စမ်းသပ်ချက်ကိုပဲ ကိုးကားတယ်။ အခန်း ၁ မှာ ပြောခဲ့သလို လက်တွေ့ CCTV ကို လေ့လာတဲ့ Philpot တို့ (2019) က အများပြည်သူ ပဋိပက္ခ အများစုမှာ တစ်ယောက်ယောက် ဝင်ကူတာ တွေ့တယ် — ဒါကြောင့် ဒီ အကျိုးသက်ရောက်မှုကို "လူ ဘယ်တော့မှ မကူ" လို့ မချဲ့သင့်ပါ။ ဒါပေမဲ့ alert channel လို "တစ်ယောက်ယောက် လုပ်မှာပဲ" လို့ ယူဆရလွယ်တဲ့ အခြေအနေမှာ သတိထားစရာပါ။)

Software မှာ အလားတူ ပုံစံ —

- Alert channel ထဲ လူ ၄၀ — ဘယ်သူမှ မကိုင်
- PR မှာ reviewer ၅ ယောက် tag — "တစ်ယောက်ယောက် ကြည့်မှာပါ" (အခန်း ၂၃)
- Shared library — "platform team ပိုင်တာ ထင်တယ်"
- Dependency upgrade — "security team လုပ်မှာပါ"

### 47.2 Ownership မရှိတဲ့ အပေါက်

Swiss cheese မှာ ownership မရှိတာ ဟာ အထူး ဆိုးတဲ့ latent condition ပါ — ဘာလို့လဲဆိုတော့ **ကျန်တဲ့ layer တွေ အလုပ်လုပ်တာကို မြင်ပြီး ဘာမှ မဖြစ်ဘူး**။

- Monitoring က alert ပို့တယ် ✓ — ဘယ်သူမှ မလက်ခံ ✗
- Postmortem က action item ထုတ်တယ် ✓ — owner မရှိ ✗ (အခန်း ၃၉)
- Rule doc ရှိတယ် ✓ — ဘယ်သူမှ update မလုပ် ✗ (အခန်း ၄၄, ၄၅)

Layer က အလုပ်လုပ်ပြီး **အချက်ပေး** ပေမဲ့ အဲဒီ အချက်ကို **လုပ်ဆောင်ချက်** ဖြစ်အောင် ပြောင်းမယ့် လူ မရှိရင် layer မရှိတာနဲ့ အတူတူပဲ။

### 47.3 RACI — ဘယ်သူ ဘာ လုပ်လဲ

RACI က task တစ်ခု အတွက် role လေးမျိုး ခွဲတဲ့ matrix —

| စာလုံး | အဓိပ္ပာယ် | မေးခွန်း |
| --- | --- | --- |
| **R** — Responsible | အလုပ်ကို တကယ် လုပ်တဲ့ လူ | ဘယ်သူ လုပ်မလဲ |
| **A** — Accountable | နောက်ဆုံး ဖြေရမယ့် လူ — **တစ်ယောက်တည်း** | ပျက်ရင် ဘယ်သူ ဖြေရှင်းရမလဲ |
| **C** — Consulted | မလုပ်ခင် မေးရမယ့် လူ (နှစ်လမ်းသွား) | ဘယ်သူ့ ထင်မြင်ချက် လိုလဲ |
| **I** — Informed | ပြီးရင် အသိပေးရမယ့် လူ (တစ်လမ်းသွား) | ဘယ်သူ သိဖို့ လိုလဲ |

ဥပမာ — database migration (အခန်း ၂၈) —

| Task | Backend dev | DBA | Tech lead | Support team |
| --- | --- | --- | --- | --- |
| Migration script ရေး | R | C | A | — |
| Production run | R | C | A | I |
| Rollback ဆုံးဖြတ် | C | R | A | I |

RACI ရဲ့ အဓိက စည်းကမ်း — **A က တစ်ယောက်တည်း**။ A နှစ်ယောက် ရှိရင် A မရှိတာနဲ့ အတူတူ။

သတိ — RACI ကို spreadsheet ကြီး လုပ်ပြီး ဘယ်သူမှ မကြည့်တော့ရင် rule debt (အခန်း ၄၄) ဖြစ်သွားတယ်။ **အရေးကြီး ဆုံးဖြတ်ချက်** နဲ့ **ကွဲလွဲမှု ဖြစ်တတ်တဲ့ နေရာ** တွေအတွက်ပဲ သုံးတာ ပိုကောင်းတယ်။

### 47.4 DRI — Directly Responsible Individual

DRI ဆိုတဲ့ စကားလုံးကို Apple က စတင်သုံးခဲ့တယ်လို့ ဆိုကြတယ်။ GitLab handbook က ဒီလို ရှင်းပြတယ် —

- DRI က project, initiative, activity တစ်ခုကို **ပိုင်** တယ်။
- **နောက်ဆုံး ဆုံးဖြတ်ခွင့်** ရှိတယ် — ဒါပေမဲ့ သက်ဆိုင်သူတွေကို **တိုင်ပင်** ရမယ်။
- RACI ထဲက **A** နဲ့ ညီတယ်။

RACI က matrix တစ်ခုလုံး ဆိုရင် DRI က "ဒီ အလုပ်အတွက် **နာမည် တစ်ခု**" ပဲ။ ပိုရိုးရှင်းလို့ startup နဲ့ သေးတဲ့ အဖွဲ့တွေမှာ ပိုသုံးဖြစ်တယ်။

DRI ကောင်းတဲ့ လက္ခဏာ —

| လက္ခဏာ | ဥပမာ |
| --- | --- |
| **နာမည်** (team မဟုတ်) | "Backend team" ✗ — "မောင်မောင်" ✓ |
| **အချိန်** ပါ | "ဒီ action item ကို ဇန်နဝါရီ ၁၅ မတိုင်ခင်" |
| **ဆုံးဖြတ်ခွင့်** ပါ | Owner ဖြစ်ပေမဲ့ approve တောင်းနေရရင် owner အစစ် မဟုတ် |
| **လက်လွှဲ** နိုင် | ခွင့်ယူရင် ဘယ်သူ့ လွှဲမလဲ ရေးထား |

### 47.5 Code ထဲမှာ ownership — CODEOWNERS

GitHub ရဲ့ `CODEOWNERS` file က ownership ကို **rule ကနေ automation** (အခန်း ၄၂) ပြောင်းပေးတယ် —

```text
# .github/CODEOWNERS
/db/migrations/   @org/dba-team
/infra/           @org/platform
/payments/        @alice @bob
```

- PR က အဲဒီ path ကို ပြင်ရင် owner ကို review အလိုအလျောက် တောင်းတယ်။
- Branch protection မှာ "require review from Code Owners" ဖွင့်ထားရင် owner တစ်ယောက်ယောက် approve မပေးဘဲ merge မရဘူး။
- Pattern တွေ အစဉ်လိုက် စစ်ပြီး **နောက်ဆုံး ကိုက်တဲ့ pattern** က အနိုင်ရတယ်။

သတိ — owner အုပ်စုထဲက **တစ်ယောက်** approve ရင် လုံလောက်တယ်။ ဒါကြောင့် owner team အကြီးကြီး ထည့်ရင် diffusion of responsibility ပြန်ဖြစ်နိုင်တယ်။

Service level မှာလည်း အလားတူ — service catalog ထဲမှာ service တိုင်းအတွက် owner team, on-call rotation, runbook link ပါအောင်။ Owner မရှိတဲ့ service ကို **orphan** လို့ သတ်မှတ်ပြီး ရှာဖွေ။

### 47.6 Accountability ≠ blame

Blameless postmortem (အခန်း ၃၇) နဲ့ accountability က ဆန့်ကျင်ဘက် ထင်ရပေမဲ့ မဟုတ်ဘူး —

| | Blame | Accountability |
| --- | --- | --- |
| အချိန် | **နောက်ကြောင်း** ကြည့် — "ဘယ်သူ မှားလဲ" | **ရှေ့ကို** ကြည့် — "ဘယ်သူ ပြင်မလဲ" |
| မေးခွန်း | "မင်း ဘာလို့ ဒါ လုပ်တာလဲ" | "နောက်တစ်ခါ မဖြစ်အောင် ဘာလုပ်မလဲ၊ ဘယ်သူ ပိုင်မလဲ" |
| ရလဒ် | အမှား ဖုံး (အခန်း ၄၆) | Action item ပြီးမြောက် |
| Incident ပြီးရင် | ပြစ်ဒဏ် | Owner + deadline + follow-up |

ဒါကို "forward-looking accountability" လို့ ခေါ်ကြတယ် — ဖြစ်ပြီးသွားတဲ့ အမှားကို အပြစ်ပေးတာ မဟုတ်ဘဲ **ပြင်ဖို့ တာဝန်ယူတာ**။ Just culture သုတေသီ Sidney Dekker ကလည်း ပြစ်ဒဏ်ပေးတာကို "last resort" လို့ ယူဆပြီး restorative (ပြန်လည်ကုစားတဲ့) ချဉ်းကပ်မှုကို အားပေးတယ်။

### 47.7 Handoff — ownership ပျောက်တတ်တဲ့ နေရာ

Ownership က ကြားနေရာ (seam) တွေမှာ ပျောက်တတ်တယ် —

- **Shift ပြောင်း** — on-call လက်လွှဲတဲ့အခါ ဆက်ဖြစ်နေတဲ့ ပြဿနာ
- **Team ပြောင်း** — reorg ပြီး service ကို ဘယ်သူ ယူလဲ
- **လူ ထွက်** — "သူ ရေးခဲ့တာ" (အခန်း ၄၉)
- **Incident → postmortem → action item** — incident commander က action item ကို ပိုင်လား

ပြင်နည်း — handoff မှာ **ရှင်းရှင်း လက်ခံ** ခိုင်း။ "ငါ ယူပြီ" (explicit acknowledgment) မပါရင် လက်လွှဲ မပြီးသေးဘူး လို့ သတ်မှတ်။ Incident response (အခန်း ၃၆) မှာ IC role လွှဲတဲ့အခါ "ငါ IC ယူပြီ" လို့ ကြေညာတာ ဒီအတွက်ပဲ။

### 47.8 AI agent ပါတဲ့ ownership

Agent နဲ့ အလုပ်လုပ်တဲ့အခါ ownership ဇဝေဇဝါ ဖြစ်လွယ်တယ် —

| မေးခွန်း | ဖြေ |
| --- | --- |
| Agent ရေးတဲ့ code ကို ဘယ်သူ ပိုင်လဲ | **Merge လုပ်တဲ့ လူ** — agent က account မရှိ၊ on-call မလုပ်နိုင် |
| Agent က PR ဖွင့်ပြီး လူက approve — ပျက်ရင် | Approver + author (agent ကို run ခိုင်းတဲ့ လူ) |
| Agent ကို ဘယ်သူ configure လဲ | Agent config / AGENTS.md ကိုလည်း CODEOWNERS ထဲ ထည့် |
| Agent က incident ကို auto-remediate | Remediation script ရဲ့ owner + escalation path |

အဓိက အချက် — **agent က R ဖြစ်နိုင်တယ်၊ A ဘယ်တော့မှ မဖြစ်ဘူး**။ Accountable က လူ ဖြစ်ရမယ်။ "AI လုပ်တာပါ" ဆိုတာ accountability ကို ရှောင်တာ ဖြစ်တယ်။

Multi-agent workflow (agent အများ) မှာ diffusion of responsibility က agent တွေကြားမှာလည်း ဖြစ်နိုင်တယ် — reviewer agent က "test agent စစ်ပြီးသား" လို့ ယူဆ၊ test agent က "reviewer agent ကြည့်မှာ" လို့ ယူဆ။ Agent တစ်ခုစီရဲ့ **စစ်ရမယ့် အရာ** ကို ရှင်းရှင်း ခွဲထား။

### 47.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Ownership ပုံစံ | RACI + service catalog + CODEOWNERS | DRI + CODEOWNERS | ကိုယ်ကိုယ်တိုင် A — agent က R |
| အဓိက ပြဿနာ | Seam (team ကြား), reorg | လူတိုင်း အကုန် လုပ် → ဘယ်သူမှ မပိုင် | "နောက်မှ လုပ်မယ်" — future self ကို လွှဲ |
| Action item | Ticket + owner + SLA | DRI + deadline | Issue + due date + ကိုယ့်ကိုယ်ကို reminder |
| Agent | Agent config ကို platform team ပိုင် | AGENTS.md ကို tech lead ပိုင် | AGENTS.md ကို ကိုယ်ပိုင်၊ ပုံမှန် review |

One-man team မှာ ownership က ရှင်းပေမဲ့ **"future me"** ဆိုတဲ့ diffusion ရှိတယ် — "နောက်ကျရင် ငါ ပြင်လိုက်မယ်"။ Future me ကို DRI လုပ်ရင် deadline ပါမှ ဖြစ်မယ်။

## မှတ်ထားရန်

- Diffusion of responsibility — လူများလေ ကိုယ်တိုင် လုပ်ဖို့ နည်းလေ။
- Ownership မရှိရင် layer က အချက်ပေးပေမဲ့ ဘာမှ မဖြစ်။
- RACI — A တစ်ယောက်တည်း။ အရေးကြီးတဲ့ နေရာမှာပဲ သုံး။
- DRI — team မဟုတ်ဘဲ နာမည်၊ deadline၊ ဆုံးဖြတ်ခွင့်၊ လက်လွှဲ plan။
- CODEOWNERS — ownership ကို automation ဖြစ်အောင်။ Owner team ကြီးကြီး မထည့်နဲ့။
- Accountability = ရှေ့ကို ကြည့်တဲ့ တာဝန်; blame = နောက်ကြောင်း ကြည့်တဲ့ အပြစ်။
- Handoff မှာ explicit acknowledgment။
- Agent = R ဖြစ်နိုင်၊ A ဘယ်တော့မှ မဖြစ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် alert channel ထဲက အဟောင်းဆုံး လက်မခံရသေးတဲ့ alert ကို ရှာပါ။ ဘယ်သူ့ ပိုင်သင့်လဲ။ နာမည် တစ်ခု သတ်မှတ်ပါ။
2. နောက်ဆုံး postmortem ရဲ့ action item တွေကို ကြည့်ပါ။ တစ်ခုစီမှာ **လူ နာမည်** နဲ့ **deadline** ပါလား။
3. ကိုယ့် repo မှာ `CODEOWNERS` ရှိလား။ မရှိရင် migration, infra, agent config folder သုံးခုအတွက် စရေးပါ။

## Sources

- Darley, J. M. & Latané, B. (1968). [Bystander intervention in emergencies: diffusion of responsibility](https://pubmed.ncbi.nlm.nih.gov/5645600). *Journal of Personality and Social Psychology*, 8(4), 377–383. ရာခိုင်နှုန်းများကို [Wikipedia: Diffusion of responsibility](https://en.wikipedia.org/wiki/Diffused_responsibility) က အကျဉ်းချုပ်အတိုင်း ဖော်ပြ။
- Wikipedia. [Murder of Kitty Genovese](https://en.wikipedia.org/wiki/Murder_of_Kitty_Genovese) — NYT 2016 ပြန်လည်ပြင်ဆင်ချက်။
- AHRQ PSNet. [In Conversation With… Sidney Dekker](https://psnet.ahrq.gov/perspective/conversation-sidney-dekker-ma-msc-phd).
- Philpot, R. et al. (2019). [Would I be helped? Cross-national CCTV footage shows that intervention is the norm in public conflicts](https://doi.org/10.1037/amp0000469). *American Psychologist*.
- GitLab Handbook. [Directly Responsible Individuals (DRI)](https://handbook.gitlab.com/handbook/people-group/directly-responsible-individuals/).
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
