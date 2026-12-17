# အခန်း ၃၇ — Blameless postmortem နဲ့ "5 whys" ရဲ့ ကန့်သတ်ချက်

![Chapter 37 illustration](../assets/chapter-37-blameless-postmortem.png)

> Postmortem meeting။ Slide ပေါ်မှာ ဒီလို ရေးထားတယ်။
>
> Root cause: Engineer က production database ကို staging လို့ ထင်ပြီး command run ခဲ့တယ်။
> Action item: Engineer တွေ ပိုသတိထားရန်။
>
> Meeting ပြီးသွားတယ်။ အဲ့ဒီ engineer က နောက်ပိုင်း ဘာမှ ပြောရဲတော့ဘူး။ ခြောက်လကြာတော့ တခြား engineer တစ်ယောက်က အတူတူ အမှားကို ထပ်လုပ်တယ်။ သူ့ terminal မှာလည်း production နဲ့ staging အရောင် တူနေတုန်းပဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Incident ပြီးနောက် တစ်ယောက်ယောက်ကို (ဒါမှမဟုတ် ကိုယ့်ကိုယ်ကို) အပြစ်တင်ပြီး ပြီးသွားခဲ့လို့ ပြဿနာ ထပ်ဖြစ်ခဲ့တာ၊ ဒါမှမဟုတ် အပြစ်မတင်ဘဲ system ကို ကြည့်လိုက်တော့ အကြောင်းရင်း အစစ် ပေါ်လာခဲ့တာ။

## ဒီအခန်းပြီးရင်

- Blameless postmortem ဆိုတာ ဘာလဲ၊ ဘာကြောင့် လိုလဲ နားလည်မယ်။
- "Human error" ကို အဆုံးသတ် မဟုတ်ဘဲ အစအဖြစ် မြင်တတ်မယ်။
- 5 whys ရဲ့ ကန့်သတ်ချက်ကို သိပြီး ပိုကောင်းတဲ့ နည်း သုံးတတ်မယ်။
- Postmortem ကောင်း တစ်ခု ရေးတတ်မယ်။

### 37.1 Postmortem ဆိုတာ

Postmortem (incident review, post-incident review လို့လည်း ခေါ်တယ်) ဆိုတာ incident ပြီးနောက် ဘာဖြစ်ခဲ့လဲ၊ ဘာကြောင့်လဲ၊ ဘာပြောင်းမလဲ ဆိုတာ ရေးတဲ့ စာတမ်းပါ။

Google SRE စာအုပ်ရဲ့ "Postmortem Culture" အခန်းက postmortem ရေးရမယ့် trigger တွေကို ကြိုသတ်မှတ်ထားဖို့ အကြံပြုတယ်။ User မြင်ရတဲ့ downtime ဒါမှမဟုတ် degradation က threshold ကျော်ရင်၊ data ပျောက်တာ ဘယ်လောက်ပဲ နည်းနည်း၊ on-call က rollback ဒါမှမဟုတ် traffic လွှဲတာလို ဝင်ကိုင်ရရင်၊ ဖြေရှင်းချိန်က threshold ကျော်ရင်၊ monitoring မဖမ်းနိုင်ဘဲ လူက ကိုယ်တိုင် တွေ့မှ သိရရင်၊ stakeholder တစ်ယောက်ယောက်က တောင်းဆိုရင် ရေးရမယ်။

Monitoring fail ဆိုတဲ့ အချက်က စိတ်ဝင်စားစရာပါ။ Monitoring က မဖမ်းဘဲ လူက တွေ့ရတယ်ဆိုတာ observability layer (အခန်း ၃၄) မှာ အပေါက် ရှိနေတာပါ။ Incident က သေးနေရင်တောင် သင်ခန်းစာ ရှိတယ်။

### 37.2 Blameless ဖြစ်ရတဲ့ အကြောင်း

SRE စာအုပ်ရဲ့ အဓိပ္ပာယ်အရ ဘယ်သူ ဒါမှမဟုတ် ဘယ် team ကိုမှ အပြစ်မတင်ဘဲ incident ကို ဖြစ်စေတဲ့ contributing cause တွေကို ဖော်ထုတ်ရင် postmortem က blameless ဖြစ်တယ်။ လူတိုင်းက သူတို့မှာ ရှိတဲ့ အချက်အလက်နဲ့ စေတနာကောင်းနဲ့ လုပ်ခဲ့တယ်လို့ ယူဆတယ်။ စာအုပ်က ဆက်ပြီး လူကို "ပြင်" လို့ မရဘူး၊ ဒါပေမဲ့ လူတွေ မှန်ကန်တဲ့ ရွေးချယ်မှု လုပ်နိုင်အောင် ပံ့ပိုးတဲ့ system နဲ့ process ကိုတော့ ပြင်လို့ရတယ်လို့ ဆိုတယ်။

Etsy က John Allspaw (2012) က blameless ရဲ့ လက်တွေ့ အကြောင်းပြချက်ကို ရှင်းပြတယ်။ အပြစ်ပေးခံရမှာ ကြောက်ရင် လူတွေက အသေးစိတ်ကို ဖုံးတယ်။ အသေးစိတ် ဖုံးရင် failure ရဲ့ အကြောင်းရင်းတွေကို မမြင်ရဘူး။ မမြင်ရရင် ထပ်ဖြစ်တယ်။

```mermaid
flowchart LR
    A[အမှား] --> B[အပြစ်ပေး]
    B --> C[လူတွေ အသေးစိတ် ဖုံး]
    C --> D[အကြောင်းရင်း မမြင်]
    D --> E[ပြင်ဆင်ချက် မရှိ]
    E --> A
```

Allspaw က ဒီစက်ဝိုင်းကို ရှောင်ရမယ်လို့ ပြောတယ်။

Blameless ဆိုတာ accountability မရှိတာ မဟုတ်ပါဘူး။ Allspaw ရဲ့ "Just Culture" မှာ engineer တွေ အပြစ်လွတ်ငြိမ်းခွင့် ရတာ မဟုတ်ဘူး။ ကိုယ့်အမှားကို ကိုယ်ကအကောင်းဆုံး သိတာမို့ ထပ်မဖြစ်အောင် ကူညီဖို့ တာဝန်ရှိတယ်။ Accountability ဆိုတာ "ငါ ဘာလုပ်ခဲ့လဲ၊ ဘာကြောင့် လုပ်ခဲ့လဲ ပြောပြမယ်၊ ပြင်ဖို့ ကူညီမယ်" ဆိုတာပါ။ Blame ကတော့ "မင်း မှားလို့" ဆိုတာပါ။

Just culture မှာ ကျိုးကြောင်း ချင့်ချိန်ချက်လည်း ရှိပါတယ်။ တမင် အန္တရာယ်ပြုတာ၊ အကြိမ်ကြိမ် ဂရုမစိုက်တာကို blameless က ဖုံးမပေးဘူး။ ဒါပေမဲ့ ဒါမျိုး ရှားပါတယ်။ Incident အများစုက စေတနာကောင်းနဲ့ လုပ်တဲ့ လူတွေကနေ ဖြစ်တာပါ။

### 37.3 "Human error" က အစ၊ အဆုံး မဟုတ်

အခန်းအစက "root cause: engineer မှားတယ်" ဆိုတာ ဘာကြောင့် အသုံးမဝင်လဲ။ "ပိုသတိထား" ဆိုတာ action မဟုတ်ဘူး (အခန်း ၄၂ မှာ rule နဲ့ guardrail မတူဘူးလို့ ပြောမယ်)။ အခြေအနေ မပြောင်းတော့ နောက်တစ်ယောက်လည်း မှားမှာပဲ။ Allspaw ခေါ်တဲ့ "bad apple theory" အရ လူကို ဖယ်ရှားလိုက်ရုံနဲ့ error ရဲ့ နောက်ခံ အကြောင်းရင်းကို မဖယ်ရှားနိုင်ဘူး။

Allspaw က "second story" ကို ရှာဖို့ ပြောတယ်။ "Human error" မှာ ရပ်မယ့်အစား အဲ့ဒီအချိန်မှာ အဲ့ဒီ လုပ်ဆောင်ချက်က ဘာကြောင့် ကျိုးကြောင်းဆီလျော်တယ်လို့ ထင်ရခဲ့လဲ ဆိုတဲ့ system အခြေအနေကို ရှာတာပါ။

အခန်းအစက ဇာတ်လမ်းရဲ့ second story က ဒီလို ဖြစ်နိုင်တယ်။

| မေးခွန်း | အဖြေ (ဥပမာ) |
| --- | --- |
| Production နဲ့ staging ကို ဘာကြောင့် ခွဲမသိခဲ့လဲ | Terminal prompt နဲ့ hostname တူ၊ အရောင် မကွာ |
| Production credential က ဘာကြောင့် လက်ထဲ ရှိနေလဲ | Debug လုပ်ဖို့ ပေးထားပြီး ပြန်မရုပ်ခဲ့ |
| ဘာကြောင့် ည ၁၁ နာရီမှာ လုပ်နေလဲ | Replication lag ကြောင့် page တက်၊ တစ်နေ့လုံး အလုပ်လုပ်ထားပြီး |
| Command က ဘာကြောင့် confirm မမေးလဲ | Tool ကို ဒီဇိုင်းကတည်းက မမေးအောင် လုပ်ထား |
| ဘာကြောင့် ချက်ချင်း မသိလဲ | Command output က environment ကို မပြ |

ဒီအဖြေ တစ်ခုချင်းက action item ဖြစ်လာတယ်။ Prompt အရောင်ခွဲ၊ credential timeout ထား၊ on-call load လျှော့၊ confirm step ထည့်၊ output ပြင်။ ဒါတွေက Swiss cheese ရဲ့ latent condition (အခန်း ၂) တွေပါ။

Hindsight bias (အခန်း ၃) ကိုလည်း သတိထားပါ။ နောက်ပြန်ကြည့်ရင် "ဒါ ရှင်းနေတာပဲ" လို့ ထင်ရတယ်။ ဒါပေမဲ့ အဲ့ဒီအချိန်က လူက ရလဒ်ကို မသိခဲ့ဘူး။ Allspaw ကလည်း နောက်မှ သိတဲ့ အချက်တွေနဲ့ ယခင် ဆုံးဖြတ်ချက်ကို မတရားစီရင်ဖို့ မဟုတ်ဘဲ လူတွေ အလုပ်လုပ်ခဲ့တဲ့ ပတ်ဝန်းကျင်ကို အာရုံစိုက်ဖို့ ပြောတယ်။

### 37.4 5 whys ရဲ့ ကန့်သတ်ချက်

5 whys ဆိုတာ ပြဿနာကနေ "ဘာကြောင့်လဲ" ကို ငါးခါ မေးပြီး root cause ကို ရောက်တယ်လို့ ယူဆတဲ့ Toyota ကလာတဲ့ နည်းပါ။ ရိုးရှင်းလို့ လူကြိုက်များတယ်။

Alan Card (2017, *BMJ Quality & Safety*) က ကျန်းမာရေး ဘေးကင်းရေး နယ်ပယ်မှာ 5 whys ကို ဝေဖန်ထားတယ်။

| ပြဿနာ | ရှင်းလင်းချက် |
| --- | --- |
| လမ်းကြောင်း တစ်ခုတည်း | ပြဿနာ တစ်ခုကို causal chain တစ်ခုတည်းနဲ့ ကြည့်တယ်။ Team မတူရင် chain မတူ၊ ရလဒ်က ပုဂ္ဂလဓိဋ္ဌာန် ဖြစ်တယ် |
| Root cause တစ်ခုတည်း | Accident တွေမှာ root cause တစ်ခုတည်း ရှိတာ ရှားတယ်။ Card ရဲ့ tree diagram ဥပမာမှာ အကြောင်းရင်းနဲ့ ပံ့ပိုးချက် ၇၅ ခုလောက် ရှိပေမဲ့ 5 whys က အများဆုံး ၁ ခု ၂ ခု (၃% အောက်) ပဲ ထောက်ပြတယ် |
| အဝေးဆုံး အကြောင်းရင်းကို ဦးစားပေး | ပဉ္စမ "why" ကို အလေးပေးတယ်၊ ဒါပေမဲ့ forcing function လို အနီးက control က ပိုထိရောက်နိုင်တယ် |
| ပံ့ပိုးချက်တွေ ပျောက် | Culture, လူအင်အား စတာတွေ ခွဲခြမ်းစိတ်ဖြာမှုထဲက ကျသွားတယ် |
| ရိုးရှင်းလွန်း | Card က "simple" မဟုတ်ဘဲ "simplistic" လို့ ခေါ်တယ်၊ သင်ခန်းစာ အများစုကို ချန်ထားခဲ့တယ် |

Card က 5 whys ကို သင်ရာမှာ မကြာခဏ ဥပမာပေးတဲ့ "Washington Monument" ဇာတ်လမ်းကိုလည်း စစ်ကြည့်တယ်။ Joel Gross ရဲ့ စုံစမ်းချက်အရ တကယ်က Lincoln Memorial ဖြစ်ပြီး ဇာတ်လမ်းရဲ့ အသေးစိတ် အတော်များများ မမှန်ဘူး။ ဒါ့အပြင် ဖြေရှင်းချက် (မီးကို တစ်နာရီ နောက်ကျမှ ဖွင့်တာ) ကိုလည်း ခရီးသွားတွေ ညည်းလို့ ပြန်ဖျက်ခဲ့ရတယ်။ System တစ်ခုလုံးကို မမြင်ဘဲ ဆောက်တဲ့ ဖြေရှင်းချက်က ပျက်တတ်တယ် ဆိုတာ ပြနေတာပါ။

ဒါက ဒီစာအုပ်ရဲ့ အဓိက အယူအဆနဲ့ ကိုက်တယ်။ Swiss cheese မှာ အပေါက် အများကြီး တစ်တန်းတည်း ကျမှ accident ဖြစ်တယ် (အခန်း ၂)။ Richard Cook ရဲ့ "How Complex Systems Fail" (အခန်း ၅) ကလည်း complex system တွေရဲ့ failure မှာ root cause တစ်ခုတည်း မရှိဘူးလို့ ဆိုတယ်။

### 37.5 5 whys အစား ဘာသုံးမလဲ

5 whys ကို လုံးဝ မသုံးရဘူး မဟုတ်ပါဘူး။ ပြဿနာ သေးသေးလေးတွေမှာ စဖို့ အသုံးဝင်ပါတယ်။ ဒါပေမဲ့ ဒီလို ချဲ့ကြည့်ပါ။

1. "Why" အစား "How" နဲ့ "What" ကို မေးပါ။ "ဘာကြောင့် မှားတာလဲ" ထက် "ဘယ်လို ဖြစ်ခဲ့တာလဲ"၊ "အဲ့ဒီအချိန်က ဘာတွေ သိခဲ့လဲ" လို့ မေးပါ။ "Why" က လူကို ကာကွယ်ခံ အနေအထား ရောက်စေတတ်တယ်။
2. Root cause တစ်ခုတည်း မဟုတ်ဘဲ technical, process, organizational, human factors ဆိုပြီး contributing factor အများကို ရှာပါ။
3. Swiss cheese ပုံ ဆွဲကြည့်ပါ။ ဘယ်အလွှာတွေ ရှိခဲ့လဲ၊ တစ်ခုချင်းမှာ ဘာအပေါက် ရှိလဲ၊ ဘယ်အလွှာက ဖမ်းခဲ့လဲ။ ဖမ်းခဲ့တဲ့ အလွှာ ရှိရင် ကောင်းတဲ့သတင်းပါ၊ ထိန်းထားပါ။
4. ဘာက ကောင်းခဲ့လဲ မေးပါ။ အခန်း ၅ ရဲ့ Safety-II အရ incident ကို ပိုမဆိုးအောင် ဘာက ကာကွယ်ခဲ့လဲ။ GitLab 2017 (အခန်း ၂၈) မှာ manual LVM snapshot လိုမျိုး ကံကောင်းခဲ့တာ ဘာလဲ၊ အဲ့ဒီကံကို စနစ်ဖြစ်အောင် ဘယ်လို လုပ်မလဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Incident တစ်ခုကို ပြန်သုံးသပ်တဲ့အခါ အကြောင်းရင်း တစ်ခုတည်း မဟုတ်ဘဲ အလွှာ အများ တစ်ပြိုင်နက် ပေါက်နေခဲ့တာ တွေ့ခဲ့တဲ့ အချိန်၊ ဒါမှမဟုတ် ကံကောင်းလို့သာ ပိုမဆိုးခဲ့တဲ့ အချိန်။

### 37.6 Postmortem ကောင်း ပုံစံ

```markdown
# Postmortem: Checkout 5xx, 2026-11-12

Status: Draft / Reviewed / Action items complete
Blameless: ဒီစာတမ်းက လူကို မဟုတ်ဘဲ system ကို ကြည့်ပါတယ်။

## အကျဉ်း (၃ ကြောင်း)
## သက်ရောက်မှု
User ဘယ်နှယောက်၊ ဘယ်လောက်ကြာ၊ data ပျောက်လား၊ ငွေ
## Timeline (UTC + local)
| အချိန် | ဖြစ်ရပ် | ဘယ်ကနေ သိ |
## ဘယ်လို ဖြစ်ခဲ့လဲ (second story)
အဲ့ဒီအချိန် လူတွေ ဘာသိခဲ့လဲ၊ ဘာကြောင့် ကျိုးကြောင်းဆီလျော်တယ် ထင်ခဲ့လဲ
## Contributing factors
- Technical:
- Process:
- Detection (ဘာကြောင့် နောက်ကျမှ သိလဲ):
## ဘာက ကောင်းခဲ့လဲ
## ကံကောင်းခဲ့တာ
## Action items
| Action | အမျိုးအစား (design/guardrail/process/doc) | Owner | ရက် | Ticket |
```

Action item ရေးတဲ့အခါ design ကို အရင် ဦးစားပေးပါ၊ ပြီးမှ စက်က တားတဲ့ guardrail၊ ပြီးမှ process၊ နောက်ဆုံးမှ documentation (အခန်း ၃၉, ၄၂)။ "Engineer တွေ ပိုသတိထား" ဆိုတာ အောက်ဆုံးမှာတောင် မရှိဘူး၊ တကယ်တော့ action item တောင် မဟုတ်ဘူး။

SRE စာအုပ်ရဲ့ review လုပ်ငန်းစဉ်မှာ ပထမ draft ကို အဖွဲ့ထဲ မျှဝေတယ်။ Senior engineer တွေက data အဓိကတွေ စုပြီးပြီလား၊ impact ကို အပြည့် ဆန်းစစ်ပြီးပြီလား၊ အကြောင်းရင်းကို နက်နက် ရှာပြီးပြီလား၊ action plan နဲ့ priority သင့်တော်လား ဆိုပြီး ပြည့်စုံမှု စစ်တယ်။ ပြီးမှ ပိုကျယ်တဲ့ audience ကို ဖြန့်ပြီး repository ထဲ သိမ်းတယ်။

### 37.7 Code agent နဲ့ postmortem

Agent က postmortem မှာ အသုံးဝင်တယ်။ Incident doc, Slack, deploy log ကနေ timeline draft ထုတ်ခိုင်းလို့ရတယ်။ ဒီ incident နဲ့ ဆင်တူတာ ယခင် postmortem တွေထဲမှာ ရှိလား repository ကို ရှာခိုင်းလို့ရတယ်။ Action item တွေကို ticket အဖြစ် ပြောင်းခိုင်းလို့ရတယ်။

ဒါပေမဲ့ သတိထားစရာ သုံးချက် ရှိတယ်။ ပထမ၊ agent က 5 whys လို chain တစ်ခုတည်း ရေးတတ်တယ်။ ရှင်းလင်းပြီး ယုံချင်စရာ ကောင်းပေမဲ့ factor အများ ပျောက်သွားတယ်။

ဒုတိယ၊ agent incident မှာ "human error" ရဲ့ agent ဗားရှင်းကို သတိထားပါ။ "Agent က hallucinate လုပ်လို့" ဆိုတာလည်း အဆုံး မဟုတ်ဘဲ အစပါ။ Second story အနေနဲ့ agent ကို ဘာ context ပေးခဲ့လဲ၊ ဘာ permission ရှိခဲ့လဲ၊ ဘာ guardrail မရှိခဲ့လဲ၊ output ကို ဘာကြောင့် မစစ်ခဲ့လဲ မေးပါ (အခန်း ၁၈ ကနေ ၂၀)။ "Agent ကို ပိုသတိထားခိုင်း" ဆိုတာလည်း action item မဟုတ်ဘူး။ Instruction file ထဲ စာကြောင်း ထပ်ထည့်တာ (rule) ထက် hook နဲ့ sandbox (guardrail) ကို ဦးစားပေးပါ။

တတိယ၊ agent incident တွေကိုလည်း blameless ဖြစ်အောင် ထားပါ။ "Agent သုံးတာ ကိုယ့်အပြစ်" လို့ လူတွေ ခံစားရရင် agent incident တွေကို ဖုံးကုန်မယ်။ Agent incident တွေက သင်ခန်းစာ အသစ်တွေမို့ မျှဝေဖို့ အားပေးပါ။

### 37.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Trigger | ကြိုသတ်မှတ် + severity | User-visible + data loss | User-visible + data loss + agent ရဲ့ destructive action |
| ပုံစံ | Template + review + repository | တစ်မျက်နှာ template | 37.6 ကို အတိုချုံ့ပြီး markdown ဖိုင်အဖြစ် repo ထဲ |
| Review | Senior review + ကျယ်ကျယ် ဖြန့် | Team meeting | နောက်တစ်ပတ် ကိုယ်တိုင် ပြန်ဖတ် |
| Action item | Ticket + tracking | Ticket | Issue + agent instruction/hook ပြင် |
| Blameless | ယဉ်ကျေးမှု + training | ခေါင်းဆောင်က ပုံသက်သေပြ | ကိုယ့်ကိုယ်ကို အပြစ်မတင်ဘဲ system ကို ကြည့် |

One-man team မှာ blameless ဆိုတာ ထူးဆန်းတယ်လို့ ထင်ရနိုင်တယ်၊ အပြစ်တင်မယ့်သူ မရှိဘူး မဟုတ်လား။ ဒါပေမဲ့ ကိုယ့်ကိုယ်ကို အပြစ်တင်တာလည်း အတူတူပါပဲ။ "ငါ ပေါ့ဆလို့" ဆိုပြီး ရပ်လိုက်ရင် system ကို မပြင်ဖြစ်ဘူး။

## မှတ်ထားရန်

- Postmortem trigger တွေကို ကြိုသတ်မှတ်ပါ။ Monitoring fail ကိုလည်း ထည့်ပါ။
- Blameless ဆိုတာ လူကို မဟုတ်ဘဲ system ကို ပြင်တာပါ။ အပြစ်ပေးရင် အသေးစိတ်တွေ ဖုံးကုန်ပြီး ထပ်ဖြစ်မယ်။
- Blameless ဆိုတာ accountability မရှိတာ မဟုတ်ဘူး။ ပြောပြဖို့နဲ့ ပြင်ဖို့ ကူညီရမယ်။
- "Human error" က second story ရဲ့ အစပါ။ Hindsight bias ကို သတိထားပါ။
- 5 whys က လမ်းကြောင်း တစ်ခု၊ root cause တစ်ခုပဲ ကြည့်လို့ ရိုးရှင်းလွန်းတယ်။ Contributing factor တွေ၊ Swiss cheese ပုံ၊ ဘာက ကောင်းခဲ့လဲ ဆိုတာတွေနဲ့ ချဲ့ကြည့်ပါ။
- Action item မှာ design၊ guardrail၊ process၊ doc အစဉ်အတိုင်း ဦးစားပေးပါ။ "ပိုသတိထား" ဆိုတာ action မဟုတ်ဘူး။
- Agent incident လည်း blameless ဖြစ်ရမယ်။ "Agent hallucinate လုပ်တယ်" ဆိုတာ အစပဲ ရှိသေးတယ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. နောက်ဆုံး postmortem တစ်ခု (ဒါမှမဟုတ် ကိုယ်တိုင် မှားခဲ့တာ တစ်ခု) ကို ယူပါ။ Root cause က လူ ဖြစ်နေလား။ 37.3 ဇယားလို second story မေးခွန်း ၅ ခု ရေးကြည့်ပါ။
2. Action item တွေကို design, guardrail, process, doc ဆိုပြီး ခွဲပါ။ ဘယ်နှခုက doc နဲ့ process ပဲ ဖြစ်နေလဲ။
3. 37.6 template ကို repo ထဲမှာ `docs/postmortems/TEMPLATE.md` အဖြစ် ထည့်ထားပါ။
## Sources

- Lunney, J. & Lueder, S. (2016). [Postmortem Culture: Learning from Failure](https://sre.google/sre-book/postmortem-culture/). In Beyer, B. et al. (eds.), *Site Reliability Engineering*. O'Reilly.
- Allspaw, J. (2012). [Blameless PostMortems and a Just Culture](https://www.etsy.com/codeascraft/blameless-postmortems). Etsy Code as Craft.
- Card, A. J. (2017). [The problem with '5 whys'](https://doi.org/10.1136/bmjqs-2016-005849). *BMJ Quality & Safety*, 26(8), 671–677.
- Cook, R. I. (1998). How Complex Systems Fail (ကြည့် — အခန်း ၅)။
