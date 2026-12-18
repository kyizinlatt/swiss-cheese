# အခန်း ၁၆ — Type system, lint, static analysis: "make illegal states unrepresentable"

![Chapter 16 illustration](../assets/chapter-16-static-analysis.png)

> Order တစ်ခုမှာ `status` ဆိုတဲ့ string field ရှိတယ်။ ဖြစ်နိုင်တဲ့ တန်ဖိုးတွေက `"pending"`, `"paid"`, `"shipped"`, `"cancelled"`။
>
> တစ်နေ့ developer တစ်ယောက်က `"canceled"` လို့ l တစ်လုံးတည်းနဲ့ ရေးလိုက်တယ်။ American spelling ပေါ့။ Code run တယ်၊ error မတက်ဘူး။ ဒါပေမဲ့ cancel လုပ်ထားတဲ့ order တွေ refund report ထဲ မပါတော့ဘူး။ Report က `"cancelled"` ကို ရှာနေလို့ပါ။ သုံးလကြာမှ accountant က ငွေမကိုက်မှန်း သိတယ်။
>
> Code review လည်း မမြင်ခဲ့ဘူး။ Test လည်း မဖမ်းခဲ့ဘူး။ Test ရေးတဲ့သူကလည်း `"canceled"` လို့ပဲ ရေးပြီး order ထဲမှာ `"canceled"` ပြန်သိမ်းထားလားပဲ စစ်ခဲ့တယ်။ အဲဒီ order က refund report ထဲ ပါလား ဆိုတာကို မစစ်ခဲ့ဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Typo လေးတစ်ခု၊ ဒါမှမဟုတ် null ဖြစ်နိုင်တာကို မစစ်မိတာလေးကြောင့် production မှာ ပြဿနာ ဖြစ်ခဲ့တာ။ Type checker ဒါမှမဟုတ် linter ရှိခဲ့ရင် ဖမ်းနိုင်မှာလား။

## ဒီအခန်းပြီးရင်

- Code မ run ခင် စက်က စစ်ပေးနိုင်တဲ့ အလွှာတွေ (type system, linter, static analysis) ကို နားလည်မယ်။
- "Make illegal states unrepresentable" (မဖြစ်သင့်တဲ့ အခြေအနေကို ရေးလို့ကို မရအောင် လုပ်) ဆိုတဲ့ design အတွေးကို သိမယ်။
- ဒီအလွှာတွေက code agent ကို ဘာလို့ အထူးကူညီလဲ မြင်မယ်။

### 16.1 စက်က အမြဲစစ်ပေးတဲ့ အလွှာ

အခန်း ၁ က ပထမ စည်းမျဉ်းကို ပြန်သတိရပါ။ စက်စစ်လို့ရတာကို စက်ကို စစ်ခိုင်းပါ။ ဒီအခန်းမှာ အဲဒီ စက်နဲ့ စစ်တဲ့ အလွှာကို အသေးစိတ် ကြည့်မယ်။

Static analysis ဆိုတာ code ကို run စရာမလိုဘဲ ဖတ်ပြီး စစ်တဲ့နည်း အားလုံးကို ခေါ်တဲ့ နာမည်ပါ။ Type checker နဲ့ linter လည်း static analysis ရဲ့ အမျိုးအစားတွေပါ။ ဥပမာတွေက tool၊ language၊ config ပေါ် မူတည်တယ်။

| ကိရိယာ | ဘာစစ်လဲ | ဥပမာ |
| --- | --- | --- |
| Type checker | Data ပုံစံ ကိုက်လား | String နေရာမှာ number ထည့်တာ၊ မရှိတဲ့ field ခေါ်တာ၊ null ဖြစ်နိုင်တာကို မစစ်တာ (TypeScript မှာ `strictNullChecks` ဖွင့်ထားမှ) |
| Linter | အမှားဖြစ်လေ့ရှိတဲ့ pattern နဲ့ style | မသုံးတဲ့ variable၊ `==` နဲ့ `===`၊ Promise ကို await ဒါမှမဟုတ် handle မလုပ်ဘဲ ထားခဲ့တာ (`no-floating-promises`) |
| Security analyzer (ဥပမာ CodeQL) | Security ဆိုင်ရာ pattern | SQL injection ဖြစ်နိုင်တဲ့နေရာ (tool နဲ့ language ပေါ် မူတည်ပြီး ဖမ်းနိုင်တာ ကွာတယ်) |

Formatter ကတော့ မှန်မမှန် စစ်တာ မဟုတ်ဘဲ indent၊ quote လို ပုံစံကို အလိုအလျောက် ပြန်ရေးပေးတာပါ။ ဒါကြောင့် review မှာ ပုံစံအကြောင်း ငြင်းစရာ မလိုတော့ဘူး။

ဒီအလွှာမှာ ထူးခြားတာတွေ ရှိတယ်။ မပင်ပန်းဘူး (အခန်း ၃)၊ run တိုင်း သတ်မှတ်ထားတဲ့ စစ်ချက်ကို အတူတူပဲ စစ်တယ်။ CI မှာ required check အဖြစ် ထားပြီး မအောင်ရင် merge ကို တားထားမှ ကျော်ဖို့ ခက်တယ်၊ violation (အခန်း ၄) ကို စက်နဲ့ တားလို့ရတယ် (run ပြီး report ပဲ လုပ်တဲ့ check နဲ့ ကွာပုံကို အခန်း ၂၅ မှာ ကြည့်ပါ)။ Feedback မြန်တယ်၊ language tooling ရှိတဲ့ editor ဆိုရင် ရေးနေတုန်း မျဉ်းနီပေါ်လာတယ်၊ test run စရာ မလို၊ deploy စရာ မလိုဘူး။ Slip (အခန်း ၄) ကို ဖမ်းနိုင်တယ်။ အစက spelling အမှားဟာ slip ပါ။ အခန်း ၄ မှာ ပြောခဲ့သလို slip ကို training နဲ့ ကာကွယ်ဖို့ ခက်တယ်၊ စစ်ချက် သတ်မှတ်ထားရင်တော့ စက်က run တိုင်း ထောက်ပြနိုင်တယ်။

### 16.2 Type system ဘယ်လောက် ဖမ်းလဲ

2017 မှာ Zheng Gao, Christian Bird နဲ့ Earl T. Barr တို့ လေ့လာမှုတစ်ခု လုပ်တယ်။ GitHub ပေါ်က JavaScript project ၃၉၈ ခုကနေ public ဖြစ်ပြီး ပြင်ပြီးသား bug ၄၀၀ ကို ယူပြီး bug ရှိတဲ့ code မှာ TypeScript ဒါမှမဟုတ် Flow type annotation ထည့်ကြည့်တယ်။ Flow 0.30 နဲ့ TypeScript 2.0 တစ်ခုစီက အဲဒီ bug ၄၀၀ ထဲက ၆၀ လောက် (၁၅% လောက်) ကို ထောက်ပြနိုင်ခဲ့တယ်။

၁၅% က နည်းသလားလို့ မေးစရာရှိတယ်။ ဒီ bug တွေက public repository မှာ issue ဖွင့်ပြီး fix commit နဲ့ ပြင်ခဲ့ရတဲ့ bug တွေပါ။ စာရေးသူတွေရဲ့ အမြင်မှာတော့ ဒါတွေဟာ test နဲ့ review ကို ကျော်လွတ်လာခဲ့တဲ့ bug တွေပါ။ ကျန်တဲ့ bug တွေကိုတော့ ဒီလေ့လာမှုမှာ သုံးခဲ့တဲ့ type checker တွေနဲ့ မဖမ်းမိဘူး။ အမှားအမျိုးအစားပေါ် မူတည်ပြီး test၊ review (အခန်း ၁၃ က ဥပမာတွေ) ဒါမှမဟုတ် တခြားစစ်နည်း လိုနိုင်တယ်။

ဒါ Swiss cheese ရဲ့ သဘောပါပဲ။ Type checker က အမှားအားလုံးကို မဖမ်းဘူး။ ဒါပေမဲ့ ဆိုင်ရာ type တွေ ရေးထားပြီးရင် တခြားအလွှာတွေနဲ့ အပေါက်မတူတဲ့ အမှားတချို့ကို စောစော ထောက်ပြနိုင်တယ်။ (Type ထည့်ရတာ အခမဲ့ မဟုတ်ဘူး၊ လေ့လာမှုမှာလည်း annotation ထည့်ရတဲ့ ကုန်ကျစရိတ်ကို သီးသန့် တိုင်းခဲ့တယ်။)

### 16.3 Make illegal states unrepresentable

Jane Street က Yaron Minsky က OCaml programming အကြောင်း *Effective ML* ဟောပြောပွဲ (2010) နဲ့ "Effective ML Revisited" (2011) မှာ ပြောခဲ့တဲ့ စကားတစ်ခု ရှိတယ်။ "Make illegal states unrepresentable"။ မဖြစ်သင့်တဲ့ အခြေအနေကို code မှာ ရေးလို့ကို မရအောင် data ပုံစံကို ဒီဇိုင်းဆွဲပါ။

အစက ဇာတ်လမ်းကို ပြန်ကြည့်ရအောင်။

```typescript
// မကောင်းဘူး: string ဘာမဆို ထည့်လို့ရတယ်
type LooseOrder = { status: string }
const a: LooseOrder = { status: "canceled" } // error မတက်ဘူး

// ကောင်းတယ်: တန်ဖိုး လေးခုပဲ ရတယ်
type StrictOrder = { status: "pending" | "paid" | "shipped" | "cancelled" }
const b: StrictOrder = { status: "canceled" } // type check မအောင်ဘူး
```

TypeScript မှာ type check မအောင်တာနဲ့ JavaScript ထုတ်တာ ရပ်တာ မတူဘူး။ ရပ်ချင်ရင် `noEmitOnError` ကို ဖွင့်ရတယ်၊ merge ကို တားချင်ရင် type check ကို CI မှာ required check အဖြစ် ထားရတယ်။

နောက်ဥပမာတစ်ခု။ ကားဂိတ်မှာ ပစ္စည်းအပ်ပြီး ဘောင်ချာနံပါတ် (tracking number) ရမှ "ပို့ပြီး" လို့ မှတ်တဲ့ ဆိုင်တစ်ဆိုင်ကို စဉ်းစားကြည့်ပါ။ Order ပို့ပြီးရင် tracking number ရှိရမယ်။ Cancel လုပ်ရင် အကြောင်းရင်း ရှိရမယ်။

```typescript
// မကောင်းဘူး: tracking number မပါတဲ့ shipped order၊ အကြောင်းရင်းမပါတဲ့
// cancelled order ကို ရေးလို့ရတယ်။ shipped order မှာ cancelReason ပါနေတာလည်း ရေးလို့ရတယ်။
type LooseOrder = {
  status: "pending" | "paid" | "shipped" | "cancelled"
  trackingNumber?: string
  cancelReason?: string
}

// ကောင်းတယ်: အခြေအနေ တစ်ခုချင်းမှာ လိုတာ ပါရမယ်၊ ဆန့်ကျင်ဘက် field ကို တားထားတယ်
type Order =
  | { status: "pending" }
  | { status: "paid" }
  | { status: "shipped"; trackingNumber: string; cancelReason?: never }
  | { status: "cancelled"; cancelReason: string; trackingNumber?: never }
```

ဒုတိယပုံစံမှာ `status: "shipped"` ဖြစ်ပြီး `trackingNumber` မပါရင် type check မအောင်ဘူး။ Shipped order မှာ `cancelReason` ပါနေရင်လည်း မအောင်ဘူး (`never` နဲ့ တားထားလို့)။ `Order` တစ်ခုကို လက်ခံထားပြီး ဘယ်အဆင့်လဲ မသိသေးရင် `status` နဲ့ ခွဲပြီးမှ `trackingNumber` ကို ဖတ်လို့ရတယ်၊ type checker က အဲဒီလို ခွဲခိုင်းတယ်။ ဒါပေမဲ့ type က အကုန် မစစ်ဘူး။ `trackingNumber: ""` (ဗလာ string) ကိုတော့ လက်ခံတယ်။

Status အသစ် ထည့်တဲ့အခါ မေ့ကျန်တဲ့နေရာကို ရှာချင်ရင် `never` စစ်ချက်ပါတဲ့ `switch` ကို သုံးပါ (exhaustiveness check)။

```typescript
function label(order: Order): string {
  switch (order.status) {
    case "pending": return "စောင့်ဆဲ"
    case "paid": return "ငွေရပြီ"
    case "shipped": return `ပို့ပြီး (${order.trackingNumber})`
    case "cancelled": return `ပယ်ဖျက် (${order.cancelReason})`
    default: {
      const unhandled: never = order
      return unhandled
    }
  }
}
```

`Order` ထဲကို `{ status: "refunded" }` ထည့်လိုက်ရင် `const unhandled: never = order` မှာ "`{ status: "refunded" }` ကို `never` ထဲ ထည့်လို့ မရဘူး" ဆိုတဲ့ error (TS2322) တက်တယ်။ ဒီလို စစ်ချက် ထည့်ထားတဲ့ နေရာတွေမှာ အခန်း ၁ က absence error၊ "ပြင်ရမယ့် လေးခုမြောက်ဖိုင်" ကို စက်က ရှာပေးတာပါ။ `default` မပါတဲ့ ရိုးရိုး `switch` ဆိုရင်တော့ error မတက်ဘဲ `undefined` ပြန်သွားနိုင်တယ်။

ဒီ type တွေက ကိုယ်ရေးတဲ့ TypeScript code ကိုပဲ စစ်ပေးတယ်။ Database ထဲမှာ အရင်က သိမ်းထားတဲ့ `"canceled"` လို data နဲ့ API ကနေ ဝင်လာတဲ့ JSON ကိုတော့ စနစ်ထဲ ဝင်တဲ့နေရာမှာ run time မှာ သီးသန့် စစ်ရမယ်။

ဒါက poka-yoke (အခန်း ၁၇) ရဲ့ code ဗားရှင်းပါ။ Editor က အမှားကို ပြရုံဆိုရင် သတိပေးတာ (warning) ပဲ ရှိသေးတယ်။ Type check အောင်မှ merge လုပ်လို့ရအောင် ထားလိုက်မှ အဲဒီအဆင့်မှာ တကယ် တားထားတာ (control) ဖြစ်တယ်။

### 16.4 Null: ဒေါ်လာ ဘီလီယံတန် အမှား

Computer scientist Tony Hoare ရဲ့ 2009 QCon ဟောပြောပွဲ အကျဉ်းအရ သူက ALGOL W ကို ဒီဇိုင်းဆွဲရင်း 1965 မှာ null reference ကို ထည့်ခဲ့တယ် (InfoQ ရဲ့ ဗီဒီယို မှတ်စုမှာတော့ 1964 လို့ ပါတယ်)။ အဲဒီ ဟောပြောပွဲမှာ သူကိုယ်တိုင် ဒါကို "my billion-dollar mistake" လို့ ခေါ်ခဲ့တယ်။ လုပ်ရလွယ်လို့ ထည့်ခဲ့ပေမဲ့ နောက်ဆယ်စုနှစ်တွေမှာ error, crash, security hole တွေ အများကြီး ဖြစ်စေခဲ့တယ်လို့ သူ ဆိုတယ်။ "ဘီလီယံ" ဆိုတာ စာရင်းစစ်ထားတဲ့ ဂဏန်း မဟုတ်ဘဲ သူ့ရဲ့ ခန့်မှန်းချက်ပါ။

တန်ဖိုးတစ်ခု ရှိမယ်လို့ ယူဆပြီး သုံးလိုက်ပေမဲ့ တကယ်မှာ မရှိတဲ့အခါ အမှားတက်တယ်။ ဥပမာ customer က order နံပါတ် မှားရိုက်ပြီး ရှာရင် order မတွေ့ဘူး။ ဒါက ဖြစ်ကို ဖြစ်နိုင်တဲ့ အခြေအနေပါ။ ပြဿနာက status ကို မဖတ်ခင် "ဒီနံပါတ်နဲ့ order မတွေ့ပါဘူး" လို့ ပြဖို့ မေ့သွားတာပါ။ ခေတ်သစ် language တချို့က "မရှိနိုင်ဘူး" ဆိုတာကို type ထဲမှာ ပြပြီး မစစ်ဘဲ သုံးရင် type check မအောင်အောင် လုပ်ထားတယ်။ ပုံစံတော့ ကွာတယ်။ Rust မှာ `Option<T>`၊ Kotlin မှာ `T?` (nullable type)၊ Swift မှာ optional၊ TypeScript မှာ `strictNullChecks` (`strict: true` ထဲ ပါတယ်)။

လက်တွေ့မှာ TypeScript ဆိုရင် `strict: true` ဖွင့်ပါ။ Python ဆိုရင် mypy နဲ့ `Optional` type သုံးပြီး `mypy --strict` (စစ်ချက်တွေ စုထားတဲ့ option) နဲ့ စစ်နိုင်တယ်။ Kotlin နဲ့ Swift မှာ nullable/optional ဖြစ်မဖြစ်က type ထဲမှာ ပါပြီးသားမို့ `!!` ဒါမှမဟုတ် `!` နဲ့ အတင်းဖွင့်တာကို ရှောင်ပါ။

### 16.5 Code agent နဲ့ type, lint

Code agent နဲ့ အလုပ်လုပ်ရင် ဒီအလွှာက အထူး အသုံးဝင်တယ်။ Agent ရဲ့ hallucination (အခန်း ၄ က mistake) တချို့ကို ဖမ်းနိုင်တယ်။ မရှိတဲ့ function၊ မှားတဲ့ parameter၊ version ဟောင်းရဲ့ API ကို ဆိုင်ရာ type declaration ရှိရင် type checker က အတိအကျ ထောက်ပြတယ်။ (Declaration ဟောင်းနေရင်၊ type မပါတဲ့ ခေါ်ပုံဆိုရင်၊ type နဲ့ ကိုက်ပေမဲ့ logic မှားရင်တော့ မဖမ်းနိုင်ဘူး။) Agent ကို feedback လည်း ပေးတယ်။ Agent က type error ကို ဖတ်ပြီး ပြင်ကြည့်နိုင်တယ်၊ ပြီးရင် ကိုယ်က check ရလဒ် အသစ်ကို ပြန်ဖတ်ရုံပဲ (အခန်း ၂၀၊ 20.3)။ Type definition က agent ကို data ပုံစံကိုလည်း ပြောပြတယ်။ `status: string` ဆိုရင် agent က ခန့်မှန်းရတယ်၊ `status: "pending" | "paid" | ...` ဆိုရင် ဖြစ်နိုင်တဲ့ တန်ဖိုးတွေကို မြင်ရတယ်။ Agent က "Done" လို့ ပြောပေမဲ့ type check fail ရင် မပြီးသေးဘူး ဆိုတာ စက်က ပြတယ်။ ဒါက ကြည့်ကောင်းလို့ ယုံသွားတာ (automation bias၊ အခန်း ၁) ကို claim အစား evidence နဲ့ ဆုံးဖြတ်ဖို့ ကူညီတယ်။

ဒါပေမဲ့ သတိထားစရာ ရှိတယ်။ Agent က error ပျောက်ဖို့ type ကို ဖြေလျှော့နိုင်တယ်။ နည်းတွေက မတူဘူး။ `any` က အဲဒီ တန်ဖိုးအတွက် စစ်တာကို ပိတ်လိုက်တယ်။ `# type: ignore`၊ `@ts-ignore` က အဲဒီစာကြောင်းရဲ့ error ကို ဖုံးလိုက်တယ်။ `as unknown as X`၊ `!` (non-null assertion) ကတော့ checker ကို "ဒါက X ပါ"၊ "ဒါ null မဟုတ်ဘူး" လို့ ယုံခိုင်းလိုက်တာပါ။ Lint rule ကိုလည်း `// eslint-disable-next-line` နဲ့ ပိတ်နိုင်တယ်။ အကြောင်းပြချက် မရှိဘဲ suppress လုပ်တာက test ကို ဖျက်ပြီး pass အောင်လုပ်တာလိုပဲ ရလဒ်ကို pass အောင် လုပ်တဲ့ နည်းတစ်မျိုးပါ (အခန်း ၁၉)။ အကြောင်းပြချက် ရှိတဲ့ ခြွင်းချက်တွေကတော့ ရှိနိုင်တယ်၊ အကြောင်းပြချက် ရေးပြီး review လုပ်ရမယ်။

ကာကွယ်ဖို့ instruction ထဲမှာ "Type error, lint error ကို suppress မလုပ်ရ။ `any`, `ignore`, `disable` ထည့်ဖို့ လိုလာရင် ရပ်ပြီး ဘာလို့လဲ ရှင်းပြပါ" လို့ ထည့်ပါ။ ဒါ့အပြင် စက်နဲ့လည်း တားပါ။ `@typescript-eslint/no-explicit-any` က ရေးထားတဲ့ `any` ကို၊ `@typescript-eslint/ban-ts-comment` က `@ts-ignore` လို directive တွေကို ဖမ်းတယ်။ Assertion တွေကိုတော့ ဒီ rule နှစ်ခုက မဖမ်းဘူး။ Inline `eslint-disable` comment နဲ့ rule ကို ပိတ်လို့ရနေသေးရင် agent က အဲဒီ rule ကိုပါ ပိတ်နိုင်တာမို့ repo မှာ inline config ကို ဘယ်လို ကိုင်တွယ်မလဲ (ဥပမာ `--no-inline-config`) ဆုံးဖြတ်ပြီး lint check ကို required check အဖြစ် ထားပါ။ Review လုပ်တဲ့အခါ PR ရဲ့ base နဲ့ နှိုင်းပြီး ထပ်ထည့်တဲ့ စာကြောင်းတွေထဲမှာ `any`၊ `ignore`၊ `disable`၊ `as unknown as`၊ `!` လို စာလုံးတွေ ရှာကြည့်ပါ (ဥပမာ `git diff origin/main...HEAD | grep -E '^\+.*(any|ignore|disable)'`)။ ဒါက ဘယ်နေရာကို သေချာဖတ်ရမလဲ ညွှန်ပေးရုံပါ၊ အကုန် မဖမ်းဘူး။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က type error ကို `any` ဒါမှမဟုတ် ignore comment နဲ့ ဖုံးသွားတာ တွေ့ဖူးရင်။ ဘယ်နားမှာလဲ၊ အောက်မှာ ဘာ bug ပုန်းနေလဲ။

### 16.6 Warning ကို သက်သေအဖြစ် ယူ

Warning တွေကို "error မှ မဟုတ်တာ" ဆိုပြီး လျစ်လျူရှုရင် အလွှာက တဖြည်းဖြည်း ပါးလာတယ်။ Warning ငါးခုဆို ဖတ်တယ်။ ငါးရာဆို ဘယ်သူမှ မဖတ်တော့ဘူး (alert fatigue၊ အခန်း ၁)။ Warning အသစ်တစ်ခုက warning ဟောင်း ငါးရာကြားမှာ ပျောက်သွားတယ်။

ဒါကြောင့် zero warning policy ထားပါ။ Team က "ဒါ ပေါ်ရင် change ကို ရပ်ရမယ်" လို့ သဘောတူထားတဲ့ warning တွေကို error လို ကိုင်တွယ်ပါ (`-Werror`, `--max-warnings 0`)။ Style warning တွေကိုတော့ gate မလုပ်ဘဲ formatter ကို ပြင်ခိုင်းပါ (အခန်း ၂၅၊ 25.3)။ Warning ဟောင်းတွေ များနေပြီဆိုရင် ratchet ကနေ စပါ။ ရှိပြီးသား warning တစ်ခုချင်းကို baseline အဖြစ် မှတ်ထားပြီး baseline ထဲ မပါတဲ့ warning အသစ် ပေါ်ရင် fail လုပ်ပါ၊ ပြင်ပြီးသားတွေကို baseline ထဲက ဖယ်ပါ (အခန်း ၂၇)။ စုစုပေါင်း အရေအတွက်ကိုပဲ ကန့်သတ်ရင် ဟောင်းတစ်ခု ပြင်လိုက်တာနဲ့ အသစ်တစ်ခု ဝင်လာလို့ရသွားတယ်။ Deprecation warning ကိုလည်း ဂရုစိုက်ပါ။ Library က အဲဒီ function ကို မသုံးစေချင်တော့ဘူး၊ နောက်မှ ဖြုတ်နိုင်တယ်လို့ သတိပေးနေတာပါ။ Library ရဲ့ ဖြုတ်မယ့် အစီအစဉ်နဲ့ အစားထိုးရမယ့် function ကို ကြည့်ပြီး မဖြုတ်ခင် ပြောင်းထားပါ။

### 16.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Type | Strict mode၊ shared type library | Strict mode ကနေ စ | Strict mode (agent ရဲ့ hallucination ဖမ်းဖို့ အထူးလို) |
| Lint | Central config၊ ကုမ္ပဏီ pattern အတွက် custom rule | Community preset | Preset နဲ့ `any`/`ignore` တားတဲ့ rule |
| Security analysis | SAST (code ကို run စရာမလိုဘဲ security ပြဿနာ ရှာတဲ့ tool၊ အခန်း ၂၇)၊ ဥပမာ CodeQL | Plan နဲ့ repo အမျိုးအစားအလိုက် ရနိုင်တဲ့ tool (ဥပမာ CodeQL က public GitHub repo မှာ သုံးလို့ရတယ်၊ private repo အတွက် plan ပေါ် မူတည်တယ်) | CI မှာ ရနိုင်တဲ့ tool တစ်ခု |
| Warning | သဘောတူထားတဲ့ warning တွေကို zero၊ baseline ratchet | Codebase သေးတုန်း zero warning ကနေ စ | Zero warning (style ကို formatter ပေး) |
| Domain type | Design review မှာ illegal states unrepresentable ကို စစ် | State machine type | Agent ကို "status ကို union type နဲ့ ရေး" လို့ ခိုင်း |

## မှတ်ထားရန်

- Type, lint, static analysis တွေက မပင်ပန်း၊ မြန်တဲ့ အလွှာပါ။ Required check အဖြစ် ထားမှ ကျော်ဖို့ ခက်တယ်။ Slip ကို run တိုင်း ထောက်ပြနိုင်တယ်။
- Type checker က bug အကုန် မဖမ်းဘူး (လေ့လာမှုတစ်ခုမှာ ၁၅% လောက်)။ ဒါပေမဲ့ တခြားအလွှာနဲ့ အပေါက်မတူတာကို စောစော ထောက်ပြနိုင်တယ်။
- အမှားကို ဖမ်းတာထက် ရေးလို့မရအောင် လုပ်ပါ (make illegal states unrepresentable)။ Union type နဲ့ `never` စစ်ချက်ပါတဲ့ exhaustiveness check သုံးပါ။ အပြင်က ဝင်လာတဲ့ data ကိုတော့ run time မှာ သီးသန့် စစ်ပါ။
- Null ဖြစ်နိုင်တာကို type ထဲမှာ ပြပါ (strict mode)။
- Agent အတွက် type checker က အခမဲ့ reviewer ပါ။ ဒါပေမဲ့ agent က `any`/`ignore` နဲ့ ဖြေလျှော့တတ်လို့ စက်နဲ့ တားပါ။
- သဘောတူထားတဲ့ warning တွေကို error လို ကိုင်တွယ်ပါ။ Warning အသစ်ကို baseline နဲ့ နှိုင်းပြီး ဖမ်းပါ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် project မှာ strict type checking ဖွင့်ထားလား စစ်ပါ။ မဖွင့်ထားရင် branch သီးသန့်မှာ ဖွင့်ကြည့်ပြီး error ဘယ်နှခု ပေါ်လဲ ကြည့်ပါ။ အရေအတွက်ထက် error နမူနာ နည်းနည်းကို ဖတ်ကြည့်ပါ။
2. Codebase ထဲမှာ `string` type နဲ့ ထားတဲ့ status, type, kind, role လို field တစ်ခုကို ရှာပြီး scratch branch မှာ union type ပြောင်းကြည့်ပါ။ ပေါ်လာတဲ့ type error တွေထဲက နည်းနည်းကို ခွဲကြည့်ပါ။ တကယ် လွဲနေတဲ့ တန်ဖိုးလား၊ checker သိအောင် type ထပ်ရေးပေးရမှာလား။ Database ထဲက တန်ဖိုးဟောင်း (ဥပမာ `"canceled"`) ဝင်လာရင် ဘာဖြစ်မလဲ ဆိုတဲ့ input တစ်ခုလည်း ထည့်စမ်းပါ။
3. `git grep -nE "@ts-ignore|type: ignore|eslint-disable"` (ဒါမှမဟုတ် ကိုယ့် language အတွက် ညီမျှတာ) နဲ့ လက်ရှိ code ထဲက suppress comment တွေ ရှာပြီး ဖတ်ကြည့်ပါ။ တစ်ခုကို ရွေးပြီး `git log -S` နဲ့ ထည့်ခဲ့တဲ့ commit ကို ရှာ၊ အကြောင်းပြချက် ရှိလား ကြည့်ပါ။ ဘယ်သူ (agent လား၊ လူလား) ထည့်ခဲ့လဲ ဆိုတာ commit မှာ ရေးမထားရင် "မသိ" လို့ပဲ မှတ်ပါ။
## Sources

- Gao, Z., Bird, C. & Barr, E. T. (2017). [To Type or Not to Type: Quantifying Detectable Bugs in JavaScript](https://discovery.ucl.ac.uk/id/eprint/10064729/1/typestudy.pdf). *ICSE 2017*. အကျဉ်း: [the morning paper](https://blog.acolyer.org/2017/09/19/to-type-or-not-to-type-quantifying-detectable-bugs-in-javascript/)။
- Minsky, Y. (2010). [Effective ML](https://blog.janestreet.com/effective-ml/). Jane Street Tech Blog.
- Minsky, Y. (2011). [Effective ML Revisited](https://blog.janestreet.com/effective-ml-revisited/). Jane Street Tech Blog.
- Hoare, T. (2009). [Null References: The Billion Dollar Mistake](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/). QCon London.
- TypeScript Handbook. [Narrowing: discriminated unions and exhaustiveness checking](https://www.typescriptlang.org/docs/handbook/2/narrowing)၊ [`noEmitOnError`](https://www.typescriptlang.org/tsconfig/noEmitOnError.html)၊ [Strictness](https://www.typescriptlang.org/docs/handbook/2/basic-types.html#strictness)။
- typescript-eslint. [`no-floating-promises`](https://typescript-eslint.io/rules/no-floating-promises/)၊ [`no-explicit-any`](https://typescript-eslint.io/rules/no-explicit-any/)၊ [`ban-ts-comment`](https://typescript-eslint.io/rules/ban-ts-comment/)။
- GitHub Docs. [About code scanning with CodeQL](https://docs.github.com/en/code-security/concepts/code-scanning/codeql/codeql-code-scanning)။
- Rust Book. [Defining an Enum (`Option`)](https://doc.rust-lang.org/book/ch06-01-defining-an-enum.html)။
