# အခန်း ၄၇ — Ownership နဲ့ accountability: RACI, DRI

![Chapter 47 illustration](../assets/chapter-47-ownership.png)

> Alert channel ထဲမှာ "disk 92%" ဆိုတဲ့ warning တစ်ခု သုံးရက်လုံး တက်နေတယ်။
>
> Channel ထဲမှာ လူ ၄၀ ရှိတယ်။ တချို့က မျက်လုံး emoji နဲ့ react လုပ်တယ်။ တစ်ယောက်က "ဒါ ဘယ်သူ့ service လဲ" လို့ မေးတယ်။ ဘယ်သူမှ မဖြေဘူး။
>
> စတုတ္ထနေ့ မနက်မှာ disk ပြည့်ပြီး database ရပ်သွားတယ်။
>
> Postmortem ရဲ့ အဖြေက "အားလုံး မြင်တယ်၊ ဘယ်သူမှ ပိုင်ရှင် မဟုတ်ဘူး" ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** လူတိုင်း မြင်ပေမဲ့ "တစ်ယောက်ယောက် လုပ်မှာပါ" ဆိုပြီး ဘယ်သူမှ မကိုင်ခဲ့တဲ့ alert, ticket ဒါမှမဟုတ် bug။ နောက်ဆုံး ဘယ်လို ဖြစ်သွားလဲ။

## ဒီအခန်းပြီးရင်

- "အားလုံးရဲ့ တာဝန်" က ဘာကြောင့် "ဘယ်သူ့မှ တာဝန် မဟုတ်" ဖြစ်သွားလဲ နားလည်မယ်။
- RACI နဲ့ DRI ကို လက်တွေ့ သုံးတတ်မယ်။
- Accountability နဲ့ blame ကို ခွဲခြားတတ်မယ်။
- AI agent ပါတဲ့ workflow မှာ ownership ဘယ်မှာ ရှိရမလဲ သတ်မှတ်တတ်မယ်။

### 47.1 လူများလေ လုပ်ဖို့ နည်းလေ

Social psychology မှာ diffusion of responsibility လို့ ခေါ်တဲ့ အယူအဆ ရှိတယ်။ Darley နဲ့ Latané (1968) ရဲ့ စမ်းသပ်ချက်မှာ intercom ကနေ တစ်ယောက်ယောက် ရောဂါထနေတာ ကြားရတဲ့ participant တွေထဲက အကူအညီ တောင်းပေးတဲ့ အချိုးက ကြားနေတယ်လို့ ထင်တဲ့ လူအရေအတွက်နဲ့ ကွာသွားတယ်။

| ကြားနေတယ်လို့ ထင်တဲ့ လူ | အကူအညီ တောင်းပေးတဲ့ အချိုး (ခန့်မှန်း) |
| --- | --- |
| ကိုယ်တစ်ယောက်တည်း | ၈၅% လောက် |
| နောက်တစ်ယောက် ရှိ | ၆၂% လောက် |
| နောက်လေးယောက် ရှိ | ၃၁% လောက် |

"တခြားလူ လုပ်ပေးမှာပါ" ဆိုတဲ့ ယူဆချက်က တာဝန်ကို ပါးသွားစေတယ်။

ဒီသုတေသနနဲ့ တွဲပြီး မကြာခဏ ပြောကြတဲ့ 1964 Kitty Genovese ဖြစ်ရပ် ("သက်သေ ၃၈ ယောက် ဘာမှ မလုပ်ခဲ့") ကတော့ အငြင်းပွားဖွယ်ပါ။ 2016 မှာ New York Times ကိုယ်တိုင်က သက်သေ အရေအတွက်နဲ့ သူတို့ သိမြင်ခဲ့တာကို "grossly exaggerated" လို့ ပြန်ဝန်ခံခဲ့တယ်။ ဒါကြောင့် ဒီမှာ စမ်းသပ်ချက်ကိုပဲ ကိုးကားတယ်။ အခန်း ၁ မှာ ပြောခဲ့သလို လက်တွေ့ CCTV ကို လေ့လာတဲ့ Philpot တို့ (2019) က အများပြည်သူ ပဋိပက္ခ အများစုမှာ တစ်ယောက်ယောက် ဝင်ကူတာကို တွေ့တယ်။ ဒါကြောင့် ဒီအကျိုးသက်ရောက်မှုကို "လူတွေ ဘယ်တော့မှ မကူဘူး" လို့ မချဲ့သင့်ပါဘူး။ ဒါပေမဲ့ alert channel လို "တစ်ယောက်ယောက် လုပ်မှာပဲ" လို့ ယူဆရလွယ်တဲ့ အခြေအနေမှာတော့ သတိထားစရာပါ။

Software မှာ အလားတူ ပုံစံတွေ ရှိတယ်။ Alert channel ထဲ လူ ၄၀ ရှိပေမဲ့ ဘယ်သူမှ မကိုင်ဘူး။ PR မှာ reviewer ၅ ယောက် tag ထားတော့ "တစ်ယောက်ယောက် ကြည့်မှာပါ" ဖြစ်သွားတယ် (အခန်း ၂၃)။ Shared library ကို "platform team ပိုင်တာ ထင်တယ်" လို့ ထင်ကြတယ်။ Dependency upgrade ကို "security team လုပ်မှာပါ" လို့ ယူဆကြတယ်။

### 47.2 Ownership မရှိတဲ့ အပေါက်

Swiss cheese မှာ ownership မရှိတာက အထူးဆိုးတဲ့ latent condition ပါ။ ကျန်တဲ့ layer တွေ အလုပ်လုပ်နေတာကို မြင်ရပေမဲ့ ဘာမှ မဖြစ်လာလို့ပါ။ Monitoring က alert ပို့တယ်၊ ဒါပေမဲ့ ဘယ်သူမှ လက်မခံဘူး။ Postmortem က action item ထုတ်တယ်၊ ဒါပေမဲ့ owner မရှိဘူး (အခန်း ၃၉)။ Rule doc ရှိတယ်၊ ဒါပေမဲ့ ဘယ်သူမှ update မလုပ်ဘူး (အခန်း ၄၄, ၄၅)။

Layer က အလုပ်လုပ်ပြီး အချက်ပေးနေပေမဲ့ အဲ့ဒီအချက်ကို လုပ်ဆောင်ချက် ဖြစ်အောင် ပြောင်းမယ့်သူ မရှိရင် layer မရှိတာနဲ့ အတူတူပါပဲ။

### 47.3 RACI: ဘယ်သူ ဘာလုပ်လဲ

RACI က task တစ်ခုအတွက် role လေးမျိုး ခွဲတဲ့ matrix ပါ။

| စာလုံး | အဓိပ္ပာယ် | မေးခွန်း |
| --- | --- | --- |
| R (Responsible) | အလုပ်ကို တကယ် လုပ်တဲ့သူ | ဘယ်သူ လုပ်မလဲ |
| A (Accountable) | နောက်ဆုံး ဖြေရမယ့်သူ၊ တစ်ယောက်တည်း | ပျက်ရင် ဘယ်သူ ဖြေရှင်းရမလဲ |
| C (Consulted) | မလုပ်ခင် မေးရမယ့်သူ (နှစ်လမ်းသွား) | ဘယ်သူ့ ထင်မြင်ချက် လိုလဲ |
| I (Informed) | ပြီးရင် အသိပေးရမယ့်သူ (တစ်လမ်းသွား) | ဘယ်သူ သိဖို့ လိုလဲ |

Database migration (အခန်း ၂၈) ကို ဥပမာ ယူကြည့်ရင် ဒီလိုပါ။

| Task | Backend dev | DBA | Tech lead | Support team |
| --- | --- | --- | --- | --- |
| Migration script ရေး | R | C | A | — |
| Production run | R | C | A | I |
| Rollback ဆုံးဖြတ် | C | R | A | I |

RACI ရဲ့ အဓိက စည်းကမ်းက A တစ်ယောက်တည်း ဖြစ်ရမယ် ဆိုတာပါ။ A နှစ်ယောက် ရှိရင် A မရှိတာနဲ့ အတူတူပဲ။

သတိထားရမှာက RACI ကို spreadsheet ကြီး လုပ်ပြီး ဘယ်သူမှ မကြည့်တော့ရင် rule debt (အခန်း ၄၄) ဖြစ်သွားတာပါ။ အရေးကြီးတဲ့ ဆုံးဖြတ်ချက်တွေနဲ့ ကွဲလွဲမှု ဖြစ်တတ်တဲ့ နေရာတွေအတွက်ပဲ သုံးတာ ပိုကောင်းတယ်။

### 47.4 DRI: Directly Responsible Individual

DRI ဆိုတဲ့ စကားလုံးကို Apple က စသုံးခဲ့တယ်လို့ ဆိုကြတယ်။ GitLab handbook အရ DRI က project, initiative, activity တစ်ခုကို ပိုင်တယ်။ နောက်ဆုံး ဆုံးဖြတ်ခွင့် ရှိတယ်၊ ဒါပေမဲ့ သက်ဆိုင်သူတွေကို တိုင်ပင်ရမယ်။ RACI ထဲက A နဲ့ ညီတယ်။

RACI က matrix တစ်ခုလုံး ဖြစ်ပြီး DRI ကတော့ "ဒီအလုပ်အတွက် နာမည် တစ်ခု" ပါ။ ပိုရိုးရှင်းလို့ startup နဲ့ အဖွဲ့ငယ်တွေမှာ ပိုသုံးဖြစ်တယ်။

DRI ကောင်းတစ်ယောက် သတ်မှတ်ရင် team နာမည် မဟုတ်ဘဲ လူနာမည် ဖြစ်ရမယ်။ "Backend team" မဟုတ်ဘဲ "မောင်မောင်" ပေါ့။ "ဒီ action item ကို ဇန်နဝါရီ ၁၅ မတိုင်ခင်" လို အချိန် ပါရမယ်။ ဆုံးဖြတ်ခွင့် ပါရမယ်၊ owner ဖြစ်ပေမဲ့ approve တောင်းနေရရင် owner အစစ် မဟုတ်ဘူး။ ခွင့်ယူရင် ဘယ်သူ့ကို လွှဲမလဲ ရေးထားရမယ်။

### 47.5 Code ထဲမှာ ownership: CODEOWNERS

GitHub ရဲ့ `CODEOWNERS` ဖိုင်က ownership ကို rule ကနေ automation (အခန်း ၄၂) ဖြစ်အောင် ပြောင်းပေးတယ်။

```text
# .github/CODEOWNERS
/db/migrations/   @org/dba-team
/infra/           @org/platform
/payments/        @alice @bob
```

PR က အဲ့ဒီ path ကို ပြင်ရင် owner ဆီ review ကို အလိုအလျောက် တောင်းတယ်။ Branch protection မှာ "require review from Code Owners" ဖွင့်ထားရင် owner တစ်ယောက်ယောက် approve မပေးဘဲ merge မရဘူး။ Pattern တွေကို အစဉ်လိုက် စစ်ပြီး နောက်ဆုံး ကိုက်တဲ့ pattern က အနိုင်ရတယ်။

သတိထားရမှာက owner အုပ်စုထဲက တစ်ယောက် approve ရင် လုံလောက်တာပါ။ ဒါကြောင့် owner team အကြီးကြီး ထည့်ထားရင် diffusion of responsibility ပြန်ဖြစ်နိုင်တယ်။

Service အဆင့်မှာလည်း အလားတူပါပဲ။ Service catalog ထဲမှာ service တိုင်းအတွက် owner team, on-call rotation, runbook link ပါအောင် ထားပါ။ Owner မရှိတဲ့ service ကို orphan လို့ သတ်မှတ်ပြီး ရှာထားပါ။

### 47.6 Accountability နဲ့ blame မတူဘူး

Blameless postmortem (အခန်း ၃၇) နဲ့ accountability က ဆန့်ကျင်ဘက်လို ထင်ရပေမဲ့ မဟုတ်ပါဘူး။

| | Blame | Accountability |
| --- | --- | --- |
| ကြည့်တဲ့ဘက် | နောက်ကြောင်းကို ကြည့်ပြီး "ဘယ်သူ မှားလဲ" | ရှေ့ကို ကြည့်ပြီး "ဘယ်သူ ပြင်မလဲ" |
| မေးခွန်း | "မင်း ဘာလို့ ဒါ လုပ်တာလဲ" | "နောက်တစ်ခါ မဖြစ်အောင် ဘာလုပ်မလဲ၊ ဘယ်သူ ပိုင်မလဲ" |
| ရလဒ် | အမှားကို ဖုံး (အခန်း ၄၆) | Action item ပြီးမြောက် |
| Incident ပြီးရင် | ပြစ်ဒဏ် | Owner + deadline + follow-up |

ဒါကို forward-looking accountability လို့ ခေါ်ကြတယ်။ ဖြစ်ပြီးသား အမှားကို အပြစ်ပေးတာ မဟုတ်ဘဲ ပြင်ဖို့ တာဝန်ယူတာပါ။ Just culture သုတေသီ Sidney Dekker ကလည်း ပြစ်ဒဏ်ပေးတာကို နောက်ဆုံးရွေးချယ်စရာ (last resort) လို့ ယူဆပြီး ပြန်လည်ကုစားတဲ့ (restorative) ချဉ်းကပ်မှုကို အားပေးတယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Owner နာမည် တစ်ခု ရှင်းရှင်း သတ်မှတ်လိုက်တာနဲ့ ကြာနေတဲ့ ပြဿနာ ချက်ချင်း ပြီးသွားခဲ့တာ၊ ဒါမှမဟုတ် "team" ကို owner ပေးထားလို့ ဘယ်တော့မှ မပြီးခဲ့တာ။

### 47.7 Handoff: ownership ပျောက်တတ်တဲ့ နေရာ

Ownership က ကြားနေရာ (seam) တွေမှာ ပျောက်တတ်တယ်။ On-call shift ပြောင်းတဲ့အခါ ဆက်ဖြစ်နေတဲ့ ပြဿနာက ပျောက်သွားတတ်တယ်။ Reorg ပြီးရင် service ကို ဘယ်သူ ယူလဲ မရှင်းဘူး။ လူထွက်သွားရင် "သူရေးခဲ့တာ" ပဲ ကျန်တယ် (အခန်း ၄၉)။ Incident ကနေ postmortem, action item ကို ရောက်တဲ့အခါ incident commander က action item ကို ပိုင်လား မရှင်းဘူး။

ဒါကို ပြင်ဖို့ handoff မှာ ရှင်းရှင်း လက်ခံခိုင်းပါ။ "ငါ ယူပြီ" လို့ ပြောတဲ့ explicit acknowledgment မပါရင် လက်လွှဲ မပြီးသေးဘူးလို့ သတ်မှတ်ပါ။ Incident response (အခန်း ၃၆) မှာ IC role လွှဲတဲ့အခါ "ငါ IC ယူပြီ" လို့ ကြေညာတာ ဒီအတွက်ပါ။

### 47.8 AI agent ပါတဲ့ ownership

Agent နဲ့ အလုပ်လုပ်တဲ့အခါ ownership က ဇဝေဇဝါ ဖြစ်လွယ်တယ်။

| မေးခွန်း | အဖြေ |
| --- | --- |
| Agent ရေးတဲ့ code ကို ဘယ်သူ ပိုင်လဲ | Merge လုပ်တဲ့သူ ပိုင်တယ်။ Agent မှာ account မရှိ၊ on-call မလုပ်နိုင် |
| Agent က PR ဖွင့်ပြီး လူက approve လုပ်တယ်၊ ပျက်ရင် | Approver နဲ့ author (agent ကို run ခိုင်းတဲ့သူ) |
| Agent ကို ဘယ်သူ configure လဲ | Agent config နဲ့ AGENTS.md ကိုလည်း CODEOWNERS ထဲ ထည့် |
| Agent က incident ကို auto-remediate လုပ်တယ် | Remediation script ရဲ့ owner နဲ့ escalation path |

အဓိက အချက်က agent က R ဖြစ်နိုင်ပေမဲ့ A ဘယ်တော့မှ မဖြစ်ဘူး ဆိုတာပါ။ Accountable က လူ ဖြစ်ရမယ်။ "AI လုပ်တာပါ" ဆိုတာ accountability ကို ရှောင်တာပါ။

Agent အများ ပါတဲ့ workflow မှာ diffusion of responsibility က agent တွေကြားမှာလည်း ဖြစ်နိုင်တယ်။ Reviewer agent က "test agent စစ်ပြီးသား" လို့ ယူဆတယ်၊ test agent က "reviewer agent ကြည့်မှာ" လို့ ယူဆတယ်။ Agent တစ်ခုစီ ဘာကို စစ်ရမလဲ ဆိုတာ ရှင်းရှင်း ခွဲထားပါ။

### 47.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Ownership ပုံစံ | RACI + service catalog + CODEOWNERS | DRI + CODEOWNERS | ကိုယ်က A၊ agent က R |
| အဓိက ပြဿနာ | Team ကြား seam, reorg | လူတိုင်း အကုန်လုပ်လို့ ဘယ်သူမှ မပိုင် | "နောက်မှ လုပ်မယ်" ဆိုပြီး future self ကို လွှဲ |
| Action item | Ticket + owner + SLA | DRI + deadline | Issue + due date + ကိုယ့်ကိုယ်ကို reminder |
| Agent | Agent config ကို platform team ပိုင် | AGENTS.md ကို tech lead ပိုင် | AGENTS.md ကို ကိုယ်ပိုင်၊ ပုံမှန် review |

One-man team မှာ ownership က ရှင်းပေမဲ့ "future me" ဆိုတဲ့ diffusion ရှိတယ်။ "နောက်ကျရင် ငါ ပြင်လိုက်မယ်" ဆိုတာပါ။ Future me ကို DRI လုပ်မယ်ဆိုရင် deadline ပါမှ ဖြစ်မယ်။

## မှတ်ထားရန်

- Diffusion of responsibility အရ လူများလေ ကိုယ်တိုင်လုပ်ဖို့ နည်းလေပါ။
- Ownership မရှိရင် layer က အချက်ပေးနေပေမဲ့ ဘာမှ မဖြစ်လာဘူး။
- RACI မှာ A တစ်ယောက်တည်း ဖြစ်ရမယ်။ အရေးကြီးတဲ့ နေရာမှာပဲ သုံးပါ။
- DRI မှာ team မဟုတ်ဘဲ လူနာမည်၊ deadline၊ ဆုံးဖြတ်ခွင့်၊ လက်လွှဲ plan ပါရမယ်။
- CODEOWNERS က ownership ကို automation ဖြစ်စေတယ်။ Owner team ကြီးကြီး မထည့်ပါနဲ့။
- Accountability က ရှေ့ကိုကြည့်တဲ့ တာဝန်၊ blame က နောက်ကြောင်းကြည့်တဲ့ အပြစ်ပါ။
- Handoff မှာ "ငါ ယူပြီ" လို့ ရှင်းရှင်း လက်ခံခိုင်းပါ။
- Agent က R ဖြစ်နိုင်ပေမဲ့ A ဘယ်တော့မှ မဖြစ်ဘူး။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် alert channel ထဲက လက်မခံရသေးတဲ့ အဟောင်းဆုံး alert ကို ရှာပါ။ ဘယ်သူ ပိုင်သင့်လဲ။ နာမည် တစ်ခု သတ်မှတ်ပါ။
2. နောက်ဆုံး postmortem ရဲ့ action item တွေကို ကြည့်ပါ။ တစ်ခုစီမှာ လူနာမည်နဲ့ deadline ပါလား။
3. ကိုယ့် repo မှာ `CODEOWNERS` ရှိလား။ မရှိရင် migration, infra, agent config folder သုံးခုအတွက် စရေးပါ။
## Sources

- Darley, J. M. & Latané, B. (1968). [Bystander intervention in emergencies: diffusion of responsibility](https://pubmed.ncbi.nlm.nih.gov/5645600). *Journal of Personality and Social Psychology*, 8(4), 377–383. ရာခိုင်နှုန်းများကို [Wikipedia: Diffusion of responsibility](https://en.wikipedia.org/wiki/Diffused_responsibility) က အကျဉ်းချုပ်အတိုင်း ဖော်ပြ။
- Wikipedia. [Murder of Kitty Genovese](https://en.wikipedia.org/wiki/Murder_of_Kitty_Genovese) — NYT 2016 ပြန်လည်ပြင်ဆင်ချက်။
- AHRQ PSNet. [In Conversation With… Sidney Dekker](https://psnet.ahrq.gov/perspective/conversation-sidney-dekker-ma-msc-phd).
- Philpot, R. et al. (2019). [Would I be helped? Cross-national CCTV footage shows that intervention is the norm in public conflicts](https://doi.org/10.1037/amp0000469). *American Psychologist*.
- GitLab Handbook. [Directly Responsible Individuals (DRI)](https://handbook.gitlab.com/handbook/people-group/directly-responsible-individuals/).
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
