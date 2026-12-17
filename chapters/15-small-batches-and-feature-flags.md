# အခန်း ၁၅ — Small batches, trunk-based development နဲ့ feature flags

![Chapter 15 illustration](../assets/chapter-15-small-batches.png)

> Feature branch တစ်ခုက သုံးလ ကြာနေပြီ။ Developer တစ်ယောက်နဲ့ agent က ဖိုင် ၈၀ ကို ပြင်ထားတယ်။ ဒီသုံးလအတွင်း main branch မှာလည်း ပြောင်းလဲမှု ၄၀၀ ဝင်ထားပြီ။
>
> Merge လုပ်တဲ့နေ့မှာ conflict ၆၀ ကျော် ထွက်လာတယ်။ နှစ်ရက်ကြာအောင် ဖြေရှင်းရတယ်။ ပြီးတော့ deploy လုပ်တယ်။ Bug ၁၂ ခု ပေါ်လာတယ်။ ပြောင်းလဲမှုတွေ အကုန် တစ်ခါတည်း ဝင်သွားလို့ ဘယ် change က ဘယ် bug ကို ဖြစ်စေလဲ မသိဘူး။ Rollback လုပ်ရင် သုံးလစာ အလုပ် အကုန် ပြန်ထွက်သွားမယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Branch ကြာကြာထားမိလို့ merge လုပ်ရတာ ဒုက္ခရောက်ခဲ့တာ၊ ဒါမှမဟုတ် အကြီးကြီး တစ်ခါတည်း deploy လုပ်ပြီး ဘာကြောင့် ပျက်လဲ ရှာမရခဲ့တာ။ ဘယ်လောက်ကြာခဲ့လဲ၊ နောက်ပိုင်း ဘာပြောင်းလိုက်လဲ။

## ဒီအခန်းပြီးရင်

- Batch size (တစ်ခါပြောင်းတဲ့ ပမာဏ) က အမှားဖြစ်နိုင်ခြေနဲ့ ရှာရလွယ်မှုကို ဘယ်လို သက်ရောက်လဲ မြင်မယ်။
- Trunk-based development နဲ့ feature flag က ဘယ်လို တွဲအလုပ်လုပ်လဲ သိမယ်။
- Feature flag ကိုယ်တိုင်မှာလည်း အန္တရာယ်ရှိတာကို (Knight Capital) သိမယ်။
- Code agent ကို အလုပ်အသေးလေးတွေနဲ့ ဘယ်လို ခိုင်းမလဲ သိမယ်။

### 15.1 အကြီး တစ်ခါနဲ့ အသေး ခဏခဏ

ဆေးဆယ်မျိုးကို တစ်ပြိုင်နက် စသောက်ပြီး ဓာတ်မတည့်ဖြစ်ရင် ဘယ်ဆေးကြောင့်လဲ မသိနိုင်ဘူး။ တစ်မျိုးချင်း စသောက်ရင်တော့ ချက်ချင်းသိတယ်။

Software ပြောင်းလဲမှုလည်း ဒီလိုပါပဲ။

| Batch ကြီး (သုံးလ၊ ဖိုင် ၈၀) | Batch သေး (တစ်ရက်၊ ဖိုင် ၃) |
| --- | --- |
| Review ညံ့တယ် (အခန်း ၁) | Review ကောင်းတယ် (စာကြောင်း ၂၀၀ အောက်) |
| Conflict များတယ် | Conflict နည်းတယ် |
| Bug ပေါ်ရင် ဘယ် change လဲ မသိ | Bug ပေါ်ရင် ချက်ချင်းသိ |
| Rollback လုပ်ရင် အကုန် ပြန်ထွက် | Rollback လုပ်ရင် သေးသေးလေးပဲ ပြန်ထွက် |
| Feedback နောက်ကျ (သုံးလနေမှ user ဆီရောက်) | Feedback မြန် |
| Blast radius ကြီး (အခန်း ၄) | Blast radius သေး |
| Sunk cost ကြီး (အခန်း ၃)၊ မှားမှန်းသိလည်း မစွန့်ရဲ | Sunk cost သေး |

ခဏခဏ deploy လုပ်တာက ပိုဘေးကင်းတယ် ဆိုတာ ကြားကြားချင်း ဆန့်ကျင်ဘက်လို ထင်ရတယ်။ ဒါပေမဲ့ DORA (DevOps Research and Assessment) ရဲ့ နှစ်စဉ်သုတေသနတွေမှာ deploy ခဏခဏ လုပ်တဲ့ team တွေဟာ change fail ဖြစ်တဲ့ ရာခိုင်နှုန်းလည်း နည်းတယ်၊ ပြန်ထူချိန်လည်း မြန်တယ် ဆိုတာ ထပ်ခါထပ်ခါ တွေ့ရတယ် (Forsgren, Humble, Kim ရဲ့ *Accelerate*, 2018)။ မြန်ဆန်မှုနဲ့ တည်ငြိမ်မှုဟာ တစ်ခုတက်ရင် တစ်ခုကျတာ မဟုတ်ဘဲ အတူတက်တတ်တယ်။

### 15.2 Trunk-based development

Trunk (ဒါမှမဟုတ် main) ဆိုတာ ပင်မ branch ပါ။ Trunk-based development ဆိုတာ developer တိုင်းက trunk ထဲကို ခဏခဏ (အနည်းဆုံး တစ်ရက်တစ်ခါ) merge လုပ်တာပါ။ Branch ရှည်ရှည် မထားဘူး။

DORA ရဲ့ 2016–2017 data အရ delivery ကောင်းတဲ့ team တွေမှာ ဒီအလေ့တွေ တွေ့ရတယ်။ Repository မှာ active branch သုံးခု ဒါမှမဟုတ် အောက်ပဲ ရှိတယ်။ Trunk ထဲကို အနည်းဆုံး တစ်ရက်တစ်ခါ merge လုပ်တယ်။ Code freeze (ပြောင်းလဲမှုတွေ ရပ်ထားတဲ့ကာလ) နဲ့ integration phase (branch တွေ ပေါင်းဖို့ သီးသန့်ကာလ) မရှိဘူး။

ဘာလို့ အလုပ်ဖြစ်လဲ ဆိုတာ အစက conflict ၆၀ က ပြနေပါတယ်။ Branch ကြာလေ ပေါင်းရခက်လေပဲ။ တစ်ရက်တစ်ခါ ပေါင်းရင် conflict က သေးသေးလေးပဲ ရှိတယ်၊ ချက်ချင်း ဖြေရှင်းလို့ရတယ်၊ ဘာကြောင့် conflict ဖြစ်လဲ မှတ်မိနေသေးတယ်။

ဒီနေရာမှာ မေးခွန်းတစ်ခု ပေါ်လာတယ်။ Feature က တစ်ရက်အတွင်း မပြီးရင် trunk ထဲ ဘယ်လိုပေါင်းမလဲ၊ မပြီးသေးတဲ့ feature ကို user က မြင်သွားမှာပေါ့။ အဖြေက feature flag ပါ။

### 15.3 Feature flag: code ထဲမှာ ရှိပေမဲ့ မဖွင့်သေး

Feature flag (ဒါမှမဟုတ် feature toggle) ဆိုတာ code ထဲက switch တစ်ခုပါ။

```python
if flags.is_enabled("new_checkout", user):
    return new_checkout(cart)
else:
    return old_checkout(cart)
```

ဒီ switch လေးနဲ့ code ကို production ထဲထည့်တာ (deploy) နဲ့ user ကို ပြတာ (release) ကို ခွဲလိုက်လို့ရတယ်။ မပြီးသေးတဲ့ code ကို trunk ထဲပေါင်း၊ deploy လုပ်ပြီး flag ကို ပိတ်ထားလို့ရတယ်။ ဖွင့်တဲ့အခါလည်း team ထဲကလူတွေ၊ ပြီးမှ user ၁%၊ ၁၀%၊ ၁၀၀% ဆိုပြီး တဖြည်းဖြည်း ဖွင့်လို့ရတယ် (အခန်း ၂၉ canary)။ ပြဿနာပေါ်ရင် deploy အသစ် မလိုဘဲ flag ပိတ်လိုက်ရုံပဲ (kill switch၊ အခန်း ၃၀)။ ဆိုလိုတာက release ကို တစ်လမ်းသွားကနေ နှစ်လမ်းသွား ဖြစ်အောင် ပြောင်းလိုက်တာပါ (အခန်း ၁၁)။

Pete Hodgson က (Martin Fowler ရဲ့ website မှာ) flag တွေကို အမျိုးအစား ခွဲထားတယ်။

| အမျိုးအစား | ရည်ရွယ်ချက် | သက်တမ်း |
| --- | --- | --- |
| Release toggle | မပြီးသေးတဲ့ feature ကို ဖုံးထား | ရက် ဒါမှမဟုတ် ပတ် (ပြီးရင် ဖြုတ်) |
| Experiment toggle | A/B test | ပတ် ဒါမှမဟုတ် လ |
| Ops toggle | Kill switch၊ load လျှော့ | ကြာရှည် (ဒါပေမဲ့ ပုံမှန်စစ်) |
| Permission toggle | Premium user၊ beta user တွေအတွက်ပဲ | ကြာရှည် |

### 15.4 Feature flag ရဲ့ အန္တရာယ်: Knight Capital

Feature flag က ကာကွယ်မှု အလွှာတစ်ခုပါ။ ဒါပေမဲ့ အလွှာတိုင်းလိုပဲ အပေါက်ရှိတယ်။

2012 ဩဂုတ် ၁ ရက်မှာ အမေရိကန် ငွေကြေးကုမ္ပဏီ Knight Capital ဟာ စျေးကွက်ဖွင့်ပြီး မိနစ် ၄၅ အတွင်း ဒေါ်လာ သန်း ၄၆၀ ကျော် ဆုံးရှုံးခဲ့တယ်။ SEC (အမေရိကန် စတော့စျေးကွက် ကြီးကြပ်ရေး) ရဲ့ အစီရင်ခံစာအရ 2003 ကတည်းက မသုံးတော့တဲ့ code ဟောင်းတစ်ခု order router ထဲမှာ မဖြုတ်ဘဲ ကျန်နေခဲ့တယ်။ 2012 ဇူလိုင်နှောင်းပိုင်းမှာ feature အသစ်အတွက် code ကို deploy လုပ်တော့ server တစ်လုံးမှာ code အသစ် မရောက်ခဲ့ဘူး။ Feature အသစ်ကို ဖွင့်လိုက်တဲ့အခါ အဲဒီ server ပေါ်က code ဟောင်းက ပြန်အသက်ဝင်လာပြီး customer order ၂၁၂ ခုကို ဖြည့်ဖို့ ကြိုးစားရင်း order သန်း ၄ ကျော်ကို စျေးကွက်ထဲ ပို့လိုက်တယ်။ စျေးကွက်မဖွင့်ခင်မှာ internal system က error ကို သတိပေးတဲ့ automated email ၉၇ စောင် ပို့ခဲ့ပေမဲ့ ဘယ်သူမှ အရေးမယူခဲ့ဘူး (အခန်း ၁ က alert fatigue)။

(လူသိများတဲ့ အသေးစိတ်ဖြစ်တဲ့ flag ဟောင်းကို အဓိပ္ပာယ်အသစ်နဲ့ ပြန်သုံးခဲ့တာကို အခန်း ၄၀ မှာ ပြန်ကြည့်ပါမယ်။)

Flag နဲ့ပတ်သက်ပြီး သင်ခန်းစာ လေးခုရှိတယ်။

- Flag ဟောင်းကို ဖြုတ်ပါ။ Release toggle ဆိုရင် feature ပြီးတာနဲ့ code ရော flag ရော ဖြုတ်ပါ။ မဖြုတ်ထားရင် dead code ဟာ ငုပ်နေတဲ့ latent condition (အခန်း ၂) ဖြစ်နေမယ်။ Flag တိုင်းမှာ ဖြုတ်မယ့်ရက်နဲ့ owner ပါရမယ်။
- Flag နာမည်ကို ပြန်မသုံးပါနဲ့။ အဓိပ္ပာယ်ဟောင်းနဲ့ ကျန်နေတဲ့ code ရှိနိုင်တယ်။
- Flag ပေါင်းစပ်မှုကို သတိထားပါ။ Flag ဆယ်ခုရှိရင် ပေါင်းစပ်မှု ၁,၀၂၄ မျိုး ဖြစ်နိုင်တယ်၊ အကုန် test မလုပ်နိုင်ဘူး။ Flag နည်းနည်းပဲထားပြီး ကြာကြာ မထားပါနဲ့။
- Flag မဖွင့်ခင် code version က server တိုင်းမှာ တူရဲ့လား စစ်ပါ။

### 15.5 Code agent နဲ့ batch size

Agent တွေက batch ကြီးကို ဖြစ်စေတတ်တယ်။ Task ကြီးကို တစ်ခါတည်း ခိုင်းရင် တစ်ခါတည်း ဆောက်ပစ်တယ်၊ ဖိုင် ၃၀၊ စာကြောင်း ၂,၀၀၀။ Scope လည်း ကျော်တတ်တယ် (အခန်း ၁၄)။ Session ရှည်ရင် ပြောင်းလဲမှုတွေ စုလာပြီး commit မလုပ်ဘဲ ကျန်နေတယ်။

Agent ကို အသေးလေးတွေနဲ့ ခိုင်းချင်ရင် ဒီလိုလုပ်ပါ။

1. Task ကို အရင်ခွဲခိုင်းပါ။ "ဒီ feature ကို တစ်ခုချင်း merge နဲ့ deploy လုပ်လို့ရတဲ့ step ငါးခုကနေ ရှစ်ခု ခွဲပါ။ Step တိုင်းမှာ test pass ရမယ်၊ system မပျက်ရဘူး" လို့ plan တောင်းပါ။
2. Step တစ်ခုပြီးမှ တစ်ခုလုပ်ပါ။ Step တစ်ခုပြီးရင် ရပ်၊ review လုပ်၊ commit လုပ်၊ ပြီးမှ နောက်တစ်ခု။
3. Flag နောက်မှာ ဆောက်ခိုင်းပါ။ "ဒီ feature ကို `new_checkout` flag နောက်မှာ ဆောက်ပါ။ Flag ပိတ်ထားရင် behavior ဟောင်းအတိုင်း ဖြစ်ရမယ်"။ ဒါမှ step တိုင်းကို trunk ထဲ ဘေးကင်းကင်း ပေါင်းလို့ရမယ်။
4. ခဏခဏ commit လုပ်ပါ။ အခန်း ၃ က sunk cost ကို ရှောင်ဖို့လည်း ကောင်းတယ်။ Step တစ်ခုမှားရင် အဲဒီ step ကိုပဲ ပြန်လုပ်ရုံပဲ။
5. Diff limit ထားပါ။ "Step တစ်ခုက စာကြောင်း ၃၀၀ ထက် မကျော်ရ၊ ကျော်ရင် ထပ်ခွဲ"။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent ကို task ကြီးတစ်ခု တစ်ခါတည်း ခိုင်းတာနဲ့ step ခွဲခိုင်းတာ နှိုင်းယှဉ်ကြည့်ဖူးရင်။ Review လုပ်ရတာ ဘယ်လိုကွာလဲ၊ bug ဘယ်လောက် မိလဲ။

### 15.6 Small batch ရဲ့ ကန့်သတ်ချက်

Small batch က အမြဲ လွယ်တာတော့ မဟုတ်ဘူး။ Migration နဲ့ data ပြောင်းလဲမှုတွေကို တစ်ခါတလေ အသေးခွဲရခက်တယ်၊ expand-contract (အခန်း ၂၈) နဲ့ ခွဲရတယ်။ Flag တွေ များလာရင် ရှုပ်ထွေးမှု တိုးလာတယ်၊ ဖြုတ်ဖို့ စည်းကမ်းရှိရမယ်။ CI နှေးရင်လည်း မရဘူး။ ခဏခဏ merge ဖို့ CI က မြန်ရမယ်။ မိနစ် ၄၅ ကြာတဲ့ CI နဲ့ တစ်ရက် ဆယ်ခါ merge မလုပ်နိုင်ဘူး၊ လူတွေ ကျော်ချင်လာမယ် (အခန်း ၄)။

### 15.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Branching | Trunk-based၊ merge queue (အခန်း ၂၅) | Short-lived branch၊ တစ်ရက်အတွင်း merge | တစ်ခါ branch တစ်ခု၊ step အလိုက် commit |
| Flag | Flag platform (LaunchDarkly လို)၊ flag ဖြုတ်တဲ့ policy | Config file ဒါမှမဟုတ် env variable | Env variable ဒါမှမဟုတ် config၊ ဖြုတ်ရက်ကို comment မှာ |
| Batch size | PR size limit | "PR တစ်ခု၊ ဆုံးဖြတ်ချက် တစ်ခု" | Agent ကို step ခွဲခိုင်း၊ diff limit |
| Flag cleanup | Stale flag report ကို အလိုအလျောက် | Sprint တိုင်း စစ် | Plan file ထဲမှာ flag စာရင်းနဲ့ ဖြုတ်ရက် |

## မှတ်ထားရန်

- Batch သေးရင် review ကောင်းတယ်၊ bug ရှာရလွယ်တယ်၊ rollback သေးတယ်၊ blast radius သေးတယ်။ မြန်ဆန်မှုနဲ့ တည်ငြိမ်မှု အတူတက်တယ်။
- Trunk-based ဆိုတာ branch သုံးခုအောက်၊ တစ်ရက်တစ်ခါ merge၊ code freeze မရှိ။
- Feature flag က deploy နဲ့ release ကို ခွဲပေးတယ်။ မပြီးသေးတာကို ဘေးကင်းကင်း ပေါင်းထားပြီး ပြဿနာပေါ်ရင် ချက်ချင်းပိတ်လို့ရတယ်။
- Flag ကိုယ်တိုင်မှာလည်း အပေါက်ရှိတယ် (Knight Capital)။ ဖြုတ်ရက်နဲ့ owner ထား၊ နာမည် ပြန်မသုံးနဲ့၊ dead code ဖြုတ်ပါ။
- Agent ကို step ခွဲခိုင်း၊ flag နောက်မှာ ဆောက်ခိုင်း၊ step တိုင်း commit လုပ်ခိုင်းပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo ရဲ့ open branch တွေ ဘယ်လောက်ကြာပြီလဲ ကြည့်ပါ (`git branch -a --sort=-committerdate`)။ တစ်ပတ်ထက် ကြာတာ ဘယ်နှခုလဲ။
2. Codebase ထဲက feature flag နဲ့ config switch အားလုံးကို ရှာပါ (agent ကို ရှာခိုင်းလို့ရတယ်)။ တစ်ခုချင်းစီ ဘာအတွက်လဲ၊ ဘယ်တုန်းက ထည့်လဲ၊ အခု လိုသေးလား ကြည့်ပြီး ဖြုတ်လို့ရတာ ဖြုတ်ပါ။
3. နောက် feature အတွက် agent ကို "merge လုပ်လို့ရတဲ့ step တွေ ခွဲပါ" လို့ ခိုင်းပြီး step တစ်ခုပြီးမှ တစ်ခု လုပ်ကြည့်ပါ။ Batch ကြီး တစ်ခါတည်း လုပ်တာနဲ့ review လုပ်ရပုံ ဘယ်လိုကွာလဲ မှတ်ပါ။
## Sources

- Forsgren, N., Humble, J. & Kim, G. (2018). *Accelerate: The Science of Lean Software and DevOps*. IT Revolution.
- DORA. [Capabilities: Trunk-based development](https://dora.dev/capabilities/trunk-based-development/)။
- Hodgson, P. (2017). [Feature Toggles (aka Feature Flags)](https://martinfowler.com/articles/feature-toggles.html). martinfowler.com.
- US SEC (2013). [SEC Charges Knight Capital With Violations of Market Access Rule](https://www.sec.gov/news/press-release/2013-222)။
