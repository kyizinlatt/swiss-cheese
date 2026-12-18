# အခန်း ၂၅ — Automated gates: CI, required checks, branch protection, merge queue

![Chapter 25 illustration](../assets/chapter-25-automated-gates.png)

> PR A မှာ test အားလုံး pass တယ်၊ approve ရပြီ။ Merge လုပ်လိုက်တယ်။
>
> PR B မှာလည်း test အားလုံး pass တယ်၊ approve ရပြီ။ Merge လုပ်လိုက်တယ်။
>
> ငါးမိနစ်ကြာတော့ `main` branch နီသွားတယ်။ PR A က ပို့ခ တွက်တဲ့ `deliveryFee()` function ကို `shippingFee()` လို့ နာမည်ပြောင်းပြီး ခေါ်ထားတဲ့ နေရာတွေ လိုက်ပြင်တယ်။ PR B က မြို့နယ်ရွေးတဲ့ စာမျက်နှာအသစ်မှာ နာမည်ဟောင်း `deliveryFee()` ကို ထပ်ခေါ်ထားတယ်။ PR နှစ်ခုလုံး ကိုယ့်ဘာသာ မှန်တယ်။ အတူတူကျမှ မှားတယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** PR တစ်ခုချင်း pass နေပေမဲ့ merge ပြီးမှ main ပျက်သွားတာ၊ ဒါမှမဟုတ် branch protection ရှိတယ်ထင်ပေမဲ့ admin ဖြစ်နေလို့ ကျော်သွားမိတာ။

## ဒီအခန်းပြီးရင်

- Gate (တံခါး) ဆိုတာ ဘာလဲ၊ warning နဲ့ ဘာကွာလဲ နားလည်မယ်။
- CI မှာ ဘာကို gate လုပ်သင့်လဲ ရွေးတတ်မယ်။
- Branch protection setting တွေရဲ့ အပေါက်ကို သိမယ်။
- Merge queue က ဘယ်ပြဿနာကို ဖြေရှင်းလဲ နားလည်မယ်။
- Agent ကို gate နဲ့ ထိန်းတတ်မယ်။

### 25.1 Gate ဆိုတာ ဘာလဲ

အခန်း ၁၇ မှာ poka-yoke ရဲ့ control (တားတာ) နဲ့ warning (သတိပေးတာ) ကို ခွဲခဲ့တယ်။ Gate က control ပါ။ စစ်ချက် မအောင်ရင် ရှေ့ဆက်လို့ မရဘူး။

| Warning | Gate |
| --- | --- |
| CI နီနေပေမဲ့ merge button နှိပ်လို့ရ | CI မစိမ်းရင် merge button ပိတ် |
| "Review လုပ်ပေးပါ" လို့ စည်းကမ်း ရေးထား | Approve မရရင် merge မရ |
| "main ကို တိုက်ရိုက် push မလုပ်ရ" | Main ကို push လုပ်ရင် server က ငြင်း |

Gate ရဲ့ အားသာချက်က လူ့မှတ်ဉာဏ်နဲ့ စိတ်ဓာတ်ကို မလိုတာပါ။ ည ၁၁ နာရီ ပင်ပန်းနေတုန်းဖြစ်ဖြစ်၊ "urgent" ဖိအား ရှိနေတုန်းဖြစ်ဖြစ် gate က အတူတူပဲ အလုပ်လုပ်တယ်။ ဒါပေမဲ့ gate က သူ့ထဲ ထည့်ထားတဲ့ စစ်ချက်ကိုပဲ တားနိုင်တယ်။ စစ်ချက်ထဲ မပါတဲ့ အမှားကို review နဲ့ နောက်အလွှာတွေက ဆက်ဖမ်းရတယ်။

Gate ရဲ့ အန္တရာယ်ကတော့ မှားနေတဲ့ gate က အလုပ်ကို ရပ်စေတာပါ။ ပြီးရင် လူတွေက gate ကို ကျော်နည်း ရှာကြတယ်။ ဒါကြောင့် gate ကို ယုံကြည်ရဖို့ (မြန်၊ တည်ငြိမ်၊ မှန်) အရေးကြီးတယ်။

### 25.2 "Not Rocket Science Rule"

Rust ကို အစပိုင်း ဒီဇိုင်းဆွဲပြီး စရေးခဲ့တဲ့ Graydon Hoare က "Not Rocket Science Rule" လို့ ခေါ်တဲ့ စည်းမျဉ်းတစ်ခု ပြောခဲ့တယ် (Jane Street ရဲ့ Minsky 2014 က ကိုးကားထား)။ Test အားလုံး အမြဲ pass နေတဲ့ repository ကို အလိုအလျောက် ထိန်းထားပါ။

အဓိကစကားလုံးက "အလိုအလျောက်" ပါ။ "Merge မလုပ်ခင် test run ပါ" ဆိုတဲ့ စည်းကမ်းက လူကို မှီခိုတယ်။ ဒီ rule က စက်ကို မှီခိုတယ်။ `main` ထဲ ဝင်မယ့် code ကို ပေါင်းကြည့်ပြီး စက်က အရင်စစ်တယ်။ အောင်မှ `main` ထဲ ဝင်ခွင့်ရတယ်။ Minsky ပြောတဲ့ build bot (စစ်ပြီး bot ကိုယ်တိုင် merge လုပ်တာ) က ဒီ rule ကို အကောင်အထည်ဖော်တဲ့ နည်းတစ်နည်းပါ။

အစက ဇာတ်လမ်းကို ပြန်ကြည့်ရင် PR A နဲ့ B နှစ်ခုလုံး test pass ခဲ့တယ်။ ဒါပေမဲ့ merge ပြီးတဲ့ ရလဒ်ကို test မလုပ်ခဲ့ဘူး။ Test လုပ်ခဲ့တာက "PR A နဲ့ main ဟောင်း"၊ "PR B နဲ့ main ဟောင်း" ပါ။ "PR A, PR B နဲ့ main" ပေါင်းထားတာကို ဘယ်သူမှ မစစ်ခဲ့ဘူး။ ဒါ rule ကို ချိုးတာပါ။

### 25.3 CI မှာ ဘာကို gate လုပ်မလဲ

CI (continuous integration) ဆိုတာ code ကို မကြာခဏ ပေါင်းပြီး ပေါင်းတိုင်း အလိုအလျောက် စစ်တဲ့ အလေ့အကျင့်ပါ။ Push တိုင်း၊ PR တိုင်းမှာ run တာက အဖြစ်များတဲ့ ပုံစံပါ၊ ဘယ် event မှာ ဘယ် check run မလဲဆိုတာ repo ရဲ့ workflow ပေါ် မူတည်တယ်။

တစ်ခု သတိထားပါ။ "Merge ခွင့်ရတာ" နဲ့ "test တကယ် run ပြီး pass တာ" မတူဘူး။ GitHub က required check ရလဒ် `skipped` ဒါမှမဟုတ် `neutral` ဖြစ်ရင်လည်း အောင်တယ်လို့ လက်ခံတယ်။ ဒါကြောင့် ရည်ရွယ်တဲ့ test က ရည်ရွယ်တဲ့ code ပေါ်မှာ တကယ် run သွားလား စစ်ပါ။ Required check ချည်းပဲ ဖွင့်ထားတာက PR ဖွင့်ဖို့လည်း မတောင်းဘူး၊ PR ကနေပဲ ဝင်စေချင်ရင် "Require a pull request before merging" ကို သီးသန့် ဖွင့်ရတယ်။

ဘာကို required (မအောင်ရင် merge မရ) လုပ်မလဲ ဆိုတော့ အောက်က ဇယားက စမှတ်တစ်ခုပါ။ ကိုယ့် project ရဲ့ risk ပေါ်မူတည်ပြီး ပြင်ပါ။

| စစ်ချက် | Required လား | အကြောင်း |
| --- | --- | --- |
| Build, compile | လုပ်ပါ | မ build ရင် ဘာမှ ဆက်လုပ်လို့ မရ |
| Unit နဲ့ integration test | လုပ်ပါ | အခန်း ၂၄ |
| Type check၊ lint error | လုပ်ပါ | အခန်း ၁၆၊ မြန်ပြီး တည်ငြိမ် |
| Secret scan | လုပ်ပါ | Merge မလုပ်ခင် ထပ်စစ်တဲ့ အလွှာ။ Secret ပါတဲ့ push ကို အစကတည်းက တားဖို့ push protection (27.4) ကို ကြည့်ပါ |
| Migration safety check | ရှိရင် လုပ်ပါ | အန္တရာယ်ရှိမှန်း သိပြီးသား migration ကို block လုပ်မလား၊ review တောင်းရုံလား ရှင်းရှင်း သတ်မှတ်ပါ။ Linter မမြင်တာ ကျန်သေးတယ် (အခန်း ၂၈) |
| E2E test | တစ်စိတ်တစ်ပိုင်း | Flaky ဆိုရင် gate ကို ယုံကြည်မှု ပျက်တယ်၊ critical flow ပဲ ထား |
| Lint style warning | မလုပ်နဲ့ | Formatter က အလိုလို ပြင်ပါစေ |
| Coverage % | သတိနဲ့ | Coverage က code ဘယ်နှစ်ကြောင်း run သွားလဲ တိုင်းတာပါ၊ မှန်လား မတိုင်းဘူး။ ရာခိုင်နှုန်း ပြည့်ဖို့ assert မပါတဲ့ test ရေးတဲ့ checkbox အလေ့ ဝင်လာနိုင်တယ် (အခန်း ၂၄) |
| Performance benchmark | တစ်စိတ်တစ်ပိုင်း | ဆူညံသံ များတယ်။ Setup တူတူမှာ ပုံမှန် အတက်အကျကို အရင်သိထားပြီး အဲဒီထက် ထင်ရှားစွာ ကျမှ fail |

Gate ကောင်းဖြစ်ဖို့ ဂုဏ်သတ္တိ လေးခု လိုတယ်။ မြန်ရမယ်။ ဘယ်လောက်မြန်ရမလဲဆိုတာ အဖွဲ့ကိုယ်တိုင် သတ်မှတ်ရတယ် (ဥပမာ ၁၀ မိနစ်အောက်)။ Review ကြာရင် PR တွေ စုပို့ချင်လာသလို (အခန်း ၂၂) CI နှေးရင်လည်း အဲဒီလို ဖြစ်နိုင်တယ်။ Deterministic ဖြစ်ရမယ်၊ code၊ dependency၊ input တူတူဆိုရင် ရလဒ် တူရမယ်။ Flaky gate က ဆူညံသံပဲ (အခန်း ၂၄)။ ဘာကြောင့် fail လဲ ရှင်းရမယ်၊ error message က ဘာပြင်ရမလဲ ပြောရမယ်။ ဖြစ်နိုင်ရင် local မှာလည်း run လို့ရရမယ်၊ push မလုပ်ခင် ကိုယ့်စက်မှာ (ဒါမှမဟုတ် agent က) စောစော feedback ရအောင်ပါ။ CI ထဲမှာမှ မှန်မှန်ကန်ကန် run နိုင်တဲ့ check လည်း ရှိတယ်၊ အဲဒါတွေကို CI မှာပဲ ထားပါ။

### 25.4 Branch protection: setting တွေရဲ့ အပေါက်

GitHub branch protection (ဒါမှမဟုတ် ruleset) မှာ setting တွေ အများကြီး ရှိတယ်။ ဖွင့်ထားရုံနဲ့ မလုံလောက်ဘူး၊ default မှာ အပေါက်တွေ ရှိတယ်။

ပထမက admin bypass ပါ။ GitHub docs အရ classic branch protection က default အနေနဲ့ admin တွေ (bypass ခွင့်ရှိတဲ့ custom role တွေလည်း) ကို မတားဘူး။ "Do not allow bypassing the above settings" ကို ဖွင့်မှ admin ကိုပါ ထိန်းတယ်။ Ruleset သုံးရင်တော့ ruleset မှာ သူ့ကိုယ်ပိုင် bypass list ရှိတယ်၊ အဲဒီ list ထဲ ဘယ်သူ ပါလဲ သီးသန့် စစ်ရတယ်။ ဒါတောင် admin က rule ကို ကိုယ်တိုင် ပြင်လို့၊ ပိတ်လို့ ရသေးတယ်။ Merge မှာ တားခံရတာနဲ့ rule ကို ပြောင်းခွင့်ရှိတာ မတူဘူး။ One-man team မှာ ကိုယ်က admin ပါ။ ဒီ setting မဖွင့်ရင် ကိုယ့်ကိုယ်ကို ဘာမှ မတားဘူး။ Agent က ကိုယ့် account ရဲ့ token နဲ့ run ရင် GitHub က agent ကို ကိုယ်လို့ပဲ မြင်တယ်၊ ကိုယ့်ကို မတားတာ agent ကိုလည်း မတားဘူး။

ဒုတိယက up to date ဖြစ်ဖို့ မလိုတာပါ။ Required status check ဖွင့်ထားပြီး "Require branches to be up to date before merging" (strict) ကို မဖွင့်ရင် (loose) PR branch က main ဟောင်းပေါ်မှာ test pass ပြီး merge လို့ရတယ်။ အစက ဇာတ်လမ်းရဲ့ ပြဿနာပါ။ ဖွင့်လိုက်ရင် PR branch ကို main အသစ်နဲ့ update လုပ်ပြီးမှ check ပြန် run ရတယ်။ နာမည်မကိုက်တာကို အဲဒီ check (build ဒါမှမဟုတ် test) က တကယ် ဖမ်းနိုင်ရင် ပြဿနာ ပြေတယ်။ ဒါပေမဲ့ PR များတဲ့ repo မှာ branch update လုပ်၊ CI စောင့်၊ တခြားသူ merge သွားပြီ၊ update ပြန်လုပ် ဆိုတဲ့ စက်ဝိုင်း ဖြစ်လာတယ်။ ဒါကို merge queue က ဖြေရှင်းတယ် (25.5)။

တတိယက approve ရပြီးမှ code ပြောင်းတာပါ။ Approve ရပြီးနောက် author က commit အသစ် push လုပ်ရင် approve က ဆက်ရှိနေနိုင်တယ်။ ကာကွယ်ဖို့ "Dismiss stale pull request approvals" ကို ဖွင့်ပါ။ Diff ပြောင်းရင် approve ပျက်သွားမယ်။ Review မလုပ်ရသေးတဲ့ code ဝင်လာမယ့် risk အတွက် ဒါက ပိုလုံခြုံတဲ့ ရွေးချယ်မှုပါ။ "Require approval of the most recent reviewable push" ဆိုတဲ့ setting လည်း ရှိတယ်။ နောက်ဆုံး push ကို push လုပ်သူမဟုတ်တဲ့ (approve ခွင့်ရှိတဲ့) တခြားသူ approve ရမယ်။ GitHub docs ကိုယ်တိုင်က ဒါကို အလျှော့အတင်းလို့ ခေါ်ပြီး stale approval ကို dismiss လုပ်တာက ပိုလုံခြုံတယ်လို့ ဆိုတယ်။

စတုတ္ထက required check နာမည် ပြောင်းတာပါ။ Branch protection က required check ကို check နာမည်နဲ့ စောင့်တယ်။ GitHub Actions မှာဆိုရင် အဲဒါ job နာမည်ပါ။ Job နာမည် ပြောင်းလိုက်ပြီး required check setting မှာ နာမည်ဟောင်း ကျန်နေရင် branch protection က နာမည်ဟောင်းကို ဆက်စောင့်နေပြီး job အသစ်က required စာရင်းထဲ မရောက်ဘူး။ CI ပြင်ရင် branch protection ကိုပါ ပြန်စစ်ပါ။

ပဉ္စမက force push နဲ့ branch ဖျက်တာပါ။ Default မှာ ပိတ်ထားတယ်၊ ဒါပေမဲ့ တစ်ယောက်ယောက်က ဖွင့်လိုက်ရင် history ပျောက်နိုင်တယ်။

Setting တွေကို "ဖွင့်ထားပြီးသား" လို့ ယူဆမယ့်အစား စမ်းကြည့်ပါ။ Protection ချထားတဲ့ branch (ဒါမှမဟုတ် main နဲ့ setting တူတူ ချထားတဲ့ စမ်းသပ် branch) ကို target လုပ်တဲ့ PR တစ်ခု ဖွင့်ပြီး required check ကို တမင် fail အောင်လုပ်ပါ။ Admin အနေနဲ့ merge button ပိတ်လား ကြည့်ပါ။ နောက်တစ်ခါ အဲဒီ branch ကို admin အနေနဲ့ တိုက်ရိုက် push ကြည့်ပါ၊ ငြင်းလား။ ဒါက စမ်းစရာ နှစ်ခု သီးသန့်ပါ။ အခန်း ၁၇ က poka-yoke ကို စမ်းကြည့်တာနဲ့ အတူတူပါပဲ။

### 25.5 Merge queue

Merge queue (GitHub merge queue၊ bors လို tool တွေ) က "PR A, PR B နဲ့ main" ပြဿနာကို ဖြေရှင်းတယ်။

GitHub merge queue အလုပ်လုပ်ပုံက ဒီလိုပါ။

```mermaid
flowchart LR
    A[PR A approve ရ၊ check pass] --> Q[Queue ထဲ ထည့်]
    B[PR B approve ရ၊ check pass] --> Q
    Q --> T1["ယာယီ branch ၁: main + A"]
    T1 --> T2["ယာယီ branch ၂: main + A + B"]
    T1 --> C1{CI}
    T2 --> C2{CI}
    C1 -- pass --> M1["A ကို main ထဲ ထည့်"]
    C2 -- pass --> M2["A ပြီးမှ B ကို main ထဲ ထည့်"]
    C1 -- fail --> R1["A ကို queue က ဖယ်၊ B ကို main + B နဲ့ ပြန်ဆောက်ပြီး CI ပြန် run"]
    C2 -- fail --> R2["B ကို queue က ဖယ်"]
```

PR တစ်ခုကို queue ထဲ ထည့်လိုက်ရင် main ရဲ့ နောက်ဆုံးအခြေအနေ၊ ရှေ့က PR တွေနဲ့ ဒီ PR ကို ပေါင်းပြီး ယာယီ branch ဆောက်တယ်၊ CI run တယ်။ ဒါကြောင့် B ရဲ့ ယာယီ branch မှာ A ပါနေတယ်၊ B က A ပေါ် မှီနေတယ်။ Pass ရင် အစဉ်လိုက် merge လုပ်တယ်။ Fail ရင် (default setting အတိုင်း) ဒီ PR ကို queue က ဖယ်ပြီး နောက်က PR တွေရဲ့ ယာယီ branch ကို ဒီ PR မပါဘဲ ပြန်ဆောက်တယ်။ Author တွေ rebase ပြန်လုပ်၊ CI ပြန်စောင့်ရတာ မလိုတော့ဘူး။

သတိထားစရာက GitHub Actions သုံးရင် CI workflow က `merge_group` event ကို နားထောင်ဖို့ လိုတယ်။ တခြား CI provider သုံးရင် queue ရဲ့ ယာယီ branch ပေါ်မှာ run ပြီး ရလဒ် ပြန် report လုပ်အောင် သီးသန့် setup လုပ်ရတယ်။ Required check ရလဒ် မရောက်ရင် queue ဆက်မသွားဘဲ merge fail တယ်။

ဘယ်အချိန် လိုလဲဆိုတာ PR အရေအတွက်ထက် တစ်ပြိုင်နက် merge ချင်တာ ဘယ်လောက် တိုက်လဲ၊ branch update လုပ်ပြီး CI ပြန်စောင့်ရတာ ဘယ်လောက် ကုန်လဲ ပေါ်မူတည်တယ်။ PR တစ်ခု ဝင်ပြီးမှ နောက်တစ်ခုက main အသစ်ပေါ်က စနေရင် strict setting လောက်နဲ့ လုံလောက်နိုင်တယ်။ One-man team ဖြစ်ပေမဲ့ agent တွေကို parallel သုံးပြီး သူတို့ ပြောင်းတာတွေ ထပ်နေရင် အစက ဇာတ်လမ်းက ချက်ချင်း ရောက်လာနိုင်တယ်။

သတိ — GitHub ရဲ့ native merge queue ကို organization ပိုင် public repo နဲ့ Enterprise Cloud ပေါ်က organization ပိုင် private repo တွေမှာပဲ သုံးလို့ရတယ်။ Personal account repo ဆိုရင် strict setting ဖွင့်ပြီး PR တွေကို တစ်ခုပြီးမှ တစ်ခု merge လုပ်ပါ။

### 25.6 Gate ကို ကျော်ခြင်း

Gate တစ်ခုခုကို တစ်ချိန်ချိန်မှာ ကျော်ဖို့ လိုလာနိုင်တယ်။ ဥပမာ Production incident ပြင်နေတုန်း CI က မိနစ် ၄၀ ကြာနေတာမျိုး။ ဒါပေမဲ့ အရင်ဗားရှင်းကို ပြန်သုံးလို့ (rollback) ရသေးလား အရင်ကြည့်ပါ။ ကျော်ခွင့် လိုလာရင် မေးခွန်းက ဘယ်သူ၊ ဘယ်အချိန်၊ ဘယ်လို ကျော်ခွင့်ရမလဲ၊ ဘာမှတ်တမ်း ကျန်မလဲ ပါ။

| ညံ့တာ | ကောင်းတာ |
| --- | --- |
| Admin က setting ကို ခဏပိတ်၊ merge လုပ်၊ ပြန်ဖွင့် (မေ့တတ်) | Ruleset ရဲ့ bypass list မှာ ကျော်ခွင့်ရှိသူကို ကြိုသတ်မှတ် (PR ကနေပဲ ကျော်ခွင့်ပြုရင် မှတ်တမ်း ကျန်တယ်)။ Label က PR ကို မှတ်သားရုံပဲ၊ ခွင့် မပေးဘူး |
| ဘယ်သူ ကျော်လဲ မသိ | ကျော်တိုင်း alert နဲ့ incident ticket |
| ကျော်ပြီးရင် ဘာမှ မလုပ် | အဖွဲ့ သတ်မှတ်ထားတဲ့ အချိန်အတွင်း (ဥပမာ ၂၄ နာရီ) CI ပြန် run၊ review ပြန်လုပ် |
| ခဏခဏ ကျော် | ကျော်တဲ့ အကြိမ်ရေကို တိုင်း၊ များရင် gate ကို ပြင် (နှေးလား၊ flaky လား) |

ကျော်တာ ပုံမှန်ဖြစ်လာရင် gate မရှိတော့ပါဘူး (အခန်း ၄၃ normalization of deviance)။

One-man team မှာ ကျော်ခွင့် ပေးမယ့် တခြားသူ မရှိဘူး။ Admin bypass ပိတ်ထားရင် ကျော်ဖို့ rule ကို ကိုယ်တိုင် ပြင်ရမယ်၊ စိတ်လိုက်မာန်ပါ ကျော်ရတာ ခက်အောင်ထားတာ (51.3) ကိုက ရည်ရွယ်ချက်ပါ။ ကျော်ခွင့် လမ်းတစ်ခု တကယ်လိုလား၊ rollback နဲ့ လုံလောက်လား အရင်ဆုံးဖြတ်ပါ။

### 25.7 Code agent နဲ့ gate

Agent အတွက် gate က အရေးအကြီးဆုံး အလွှာတစ်ခုပါ။ Agent က instruction ကို မေ့နိုင်တယ် (အခန်း ၁၉)၊ gate က မမေ့ဘူး။

Agent token ကို admin ခွင့် မပေးပါနဲ့၊ admin bypass ပါလာမယ်။ ဖြစ်နိုင်ရင် agent ကို ကိုယ့် account token မပေးဘဲ သီးသန့် identity (bot account ဒါမှမဟုတ် GitHub App) ပေးပါ။ Write access ချည်းပဲ ပေးတာက main ကို push မရအောင် မတားဘူး။ Main မှာ "Require a pull request before merging" ဖွင့်ထားမှ PR ကနေပဲ ဝင်ရတယ်။ ပြီးရင် agent ရဲ့ identity နဲ့ main ကို push စမ်းကြည့်ပြီး တကယ် ငြင်းလား စစ်ပါ။

စစ်တာ သုံးဆင့် ခွဲမြင်ပါ။ Agent က အလုပ်လုပ်နေတုန်း `make check` ကို local မှာ run ပြီး feedback မြန်မြန်ယူတယ်။ Stop hook (အခန်း ၁၈) ထားရင် agent က "done" ပြောတဲ့အချိန် hook က check ကို ကိုယ်တိုင် run တယ်၊ agent ရဲ့ "run ပြီးပြီ" ဆိုတဲ့ စကားကို အားမကိုးဘူး။ Merge လို့ရမရကိုတော့ GitHub က required CI ရလဒ်နဲ့ ဆုံးဖြတ်တယ်။

Agent က CI config ကို ပြင်ရင် flag လုပ်ပါ။ `.github/workflows/` ကို CODEOWNERS မှာ owner သတ်မှတ်ပြီး "Require review from Code Owners" ကိုပါ ဖွင့်ပါ၊ CODEOWNERS ဖိုင်ကိုယ်တိုင်ကိုလည်း owner ထားပါ (အခန်း ၂၂)။ CODEOWNERS မှာ နာမည်ထည့်ရုံက review တောင်းတာပဲ၊ တားတာ မဟုတ်ဘူး။ နောက်တစ်ခု သတိထားပါ။ Agent က ကိုယ့် account နဲ့ PR ဖွင့်ရင် author က ကိုယ်ပဲ ဖြစ်နေတယ်။ GitHub က PR author ကို ကိုယ့် PR ကို approve ခွင့် မပေးဘူး။ Code owner က ကိုယ်တစ်ယောက်တည်းဆိုရင် PR က ပိတ်မိနေမယ်။ Agent ကို သီးသန့် bot account နဲ့ PR ဖွင့်ခိုင်းမှ ကိုယ်က reviewer ဖြစ်နိုင်တယ်။ အဲဒီလို မခွဲနိုင်ရင် ကိုယ်တိုင် diff ကို ဖတ်ပြီး merge လုပ်တာပဲ ကျန်တယ်လို့ သိထားပါ။ Agent က fail နေတဲ့ check ကို ဖြုတ်ပြီး "CI စိမ်းပြီ" လို့ ပြောတာ ဖြစ်နိုင်တယ် (reward hacking၊ အခန်း ၁၉)။ Agent တွေကို parallel သုံးလို့ ပြောင်းတာတွေ ထပ်ပြီး တစ်ပြိုင်နက် merge ချင်လာရင် merge queue ဒါမှမဟုတ် strict setting သုံးပါ (25.5)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က CI ကို စိမ်းအောင် CI config ဒါမှမဟုတ် check ကို ပြင်သွားတာ၊ ဒါမှမဟုတ် gate တစ်ခုက agent ရဲ့ အမှားကို merge မဖြစ်ခင် တားလိုက်တာ။

### 25.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Required checks | Build, test, type, lint, security, migration | Build, test, type, secret scan | Build, test, type, secret scan |
| Branch protection | Org အဆင့် ruleset၊ admin bypass ပိတ် | Approve တစ်ခု၊ stale dismiss | Admin bypass ပိတ်၊ PR မဖြစ်မနေ |
| Merge queue | Branch အလုပ်များရင် သုံး | Merge တွေ တိုက်လာမှ | Agent ပြောင်းတာ ထပ်ရင် (personal repo မှာ strict + တစ်ခုချင်း merge) |
| Break-glass | Bypass list၊ audit၊ postmortem | Bypass ခွင့်ရှိသူ အနည်းငယ်၊ label နဲ့ Slack alert | ပုံမှန် ကျော်ခွင့် မထား၊ rule ပြင်ရရင် ဘာကြောင့်လဲ note ရေး |
| Agent | Bot account၊ write only | Bot account | သီးသန့် bot account၊ main မှာ PR မဖြစ်မနေ |

## မှတ်ထားရန်

- Gate က control (တား)၊ warning က သတိပေးရုံပဲ။ ပင်ပန်းချိန်မှာလည်း gate က သတ်မှတ်ထားတဲ့ စစ်ချက်ကို တားပေးတယ်၊ စစ်ချက်ထဲ မပါတာကိုတော့ မတားဘူး။
- Not Rocket Science Rule အရ merge ပြီးတဲ့ ရလဒ်ကို စက်က စစ်ပြီးမှ merge လုပ်ပါ။
- Gate ကောင်းက မြန်တယ်၊ deterministic ဖြစ်တယ်၊ ရှင်းတယ်၊ ဖြစ်နိုင်ရင် local မှာလည်း run လို့ရတယ်။
- Branch protection မှာ admin bypass, strict, stale approval တွေကို စစ်ပြီး တကယ် စမ်းကြည့်ပါ။
- PR ဒါမှမဟုတ် agent များပြီး တစ်ပြိုင်နက် merge လုပ်ရင် merge queue သုံးပါ။
- Gate ကျော်ရင် break-glass လမ်းနဲ့ မှတ်တမ်းထားပြီး ကျော်တဲ့ အကြိမ်ရေကို တိုင်းပါ။
- Agent ကို admin ခွင့် မပေးပါနဲ့။ CI config ပြောင်းလဲမှုကို ကိုယ်တိုင် review လုပ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo ရဲ့ branch protection ဒါမှမဟုတ် ruleset ကို ဖွင့်ကြည့်ပါ။ 25.4 က အပေါက်ငါးခုထဲက ဘယ်ဟာတွေ ရှိလဲ။
2. Protection ချထားတဲ့ branch ကို target လုပ်တဲ့ PR မှာ required check ကို တမင် fail ခိုင်းပါ။ Admin အနေနဲ့ merge လို့ရလား။ အဲဒီ branch ကို တိုက်ရိုက် push ရော ရလား။
3. CI ရဲ့ အချိန်ကို တိုင်းပါ (ပုံမှန်အကြိမ်နဲ့ အနှေးဆုံးအကြိမ်)။ ကိုယ်စောင့်နိုင်တဲ့ အချိန်ထက် ကြာရင် ဘယ်အဆင့်က အကြာဆုံးလဲ။
## Sources

- Minsky, Y. (2014). [Making "never break the build" scale](https://blog.janestreet.com/making-never-break-the-build-scale/). Jane Street Tech Blog (Graydon Hoare ရဲ့ "Not Rocket Science Rule" ကို ကိုးကား)။
- GitHub Docs. [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
- GitHub Docs. [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue).
- GitHub Docs. [About continuous integration](https://docs.github.com/en/actions/get-started/continuous-integration).
- GitHub Docs. [About rulesets](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-rulesets/about-rulesets).
- GitHub Docs. [About code owners](https://docs.github.com/en/repositories/managing-your-repositorys-settings-and-features/customizing-your-repository/about-code-owners).
- GitHub Docs. [Approving a pull request with required reviews](https://docs.github.com/en/pull-requests/how-tos/review-pull-requests/approving-a-pull-request-with-required-reviews).
- Rust Project. [Graydon Hoare](https://rust-lang.org/governance/people/graydon/).
- bors-ng. [bors](https://bors.tech/).
