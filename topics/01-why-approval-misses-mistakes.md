# 01. လူက approve လုပ်ပေမဲ့ ဘာလို့ မှားတာ လွတ်သွားလဲ

## အဓိက အချက်
**"လူက OK လို့ ပြောတာ" နဲ့ "လူက တကယ် စစ်လိုက်တာ" က မတူဘူး။**

## အကြောင်းရင်း ၄ ခု

### ၁။ ကြည့်ကောင်းရင် ယုံသွားတယ် (automation bias)
- ဥပမာ: logo ပါ၊ ပုံစံမှန်တဲ့ ငွေလွှဲ slip ကို ငွေပမာဏ မစစ်ဘဲ လက်ခံမိတယ်။
- Code agent: နာမည်ကောင်း၊ comment ပါ၊ "Done, all tests pass" လို့ ယုံကြည်မှုရှိရှိ ပြောတော့ logic အမှားကို မမြင်ဘူး။

### ၂။ ခဏခဏ approve လုပ်ရရင် ဘာမှ မကြည့်တော့ဘူး (rubber-stamp / approval fatigue)
- ဥပမာ: ဖုန်းမှာ "Allow?" popup ခဏခဏ တက်ရင် မဖတ်ဘဲ နှိပ်တယ်။
- Agent က တစ်နေ့ ၃၀ ခါ မေးရင် အန္တရာယ်ရှိတဲ့ တစ်ခုက "ok" တွေကြား ညပ်ပါသွားတယ်။
- Diff ကြီးလေ review ညံ့လေ ("10 lines = 10 issues, 500 lines = looks good")။

### ၃။ ပြထားတာကိုပဲ မြင်တယ် (absence error)
- ဥပမာ: ဆရာက ရေးထားတဲ့ အဖြေကိုပဲ စစ်လို့ မဖြေထားတဲ့ မေးခွန်းကို မသိဘူး။
- Code: ဖိုင် ၃ ခု မှန်တယ်၊ ပြင်ရမယ့် ၄ ခုမြောက် ကို မေ့သွားတယ်။ config, database data, ခေါ်နေတဲ့ တခြား code တွေ diff ထဲ မပါဘူး။
- **အန္တရာယ် အများဆုံး**: မရှိတာကို လူ့မျက်စိက မရှာတတ်ဘူး။

### ၄။ "တခြားသူ စစ်မှာပဲ" (diffusion of responsibility)
- ဥပမာ: လမ်းမှာ လူလဲနေတာ လူ ၂၀ မြင်ပေမဲ့ ဘယ်သူမှ ဖုန်းမဆက်ဘူး။
- Agent က "လူ စစ်မှာပဲ"၊ လူက "agent test run ပြီးပြီ"။ စစ်တဲ့သူ ၂ ယောက်၊ တကယ်စစ်တာ သုည။

## ကုမ္ပဏီကြီးတွေရဲ့ အဖြေ: Swiss Cheese Model
အလွှာတိုင်းမှာ အပေါက်ရှိတယ်။ အလွှာ တစ်ခုကို ပြီးပြည့်စုံအောင် လုပ်မယ့်အစား အပေါက်နေရာ မတူတဲ့ အလွှာ အများကြီး ထပ်တယ်။

| ချပ် | ကာကွယ်မှု |
|---|---|
| 1 | ရေးသူ / agent ကိုယ်တိုင် စစ်ခြင်း |
| 2 | စက် စစ်ခြင်း (test, type check, lint) |
| 3 | လူ review |
| 4 | တဖြည်းဖြည်း ထုတ်ခြင်း (canary) |
| 5 | Production စောင့်ကြည့်ပြီး ချက်ချင်း rollback |

လူ review (ချပ် 3) ကို ပြီးပြည့်စုံအောင် ကြိုးစားတာ မဟုတ်ဘူး။ မဖြစ်နိုင်ဘူးလို့ လက်ခံပြီး ချပ်တွေ ထပ်တာ။

## လက်တွေ့ စည်းမျဉ်း ၃ ခု
- **က။ စက်စစ်လို့ရတာကို လူ မစစ်ခိုင်းနဲ့။** လူကို စက် မဆုံးဖြတ်နိုင်တဲ့ judgment အတွက်ပဲ သုံး။
- **ခ။ Approval သေးပြီး ရှင်းရမယ်။** "ဒါ approve မလား" ထက် "record ၁၂ ခု ဖျက်မယ်၊ ပြန်မရဘူး၊ approve မလား"။
- **ဂ။ မှားမှာပဲလို့ ယူဆ၊ ပြန်ပြင်လွယ်အောင် လုပ်။** "၅ မိနစ်နဲ့ ပြန်ရုတ်လို့ရလား" ကလည်း ကာကွယ်မှု။

## One-man team
ကိုယ့်စာကိုယ် proofread လုပ်ရင် စာလုံးပေါင်းအမှား မမြင်သလို ကိုယ့် code ကိုယ်စစ်ရင် ရေးချင်ခဲ့တာကို ဖတ်မိတယ်။
"ဒုတိယလူ" ကို တခြားနည်းနဲ့ ဖန်တီး: **အချိန်** (နောက်နေ့မှ ကြည့်), **စက်** (test, AI reviewer), **checklist** (မှတ်ဉာဏ်ကို မယုံ)။

## Sources
- [Addy Osmani, Automation Bias](https://addyosmani.com/agentic-engineering/automation-bias/)
- [Codacy, Automation bias in AI code review](https://blog.codacy.com/automation-bias-in-ai-generated-code-review-why-clean-code-still-ships-broken)
- [When every PR is a rubber stamp](https://dev.to/toniantunovic/when-every-pr-is-a-rubber-stamp-what-automated-gates-catch-that-exhausted-reviewers-miss-3cgl)
- [Who pays the review cost? (arXiv)](https://arxiv.org/pdf/2610.11179)
