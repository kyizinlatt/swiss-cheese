# အခန်း ၂၂ — Code review ကို ထိရောက်အောင်

![Chapter 22 illustration](../assets/chapter-22-code-review.png)

> PR နှစ်ခု ရောက်လာတယ်။
>
> ပထမ PR က ဖိုင် ၄၇ ခု၊ စာကြောင်း ၂,၃၀၀။ Description က "Refactor + fix bugs"။
>
> ဒုတိယ PR က ဖိုင်သုံးခု၊ စာကြောင်း ၆၀။ Description က "Refund မှာ tax ကို discount ပြီးမှ တွက်အောင် ပြင်တယ်။ `refund.py:84` ကို အဓိက ကြည့်ပေးပါ။ Currency မတူတဲ့ case မစစ်ရသေးဘူး။"
>
> ဘယ် PR မှာ reviewer က bug ကို ပိုရှာတွေ့နိုင်မလဲ။ ဘယ် PR ကို "LGTM" ပဲ နှိပ်ပြီး ပြန်ပို့မလဲ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** ကိုယ် review လုပ်ခဲ့တဲ့ (ဒါမှမဟုတ် review ခံခဲ့ရတဲ့) PR ကြီးတစ်ခုကို "LGTM" နဲ့ ဖြတ်သွားပြီး နောက်မှ bug ထွက်လာတာ။ PR က ဘယ်လောက်ကြီးလဲ၊ ဘာကို လွတ်သွားလဲ။

## ဒီအခန်းပြီးရင်

- Code review က တကယ်တမ်း ဘာကို ဖမ်းလဲ သိမယ်။
- PR အရွယ်အစား၊ description၊ checklist တွေက review ကို ဘယ်လို ပြောင်းလဲလဲ နားလည်မယ်။
- Reviewer ရွေးတာနဲ့ CODEOWNERS ကို သုံးတတ်မယ်။
- Agent ရေးထားတဲ့ PR ကို review လုပ်ရလွယ်အောင် ပြင်ဆင်တတ်မယ်။

### 22.1 Review က တကယ် ဘာဖမ်းလဲ

Code review ဘာအတွက်လဲ မေးရင် လူအများစုက "bug ရှာဖို့" လို့ ဖြေမယ်။ Microsoft မှာ Bacchelli နဲ့ Bird (2013) လေ့လာတော့လည်း developer တွေရဲ့ အဓိက ရည်ရွယ်ချက်က defect ရှာဖို့ပါပဲ။ ဒါပေမဲ့ review comment တွေကို တကယ် ခွဲခြားကြည့်တော့ review က မျှော်လင့်ထားတာထက် defect နည်းနည်းပဲ ဖမ်းတယ်။ ပိုများတာက ဗဟုသုတ မျှဝေတာ၊ အဖွဲ့ရဲ့ သတိပြုမိမှု၊ တခြား ဖြေရှင်းနည်း အကြံပြုတာတွေပါ။ အဓိက အခက်အခဲက ပြောင်းလဲမှုကို နားလည်ဖို့ပါ။

Google ရဲ့ *Software Engineering at Google* (ch. 9) ကလည်း ဒီလိုပဲ ပြောတယ်။ Code မှန်မမှန် စစ်တာက Google က review ကနေ ရတဲ့ အဓိကအကျိုး မဟုတ်ဘူး၊ နားလည်လွယ်မှု၊ ထိန်းသိမ်းလွယ်မှုနဲ့ ဗဟုသုတ မျှဝေတာက ပိုအရေးကြီးတယ်။

ဒါက review အသုံးမဝင်ဘူးလို့ မဆိုလိုပါဘူး။ Review ကို bug ဖမ်းတဲ့ အလွှာတစ်ခုတည်းလို့ မယူဆပါနဲ့လို့ ဆိုလိုတာပါ။ Bug ဖမ်းဖို့ test, type, static analysis (အခန်း ၁၆, ၂၄) က ပိုယုံကြည်ရတယ်။ Review ကို အကောင်းဆုံးသုံးရမှာက စက်မမြင်နိုင်တဲ့ နေရာတွေပါ။ Design မှားတာ၊ requirement လွဲတာ၊ "ဒါ မလိုဘူး"၊ "ဒါ ဘယ်သူမှ နားမလည်ဘူး" ဆိုတာမျိုး။ Reviewer က နားလည်မှ စစ်နိုင်တယ်။ ဒါကြောင့် နားလည်ရလွယ်အောင် ပြင်ဆင်ပေးတာက author ရဲ့ တာဝန်ပါ။

### 22.2 PR အရွယ်အစား

အခန်း ၁ မှာ SmartBear/Cisco လေ့လာချက်ကို ပြောခဲ့တယ်။ တစ်ခါမှာ စာကြောင်း ၂၀၀ ကနေ ၄၀၀ ထက် ပိုရင် defect ရှာနိုင်စွမ်း ကျတယ်။ Google ရဲ့ လမ်းညွှန်ကလည်း သေးတဲ့ change ကို စာကြောင်း ၂၀၀ ဝန်းကျင်လို့ ပြောတယ်။

| PR သေး | PR ကြီး |
| --- | --- |
| Reviewer က တစ်ထိုင်တည်း ဖတ်နိုင် | "နောက်မှ ဖတ်မယ်" ဆိုပြီး ရက်တွေ ကြာ |
| Comment အတိုင်း ပြင်ရလွယ် | ပြင်ရင် ထပ်ပြီး review လုပ်ရ |
| Revert လုပ်ရလွယ် (အခန်း ၃၁) | Revert ရင် တခြားပြင်ဆင်ချက်တွေပါ ပါသွား |
| ဘာပြောင်းလဲ ရှင်း | Refactor နဲ့ behavior change ရောနေ |

PR ကြီးကို ခွဲနည်း လေးမျိုး ရှိတယ်။

1. Refactor နဲ့ behavior change ကို ခွဲပါ။ "ဘာမှ မပြောင်းဘဲ ရွှေ့ထားတာ" PR တစ်ခု၊ "တကယ် ပြောင်းတာ" PR တစ်ခု။ ပထမ PR ကို test က အဓိက စစ်ပေးပြီး ဒုတိယ PR ကို လူက အာရုံစိုက်လို့ရတယ်။
2. Stacked PR သုံးပါ။ PR ၁ ပေါ်မှာ PR ၂၊ PR ၂ ပေါ်မှာ PR ၃ ဆိုပြီး တစ်ခုချင်း review လုပ်တာ။
3. Feature flag နောက်မှာ ဆောက်ပါ (အခန်း ၁၅)။ မပြီးသေးတဲ့ feature ကို ပိတ်ထားပြီး အပိုင်းလိုက် merge လုပ်တာ။
4. Generated code ကို ခွဲထားပါ။ Lock file, generated client တွေကို သီးသန့် commit ထားပြီး reviewer ကို "ဒါ generated ပါ" လို့ ပြောပါ။

### 22.3 Description က review ရဲ့ မြေပုံ

အစက ဒုတိယ PR description မှာ အချက်သုံးခု ပါတယ်။ ဘာလို့ပြင်တာလဲ (refund မှာ tax ကို discount ပြီးမှ တွက်ဖို့)၊ ဘယ်ကို ကြည့်ရမလဲ (`refund.py:84`)၊ ဘာ မစစ်ရသေးလဲ (currency မတူတဲ့ case)။

ဒါတွေက reviewer ရဲ့ အာရုံကို အန္တရာယ်ရှိတဲ့ နေရာဆီ ပို့ပေးတယ်။ Description ကောင်းတစ်ခုရဲ့ ပုံစံက ဒီလိုပါ။

```markdown
## ဘာလို့
(issue link၊ user ပြဿနာ တစ်ကြောင်း)

## ဘာပြောင်းလဲ
(ပြောင်းလဲမှု နှစ်ချက်ကနေ ငါးချက်)

## Review မှာ အဓိက ကြည့်ပေးရန်
(ဖိုင်:စာကြောင်း၊ ဘာကြောင့် စိုးရိမ်လဲ)

## ဘယ်လို စစ်ခဲ့လဲ
(command, output, screenshot)

## မစစ်ရသေးတာ / ယူဆချက်
```

ဒါက အခန်း ၂၀ က agent handoff ပုံစံနဲ့ အတူတူပါပဲ။ လူရေးတဲ့ PR ဖြစ်ဖြစ်၊ agent ရေးတဲ့ PR ဖြစ်ဖြစ် သုံးလို့ရတယ်။ Repository ထဲမှာ PR template ထားပြီး ဒီခေါင်းစဉ်တွေကို default ထည့်ထားနိုင်တယ်။

Reviewer ကို မခေါ်ခင် ကိုယ့် diff ကို GitHub ပေါ်မှာ ကိုယ်တိုင် တစ်ခေါက်ဖတ်ပါ (author self-review)။ Editor ထဲမှာ မမြင်ခဲ့တဲ့ debug print, comment out လုပ်ထားတာ၊ မတော်တဆ ထည့်မိတဲ့ ဖိုင်တွေကို diff view မှာ မြင်ရတတ်တယ်။ ဒါက review ရဲ့ အလွယ်ဆုံး အလွှာပါ။

### 22.4 Checklist: ဘာကို မမေ့ဖို့လဲ

Reviewer ရဲ့ ခေါင်းထဲမှာ ဘာစစ်ရမလဲ ဆိုတာ အမြဲ ရှိနေတာ မဟုတ်ဘူး။ ပင်ပန်းလာရင် code style လို မြင်သာတာကိုပဲ ကြည့်ပြီး မရှိတာ (absence error၊ အခန်း ၁) ကို မမြင်တော့ဘူး။

Checklist က အခန်း ၆ က surgical checklist လိုပါပဲ။ မေ့တတ်တဲ့ အရာ အနည်းငယ်ကိုပဲ ထည့်ပါ။ ရှည်ရင် ဘယ်သူမှ မဖတ်ဘူး (အခန်း ၄၁)။

မရှိတာကို ရှာဖို့ အဓိကထားတဲ့ ဥပမာ checklist။

- [ ] Error path၊ ဗလာ input၊ timeout ကို ကိုင်တွယ်ထားလား
- [ ] Test က behavior အသစ်ကို တကယ်စစ်လား (ပြင်ခင်မှာ fail ဖြစ်မလား)
- [ ] Migration, permission, delete, payment ပါလား။ ပါရင် ပိုသေချာ စစ်ပါ (22.6)
- [ ] Log ဒါမှမဟုတ် error message ထဲမှာ secret ဒါမှမဟုတ် ကိုယ်ရေး data ပါမလား
- [ ] Rollback လုပ်ရင် ဘာဖြစ်မလဲ

Style နဲ့ format ကို checklist ထဲ မထည့်ပါနဲ့။ Linter နဲ့ formatter ကို ခိုင်းပါ (အခန်း ၁၆)။ လူ့အာရုံကို စက်လုပ်နိုင်တဲ့ အလုပ်မှာ မဖြုန်းပါနဲ့။

### 22.5 Reviewer ရွေးခြင်း

Review တစ်ခုရဲ့ တန်ဖိုးက ဘယ်သူ review လုပ်လဲ ဆိုတာပေါ် များစွာ မူတည်တယ်။

| Reviewer | ဘာဖမ်းနိုင်လဲ | အန္တရာယ် |
| --- | --- | --- |
| ဒီ code ကို ပိုင်တဲ့သူ | Codebase နဲ့ မကိုက်တာ၊ ဘေးထွက်ဆိုးကျိုး | ယူဆချက် တူနေ |
| Domain ကျွမ်းကျင်သူ (security, DB) | သူ့နယ်ပယ်ရဲ့ အမှား | အချိန်မရ၊ bottleneck ဖြစ် |
| Codebase ကို အသစ်ရောက်သူ | "ဒါ နားမလည်ဘူး" ဆိုတဲ့ ရှင်းလင်းမှု ပြဿနာ | Bug ကို မမြင် |
| အမြဲ approve လုပ်ပေးသူ | ဘာမှ မဖမ်း | Rubber stamp |

Google မှာ review အများစုကို reviewer တစ်ယောက်တည်းက လုပ်တယ်။ ဒါပေမဲ့ approval သုံးမျိုး ရှိတယ်။ Peer ရဲ့ LGTM, directory owner ရဲ့ approval, language readability ရှိသူရဲ့ approval။ လူတစ်ယောက်က သုံးခုလုံး ကိုင်ထားနိုင်တယ်။ အဓိကက ဘယ်မေးခွန်းကို ဘယ်သူ ဖြေရမလဲ ရှင်းနေဖို့ပါ။

GitHub မှာ `.github/CODEOWNERS` ဖိုင်ထဲ path နဲ့ ပိုင်ရှင်ကို ရေးထားနိုင်တယ်။ PR က အဲဒီ path ကို ထိရင် ပိုင်ရှင်ကို review အလိုအလျောက် တောင်းတယ်။ Branch protection မှာ "Require review from Code Owners" ဖွင့်ထားရင် ပိုင်ရှင် approve မှ merge လို့ရတယ်။

```text
# နောက်ဆုံး ကိုက်ညီတဲ့ pattern က အနိုင်ရတယ်
*                    @team/backend
/db/migrations/      @alice @team/dba
/billing/            @team/payments
/.github/            @owner
/CODEOWNERS          @owner
```

သတိထားစရာ သုံးချက် ရှိတယ်။ GitHub docs အရ နောက်ဆုံး ကိုက်ညီတဲ့ pattern က အနိုင်ရတယ်၊ ဒါကြောင့် ကျယ်တဲ့ pattern ကို အပေါ်မှာ၊ တိကျတဲ့ pattern ကို အောက်မှာ ထားပါ။ တစ်ကြောင်းမှာ ပိုင်ရှင် အများကြီး ရှိရင် တစ်ယောက် approve လုပ်တာနဲ့ လုံလောက်တယ်၊ နှစ်ယောက်လုံး approve လိုချင်ရင် တခြား setting လိုတယ်။ CODEOWNERS ဖိုင်ကိုယ်တိုင်ကိုလည်း ပိုင်ရှင် သတ်မှတ်ပါ။ မဟုတ်ရင် တစ်ယောက်ယောက်က ကိုယ့်နာမည်ထည့်ပြီး ကိုယ့်ဟာကိုယ် approve လုပ်နိုင်တယ်။

### 22.6 Risk နဲ့ review အဆင့်

PR တိုင်းကို တူညီစွာ review မလုပ်နိုင်ဘူး။ လုပ်ရင်လည်း approval fatigue (အခန်း ၂၃) ဖြစ်တယ်။ အခန်း ၁၁ က ခဲတံ၊ ဘောပင်၊ တက်တူး နဲ့ ချိန်ပါ။

| အမျိုးအစား | ဥပမာ | Review |
| --- | --- | --- |
| ခဲတံ | Copy ပြင်၊ flag နောက်က UI၊ test ထည့် | Reviewer တစ်ယောက်၊ မြန်မြန် |
| ဘောပင် | Business logic၊ API ပြောင်း | Owner review နဲ့ test evidence |
| တက်တူး | Migration, delete, permission, payment, auth | Owner နဲ့ domain expert၊ rollback plan၊ staging မှာ စမ်းပြီးမှ |

Risk ကို PR label ဒါမှမဟုတ် CODEOWNERS path နဲ့ အလိုအလျောက် သတ်မှတ်ရင် ပိုကောင်းတယ်။ Author ကိုယ်တိုင် "ဒါ ခဲတံပါ" လို့ ဆုံးဖြတ်ရတာမှာ bias ရှိတယ်။

### 22.7 Review latency: မြန်တာလည်း safety

Review ကြာရင် author က တစ်ခါစောင့်ရတာ နည်းအောင် PR ကြီးကြီး စုပြီး တစ်ခါတည်း ပို့လာတယ်။ PR ကြီးလာတော့ review ညံ့လာတယ်။ ဒါမှမဟုတ် review မစောင့်ဘဲ "urgent" ဆိုပြီး ကျော်လာတယ်။ ကျော်တာ ပုံမှန်ဖြစ်လာတယ် (အခန်း ၄၃)။

Google ရဲ့ လမ်းညွှန်က reviewer ကို အလုပ်ချိန် ၂၄ နာရီအတွင်း feedback ပေးဖို့ မျှော်လင့်တယ်။ မပြီးနိုင်ရင်လည်း "မြင်ပြီ" လို့ ပြောဖို့။ ပေါ့ပေါ့ကြည့်ရင် productivity ကိစ္စလို ထင်ရပေမဲ့ တကယ်တော့ PR သေးသေးလေးတွေ ပို့ဖို့ မက်လုံးပေးတာပါ။

### 22.8 Code agent နဲ့ review

Agent က code ကို လူထက် အများကြီး မြန်မြန်ရေးတယ်။ ဒါက review ကို ပိုခက်စေတယ်။ PR ကြီးလာ၊ PR များလာပေမဲ့ reviewer ရဲ့ အချိန်က အတူတူပဲ။

Agent ရေးတဲ့ PR ကို review လုပ်ရလွယ်အောင် ဒီလိုလုပ်ပါ။

1. PR အရွယ်အစား ကန့်သတ်ချက်ကို instruction ထဲ ထည့်ပါ။ "PR တစ်ခုမှာ စာကြောင်း ၃၀၀ လောက်ထက် မကျော်ရ။ ကျော်မယ်ဆိုရင် ခွဲဖို့ plan အရင်ပြပါ"။
2. Refactor နဲ့ behavior change ကို ခွဲခိုင်းပါ။ Agent တွေက "ဒီနားရောက်တုန်း" ဆိုပြီး ဘေးက code ကို သပ်ရပ်အောင် ပြင်တတ်တယ် (အခန်း ၁၄၊ ၁၉)။
3. 22.3 က description ပုံစံကို agent ကို ဖြည့်ခိုင်းပါ။ အထူးသဖြင့် "Review မှာ အဓိက ကြည့်ပေးရန်" နဲ့ "မစစ်ရသေးတာ"။
4. AI reviewer ကို ပထမအလွှာအဖြစ် သုံးပါ (အခန်း ၂၆)။ လူမကြည့်ခင် အလွယ်အမှားတွေကို ဖယ်ပေးတယ်။ ဒါပေမဲ့ လူ့ review ကို အစားမထိုးပါနဲ့။
5. CODEOWNERS က agent ကိုလည်း ထိန်းတယ်။ Agent က `/db/migrations/` ကို ထိရင် DBA review မပါဘဲ merge မရဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ရေးတဲ့ PR ကြီးကို ခွဲခိုင်းလိုက်မှ review လုပ်လို့ရလာတာ၊ ဒါမှမဟုတ် description ထဲက "မစစ်ရသေးတာ" ကြောင့် bug ကို မိသွားတာ။

### 22.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| PR size | Tool နဲ့ သတိပေး၊ stacked PR | စည်းကမ်း (စာကြောင်း ၄၀၀ လောက်) | Agent instruction ထဲမှာ ကန့်သတ် |
| Description | PR template မဖြစ်မနေ | PR template | Agent ကို template ဖြည့်ခိုင်း |
| Reviewer | CODEOWNERS နဲ့ readability | ရိုးရိုး CODEOWNERS | ကိုယ်တိုင်နဲ့ session သစ် AI review |
| Risk-based | Path အလိုက် အလိုအလျောက် | Label | တက်တူးဆို နောက်နေ့ ပြန်ဖတ် |
| Latency | SLA (၂၄ နာရီ) | ယဉ်ကျေးမှု | မရှိ၊ ဒါပေမဲ့ ချက်ချင်း merge တာ အန္တရာယ်ရှိ |

One-man team မှာ reviewer မရှိဘူး၊ ဒါပေမဲ့ အချိန် ရှိတယ်။ ညနေက agent ရေးထားတဲ့ PR ကို နောက်နေ့မနက် ကိုယ်တိုင် ပြန်ဖတ်တာဟာ ကိုယ့်ကိုယ်ကို "တခြားလူ" ဖြစ်အောင် လုပ်တာပါ (အခန်း ၅၁)။

## မှတ်ထားရန်

- Review က bug ထက် နားလည်မှု၊ ဗဟုသုတ မျှဝေမှု၊ design ကို ပိုဖမ်းတယ်။ Bug ဖမ်းဖို့ test, type, static analysis ကို အားကိုးပါ။
- PR ကို သေးသေး (စာကြောင်း ၂၀၀ ကနေ ၄၀၀ လောက်) ထားပါ။ Refactor နဲ့ behavior change ကို ခွဲပါ။
- Description မှာ ဘာလို့၊ ဘယ်ကို ကြည့်ရမလဲ၊ ဘယ်လို စစ်ခဲ့လဲ၊ ဘာ မစစ်ရသေးလဲ ပါရမယ်။
- Checklist ကို တိုတိုထားပြီး မရှိတာကို ရှာဖို့ သုံးပါ။ Style ကို စက်ကို ခိုင်းပါ။
- CODEOWNERS မှာ နောက်ဆုံး pattern က အနိုင်ရတယ်။ CODEOWNERS ဖိုင်ကိုယ်တိုင်ကိုလည်း ကာကွယ်ပါ။
- Risk နဲ့ review အဆင့်ကို ချိန်ပါ။ Review မြန်တာလည်း safety ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo ရဲ့ နောက်ဆုံး PR ဆယ်ခုရဲ့ အရွယ်အစားနဲ့ review comment အရေအတွက်ကို ကြည့်ပါ။ PR ကြီးလေ comment နည်းလေ ဖြစ်နေလား။
2. 22.3 က template ကို `.github/pull_request_template.md` အဖြစ် ထည့်ပါ။
3. CODEOWNERS ဖိုင်တစ်ခု ရေးပါ။ Migration, auth, billing လို တက်တူး path တွေကို ရှာပြီး ပိုင်ရှင် သတ်မှတ်ပါ။
## Sources

- Bacchelli, A. & Bird, C. (2013). [Expectations, Outcomes, and Challenges of Modern Code Review](https://www.microsoft.com/en-us/research/?p=164195). *ICSE 2013*.
- Winters, T., Manshreck, T. & Wright, H. (eds.) (2020). [Software Engineering at Google, Chapter 9: Code Review](https://abseil.io/resources/swe-book/html/ch09.html). O'Reilly.
- Sadowski, C. et al. (2018). [Modern Code Review: A Case Study at Google](https://research.google/pubs/modern-code-review-a-case-study-at-google/). *ICSE-SEIP 2018*.
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
- SmartBear. [Best Practices for Code Review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) (Cisco case study; ကြည့် — အခန်း ၁)။
