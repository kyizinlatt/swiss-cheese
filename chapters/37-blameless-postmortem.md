# အခန်း ၃၇ — Blameless postmortem နဲ့ "5 whys" ရဲ့ ကန့်သတ်ချက်

![Chapter 37 illustration](../assets/chapter-37-blameless-postmortem.png)

> Postmortem meeting။ Slide ပေါ်မှာ —
>
> **Root cause: Engineer က production database ကို staging လို့ ထင်ပြီး command run ခဲ့တယ်။**
> **Action item: Engineer တွေ ပိုသတိထားရန်။**
>
> Meeting ပြီးတယ်။ အဲ့ဒီ engineer က နောက်ပိုင်း ဘာမှ ပြောရဲတော့ဘူး။ ခြောက်လကြာတော့ တခြား engineer တစ်ယောက်က အတူတူ အမှားကို လုပ်တယ်။ သူ့ terminal ကလည်း production နဲ့ staging အရောင် တူနေတုန်းပဲ။

## ဒီအခန်းပြီးရင်

- Blameless postmortem ရဲ့ အဓိပ္ပာယ်နဲ့ ဘာကြောင့် လိုလဲ နားလည်မယ်။
- "Human error" ကို အဆုံးသတ် မဟုတ်ဘဲ **အစ** အဖြစ် မြင်တတ်မယ်။
- 5 whys ရဲ့ ကန့်သတ်ချက်ကို သိပြီး ပိုကောင်းတဲ့ နည်း သုံးတတ်မယ်။
- Postmortem ကောင်း တစ်ခု ရေးတတ်မယ်။

### 37.1 Postmortem ဆိုတာ

Postmortem (incident review, post-incident review လို့လည်း ခေါ်) — incident ပြီးနောက် **ဘာဖြစ်ခဲ့လဲ၊ ဘာကြောင့်လဲ၊ ဘာ ပြောင်းမလဲ** ကို ရေးသားတဲ့ စာတမ်း။

Google SRE စာအုပ်ရဲ့ "Postmortem Culture" အခန်းက postmortem ရေးဖို့ **trigger ကို ကြိုတင် သတ်မှတ်** ဖို့ အကြံပြုတယ် —

- User မြင်ရတဲ့ downtime/degradation threshold ကျော်
- Data ပျောက်ဆုံးမှု **ဘယ်လောက်ပဲ ဖြစ်ဖြစ်**
- On-call ဝင်ရောက်မှု (rollback, traffic လွှဲ)
- ဖြေရှင်းချိန် threshold ကျော်
- **Monitoring fail** — လူက ကိုယ်တိုင် တွေ့မှ သိရ
- Stakeholder တစ်ယောက်ယောက် တောင်းဆို

နောက်ဆုံး မတိုင်ခင် အချက် စိတ်ဝင်စားစရာ — monitoring က မဖမ်းဘဲ လူက တွေ့ရင် **observability layer ရဲ့ အပေါက်** (အခန်း ၃၄) ပါ — incident ငယ်ငယ်လေး ဖြစ်ပေမဲ့ သင်ခန်းစာ ရှိတယ်။

### 37.2 Blameless — ဘာကြောင့်လဲ

SRE စာအုပ်ရဲ့ အဓိပ္ပာယ် — postmortem က "**ဘယ်သူ ဒါမှမဟုတ် ဘယ် team ကိုမှ အပြစ်မတင်ဘဲ** incident ရဲ့ contributing cause (ပံ့ပိုးတဲ့ အကြောင်းရင်း) တွေကို ဖော်ထုတ်" ရင် blameless ဖြစ်တယ်။ လူတိုင်းက သူတို့မှာ ရှိတဲ့ အချက်အလက်နဲ့ **စေတနာ ကောင်းနဲ့** လုပ်ခဲ့တယ်လို့ ယူဆတယ်။

ပြီးတော့ —

> "လူကို 'ပြင်' လို့ မရဘူး။ ဒါပေမဲ့ လူတွေ မှန်ကန်တဲ့ ရွေးချယ်မှု လုပ်နိုင်အောင် ပံ့ပိုးတဲ့ **system နဲ့ process** ကို ပြင်လို့ရတယ်။"

Etsy ရဲ့ John Allspaw (2012) က blameless ရဲ့ လက်တွေ့ အကြောင်းပြချက်ကို ရှင်းတယ် — အပြစ်ပေးခံရမှာ ကြောက်ရင် လူတွေက **အသေးစိတ်ကို ဖုံး** တယ်။ အသေးစိတ် ဖုံးရင် failure ရဲ့ အကြောင်းရင်းတွေ မမြင်ရဘူး။ မမြင်ရရင် ထပ်ဖြစ်တယ်။

```mermaid
flowchart LR
    A[အမှား] --> B[အပြစ်ပေး]
    B --> C[လူတွေ အသေးစိတ် ဖုံး]
    C --> D[အကြောင်းရင်း မမြင်]
    D --> E[ပြင်ဆင်ချက် မရှိ]
    E --> A
```

Allspaw က "ဒီ စက်ဝိုင်းကို ရှောင်ရမယ်" လို့ ပြောတယ်။

**Blameless ≠ accountability မရှိ**။ Allspaw ရဲ့ "Just Culture" — engineer တွေ အပြစ်လွတ်ငြိမ်းခွင့် ရတာ မဟုတ်ဘူး။ သူတို့ကိုယ်တိုင် ကိုယ့် အမှားကို အကောင်းဆုံး သိလို့ **ထပ်မဖြစ်အောင် ကူညီဖို့** တာဝန် ရှိတယ်။ Accountability = "ငါ ဘာလုပ်ခဲ့လဲ၊ ဘာကြောင့် လုပ်ခဲ့လဲ ပြောပြမယ်၊ ပြင်ဖို့ ကူညီမယ်"။ Blame = "မင်း မှားလို့"။

(Just culture မှာ ကျိုးကြောင်း ချင့်ချိန်ချက် ရှိတယ် — တမင် အန္တရာယ်ပြုခြင်း, အကြိမ်ကြိမ် ဂရုမစိုက်ခြင်းကို blameless က ဖုံးကွယ်မပေးဘူး။ ဒါပေမဲ့ ဒါတွေ ရှားတယ် — incident အများစုက စေတနာကောင်းနဲ့ လူတွေကနေ ဖြစ်တယ်။)

### 37.3 "Human error" က အစ — အဆုံး မဟုတ်

ပွဲဦး scene ရဲ့ "root cause: engineer မှား" က ဘာကြောင့် အသုံးမဝင်လဲ —

- **Action item မရှိ** — "ပိုသတိထား" က action မဟုတ်ဘူး (အခန်း ၄၂ — rule ≠ guardrail)။
- **နောက်တစ်ယောက်လည်း မှားမယ်** — အခြေအနေ မပြောင်းလို့။
- **"Bad apple theory"** — Allspaw ရဲ့ စကား — လူကို ဖယ်ရှားတာက error ရဲ့ နောက်ခံ အကြောင်းရင်းကို မဖယ်ရှားဘူး။

Allspaw ရဲ့ "**second story**" — "human error" မှာ ရပ်မယ့်အစား **အဲ့ဒီအချိန်မှာ အဲ့ဒီ လုပ်ဆောင်ချက်က ဘာကြောင့် ကျိုးကြောင်း ဆီလျော်ပုံ ပေါ်ခဲ့လဲ** ဆိုတဲ့ system အခြေအနေကို ရှာ။

ပွဲဦး scene ရဲ့ second story —

| မေးခွန်း | အဖြေ (ဥပမာ) |
| --- | --- |
| Production နဲ့ staging ကို ဘာကြောင့် မခွဲနိုင်ခဲ့လဲ | Terminal prompt, hostname တူ — အရောင် မကွာ |
| ဘာကြောင့် production credential က လက်ထဲ ရှိနေလဲ | Debug လုပ်ဖို့ ပေးထားပြီး မပြန်ရုပ် |
| ဘာကြောင့် ည ၁၁ နာရီမှာ လုပ်နေလဲ | Replication lag ကြောင့် page — တစ်နေ့လုံး အလုပ် |
| Command က ဘာကြောင့် confirm မမေးလဲ | Tool က ဒီဇိုင်းအရ မမေး |
| ဘာကြောင့် ချက်ချင်း မသိလဲ | Command output က environment မပြ |

ဒီအဖြေ တစ်ခုချင်းက **action item** ဖြစ်တယ် — prompt အရောင်, credential timeout, on-call load, confirm step, output ပြင်။ ဒါ Swiss cheese ရဲ့ latent condition (အခန်း ၂) တွေပါ။

**Hindsight bias** (အခန်း ၃) ကိုလည်း သတိ — နောက်ပြန်ကြည့်ရင် "ဒါ ရှင်းနေတာပဲ" ထင်ရတယ်။ ဒါပေမဲ့ အဲ့ဒီအချိန်က လူမှာ ရလဒ်ကို မသိခဲ့ဘူး။ Allspaw — နောက်မှ သိတဲ့ အချက်နဲ့ ယခင် ဆုံးဖြတ်ချက်ကို မဆုံးဖြတ်နဲ့၊ လူတွေ အလုပ်လုပ်ခဲ့တဲ့ ပတ်ဝန်းကျင်ကို အာရုံစိုက်။

### 37.4 5 whys ရဲ့ ကန့်သတ်ချက်

"5 whys" — ပြဿနာကနေ "ဘာကြောင့်လဲ" ကို ငါးခါ မေးပြီး root cause ရောက်တယ်လို့ ယူဆတဲ့ နည်း (Toyota ကနေ လာ)။ ရိုးရှင်းလို့ လူကြိုက်များတယ်။

Alan Card (2017, *BMJ Quality & Safety*) က ကျန်းမာရေး ဘေးကင်းရေး နယ်ပယ်မှာ 5 whys ကို ဝေဖန်တယ် —

| ပြဿနာ | ရှင်းလင်းချက် |
| --- | --- |
| **လမ်းကြောင်း တစ်ခုတည်း** | ပြဿနာ တစ်ခုကို causal chain တစ်ခုတည်း။ Team မတူရင် chain မတူ — ရလဒ်က ပုဂ္ဂလဓိဋ္ဌာန် |
| **Root cause တစ်ခုတည်း** | Accident တွေမှာ root cause တစ်ခုတည်း ရှိတာ ရှား။ Card ရဲ့ tree diagram ဥပမာမှာ အကြောင်းရင်းနဲ့ ပံ့ပိုးချက် ~၇၅ ခု ရှိပြီး 5 whys က အများဆုံး ၁–၂ ခု (၃% အောက်) ပဲ ထောက်ပြ |
| **အဝေးဆုံး အကြောင်းရင်းကို ဦးစားပေး** | ပဉ္စမ "why" ကို အလေးပေး — ဒါပေမဲ့ အနီးက control (forcing function) က ပိုထိရောက်နိုင် |
| **ပံ့ပိုးချက်တွေ ပျောက်** | Culture, လူအင်အား စတာတွေ ခွဲခြမ်းစိတ်ဖြာမှုကနေ ကျသွား |
| **ရိုးရှင်းလွန်း** | Card က "simple" မဟုတ်ဘဲ "simplistic" လို့ ခေါ် — သင်ခန်းစာ အများစုကို ချန်ထား |

Card က 5 whys ကို သင်ကြားရေး ဥပမာအဖြစ် မကြာခဏ ပြောတဲ့ "Washington Monument" ဇာတ်လမ်းကိုလည်း စစ်တယ် — Joel Gross ရဲ့ စုံစမ်းချက်အရ တကယ်တော့ Lincoln Memorial ဖြစ်ပြီး ဇာတ်လမ်းရဲ့ အသေးစိတ် အများအပြား မမှန်ဘူး၊ ပြီးတော့ အဖြေ (မီး တစ်နာရီ နောက်ကျ ဖွင့်) က ခရီးသွားတွေ ညည်းလို့ ပြန်ဖျက်ခဲ့ရတယ် — **system တစ်ခုလုံးကို မမြင်ဘဲ ဆောက်တဲ့ ဖြေရှင်းချက် ပျက်နိုင်** ကြောင်း ပြတယ်။

ဒါက ဒီစာအုပ်ရဲ့ အဓိက အယူအဆနဲ့ ကိုက်တယ် — Swiss cheese မှာ **အပေါက် အများ တစ်တန်းတည်း** ကျမှ accident ဖြစ်တယ် (အခန်း ၂)။ Richard Cook ရဲ့ "How Complex Systems Fail" (အခန်း ၅) — complex system တွေရဲ့ failure မှာ "root cause" တစ်ခုတည်း မရှိဘူး။

### 37.5 5 whys အစား

5 whys ကို လုံးဝ မသုံးရ မဟုတ်ဘူး — သေးတဲ့ ပြဿနာ, စတင်ဖို့ အသုံးဝင်တယ်။ ဒါပေမဲ့ —

1. **"Why" အစား "How" နဲ့ "What"** — "ဘာကြောင့် မှားလဲ" ထက် "**ဘယ်လို** ဖြစ်ခဲ့လဲ"၊ "အဲ့ဒီအချိန် **ဘာ** သိခဲ့လဲ"။ "Why" က လူကို ကာကွယ်ခံ အနေအထား ရောက်စေတတ်တယ်။
2. **Contributing factors (ပံ့ပိုးချက်များ)** — Root cause တစ်ခု မဟုတ်ဘဲ factor အများ — technical, process, organizational, human factors။
3. **Swiss cheese ပုံ ဆွဲ** — ဘယ်အလွှာတွေ ရှိခဲ့လဲ၊ အလွှာ တစ်ခုချင်းမှာ အပေါက် ဘာလဲ၊ ဘယ်အလွှာက ဖမ်းခဲ့လဲ (ဖမ်းခဲ့တာ ရှိရင် — ဒါက ကောင်းတဲ့ သတင်း၊ ထိန်းထားရမယ်)။
4. **"ဘာက ကောင်းခဲ့လဲ"** — အခန်း ၅ ရဲ့ Safety-II — incident ကို ပိုမဆိုးအောင် ဘာက ကာကွယ်ခဲ့လဲ။ GitLab 2017 (အခန်း ၂၈) ရဲ့ manual LVM snapshot — ကံကောင်းခဲ့တာ ဘာလဲ၊ ကံကို စနစ် ဖြစ်အောင် ဘယ်လို လုပ်မလဲ။

### 37.6 Postmortem ကောင်း ပုံစံ

```markdown
# Postmortem: Checkout 5xx — 2026-11-12

**Status**: Draft / Reviewed / Action items complete
**Blameless**: ဒီစာတမ်းက လူကို မဟုတ်ဘဲ system ကို ကြည့်ပါတယ်။

## အကျဉ်း (၃ ကြောင်း)
## သက်ရောက်မှု
User ဘယ်နှယောက်၊ ဘယ်လောက်ကြာ၊ data ပျောက်လား၊ ငွေ
## Timeline (UTC + local)
| အချိန် | ဖြစ်ရပ် | ဘယ်ကနေ သိ |
## ဘယ်လို ဖြစ်ခဲ့လဲ (second story)
အဲ့ဒီအချိန် လူတွေ ဘာသိခဲ့လဲ၊ ဘာကြောင့် ကျိုးကြောင်း ဆီလျော်ပုံ ပေါ်ခဲ့လဲ
## Contributing factors
- Technical:
- Process:
- Detection (ဘာကြောင့် နောက်ကျမှ သိလဲ):
## ဘာက ကောင်းခဲ့လဲ
## ကံကောင်းခဲ့တာ
## Action items
| Action | အမျိုးအစား (design/guardrail/process/doc) | Owner | ရက် | Ticket |
```

Action item တွေ ရေးတဲ့အခါ — **design > guardrail (စက်က တား) > process > documentation** အစီအစဉ်နဲ့ ဦးစားပေး (အခန်း ၃၉, ၄၂)။ "Engineer တွေ ပိုသတိထား" က အောက်ဆုံး — တကယ်တော့ action item တောင် မဟုတ်ဘူး။

SRE စာအုပ်ရဲ့ review process — ပထမ draft ကို internal မျှဝေ, senior engineer တွေက ပြည့်စုံမှု စစ် (data အဓိက စုပြီးလား, impact အပြည့် ဆန်းစစ်ပြီးလား, အကြောင်းရင်း နက်လောက်လား, action plan နဲ့ priority သင့်လျော်လား), ပြီးမှ ပိုကျယ်တဲ့ audience ကို ဖြန့် — repository ထဲ သိမ်း။

### 37.7 Code agent နဲ့ postmortem

**Agent က အသုံးဝင်** —
- Incident doc, Slack, deploy log ကနေ timeline draft
- "ဒီ incident နဲ့ ဆင်တူတာ ယခင် postmortem ထဲမှာ ရှိလား" — repository ရှာ
- Action item တွေကို ticket အဖြစ် ပြောင်း

**သတိ** —
- **Agent ရဲ့ "root cause" ကို ယုံ** — Agent က 5 whys လို chain တစ်ခုတည်း ရေးတတ်တယ် — ရှင်းလင်းပြီး ယုံကြည်ရ ပုံပေါ်ပေမဲ့ factor အများ ပျောက်။
- **Agent incident မှာ "human error" ရဲ့ agent ဗားရှင်း** — "Agent က hallucinate လုပ်ခဲ့လို့" — ဒါလည်း အဆုံး မဟုတ်ဘဲ အစ။ Second story — agent ကို ဘာ context ပေးခဲ့လဲ, ဘာ permission ရှိခဲ့လဲ, ဘာ guardrail မရှိခဲ့လဲ, ဘာကြောင့် output ကို မစစ်ခဲ့လဲ (အခန်း ၁၈–၂၀)။ "Agent ကို ပိုသတိထားခိုင်း" ကလည်း action item မဟုတ်ဘူး — instruction file ထဲ စာကြောင်း ထပ်ထည့်တာ (rule) ထက် hook/sandbox (guardrail) ကို ဦးစားပေး။
- **Agent incident ကို blameless ဖြစ်အောင်** — "Agent သုံးတာ ကိုယ့်အပြစ်" လို့ လူတွေ ခံစားရရင် agent incident တွေကို ဖုံးမယ်။ Agent incident တွေက **သင်ခန်းစာ အသစ်** — မျှဝေဖို့ အားပေး။

### 37.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Trigger | ကြိုတင် သတ်မှတ် + severity | User-visible + data loss | User-visible + data loss + agent destructive action |
| ပုံစံ | Template + review + repository | Template (တစ်မျက်နှာ) | §37.6 ကို အတိုချုံ့ — markdown ဖိုင် repo ထဲ |
| Review | Senior review + ကျယ်ကျယ် ဖြန့် | Team meeting | နောက်တစ်ပတ် ကိုယ်တိုင် ပြန်ဖတ် |
| Action item | Ticket + tracking | Ticket | Issue + agent instruction/hook ပြင် |
| Blameless | ယဉ်ကျေးမှု + training | ခေါင်းဆောင်က ပုံသက်သေ | ကိုယ့်ကိုယ်ကို အပြစ်မတင် — system ကို ကြည့် |

One-man team မှာ blameless က ထူးဆန်းတယ်လို့ ထင်ရနိုင်တယ် — အပြစ်တင်မယ့် သူ မရှိဘူး။ ဒါပေမဲ့ **ကိုယ့်ကိုယ်ကို** အပြစ်တင်တာလည်း အတူတူ အလုပ်လုပ်တယ် — "ငါ ပေါ့ဆလို့" ဆိုပြီး ရပ်လိုက်ရင် system ကို မပြင်ဘူး။

## မှတ်ထားရန်

- Postmortem trigger ကို ကြိုတင် သတ်မှတ်။ Monitoring fail ပါ ထည့်။
- Blameless — လူကို မဟုတ်ဘဲ system ကို ပြင်။ အပြစ်ပေးရင် အသေးစိတ် ဖုံး → ထပ်ဖြစ်။
- Blameless ≠ accountability မရှိ — ပြောပြ, ပြင်ဖို့ ကူ။
- "Human error" = second story ရဲ့ အစ။ Hindsight bias ကို သတိ။
- 5 whys — လမ်းကြောင်း တစ်ခု, root cause တစ်ခု, ရိုးရှင်းလွန်း။ Contributing factors + Swiss cheese ပုံ + ဘာက ကောင်းခဲ့လဲ။
- Action item — design > guardrail > process > doc။ "ပိုသတိထား" ≠ action။
- Agent incident လည်း blameless — "agent hallucinate" က အစ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး postmortem (ဒါမှမဟုတ် ကိုယ်တိုင် မှားခဲ့တာ) တစ်ခုကို ယူပါ။ "Root cause" က လူ ဖြစ်နေလား။ §37.3 ဇယားလို second story မေးခွန်း ၅ ခု ရေးကြည့်ပါ။
2. Action item တွေကို design/guardrail/process/doc အဖြစ် ခွဲပါ။ ဘယ်နှခုက doc/process ပဲလဲ။
3. §37.6 template ကို repo ထဲ `docs/postmortems/TEMPLATE.md` အဖြစ် ထည့်ပါ။

## Sources

- Lunney, J. & Lueder, S. (2016). [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- Allspaw, J. (2012). [Blameless PostMortems and a Just Culture](https://www.etsy.com/codeascraft/blameless-postmortems). Etsy Code as Craft.
- Card, A. J. (2017). [The problem with '5 whys'](https://doi.org/10.1136/bmjqs-2016-005849). *BMJ Quality & Safety*, 26(8), 671–677.
- Cook, R. I. (1998). How Complex Systems Fail (ကြည့် — အခန်း ၅)။
