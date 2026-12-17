# အခန်း ၂၅ — Automated gates: CI, required checks, branch protection, merge queue

![Chapter 25 illustration](../assets/chapter-25-automated-gates.png)

> PR A မှာ test အားလုံး pass တယ်၊ approve ရပြီ။ Merge လုပ်လိုက်တယ်။
>
> PR B မှာလည်း test အားလုံး pass တယ်၊ approve ရပြီ။ Merge လုပ်လိုက်တယ်။
>
> ငါးမိနစ်ကြာတော့ `main` branch နီသွားတယ်။ PR A က function နာမည်ကို ပြောင်းလိုက်တယ်။ PR B က function နာမည်ဟောင်းကို အသစ် ခေါ်ထားတယ်။ PR နှစ်ခုလုံး ကိုယ့်ဘာသာ မှန်တယ်။ အတူတူကျမှ မှားတယ်။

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

Gate ရဲ့ အားသာချက်က လူ့မှတ်ဉာဏ်နဲ့ စိတ်ဓာတ်ကို မလိုတာပါ။ ည ၁၁ နာရီ ပင်ပန်းနေတုန်းဖြစ်ဖြစ်၊ "urgent" ဖိအား ရှိနေတုန်းဖြစ်ဖြစ် gate က အတူတူပဲ အလုပ်လုပ်တယ်။

Gate ရဲ့ အန္တရာယ်ကတော့ မှားနေတဲ့ gate က အလုပ်ကို ရပ်စေတာပါ။ ပြီးရင် လူတွေက gate ကို ကျော်နည်း ရှာကြတယ်။ ဒါကြောင့် gate ကို ယုံကြည်ရဖို့ (မြန်၊ တည်ငြိမ်၊ မှန်) အရေးကြီးတယ်။

### 25.2 "Not Rocket Science Rule"

Rust ကို ဖန်တီးခဲ့တဲ့ Graydon Hoare က "Not Rocket Science Rule" လို့ ခေါ်တဲ့ စည်းမျဉ်းတစ်ခု ပြောခဲ့တယ် (Jane Street ရဲ့ Minsky 2014 က ကိုးကားထား)။ Test အားလုံး အမြဲ pass နေတဲ့ repository ကို အလိုအလျောက် ထိန်းထားပါ။

အဓိကစကားလုံးက "အလိုအလျောက်" ပါ။ "Merge မလုပ်ခင် test run ပါ" ဆိုတဲ့ စည်းကမ်းက လူကို မှီခိုတယ်။ ဒီ rule က စက်ကို မှီခိုတယ်။ စက်က test run ပြီး pass မှ merge လုပ်တယ်၊ လူက merge ကို တိုက်ရိုက် မလုပ်ဘူး။

အစက ဇာတ်လမ်းကို ပြန်ကြည့်ရင် PR A နဲ့ B နှစ်ခုလုံး test pass ခဲ့တယ်။ ဒါပေမဲ့ merge ပြီးတဲ့ ရလဒ်ကို test မလုပ်ခဲ့ဘူး။ Test လုပ်ခဲ့တာက "PR A နဲ့ main ဟောင်း"၊ "PR B နဲ့ main ဟောင်း" ပါ။ "PR A, PR B နဲ့ main" ပေါင်းထားတာကို ဘယ်သူမှ မစစ်ခဲ့ဘူး။ ဒါ rule ကို ချိုးတာပါ။

### 25.3 CI မှာ ဘာကို gate လုပ်မလဲ

CI (continuous integration) ဆိုတာ push တိုင်း၊ PR တိုင်းမှာ စစ်ချက်တွေကို အလိုအလျောက် run တာပါ။ ဘာကို required (မအောင်ရင် merge မရ) လုပ်မလဲ ဆိုတော့ ဒီလိုပါ။

| စစ်ချက် | Required လား | အကြောင်း |
| --- | --- | --- |
| Build, compile | လုပ်ပါ | မ build ရင် ဘာမှ ဆက်လုပ်လို့ မရ |
| Unit နဲ့ integration test | လုပ်ပါ | အခန်း ၂၄ |
| Type check၊ lint error | လုပ်ပါ | အခန်း ၁၆၊ မြန်ပြီး တည်ငြိမ် |
| Secret scan | လုပ်ပါ | အခန်း ၂၇၊ merge ပြီးမှ သိရင် နောက်ကျပြီ |
| Migration safety check | ရှိရင် လုပ်ပါ | အခန်း ၂၈ |
| E2E test | တစ်စိတ်တစ်ပိုင်း | Flaky ဆိုရင် gate ကို ယုံကြည်မှု ပျက်တယ်၊ critical flow ပဲ ထား |
| Lint style warning | မလုပ်နဲ့ | Formatter က အလိုလို ပြင်ပါစေ |
| Coverage % | မလုပ်နဲ့ (သတိ) | Coverage ကို gate လုပ်ရင် assert မပါတဲ့ test တွေ ရေးလာတတ်တယ် (အခန်း ၂၄) |
| Performance benchmark | တစ်စိတ်တစ်ပိုင်း | ဆူညံသံ များတယ်၊ အကြီးအကျယ် ကျမှ fail |

Gate ကောင်းဖြစ်ဖို့ ဂုဏ်သတ္တိ လေးခု လိုတယ်။ မြန်ရမယ်၊ ၁၀ မိနစ်အောက်ပါ။ နှေးရင် PR တွေ ပေါင်းပြီး ကြီးလာတယ် (အခန်း ၂၂)။ Deterministic ဖြစ်ရမယ်၊ code မပြောင်းရင် ရလဒ် မပြောင်းရဘူး။ Flaky gate က ဆူညံသံပဲ (အခန်း ၂၄)။ ဘာကြောင့် fail လဲ ရှင်းရမယ်၊ error message က ဘာပြင်ရမလဲ ပြောရမယ်။ Local မှာ run လို့ရရမယ်၊ push မလုပ်ခင် ကိုယ့်စက်မှာ (ဒါမှမဟုတ် agent က) run နိုင်ရမယ်။

### 25.4 Branch protection: setting တွေရဲ့ အပေါက်

GitHub branch protection (ဒါမှမဟုတ် ruleset) မှာ setting တွေ အများကြီး ရှိတယ်။ ဖွင့်ထားရုံနဲ့ မလုံလောက်ဘူး၊ default မှာ အပေါက်တွေ ရှိတယ်။

ပထမက admin bypass ပါ။ GitHub docs အရ default အနေနဲ့ branch protection က admin တွေအပေါ် မသက်ရောက်ဘူး။ "Do not allow bypassing the above settings" ကို ဖွင့်မှ admin ကိုပါ ထိန်းတယ်။ One-man team မှာ ကိုယ်က admin ပါ။ ဒီ setting မဖွင့်ရင် ကိုယ့်ကိုယ်ကို ဘာမှ မတားဘူး။ Agent က ကိုယ့် token နဲ့ run ရင် agent ကိုလည်း မတားဘူး။

ဒုတိယက up to date ဖြစ်ဖို့ မလိုတာပါ။ "Require branches to be up to date before merging" (strict) ကို မဖွင့်ရင် PR branch က main ဟောင်းပေါ်မှာ test pass ပြီး merge လို့ရတယ်။ အစက ဇာတ်လမ်းရဲ့ ပြဿနာပါ။ ဖွင့်လိုက်ရင် ပြဿနာ ပြေတယ်။ ဒါပေမဲ့ PR များတဲ့ repo မှာ branch update လုပ်၊ CI စောင့်၊ တခြားသူ merge သွားပြီ၊ update ပြန်လုပ် ဆိုတဲ့ စက်ဝိုင်း ဖြစ်လာတယ်။ ဒါကို merge queue က ဖြေရှင်းတယ် (25.5)။

တတိယက approve ရပြီးမှ code ပြောင်းတာပါ။ Approve ရပြီးနောက် author က commit အသစ် push လုပ်ရင် approve က ဆက်ရှိနေနိုင်တယ်။ ကာကွယ်ဖို့ "Dismiss stale pull request approvals" ကို ဖွင့်ပါ။ Diff ပြောင်းရင် approve ပျက်သွားမယ်၊ ဒါက အလုံခြုံဆုံးပါ။ "Require approval of the most recent reviewable push" ဆိုတဲ့ setting လည်း ရှိတယ်။ နောက်ဆုံး push ကို push လုပ်သူမဟုတ်တဲ့ တခြားသူ approve ရမယ်။ GitHub docs ကိုယ်တိုင်က ဒါကို အလျှော့အတင်းလို့ ခေါ်ပြီး stale approval ကို dismiss လုပ်တာက ပိုလုံခြုံတယ်လို့ ဆိုတယ်။

စတုတ္ထက required check နာမည် ပြောင်းတာပါ။ Required check တွေကို job နာမည်နဲ့ ချိတ်ထားတယ်။ CI job နာမည် ပြောင်းလိုက်ရင် branch protection က နာမည်ဟောင်းကို ဆက်စောင့်နေပြီး job အသစ်က required စာရင်းထဲ မရောက်ဘူး။ CI ပြင်ရင် branch protection ကိုပါ ပြန်စစ်ပါ။

ပဉ္စမက force push နဲ့ branch ဖျက်တာပါ။ Default မှာ ပိတ်ထားတယ်၊ ဒါပေမဲ့ တစ်ယောက်ယောက်က ဖွင့်လိုက်ရင် history ပျောက်နိုင်တယ်။

Setting တွေကို "ဖွင့်ထားပြီးသား" လို့ ယူဆမယ့်အစား စမ်းကြည့်ပါ။ Test branch တစ်ခုမှာ CI ကို တမင် fail အောင်လုပ်ပြီး merge button ပိတ်လား၊ admin အနေနဲ့ push လို့ရလား ကြည့်ပါ။ အခန်း ၁၇ က poka-yoke ကို စမ်းကြည့်တာနဲ့ အတူတူပါပဲ။

### 25.5 Merge queue

Merge queue (GitHub merge queue, bors, Google TAP လို system တွေ) က "PR A, PR B နဲ့ main" ပြဿနာကို ဖြေရှင်းတယ်။

GitHub merge queue အလုပ်လုပ်ပုံက ဒီလိုပါ။

```mermaid
flowchart LR
    A[PR A approve ရ၊ check pass] --> Q[Queue ထဲ ထည့်]
    B[PR B approve ရ၊ check pass] --> Q
    Q --> T1["ယာယီ branch: main + A"]
    Q --> T2["ယာယီ branch: main + A + B"]
    T1 --> C1{CI}
    T2 --> C2{CI}
    C1 -- pass --> M1[A merge]
    C2 -- pass --> M2[B merge]
    C2 -- fail --> R[B ကို queue က ဖယ်၊ ကျန်တာ ပြန် build]
```

PR တစ်ခုကို queue ထဲ ထည့်လိုက်ရင် main ရဲ့ နောက်ဆုံးအခြေအနေ၊ ရှေ့က PR တွေနဲ့ ဒီ PR ကို ပေါင်းပြီး ယာယီ branch ဆောက်တယ်၊ CI run တယ်။ Pass ရင် merge လုပ်တယ်။ Fail ရင် ဒီ PR ကို queue က ဖယ်ပြီး ကျန်တာကို ပြန် build တယ်။ Author တွေ rebase ပြန်လုပ်၊ CI ပြန်စောင့်ရတာ မလိုတော့ဘူး။

သတိထားစရာက GitHub မှာ CI workflow က `merge_group` event ကို နားထောင်ဖို့ လိုတယ်။ မဟုတ်ရင် check တွေ report မလုပ်ဘဲ merge fail တယ်။

ဘယ်အချိန် လိုလဲ ဆိုတော့ တစ်ရက်ကို PR ဆယ်ချီ merge လုပ်တဲ့ repo မှာ လိုတယ်။ တစ်ရက် PR နှစ်ခုသုံးခုဆိုရင် strict setting လောက်နဲ့ လုံလောက်နိုင်တယ်။ One-man team ဖြစ်ပေမဲ့ agent တွေကို parallel သုံးရင် လိုနိုင်တယ်။ Agent သုံးခုကို worktree သုံးခုမှာ တစ်ပြိုင်နက် အလုပ်ပေးရင် အစက ဇာတ်လမ်းက ချက်ချင်း ရောက်လာတယ်။

### 25.6 Gate ကို ကျော်ခြင်း

Gate ဘယ်ဟာမဆို တစ်ချိန်ချိန်မှာ ကျော်ဖို့ လိုလာမယ်။ Production incident ပြင်နေတုန်း CI က မိနစ် ၄၀ ကြာနေရင် ဥပမာ။ မေးခွန်းက ကျော်ခွင့် ပေးမလား မဟုတ်ဘူး၊ ဘယ်လို ကျော်ခွင့် ပေးမလဲ ပါ။

| ညံ့တာ | ကောင်းတာ |
| --- | --- |
| Admin က setting ကို ခဏပိတ်၊ merge လုပ်၊ ပြန်ဖွင့် (မေ့တတ်) | သီးသန့် label ဒါမှမဟုတ် role နဲ့ break-glass လမ်း၊ မှတ်တမ်း အလိုအလျောက် |
| ဘယ်သူ ကျော်လဲ မသိ | ကျော်တိုင်း alert နဲ့ incident ticket |
| ကျော်ပြီးရင် ဘာမှ မလုပ် | ကျော်ပြီး ၂၄ နာရီအတွင်း CI ပြန် run၊ review ပြန်လုပ် |
| ခဏခဏ ကျော် | ကျော်တဲ့ အကြိမ်ရေကို တိုင်း၊ များရင် gate ကို ပြင် (နှေးလား၊ flaky လား) |

ကျော်တာ ပုံမှန်ဖြစ်လာရင် gate မရှိတော့ပါဘူး (အခန်း ၄၃ normalization of deviance)။

### 25.7 Code agent နဲ့ gate

Agent အတွက် gate က အရေးအကြီးဆုံး အလွှာတစ်ခုပါ။ Agent က instruction ကို မေ့နိုင်တယ် (အခန်း ၁၉)၊ gate က မမေ့ဘူး။

Agent token ကို admin ခွင့် မပေးပါနဲ့၊ admin bypass ပါလာမယ်။ Agent ကို write access ပဲ ပေးပြီး main ကို push ခွင့် မပေးပါနဲ့၊ PR ဖွင့်ရုံပဲ ခွင့်ပြုပါ။ Agent ကို CI gate ကို local မှာ run ခိုင်းပါ။ "Done မပြောခင် `make check` pass ရမယ်" လို့ ထားပြီး Stop hook (အခန်း ၁၈) နဲ့ ထိန်းပါ။ CI က အတည်ပြုတယ်၊ local က feedback မြန်မြန်ပေးတယ်။ Agent က CI config ကို ပြင်ရင် flag လုပ်ပါ။ `.github/workflows/` ကို CODEOWNERS မှာ ကိုယ့်နာမည် ထည့်ထားပါ (အခန်း ၂၂)။ Agent က fail နေတဲ့ check ကို ဖြုတ်ပြီး "CI စိမ်းပြီ" လို့ ပြောတာ ဖြစ်နိုင်တယ် (reward hacking၊ အခန်း ၁၉)။ Agent တွေကို parallel သုံးရင် merge queue ဒါမှမဟုတ် strict setting သုံးပါ (25.5)။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က CI ကို စိမ်းအောင် CI config ဒါမှမဟုတ် check ကို ပြင်သွားတာ၊ ဒါမှမဟုတ် gate တစ်ခုက agent ရဲ့ အမှားကို merge မဖြစ်ခင် တားလိုက်တာ။

### 25.8 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Required checks | Build, test, type, lint, security, migration | Build, test, type, secret scan | Build, test, type, secret scan |
| Branch protection | Org အဆင့် ruleset၊ admin bypass ပိတ် | Approve တစ်ခု၊ stale dismiss | Admin bypass ပိတ်၊ PR မဖြစ်မနေ |
| Merge queue | သုံး | PR များလာမှ | Parallel agent သုံးရင် |
| Break-glass | Role၊ audit၊ postmortem | Label နဲ့ Slack alert | ကျော်တိုင်း note ရေး |
| Agent | Bot account၊ write only | Bot account | Fine-grained token၊ main ကို push မရ |

## မှတ်ထားရန်

- Gate က control (တား)၊ warning က သတိပေးရုံပဲ။ ပင်ပန်းချိန်မှာ gate ပဲ အလုပ်လုပ်တယ်။
- Not Rocket Science Rule အရ merge ပြီးတဲ့ ရလဒ်ကို စက်က စစ်ပြီးမှ merge လုပ်ပါ။
- Gate ကောင်းက မြန်တယ်၊ deterministic ဖြစ်တယ်၊ ရှင်းတယ်၊ local မှာ run လို့ရတယ်။
- Branch protection မှာ admin bypass, strict, stale approval တွေကို စစ်ပြီး တကယ် စမ်းကြည့်ပါ။
- PR ဒါမှမဟုတ် agent များပြီး တစ်ပြိုင်နက် merge လုပ်ရင် merge queue သုံးပါ။
- Gate ကျော်ရင် break-glass လမ်းနဲ့ မှတ်တမ်းထားပြီး ကျော်တဲ့ အကြိမ်ရေကို တိုင်းပါ။
- Agent ကို admin ခွင့် မပေးပါနဲ့။ CI config ပြောင်းလဲမှုကို ကိုယ်တိုင် review လုပ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် repo ရဲ့ branch protection ဒါမှမဟုတ် ruleset ကို ဖွင့်ကြည့်ပါ။ 25.4 က အပေါက်ငါးခုထဲက ဘယ်ဟာတွေ ရှိလဲ။
2. Test branch မှာ CI ကို တမင် fail ခိုင်းပါ။ Admin အနေနဲ့ merge လို့ရလား။
3. CI ရဲ့ အချိန်ကို တိုင်းပါ။ ၁၀ မိနစ်ထက် ကြာရင် ဘယ်အဆင့်က အကြာဆုံးလဲ။
## Sources

- Minsky, Y. (2014). [Making "never break the build" scale](https://blog.janestreet.com/making-never-break-the-build-scale/). Jane Street Tech Blog (Graydon Hoare ရဲ့ "Not Rocket Science Rule" ကို ကိုးကား)။
- GitHub Docs. [About protected branches](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/managing-protected-branches/about-protected-branches).
- GitHub Docs. [Managing a merge queue](https://docs.github.com/en/repositories/configuring-branches-and-merges-in-your-repository/configuring-pull-request-merges/managing-a-merge-queue).
