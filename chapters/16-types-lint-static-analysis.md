# အခန်း ၁၆ — Type system, lint, static analysis: "make illegal states unrepresentable"

![Chapter 16 illustration](../assets/chapter-16-static-analysis.png)

> Order တစ်ခုမှာ `status` ဆိုတဲ့ string field ရှိတယ်။ ဖြစ်နိုင်တဲ့ တန်ဖိုးတွေက `"pending"`, `"paid"`, `"shipped"`, `"cancelled"`။
>
> တစ်နေ့ developer တစ်ယောက်က `"canceled"` လို့ l တစ်လုံးတည်းနဲ့ ရေးလိုက်တယ်။ American spelling ပေါ့။ Code run တယ်၊ error မတက်ဘူး။ ဒါပေမဲ့ cancel လုပ်ထားတဲ့ order တွေ refund report ထဲ မပါတော့ဘူး။ Report က `"cancelled"` ကို ရှာနေလို့ပါ။ သုံးလကြာမှ accountant က ငွေမကိုက်မှန်း သိတယ်။
>
> Code review လည်း မမြင်ခဲ့ဘူး။ Test လည်း မဖမ်းခဲ့ဘူး။ Test ရေးတဲ့သူကလည်း `"canceled"` လို့ပဲ ရေးခဲ့လို့ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Typo လေးတစ်ခု၊ ဒါမှမဟုတ် null ဖြစ်နိုင်တာကို မစစ်မိတာလေးကြောင့် production မှာ ပြဿနာ ဖြစ်ခဲ့တာ။ Type checker ဒါမှမဟုတ် linter ရှိခဲ့ရင် ဖမ်းနိုင်မှာလား။

## ဒီအခန်းပြီးရင်

- Code မ run ခင် စက်က စစ်ပေးနိုင်တဲ့ အလွှာတွေ (type system, linter, static analysis) ကို နားလည်မယ်။
- "Make illegal states unrepresentable" (မဖြစ်သင့်တဲ့ အခြေအနေကို ရေးလို့ကို မရအောင် လုပ်) ဆိုတဲ့ design အတွေးကို သိမယ်။
- ဒီအလွှာတွေက code agent ကို ဘာလို့ အထူးကူညီလဲ မြင်မယ်။

### 16.1 စက်က အမြဲစစ်ပေးတဲ့ အလွှာ

အခန်း ၁ က စည်းမျဉ်း က ကို ပြန်သတိရပါ။ စက်စစ်လို့ရတာကို လူကို မစစ်ခိုင်းနဲ့။ ဒီအခန်းက အဲဒီ "စက်" ရဲ့ ပထမအလွှာပါ။

| ကိရိယာ | ဘာစစ်လဲ | ဥပမာ |
| --- | --- | --- |
| Type checker | Data ပုံစံ ကိုက်လား | String နေရာမှာ number ထည့်တာ၊ မရှိတဲ့ field ခေါ်တာ၊ null ဖြစ်နိုင်တာကို မစစ်တာ |
| Linter | အမှားဖြစ်လေ့ရှိတဲ့ pattern နဲ့ style | မသုံးတဲ့ variable၊ `==` နဲ့ `===`၊ async ကို await မလုပ်တာ |
| Static analysis | ပိုနက်တဲ့ logic နဲ့ security | SQL injection ဖြစ်နိုင်တဲ့နေရာ၊ resource leak၊ ဘယ်တော့မှ မရောက်တဲ့ code |
| Formatter | ပုံစံ တူအောင် | Indent၊ quote။ Review မှာ ငြင်းစရာ မလိုတော့ဘူး |

ဒီအလွှာမှာ ထူးခြားတာတွေ ရှိတယ်။ မပင်ပန်းဘူး (အခန်း ၃)၊ ည ၁ နာရီမှာလည်း အတူတူပဲ စစ်တယ်။ CI ထဲ ထည့်ထားရင် ကျော်ဖို့ ခက်တယ်၊ violation (အခန်း ၄) ကို စက်နဲ့ တားလို့ရတယ်။ Feedback မြန်တယ်၊ editor ထဲမှာ ရေးနေတုန်း မျဉ်းနီပေါ်လာတယ်၊ test run စရာ မလို၊ deploy စရာ မလိုဘူး။ Slip (အခန်း ၄) ကို ဖမ်းတယ်။ အစက spelling အမှားဟာ slip ပါ။ Training က မကူညီနိုင်ဘူး၊ စက်ကတော့ ကူညီနိုင်တယ်။

### 16.2 Type system ဘယ်လောက် ဖမ်းလဲ

2017 မှာ Zheng Gao, Christian Bird နဲ့ Earl Barr တို့ လေ့လာမှုတစ်ခု လုပ်တယ်။ GitHub ပေါ်က JavaScript project ၃၉၈ ခုကနေ ပြင်ပြီးသား bug ၄၀၀ ကို ယူပြီး bug ရှိတဲ့ code မှာ TypeScript ဒါမှမဟုတ် Flow type annotation ထည့်ကြည့်တယ်။ Type checker က bug ၁၅% လောက်ကို ဖမ်းနိုင်မယ်လို့ တွေ့တယ်။

၁၅% က နည်းသလားလို့ မေးစရာရှိတယ်။ ဒီ bug တွေက public repository မှာ commit လုပ်ပြီး၊ issue ဖွင့်ပြီး၊ ပြင်ခဲ့ရတဲ့ bug တွေပါ။ Review နဲ့ test ကို ဖြတ်ပြီးသားတွေ။ ဒီ ၁၅% ကို ရေးနေတုန်းမှာပဲ အခမဲ့နီးပါး ဖမ်းနိုင်တာပါ။ ကျန်တဲ့ ၈၅% က logic နဲ့ requirement အမှားတွေမို့ တခြားအလွှာ (test, review, အခန်း ၁၃ က ဥပမာတွေ) က ဖမ်းရမယ်။

ဒါ Swiss cheese ရဲ့ သဘောပါပဲ။ Type checker က အမှားအားလုံးကို မဖမ်းဘူး။ ဒါပေမဲ့ တခြားအလွှာတွေနဲ့ အပေါက်မတူတဲ့ အမှားတွေကို စျေးပေါပေါနဲ့ ဖမ်းတယ်။

### 16.3 Make illegal states unrepresentable

Jane Street က Yaron Minsky က OCaml programming အကြောင်း ပြောရင်း နာမည်ကြီးလာတဲ့ စကားတစ်ခု ရှိတယ်။ "Make illegal states unrepresentable"။ မဖြစ်သင့်တဲ့ အခြေအနေကို code မှာ ရေးလို့ကို မရအောင် data ပုံစံကို ဒီဇိုင်းဆွဲပါ။

အစက ဇာတ်လမ်းကို ပြန်ကြည့်ရအောင်။

```typescript
// မကောင်းဘူး: string ဘာမဆို ထည့်လို့ရတယ်၊ "canceled" လည်း ရေးလို့ရတယ်
type Order = { status: string }

// ကောင်းတယ်: တန်ဖိုး လေးခုပဲ ရတယ်၊ "canceled" ရေးရင် compile မရဘူး
type Order = { status: "pending" | "paid" | "shipped" | "cancelled" }
```

နောက်ဥပမာတစ်ခု။ Order ပို့ပြီးရင် tracking number ရှိရမယ်။ Cancel လုပ်ရင် အကြောင်းရင်း ရှိရမယ်။

```typescript
// မကောင်းဘူး: tracking number မပါတဲ့ shipped order၊ အကြောင်းရင်းမပါတဲ့
// cancelled order ကို ရေးလို့ရတယ်။ shipped order မှာ cancelReason ပါနေတာလည်း ရေးလို့ရတယ်။
type Order = {
  status: "pending" | "paid" | "shipped" | "cancelled"
  trackingNumber?: string
  cancelReason?: string
}

// ကောင်းတယ်: အခြေအနေ တစ်ခုချင်းမှာ လိုတာပဲ ပါတယ်၊ မဖြစ်သင့်တာကို ရေးလို့မရဘူး
type Order =
  | { status: "pending" }
  | { status: "paid"; paidAt: Date }
  | { status: "shipped"; paidAt: Date; trackingNumber: string }
  | { status: "cancelled"; cancelReason: string }
```

ဒုတိယပုံစံမှာ `status: "shipped"` ဖြစ်ပြီး `trackingNumber` မပါရင် compile မရဘူး။ Tracking number ကို သုံးချင်ရင် shipped ဖြစ်ကြောင်း အရင်စစ်မှ ရတယ်၊ type checker က အတင်းစစ်ခိုင်းတယ်။ Status အသစ် (`"refunded"`) ထည့်လိုက်ရင် status ကို စစ်တဲ့နေရာတိုင်းမှာ "ဒါကို handle မလုပ်ရသေးဘူး" လို့ compiler က ပြောတယ် (exhaustiveness check)။ အခန်း ၁ က absence error၊ "ပြင်ရမယ့် လေးခုမြောက်ဖိုင်" ကို စက်က ရှာပေးတာပါ။

ဒါက poka-yoke (အခန်း ၁၇) ရဲ့ code ဗားရှင်းပါ။ အမှားကို ဖမ်းတာထက် အမှား လုပ်လို့မရအောင် လုပ်တာ။

### 16.4 Null: ဒေါ်လာ ဘီလီယံတန် အမှား

Computer scientist Tony Hoare က 1965 မှာ ALGOL W language ထဲကို null reference ထည့်ခဲ့တယ်။ 2009 QCon conference မှာ သူကိုယ်တိုင် ဒါကို "my billion-dollar mistake" လို့ ခေါ်ခဲ့တယ်။ လုပ်ရလွယ်လို့ ထည့်ခဲ့ပေမဲ့ နောက်ဆယ်စုနှစ်တွေမှာ error, crash, security hole တွေ မရေမတွက်နိုင်အောင် ဖြစ်စေခဲ့လို့ပါ။

Null က illegal state ရဲ့ အဖြစ်အများဆုံး ပုံစံပါ။ "ဒီ variable ထဲမှာ user ရှိတယ်" လို့ type က ပြောပေမဲ့ တကယ်တော့ ဘာမှ မရှိနိုင်ဘူး။ ခေတ်သစ် language တွေ (Rust, Kotlin, Swift, TypeScript strict mode) က null ဖြစ်နိုင်တာကို type ထဲမှာ ပြပြီး မစစ်ဘဲ သုံးရင် compile မရအောင် လုပ်ထားတယ်။

လက်တွေ့မှာ TypeScript ဆိုရင် `strict: true`၊ Python ဆိုရင် `mypy --strict`၊ Kotlin နဲ့ Swift ဆိုရင် optional ကို သေချာသုံးပါ။

### 16.5 Code agent နဲ့ type, lint

Code agent တွေအတွက် ဒီအလွှာက အထူး အရေးကြီးတယ်။ Agent ရဲ့ hallucination (အခန်း ၄ က mistake) ကို ဖမ်းတယ်။ မရှိတဲ့ function၊ မှားတဲ့ parameter၊ version ဟောင်းရဲ့ API ကို type checker က ချက်ချင်း ဖမ်းတယ်။ Agent ကို feedback လည်း ပေးတယ်။ Agent က type error ကို ဖတ်ပြီး ကိုယ်တိုင်ပြင်နိုင်တော့ လူက "ဒီ function မရှိဘူး" လို့ ပြောစရာ မလိုဘူး။ Agent ရဲ့ ရေး၊ စစ်၊ ပြင် loop ထဲမှာ type checker က အခမဲ့ reviewer ဖြစ်နေတယ်။ Type definition က agent ကို data ပုံစံကိုလည်း ပြောပြတယ်။ `status: string` ဆိုရင် agent က ခန့်မှန်းရတယ်၊ `status: "pending" | "paid" | ...` ဆိုရင် အတိအကျ သိတယ်။ နောက်ဆုံး automation bias (အခန်း ၁) ကို ချိုးပေးတယ်။ Agent က "Done" လို့ ပြောပေမဲ့ type check fail ရင် မပြီးသေးဘူး ဆိုတာ စက်က သက်သေပြတယ်။

ဒါပေမဲ့ သတိထားစရာ ရှိတယ်။ Agent က error ပျောက်ဖို့ type ကို ဖြေလျှော့တတ်တယ်။ `any`, `# type: ignore`, `@ts-ignore`, `as unknown as X`, `!` (non-null assertion) တွေ ထည့်တတ်တယ်။ Lint rule ကိုလည်း `// eslint-disable-next-line` နဲ့ ပိတ်တတ်တယ်။ ဒါက test ကို ဖျက်ပြီး pass အောင်လုပ်တာ (အခန်း ၁၉) နဲ့ အတူတူပါပဲ။

ကာကွယ်ဖို့ instruction ထဲမှာ "Type error, lint error ကို suppress မလုပ်ရ။ `any`, `ignore`, `disable` ထည့်ဖို့ လိုလာရင် ရပ်ပြီး ဘာလို့လဲ ရှင်းပြပါ" လို့ ထည့်ပါ။ ဒါ့အပြင် စက်နဲ့လည်း တားပါ။ Lint rule နဲ့ `any` နဲ့ `@ts-ignore` ကို တားမြစ်ပါ (`@typescript-eslint/no-explicit-any`, `ban-ts-comment`)။ ဒါမှမဟုတ် CI မှာ suppress comment အသစ်တွေကို ရေတွက်ပြီး တိုးလာရင် fail လုပ်ပါ။ Review လုပ်တဲ့အခါ `git diff | grep -E "any|ignore|disable"` နဲ့ တစ်ချက်ကြည့်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က type error ကို `any` ဒါမှမဟုတ် ignore comment နဲ့ ဖုံးသွားတာ တွေ့ဖူးရင်။ ဘယ်နားမှာလဲ၊ အောက်မှာ ဘာ bug ပုန်းနေလဲ။

### 16.6 Warning ကို သက်သေအဖြစ် ယူ

Warning တွေကို "error မှ မဟုတ်တာ" ဆိုပြီး လျစ်လျူရှုရင် အလွှာက တဖြည်းဖြည်း ပါးလာတယ်။ Warning ငါးခုဆို ဖတ်တယ်။ ငါးရာဆို ဘယ်သူမှ မဖတ်တော့ဘူး (alert fatigue၊ အခန်း ၁)။ Warning အသစ်တစ်ခုက warning ဟောင်း ငါးရာကြားမှာ ပျောက်သွားတယ်။

ဒါကြောင့် zero warning policy ထားပါ။ Warning ကို error လို ကိုင်တွယ်ပါ (`-Werror`, `--max-warnings 0`)။ Warning ဟောင်းတွေ များနေပြီဆိုရင် အသစ် မတိုးအောင် ratchet ကနေ စပါ။ Deprecation warning ကိုလည်း ဂရုစိုက်ပါ။ Library ဟောင်းရဲ့ function ဖြုတ်တော့မယ်လို့ သတိပေးနေတာပါ။ လျစ်လျူရှုထားရင် upgrade လုပ်တဲ့နေ့မှာ အကုန် တစ်ခါတည်း ကျိုးမယ်။

### 16.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Type | Strict mode၊ shared type library | Strict mode ကနေ စ | Strict mode (agent ရဲ့ hallucination ဖမ်းဖို့ အထူးလို) |
| Lint | Central config၊ ကုမ္ပဏီ pattern အတွက် custom rule | Community preset | Preset နဲ့ `any`/`ignore` တားတဲ့ rule |
| Static analysis | SAST tool (အခန်း ၂၇)၊ CodeQL | Free tier tool | CI မှာ free tool |
| Warning | Zero warning၊ ratchet | Codebase သေးတုန်း zero warning ကနေ စ | Zero warning |
| Domain type | Design review မှာ illegal states unrepresentable ကို စစ် | State machine type | Agent ကို "status ကို union type နဲ့ ရေး" လို့ ခိုင်း |

## မှတ်ထားရန်

- Type, lint, static analysis တွေက မပင်ပန်း၊ မြန်၊ ကျော်ဖို့ခက်တဲ့ အလွှာပါ။ Slip ကို training ထက် ပိုကောင်းကောင်း ဖမ်းတယ်။
- Type checker က bug အကုန် မဖမ်းဘူး (လေ့လာမှုတစ်ခုမှာ ၁၅% လောက်)။ ဒါပေမဲ့ တခြားအလွှာနဲ့ အပေါက်မတူတာကို စျေးပေါပေါနဲ့ ဖမ်းတယ်။
- အမှားကို ဖမ်းတာထက် ရေးလို့မရအောင် လုပ်ပါ (make illegal states unrepresentable)။ Union type နဲ့ exhaustiveness check သုံးပါ။
- Null ဖြစ်နိုင်တာကို type ထဲမှာ ပြပါ (strict mode)။
- Agent အတွက် type checker က အခမဲ့ reviewer ပါ။ ဒါပေမဲ့ agent က `any`/`ignore` နဲ့ ဖြေလျှော့တတ်လို့ စက်နဲ့ တားပါ။
- Warning ကို error လို ကိုင်တွယ်ပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် project မှာ strict type checking ဖွင့်ထားလား စစ်ပါ။ မဖွင့်ထားရင် ဖွင့်ကြည့်ပြီး error ဘယ်နှခု ပေါ်လဲ ကြည့်ပါ။ ချက်ချင်း မပြင်လည်း ရပါတယ်၊ အရေအတွက်ကို သိဖို့ပါ။
2. Codebase ထဲမှာ `string` type နဲ့ ထားတဲ့ status, type, kind, role လို field တစ်ခုကို ရှာပြီး union type ပြောင်းကြည့်ပါ။ Compile error တွေက ဘယ်နေရာတွေကို ပြလဲ၊ bug တွေ့လား။
3. `grep -rnE "@ts-ignore|type: ignore|eslint-disable" src | wc -l` (ဒါမှမဟုတ် ကိုယ့် language အတွက် ညီမျှတာ) နဲ့ suppress comment ဘယ်နှခု ရှိလဲ ရေတွက်ပါ။ `git blame` နဲ့ကြည့်ပြီး agent ထည့်ခဲ့တာ ဘယ်နှခုလဲ ခွဲကြည့်ပါ။
## Sources

- Gao, Z., Bird, C. & Barr, E. T. (2017). [To Type or Not to Type: Quantifying Detectable Bugs in JavaScript](https://discovery-pp.ucl.ac.uk/id/eprint/10064729/1/typestudy.pdf). *ICSE 2017*. အကျဉ်း: [the morning paper](https://blog.acolyer.org/2017/09/19/to-type-or-not-to-type-quantifying-detectable-bugs-in-javascript)။
- Minsky, Y. (2011). Effective ML (talk) နဲ့ "Effective ML Revisited", Jane Street Tech Blog.
- Hoare, T. (2009). [Null References: The Billion Dollar Mistake](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/). QCon London.
