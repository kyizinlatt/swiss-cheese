# အခန်း ၂၂ — Code review ကို ထိရောက်အောင်

![Chapter 22 illustration](../assets/chapter-22-code-review.png)

> PR နှစ်ခု ရောက်လာတယ်။
>
> ပထမ PR — ဖိုင် ၄၇ ခု၊ စာကြောင်း ၂,၃၀၀။ Description: "Refactor + fix bugs"။
>
> ဒုတိယ PR — ဖိုင် ၃ ခု၊ စာကြောင်း ၆၀။ Description: "Refund မှာ tax ကို discount ပြီးမှ တွက်အောင် ပြင်တယ်။ `refund.py:84` ကို အဓိက ကြည့်ပေးပါ။ Currency မတူတဲ့ case မစစ်ရသေးဘူး။"
>
> ဘယ် PR မှာ reviewer က bug ကို ပိုရှာတွေ့နိုင်မလဲ။ ဘယ် PR ကို "LGTM" ပဲ နှိပ်ပြီး ပြန်ပို့မလဲ။

## ဒီအခန်းပြီးရင်

- Code review က တကယ်တမ်း ဘာကို ဖမ်းလဲ သိမယ်။
- PR အရွယ်အစား၊ description၊ checklist တို့က review ကို ဘယ်လို ပြောင်းလဲ နားလည်မယ်။
- Reviewer ရွေးခြင်းနဲ့ CODEOWNERS ကို သုံးတတ်မယ်။
- Agent ရေးထားတဲ့ PR ကို review လုပ်ရလွယ်အောင် ပြင်ဆင်တတ်မယ်။

### 22.1 Review က တကယ် ဘာ ဖမ်းလဲ

လူအများစုက code review ရဲ့ ရည်ရွယ်ချက်ကို "bug ရှာဖို့" လို့ ဖြေမယ်။ Microsoft မှာ Bacchelli နဲ့ Bird (2013) လေ့လာတော့လည်း developer တွေရဲ့ အဓိက ရည်ရွယ်ချက်က defect ရှာဖို့ပါပဲ။ ဒါပေမဲ့ review comment တွေကို တကယ် ခွဲခြားကြည့်တော့ review က "**မျှော်လင့်ထားတာထက် defect နည်းတယ်**"။ ပိုများတာက — ဗဟုသုတ မျှဝေခြင်း၊ အဖွဲ့ရဲ့ သတိပြုမိမှု၊ တခြား ဖြေရှင်းနည်း အကြံပြုခြင်း။ အဓိက အခက်အခဲက **ပြောင်းလဲမှုကို နားလည်ဖို့**။

Google ရဲ့ *Software Engineering at Google* (ch. 9) ကလည်း ဒီလိုပဲ ပြောတယ် — code မှန်မမှန် စစ်တာက Google က review ကနေ ရတဲ့ **အဓိက အကျိုး မဟုတ်ဘူး**၊ နားလည်လွယ်မှု၊ ထိန်းသိမ်းလွယ်မှုနဲ့ ဗဟုသုတ မျှဝေခြင်းက ပိုအရေးကြီးတယ်။

ဒါက review ကို အသုံးမဝင်ဘူးလို့ မဆိုလိုပါဘူး။ ဆိုလိုတာက —

- Review ကို **bug ဖမ်းတဲ့ အလွှာ တစ်ခုတည်း** လို့ မယူဆနဲ့။ Bug ဖမ်းဖို့ test, type, static analysis (အခန်း ၁၆, ၂၄) က ပိုယုံကြည်ရတယ်။
- Review ရဲ့ အကောင်းဆုံး အသုံးက **စက်က မမြင်နိုင်တာ** — design မှားတာ၊ requirement လွဲတာ၊ "ဒါ မလိုဘူး"၊ "ဒီဟာ ဘယ်သူမှ နားမလည်ဘူး"။
- Reviewer က **နားလည်မှ** စစ်နိုင်တယ်။ ဒါကြောင့် နားလည်ရလွယ်အောင် ပြင်ဆင်တာက author ရဲ့ တာဝန်။

### 22.2 PR အရွယ်အစား

အခန်း ၁ မှာ SmartBear/Cisco လေ့လာချက်ကို ပြောခဲ့တယ် — တစ်ခါမှာ စာကြောင်း ၂၀၀–၄၀၀ ထက် ပိုရင် defect ရှာနိုင်စွမ်း ကျတယ်။ Google ရဲ့ လမ်းညွှန်ကလည်း သေးတဲ့ change ကို စာကြောင်း ၂၀၀ ဝန်းကျင်လို့ ပြောတယ်။

PR ကြီးရင် ဘာဖြစ်လဲ —

| PR သေး | PR ကြီး |
| --- | --- |
| Reviewer က တစ်ထိုင်တည်း ဖတ်နိုင် | "နောက်မှ ဖတ်မယ်" — ရက်တွေ ကြာ |
| Comment ကို ပြင်ရ လွယ် | ပြင်ရင် ထပ်ပြီး review လုပ်ရ |
| Revert လုပ်ရ လွယ် (အခန်း ၃၁) | Revert ရင် တခြား ပြင်ဆင်ချက်တွေပါ ပါသွား |
| ဘာပြောင်းလဲ ရှင်း | Refactor နဲ့ behavior change ရောနေ |

PR ကြီးကို ခွဲနည်းများ —

1. **Refactor နဲ့ behavior change ကို ခွဲ** — "ဘာမှ မပြောင်းဘဲ ရွှေ့ထားတာ" PR တစ်ခု၊ "တကယ် ပြောင်းတာ" PR တစ်ခု။ ပထမ PR ကို test က အဓိက စစ်တယ်၊ ဒုတိယကို လူ အာရုံစိုက်တယ်။
2. **Stacked PR** — PR ၁ ပေါ်မှာ PR ၂၊ PR ၂ ပေါ်မှာ PR ၃။ တစ်ခုချင်း review။
3. **Feature flag နောက်မှာ** (အခန်း ၁၅) — မပြီးသေးတဲ့ feature ကို ပိတ်ထားပြီး အပိုင်းလိုက် merge။
4. **Generated code ကို ခွဲထား** — lock file, generated client တွေကို သီးသန့် commit ထား၊ reviewer ကို "ဒါ generated" လို့ ပြော။

### 22.3 Description က review ရဲ့ လမ်းပြမြေပုံ

ပွဲဦး scene ရဲ့ ဒုတိယ PR description မှာ အချက် သုံးခု ပါတယ် —

- **ဘာလို့** (Refund မှာ tax ကို discount ပြီးမှ တွက်ဖို့)
- **ဘယ်ကို ကြည့်ရမလဲ** (`refund.py:84`)
- **ဘာ မစစ်ရသေးလဲ** (currency မတူတဲ့ case)

ဒါတွေက reviewer ရဲ့ အာရုံကို **အန္တရာယ် ရှိတဲ့နေရာ** ဆီ ပို့ပေးတယ်။ Description ကောင်း တစ်ခုရဲ့ ပုံစံ —

```markdown
## ဘာလို့
(issue link, user ပြဿနာ တစ်ကြောင်း)

## ဘာပြောင်းလဲ
(ပြောင်းလဲမှု ၂–၅ ချက်)

## Review မှာ အဓိက ကြည့်ပေးရန်
(ဖိုင်:စာကြောင်း, ဘာကြောင့် စိုးရိမ်လဲ)

## ဘယ်လို စစ်ခဲ့လဲ
(command, output, screenshot)

## မစစ်ရသေးတာ / ယူဆချက်
```

ဒါက အခန်း ၂၀ ရဲ့ agent handoff ပုံစံနဲ့ အတူတူပါပဲ — လူ ရေးတဲ့ PR ဖြစ်ဖြစ်၊ agent ရေးတဲ့ PR ဖြစ်ဖြစ်။ Repository ထဲမှာ PR template ထားပြီး ဒီခေါင်းစဉ်တွေကို default ထည့်ထားနိုင်တယ်။

**Author self-review** — PR ဖွင့်ပြီး reviewer ကို မခေါ်ခင် ကိုယ့် diff ကို GitHub ပေါ်မှာ ကိုယ်တိုင် တစ်ခေါက် ဖတ်ပါ။ Editor ထဲမှာ မမြင်ခဲ့တာ (debug print, comment out လုပ်ထားတာ, မတော်တဆ ထည့်မိတဲ့ ဖိုင်) diff view မှာ မြင်ရတတ်တယ်။ ဒါက review ရဲ့ အလွယ်ဆုံး အလွှာ။

### 22.4 Checklist — ဘာကို မမေ့ဖို့လဲ

Reviewer ရဲ့ ခေါင်းထဲမှာ "ဘာစစ်ရမလဲ" အမြဲ ရှိနေတာ မဟုတ်ဘူး။ ပင်ပန်းရင် code style လို မြင်သာတဲ့ အရာပဲ ကြည့်ပြီး **မရှိတာ** (absence error — အခန်း ၁) ကို မမြင်တော့ဘူး။

Checklist က အခန်း ၆ ရဲ့ surgical checklist လိုပါပဲ — မေ့တတ်တဲ့ အရာ အနည်းငယ်ကိုပဲ ထည့်ပါ။ ရှည်ရင် ဘယ်သူမှ မဖတ်ဘူး (အခန်း ၄၁)။

ဥပမာ review checklist (မရှိတာကို ရှာဖို့ အဓိက) —

- [ ] Error path / ဗလာ input / timeout ကို ကိုင်တွယ်ထားလား
- [ ] Test က behavior အသစ်ကို တကယ် စစ်လား (ပြင်ခင် fail ဖြစ်မလား)
- [ ] Migration, permission, delete, payment ပါလား → ပါရင် ပိုသေချာ စစ် (§22.6)
- [ ] Log/error message ထဲ secret သို့မဟုတ် ကိုယ်ရေး data ပါမလား
- [ ] Rollback လုပ်ရင် ဘာဖြစ်မလဲ

Style နဲ့ format ကို checklist မှာ မထည့်နဲ့ — linter/formatter ကို ခိုင်းပါ (အခန်း ၁၆)။ လူ့ အာရုံကို စက်လုပ်နိုင်တဲ့ အလုပ်မှာ မဖြုန်းနဲ့။

### 22.5 Reviewer ရွေးခြင်း

Review တစ်ခုရဲ့ တန်ဖိုးက **ဘယ်သူ** review လုပ်လဲ ပေါ် များစွာ မူတည်တယ်။

| Reviewer | ဘာ ဖမ်းနိုင်လဲ | အန္တရာယ် |
| --- | --- | --- |
| ဒီ code ကို ပိုင်တဲ့သူ | Codebase နဲ့ မကိုက်တာ၊ ဘေးထွက် ဆိုးကျိုး | ယူဆချက် တူ |
| Domain ကျွမ်းကျင်သူ (security, DB) | သူ့နယ်ပယ်ရဲ့ အမှား | အချိန်မရ — bottleneck |
| Codebase အသစ်ရောက်သူ | "ဒါ နားမလည်ဘူး" — ရှင်းလင်းမှု ပြဿနာ | Bug ကို မမြင် |
| အမြဲ approve လုပ်ပေးသူ | ဘာမှ | Rubber stamp |

Google မှာ review အများစုကို reviewer **တစ်ယောက်တည်း** က လုပ်တယ်။ ဒါပေမဲ့ approval သုံးမျိုး ရှိတယ် — peer ရဲ့ LGTM, directory owner ရဲ့ approval, language readability ရှိသူရဲ့ approval။ လူတစ်ယောက်က သုံးခုလုံး ကိုင်ထားနိုင်တယ်။ အဓိက အချက်က **ဘယ် မေးခွန်း ကို ဘယ်သူ ဖြေရမလဲ** ဆိုတာ ရှင်းတာ။

**CODEOWNERS** — GitHub မှာ `.github/CODEOWNERS` ဖိုင်ထဲ path နဲ့ ပိုင်ရှင်ကို ရေးထားနိုင်တယ်။ PR က အဲ့ဒီ path ကို ထိရင် ပိုင်ရှင်ကို အလိုအလျောက် review တောင်းတယ်။ Branch protection မှာ "Require review from Code Owners" ဖွင့်ထားရင် ပိုင်ရှင် approve မှ merge လို့ရတယ်။

```text
# နောက်ဆုံး ကိုက်ညီတဲ့ pattern က အနိုင်ရတယ်
*                    @team/backend
/db/migrations/      @alice @team/dba
/billing/            @team/payments
/.github/            @owner
/CODEOWNERS          @owner
```

သတိထားစရာ —

- GitHub docs အရ **နောက်ဆုံး ကိုက်ညီတဲ့ pattern** က အနိုင်ရတယ်။ ကျယ်တဲ့ pattern ကို အပေါ်မှာ၊ တိကျတဲ့ pattern ကို အောက်မှာ ထား။
- တစ်ကြောင်းမှာ ပိုင်ရှင် အများကြီး ရှိရင် **တစ်ယောက်** approve ရင် လုံလောက်တယ်။ "နှစ်ယောက်လုံး approve" လိုချင်ရင် တခြား setting လိုတယ်။
- CODEOWNERS ဖိုင်ကိုယ်တိုင်ကိုလည်း ပိုင်ရှင် သတ်မှတ်ပါ — မဟုတ်ရင် တစ်ယောက်ယောက်က ကိုယ့်နာမည် ထည့်ပြီး ကိုယ့်ဟာ ကိုယ် approve နိုင်တယ်။

### 22.6 Risk နဲ့ review အဆင့်

PR တိုင်းကို တူညီစွာ review မလုပ်နိုင်ဘူး — လုပ်ရင်လည်း approval fatigue (အခန်း ၂၃) ဖြစ်တယ်။ အခန်း ၁၁ ရဲ့ ခဲတံ/ဘောပင်/တက်တူး နဲ့ ချိန်ပါ —

| အမျိုးအစား | ဥပမာ | Review |
| --- | --- | --- |
| ခဲတံ | Copy ပြင်, flag နောက်က UI, test ထည့် | Reviewer တစ်ယောက်, မြန်မြန် |
| ဘောပင် | Business logic, API ပြောင်း | Owner review + test evidence |
| တက်တူး | Migration, delete, permission, payment, auth | Owner + domain expert, rollback plan, staging မှာ စမ်းပြီး |

Risk ကို PR label သို့မဟုတ် CODEOWNERS path နဲ့ အလိုအလျောက် သတ်မှတ်ရင် ပိုကောင်းတယ် — author ကိုယ်တိုင် "ဒါ ခဲတံပါ" လို့ ဆုံးဖြတ်ရတာ bias ရှိတယ်။

### 22.7 Review latency — မြန်တာလည်း safety

Review ကြာရင် ဘာဖြစ်လဲ —

- Author က PR ကြီးကြီး စုပြီး တစ်ခါတည်း ပို့တယ် (တစ်ခါ စောင့်ရတာ နည်းအောင်)။ → PR ကြီး → review ညံ့။
- Author က review မစောင့်ဘဲ "urgent" လို့ ကျော်တယ်။ → Bypass ပုံမှန်ဖြစ်လာ (အခန်း ၄၃)။

Google ရဲ့ လမ်းညွှန်က reviewer ကို အလုပ်ချိန် **၂၄ နာရီ** အတွင်း feedback ပေးဖို့ မျှော်လင့်တယ်။ မပြီးနိုင်ရင်လည်း "မြင်ပြီ" လို့ ပြောဖို့။ ဒါက ပေါ့ပေါ့ကြည့်ရင် productivity ကိစ္စ ထင်ရပေမဲ့ တကယ်တော့ **PR သေးသေးလေးတွေ ပို့ဖို့ မက်လုံး** ဖြစ်တယ်။

### 22.8 Code agent နဲ့ review

Agent က code ကို လူထက် အများကြီး မြန်မြန် ရေးတယ်။ ဒါက review ကို **ပိုခက်** စေတယ် — PR ကြီး၊ PR များ၊ reviewer ရဲ့ အချိန်က အတူတူ။

Agent ရေးတဲ့ PR ကို review လုပ်ရလွယ်အောင် —

1. **PR အရွယ်အစား ကန့်သတ်ချက်ကို instruction မှာ** — "PR တစ်ခုမှာ စာကြောင်း ~၃၀၀ ထက် မကျော်ရ။ ကျော်မယ်ဆိုရင် ခွဲဖို့ plan အရင်ပြ"။
2. **Refactor နဲ့ behavior change ခွဲခိုင်း** — Agent တွေက "ဒီနားရောက်တုန်း" ဆိုပြီး ဘေးက code ကို သပ်ရပ်အောင် ပြင်တတ်တယ် (အခန်း ၁၉ scope creep)။
3. **§22.3 description ပုံစံကို agent ကို ဖြည့်ခိုင်း** — အထူးသဖြင့် "Review မှာ အဓိက ကြည့်ပေးရန်" နဲ့ "မစစ်ရသေးတာ"။
4. **AI reviewer ကို ပထမ အလွှာ** (အခန်း ၂၆) — လူ မကြည့်ခင် အလွယ် အမှားတွေကို ဖယ်။ ဒါပေမဲ့ လူ့ review ကို အစားမထိုး။
5. **CODEOWNERS က agent ကိုလည်း ထိန်းတယ်** — Agent က `/db/migrations/` ကို ထိရင် DBA review မပါဘဲ merge မရ။

### 22.9 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| PR size | Tool နဲ့ သတိပေး, stacked PR | စည်းကမ်း (~၄၀၀ စာကြောင်း) | Agent instruction မှာ ကန့်သတ် |
| Description | PR template မဖြစ်မနေ | PR template | Agent ကို template ဖြည့်ခိုင်း |
| Reviewer | CODEOWNERS + readability | CODEOWNERS (ရိုးရိုး) | ကိုယ် + session သစ် AI review |
| Risk-based | Path အလိုက် အလိုအလျောက် | Label | တက်တူး = နောက်နေ့ ပြန်ဖတ် |
| Latency | SLA (၂၄ နာရီ) | ယဉ်ကျေးမှု | မရှိ — ဒါပေမဲ့ "ချက်ချင်း merge" က အန္တရာယ် |

One-man team မှာ reviewer မရှိဘူး — ဒါပေမဲ့ **အချိန်** ရှိတယ်။ ညနေ agent ရေးထားတဲ့ PR ကို နောက်နေ့မနက် ကိုယ်တိုင် ပြန်ဖတ်တာက ကိုယ့်ကိုယ်ကို "တခြားလူ" ဖြစ်အောင် လုပ်တာပါ (အခန်း ၅၁)။

## မှတ်ထားရန်

- Review က bug ထက် **နားလည်မှု၊ ဗဟုသုတ မျှဝေမှု၊ design** ကို ပိုဖမ်းတယ်။ Bug ဖမ်းဖို့ test/type/static analysis ကို အားကိုး။
- PR သေး (~၂၀၀–၄၀၀ စာကြောင်း)။ Refactor နဲ့ behavior change ခွဲ။
- Description — ဘာလို့၊ ဘယ်ကို ကြည့်ရမလဲ၊ ဘယ်လို စစ်ခဲ့လဲ၊ ဘာ မစစ်ရသေးလဲ။
- Checklist တို — မရှိတာကို ရှာဖို့။ Style ကို စက်ကို ခိုင်း။
- CODEOWNERS — နောက်ဆုံး pattern အနိုင်ရ၊ CODEOWNERS ဖိုင်ကိုယ်တိုင်ကိုလည်း ကာကွယ်။
- Risk နဲ့ review အဆင့် ချိန်။ Review မြန်တာလည်း safety ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo ရဲ့ နောက်ဆုံး PR ၁၀ ခုရဲ့ အရွယ်အစားနဲ့ review comment အရေအတွက်ကို ကြည့်ပါ။ PR ကြီးလေ comment နည်းလေ ဖြစ်နေလား။
2. §22.3 template ကို `.github/pull_request_template.md` အဖြစ် ထည့်ပါ။
3. CODEOWNERS ဖိုင် တစ်ခု ရေးပါ — တက်တူး path (migration, auth, billing) တွေကို ရှာပြီး ပိုင်ရှင် သတ်မှတ်ပါ။

## Sources

- Bacchelli, A. & Bird, C. (2013). [Expectations, Outcomes, and Challenges of Modern Code Review](https://www.microsoft.com/en-us/research/?p=164195). *ICSE 2013*.
- Winters, T., Manshreck, T. & Wright, H. (eds.) (2020). [Software Engineering at Google, Chapter 9: Code Review](https://abseil.io/resources/swe-book/html/ch09.html). O'Reilly.
- Sadowski, C. et al. (2018). [Modern Code Review: A Case Study at Google](https://research.google/pubs/modern-code-review-a-case-study-at-google/). *ICSE-SEIP 2018*.
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
- SmartBear. [Best Practices for Code Review](https://smartbear.com/learn/code-review/best-practices-for-peer-code-review/) (Cisco case study; ကြည့် — အခန်း ၁)။
