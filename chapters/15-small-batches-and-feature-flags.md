# အခန်း ၁၅ — Small batches, trunk-based development နဲ့ feature flags

![Chapter 15 illustration](../assets/chapter-15-small-batches.png)

> — Feature branch တစ်ခု က သုံးလ ကြာပြီ။ Developer တစ်ယောက် နဲ့ agent က ဖိုင် ၈၀ ကို ပြင်ထားတယ်။ Main branch ကလည်း ဒီ သုံးလ အတွင်း ပြောင်းလဲမှု ၄၀၀ ရှိတယ်။
>
> Merge လုပ်တဲ့ နေ့ conflict ၆၀ ကျော်။ နှစ်ရက် ကြာ ဖြေရှင်း တယ်။ ပြီးတော့ deploy လုပ်တယ်။ Bug ၁၂ ခု ပေါ်တယ်။ ဘယ် change က ဘယ် bug ကို ဖြစ်စေလဲ မသိဘူး — ပြောင်းလဲမှု အကုန် တစ်ခါတည်း ဝင်သွား လို့။ Rollback လုပ်ရင် သုံးလစာ အလုပ် အကုန် ပြန်ထွက်မယ်။

## ဒီအခန်းပြီးရင်

- **Batch size** (တစ်ခါ ပြောင်းလဲမှု ပမာဏ) က အမှား ရဲ့ ဖြစ်နိုင်ခြေ နဲ့ ရှာဖွေရ လွယ်မှု ကို ဘယ်လို သက်ရောက်လဲ မြင်မယ်။
- **Trunk-based development** နဲ့ **feature flag** က ဘယ်လို တွဲ အလုပ်လုပ်လဲ သိမယ်။
- Feature flag ကိုယ်တိုင် ရဲ့ အန္တရာယ် (Knight Capital) ကို သိမယ်။
- Code agent ကို အလုပ် အသေး တွေ နဲ့ ဘယ်လို ခိုင်းမလဲ သိမယ်။

### 15.1 အကြီး တစ်ခါ နဲ့ အသေး ခဏခဏ

ဆေး ဆယ်မျိုး ကို တစ်ပြိုင်နက် စသောက် ပြီး ဓာတ်မတည့် ဖြစ်ရင် ဘယ်ဆေး ကြောင့် လဲ မသိဘူး။ တစ်မျိုး ချင်း စရင် ချက်ချင်း သိတယ်။

Software ပြောင်းလဲမှု လည်း ဒီလို ပဲ —

| Batch ကြီး (သုံးလ, ဖိုင် ၈၀) | Batch သေး (တစ်ရက်, ဖိုင် ၃) |
| --- | --- |
| Review ညံ့ (အခန်း ၁) | Review ကောင်း (စာကြောင်း ၂၀၀ အောက်) |
| Conflict များ | Conflict နည်း |
| Bug ပေါ်ရင် ဘယ် change လဲ မသိ | Bug ပေါ်ရင် ချက်ချင်း သိ |
| Rollback = အကုန် ပြန်ထွက် | Rollback = သေးသေး လေး ပြန်ထွက် |
| Feedback နောက်ကျ (သုံးလ နောက်မှ user ဆီ) | Feedback မြန် |
| Blast radius ကြီး (အခန်း ၄) | Blast radius သေး |
| Sunk cost ကြီး (အခန်း ၃) — မှားမှန်း သိလည်း မစွန့်ရဲ | Sunk cost သေး |

ဒါက ဆန့်ကျင်ဘက် လို ထင်ရတယ် — **ခဏခဏ deploy လုပ်တာ က ပို ဘေးကင်း တယ်**။ ဒါပေမဲ့ DORA (DevOps Research and Assessment) ရဲ့ နှစ်စဉ် သုတေသန တွေ က deploy ခဏခဏ လုပ်တဲ့ team တွေ က **ပြောင်းလဲမှု fail ရာခိုင်နှုန်း လည်း နည်း** ပြီး **ပြန်ထူ ချိန် လည်း မြန်** တယ် လို့ ထပ်ခါ ထပ်ခါ တွေ့ ရတယ် (Forsgren, Humble, Kim ရဲ့ *Accelerate*, 2018)။ မြန်ဆန်မှု နဲ့ တည်ငြိမ်မှု က ဆန့်ကျင်ဘက် မဟုတ်ဘဲ **အတူ တက်** တယ်။

### 15.2 Trunk-based development

**Trunk** (ဒါမှမဟုတ် main) ဆိုတာ ပင်မ branch။ **Trunk-based development** ဆိုတာ developer တိုင်း က trunk ကို **ခဏခဏ** (အနည်းဆုံး တစ်ရက် တစ်ခါ) merge လုပ်တာ။ Branch ရှည်ရှည် မရှိဘူး။

DORA ရဲ့ 2016–2017 data အရ delivery ကောင်းတဲ့ team တွေ ရဲ့ အလေ့ အထ —

- Repository မှာ **active branch သုံးခု သို့မဟုတ် အောက်**။
- Trunk ကို **အနည်းဆုံး တစ်ရက် တစ်ခါ** merge။
- **Code freeze** (ပြောင်းလဲမှု ရပ်ထား တဲ့ ကာလ) နဲ့ **integration phase** (branch တွေ ကို ပေါင်းဖို့ သီးသန့် ကာလ) မရှိ။

ဘာလို့ အလုပ် ဖြစ်လဲ — ပွဲဦး scene ရဲ့ conflict ၆၀ က **branch ကြာလေ ပေါင်းရ ခက်လေ** ဆိုတာ ပြတယ်။ တစ်ရက် တစ်ခါ ပေါင်းရင် conflict က သေးသေး၊ ချက်ချင်း ဖြေရှင်း လို့ ရတယ်၊ ဘာကြောင့် conflict ဖြစ်လဲ မှတ်မိ သေးတယ်။

**မေးခွန်း** — "Feature က တစ်ရက် အတွင်း မပြီးရင် ဘယ်လို trunk ကို ပေါင်းမလဲ။ မပြီးသေး တဲ့ feature ကို user မြင်သွား မှာ ပေါ့"။ အဖြေ က feature flag။

### 15.3 Feature flag — code ထဲ ရှိပေမဲ့ မဖွင့်သေး

**Feature flag** (ဒါမှမဟုတ် feature toggle) ဆိုတာ code ထဲ က switch တစ်ခု —

```python
if flags.is_enabled("new_checkout", user):
    return new_checkout(cart)
else:
    return old_checkout(cart)
```

ဒါနဲ့ —

- **Deploy ≠ release** — Code ကို production ထဲ ထည့်တာ (deploy) နဲ့ user ကို ပြတာ (release) ကို **ခွဲ** လိုက်တယ်။ မပြီးသေး တဲ့ code ကို trunk ထဲ ပေါင်း၊ deploy လုပ်၊ flag ပိတ်ထား။
- **တဖြည်းဖြည်း ဖွင့်** — Team ထဲ က လူ → user ၁% → ၁၀% → ၁၀၀% (အခန်း ၂၉ canary)။
- **ချက်ချင်း ပိတ်** — ပြဿနာ ပေါ်ရင် deploy အသစ် မလို၊ flag ပိတ်ရုံ (kill switch, အခန်း ၃၀)။
- **တစ်လမ်းသွား ကို နှစ်လမ်းသွား ဖြစ်အောင်** (အခန်း ၁၁) — Release ကို ပြန်ရုတ် လို့ ရတယ်။

Pete Hodgson (Martin Fowler ရဲ့ website) က flag တွေ ကို အမျိုးအစား ခွဲတယ် —

| အမျိုးအစား | ရည်ရွယ်ချက် | သက်တမ်း |
| --- | --- | --- |
| **Release toggle** | မပြီးသေး တဲ့ feature ကို ဖုံး | ရက်/ပတ် (ပြီးရင် ဖြုတ်) |
| **Experiment toggle** | A/B test | ပတ်/လ |
| **Ops toggle** | Kill switch, load လျှော့ | ကြာရှည် (ဒါပေမဲ့ ပုံမှန် စစ်) |
| **Permission toggle** | Premium user, beta user ကို ပဲ | ကြာရှည် |

### 15.4 Feature flag ရဲ့ အန္တရာယ် — Knight Capital

Feature flag က ကာကွယ်မှု **အလွှာ** တစ်ခု ပါ။ ဒါပေမဲ့ အလွှာ တိုင်း လိုပဲ **အပေါက်** ရှိတယ်။

2012 ဩဂုတ် ၁ ရက် မှာ အမေရိကန် ငွေကြေး ကုမ္ပဏီ Knight Capital က စျေးကွက် ဖွင့်ပြီး **မိနစ် ၄၅** အတွင်း ဒေါ်လာ **သန်း ၄၆၀ ကျော်** ဆုံးရှုံး ခဲ့တယ်။ SEC (အမေရိကန် စတော့ စျေးကွက် ကြီးကြပ် ရေး) ရဲ့ အစီရင်ခံ စာ အရ —

- 2003 ကတည်း က **မသုံးတော့ တဲ့ code ဟောင်း** တစ်ခု router ထဲ ကျန် နေခဲ့ တယ် (ဖြုတ် မထား ခဲ့ ဘူး)။
- 2012 ဇူလိုင် နှောင်းပိုင်း မှာ feature အသစ် အတွက် code ကို deploy လုပ်တဲ့ အခါ server တစ်လုံး မှာ **မှန်မှန် ကန်ကန် မရောက် ခဲ့ ဘူး**။
- Feature အသစ် ကို ဖွင့်တဲ့ အခါ အဲဒီ server ပေါ်က code ဟောင်း က **ပြန် အသက် ဝင်** လာပြီး customer order ၂၁၂ ခု အတွက် order **သန်း ၄ ကျော်** ပို့ခဲ့ တယ်။
- စျေးကွက် မဖွင့် ခင် internal system က error ကို သတိပေး တဲ့ **automated email ၉၇ စောင်** ပို့ခဲ့ ပေမဲ့ ဘယ်သူ မှ အရေးယူ မခဲ့ ဘူး (အခန်း ၁ ရဲ့ alert fatigue)။

(လူသိများ တဲ့ အသေးစိတ် — flag ဟောင်း ကို အဓိပ္ပာယ် အသစ် နဲ့ ပြန်သုံး ခဲ့တာ — ကို အခန်း ၄၀ မှာ ပြန်ကြည့်ပါမယ်။)

**Flag နဲ့ ဆိုင်တဲ့ သင်ခန်းစာ** —

- **Flag ဟောင်း ကို ဖြုတ်** — Release toggle က feature ပြီးရင် **code ရော flag ရော** ဖြုတ်။ ဖြုတ် မထား ရင် "dead code" က ငုပ်နေ တဲ့ latent condition (အခန်း ၂)။ Flag တိုင်း မှာ **ဖြုတ်မယ့် ရက်** နဲ့ **owner** ပါ ရမယ်။
- **Flag နာမည် ကို ပြန် မသုံး** နဲ့ — အဓိပ္ပာယ် ဟောင်း နဲ့ ကျန်နေ တဲ့ code ရှိနိုင် တယ်။
- **Flag ပေါင်းစပ်မှု** — Flag ၁၀ ခု ရှိရင် ပေါင်းစပ်မှု ၁,၀၂၄ မျိုး ဖြစ်နိုင်တယ်။ Test အကုန် မလုပ်နိုင် ဘူး။ Flag နည်းနည်း ထား၊ ကြာကြာ မထား။
- **Deploy ကို server အားလုံး မှာ စစ်** — Flag ဖွင့်ခင် code version က နေရာ တိုင်း တူ လား စစ်။

### 15.5 Code agent နဲ့ batch size

Agent တွေ က **batch ကြီး** ကို ဖြစ်စေ တတ်တယ် —

- Task ကြီး ကို တစ်ခါတည်း ခိုင်းရင် တစ်ခါတည်း ဆောက်တယ် — ဖိုင် ၃၀, စာကြောင်း ၂,၀၀၀။
- Scope ကျော် (အခန်း ၁၄)။
- Session ရှည်ရင် ပြောင်းလဲမှု တွေ စုလာ ပြီး commit မလုပ် ဘဲ ကျန်နေ တယ်။

**Agent ကို အသေး နဲ့ ခိုင်း နည်း** —

1. **Task ကို အရင် ခွဲ** — "ဒီ feature ကို merge လုပ်လို့ ရတဲ့ (တစ်ခုချင်း deploy လုပ်လို့ ရတဲ့) step ၅–၈ ခု ခွဲပါ။ Step တိုင်း က test pass ပြီး system ကို မပျက်စေ ရ" လို့ plan ခိုင်း။
2. **Step တစ်ခု ပြီး တစ်ခု** — Step တစ်ခု ပြီးရင် ရပ်၊ review, commit, ပြီးမှ နောက်တစ်ခု။
3. **Flag နောက်က ဆောက်** — "ဒီ feature ကို `new_checkout` flag နောက် မှာ ဆောက်ပါ။ Flag ပိတ်ထား ရင် behavior ဟောင်း အတိုင်း ဖြစ်ရ မယ်" — ဒါမှ step တိုင်း ကို trunk ထဲ ဘေးကင်း စွာ ပေါင်း လို့ ရတယ်။
4. **Commit ကို ခဏခဏ** — အခန်း ၃ ရဲ့ sunk cost ကို ရှောင်ဖို့ လည်း ကောင်းတယ် — step တစ်ခု မှားရင် အဲဒီ step ပဲ ပြန်လုပ်။
5. **Diff limit** — "Step တစ်ခု က စာကြောင်း ၃၀၀ ထက် မကျော် ရ။ ကျော်ရင် ထပ်ခွဲ"။

### 15.6 Small batch ရဲ့ ကန့်သတ်ချက်

- **Migration နဲ့ data ပြောင်းလဲမှု** — တစ်ခါတလေ အသေး ခွဲ ရ ခက်တယ်။ Expand-contract (အခန်း ၂၈) နဲ့ ခွဲ။
- **Flag တွေ များလာ** — ရှုပ်ထွေးမှု ထပ်တိုး တယ်။ ဖြုတ်ဖို့ discipline လို တယ်။
- **CI က နှေးရင်** — ခဏခဏ merge ဖို့ CI က မြန် ရမယ်။ ၄၅ မိနစ် CI နဲ့ တစ်ရက် ၁၀ ခါ merge မလုပ်နိုင် ဘူး (အခန်း ၄ — လူတွေ ကျော်ချင် လာမယ်)။

### 15.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Branching | Trunk-based, merge queue (အခန်း ၂၅) | Short-lived branch, တစ်ရက် အတွင်း merge | Branch တစ်ခု တစ်ခါ, step အလိုက် commit |
| Flag | Flag platform (LaunchDarkly လို), flag ဖြုတ် policy | Config file / env variable | Env variable / config, ဖြုတ်ရက် comment |
| Batch size | PR size limit | "PR တစ်ခု = ဆုံးဖြတ်ချက် တစ်ခု" | Agent ကို step ခွဲ ခိုင်း, diff limit |
| Flag cleanup | Automated stale flag report | Sprint တိုင်း စစ် | Plan file ထဲ flag စာရင်း + ဖြုတ်ရက် |

## မှတ်ထားရန်

- **Batch သေး** = review ကောင်း, bug ရှာ လွယ်, rollback သေး, blast radius သေး။ မြန်ဆန်မှု နဲ့ တည်ငြိမ်မှု အတူ တက်တယ်။
- **Trunk-based** — branch ၃ ခု အောက်, တစ်ရက် တစ်ခါ merge, code freeze မရှိ။
- **Feature flag** — deploy နဲ့ release ကို ခွဲ။ မပြီးသေး တာ ကို ဘေးကင်း စွာ ပေါင်း၊ ပြဿနာ ပေါ်ရင် ချက်ချင်း ပိတ်။
- Flag ကိုယ်တိုင် ကလည်း အပေါက် ရှိ (Knight Capital) — ဖြုတ်ရက်, owner, နာမည် ပြန် မသုံး, dead code ဖြုတ်။
- Agent ကို step ခွဲ ခိုင်း, flag နောက်က ဆောက် ခိုင်း, step တိုင်း commit။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo ရဲ့ open branch တွေ နဲ့ ဘယ်လောက် ကြာပြီလဲ ကြည့်ပါ (`git branch -a --sort=-committerdate`)။ တစ်ပတ် ထက် ကြာတာ ဘယ်နှခု လဲ။
2. Codebase ထဲ က feature flag / config switch အားလုံး ကို ရှာပါ (agent ကို ရှာ ခိုင်း)။ တစ်ခုချင်း — ဘာ အတွက်လဲ, ဘယ်တုန်း က ထည့်လဲ, အခု လို သေးလား။ ဖြုတ်လို့ ရတာ ကို ဖြုတ်ပါ။
3. နောက် feature အတွက် agent ကို "merge လုပ်လို့ ရတဲ့ step တွေ ခွဲ" ခိုင်းပြီး step တစ်ခု ပြီး တစ်ခု လုပ်ကြည့်ပါ။ Batch ကြီး တစ်ခါ လုပ်တာ နဲ့ review လုပ်ရ ပုံ ဘယ်လို ကွာလဲ မှတ်ပါ။

## Sources

- Forsgren, N., Humble, J. & Kim, G. (2018). *Accelerate: The Science of Lean Software and DevOps*. IT Revolution.
- DORA. [Capabilities: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/)။
- Hodgson, P. (2017). [Feature Toggles (aka Feature Flags)](https://martinfowler.com/articles/feature-toggles.html). martinfowler.com.
- US SEC (2013). [SEC Charges Knight Capital With Violations of Market Access Rule](https://www.sec.gov/news/press-release/2013-222)။
