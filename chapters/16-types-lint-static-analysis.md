# အခန်း ၁၆ — Type system, lint, static analysis: "make illegal states unrepresentable"

![Chapter 16 illustration](../assets/chapter-16-static-analysis.png)

> — Order တစ်ခု မှာ `status` field ရှိတယ် — string။ ဖြစ်နိုင်တဲ့ တန်ဖိုး တွေ က `"pending"`, `"paid"`, `"shipped"`, `"cancelled"`။
>
> တစ်နေ့ developer တစ်ယောက် က `"canceled"` (l တစ်လုံး) လို့ ရေးလိုက်တယ်။ American spelling။ Code run တယ်၊ error မရှိဘူး။ ဒါပေမဲ့ cancel လုပ်ထားတဲ့ order တွေ က refund report ထဲ မပါ တော့ဘူး — report က `"cancelled"` ကို ရှာနေလို့။ သုံးလ ကြာမှ accountant က ငွေ မကိုက်မှန်း သိတယ်။
>
> Code review ကလည်း မမြင်ခဲ့ဘူး။ Test ကလည်း မဖမ်းခဲ့ဘူး — test ရေးတဲ့ သူ ကလည်း `"canceled"` လို့ ရေးခဲ့လို့။

## ဒီအခန်းပြီးရင်

- **စက် က code မ run ခင် စစ်** ပေးနိုင်တဲ့ အလွှာ — type system, linter, static analysis — ကို နားလည်မယ်။
- **"Make illegal states unrepresentable"** (မဖြစ်သင့်တဲ့ အခြေအနေ ကို ရေးလို့ မရအောင် လုပ်) ဆိုတဲ့ design အတွေး ကို သိမယ်။
- ဒီ အလွှာ တွေ က code agent ကို ဘာလို့ အထူး ကူညီလဲ မြင်မယ်။

### 16.1 စက် က အမြဲ စစ်ပေးတဲ့ အလွှာ

အခန်း ၁ ရဲ့ စည်းမျဉ်း **က** — "စက် စစ်လို့ ရတာ ကို လူ မစစ်ခိုင်းနဲ့"။ ဒီ အခန်း က အဲဒီ "စက်" ရဲ့ ပထမ အလွှာ ပါ။

| ကိရိယာ | ဘာ စစ်လဲ | ဥပမာ |
| --- | --- | --- |
| **Type checker** | Data ပုံစံ ကိုက်လား | String နေရာ မှာ number ထည့်, မရှိတဲ့ field ခေါ်, null ဖြစ်နိုင်တာ ကို မစစ် |
| **Linter** | အမှား ဖြစ်လေ့ ရှိတဲ့ pattern, style | သုံးမထားတဲ့ variable, `==` vs `===`, async ကို await မလုပ် |
| **Static analysis** | ပိုနက်တဲ့ logic, security | SQL injection ဖြစ်နိုင်တဲ့ နေရာ, resource leak, unreachable code |
| **Formatter** | ပုံစံ တူအောင် | Indent, quote — review မှာ ငြင်းခုံ စရာ မလို |

ဒီ အလွှာ ရဲ့ ထူးခြားချက် —

- **မပင်ပန်းဘူး** (အခန်း ၃) — ည ၁ နာရီ မှာ လည်း တူတူ စစ်တယ်။
- **ကျော်ဖို့ ခက်တယ်** (CI မှာ ထည့်ရင်) — Violation (အခန်း ၄) ကို စက် နဲ့ တား။
- **Feedback မြန်တယ်** — Editor ထဲမှာ ရေးနေတုန်း မျဉ်းနီ ပေါ်တယ်။ Test run စရာ မလို၊ deploy စရာ မလို။
- **Slip ကို ဖမ်းတယ်** (အခန်း ၄) — ပွဲဦး scene ရဲ့ spelling အမှား ဆိုတာ slip ပါ။ Training က မကူညီ နိုင်ဘူး၊ စက် က ကူညီ နိုင်တယ်။

### 16.2 Type system ဘယ်လောက် ဖမ်းလဲ

2017 မှာ Zheng Gao, Christian Bird နဲ့ Earl Barr တို့ ရဲ့ လေ့လာမှု — GitHub ပေါ်က JavaScript project ၃၉၈ ခု ရဲ့ ပြင်ပြီးသား bug ၄၀၀ ကို ယူ၊ bug ရှိတဲ့ code မှာ TypeScript / Flow type annotation ထည့်ကြည့်တယ်။ Type checker က **bug ၁၅% လောက်** ကို ဖမ်းနိုင် ခဲ့ မယ်။

၁၅% က နည်းသလား။ ဒီ bug တွေ က **public repository မှာ commit လုပ်ပြီး၊ issue ဖွင့်ပြီး၊ ပြင်ရ တဲ့** bug တွေ ပါ — review, test ကို ဖြတ်ပြီးသား။ ပြီးတော့ ဒီ ၁၅% ကို **အခမဲ့ နီးပါး** (ရေးနေတုန်း) ဖမ်းတာ။ တခြား ၈၅% က logic, requirement အမှား — ဒါ ကို တခြား အလွှာ (test, review, အခန်း ၁၃ ရဲ့ ဥပမာ) က ဖမ်းရမယ်။

ဒါ က Swiss cheese ရဲ့ သဘော ပါ — type checker က အမှား **အားလုံး** ကို မဖမ်းဘူး။ ဒါပေမဲ့ **တခြား အလွှာ တွေ နဲ့ အပေါက် မတူ** တဲ့ အမှား တွေ ကို ဈေးပေါ်ပေါ် နဲ့ ဖမ်းတယ်။

### 16.3 Make illegal states unrepresentable

Yaron Minsky (Jane Street) က OCaml programming အကြောင်း ပြောရင်း နာမည်ကြီး လာတဲ့ စကား — **"Make illegal states unrepresentable"** — မဖြစ်သင့်တဲ့ အခြေအနေ ကို code မှာ **ရေးလို့ ကို မရ** အောင် data ပုံစံ ကို ဒီဇိုင်း ဆွဲ။

ပွဲဦး scene ကို ပြန်ကြည့် —

```typescript
// ❌ ဖြစ်နိုင်တဲ့ တန်ဖိုး: string အားလုံး (သန်းချီ) — "canceled" လည်း ရေးလို့ ရ
type Order = { status: string }

// ✅ ဖြစ်နိုင်တဲ့ တန်ဖိုး: ၄ ခု ပဲ — "canceled" ရေးရင် compile မရ
type Order = { status: "pending" | "paid" | "shipped" | "cancelled" }
```

နောက်ထပ် ဥပမာ — order ကို ပို့ပြီးရင် tracking number ရှိရမယ်။ Cancel လုပ်ရင် အကြောင်းရင်း ရှိရမယ်။

```typescript
// ❌ Tracking number မရှိတဲ့ shipped order၊ အကြောင်းရင်း မရှိတဲ့ cancelled order
// ရေးလို့ ရတယ်။ "shipped" order မှာ cancelReason ရှိနေတာ လည်း ရေးလို့ ရတယ်။
type Order = {
  status: "pending" | "paid" | "shipped" | "cancelled"
  trackingNumber?: string
  cancelReason?: string
}

// ✅ အခြေအနေ တစ်ခုချင်း မှာ လိုတာ ပဲ ရှိ — မဖြစ်သင့်တာ ကို ရေးလို့ မရ
type Order =
  | { status: "pending" }
  | { status: "paid"; paidAt: Date }
  | { status: "shipped"; paidAt: Date; trackingNumber: string }
  | { status: "cancelled"; cancelReason: string }
```

ဒုတိယ ပုံစံ မှာ —

- `status: "shipped"` ဆိုရင် `trackingNumber` **မပါရင် compile မရ**။
- Tracking number ကို သုံးချင်ရင် shipped ဖြစ်ကြောင်း **အရင် စစ်မှ** ရ (type checker က အတင်း စစ်ခိုင်း)။
- Status အသစ် ထည့်ရင် (`"refunded"`) — status ကို စစ်တဲ့ နေရာ တိုင်း မှာ **မ handle လုပ်ရ သေးဘူး** လို့ compiler က ပြော (exhaustiveness check)။ အခန်း ၁ ရဲ့ absence error — "ပြင်ရမယ့် ၄ ခုမြောက် ဖိုင်" — ကို စက် က ရှာပေး တယ်။

ဒါ က **poka-yoke** (အခန်း ၁၇) ရဲ့ code ဗားရှင်း ပါ — အမှား ကို ဖမ်းတာ ထက် အမှား **လုပ်လို့ မရ** အောင် လုပ်တာ။

### 16.4 Null — ဒေါ်လာ ဘီလီယံ တန် အမှား

Computer scientist Tony Hoare က 1965 မှာ ALGOL W language ထဲ **null reference** ကို ထည့်ခဲ့တယ်။ 2009 QCon conference မှာ သူ ကိုယ်တိုင် ဒါ ကို "**my billion-dollar mistake**" (ကျွန်တော့် ဒေါ်လာ ဘီလီယံ တန် အမှား) လို့ ခေါ်ခဲ့တယ် — လုပ်ရ လွယ်လို့ ထည့်ခဲ့ ပေမဲ့ နောက် ဆယ်စုနှစ် တွေ အတွင်း error, crash, security hole မရေမတွက် နိုင်အောင် ဖြစ်စေ ခဲ့လို့။

Null က illegal state ရဲ့ အဖြစ်အများဆုံး ပုံစံ — "ဒီ variable မှာ user ရှိတယ်" လို့ type က ပြောပေမဲ့ တကယ်တော့ **ဘာမှ မရှိ** နိုင်တယ်။ ခေတ်သစ် language တွေ (Rust, Kotlin, Swift, TypeScript strict mode) က null ဖြစ်နိုင်တာ ကို **type ထဲမှာ ပြ** ပြီး မစစ်ဘဲ သုံးရင် compile မရ အောင် လုပ်တယ်။

**လက်တွေ့** — TypeScript မှာ `strict: true`, Python မှာ `mypy --strict`, Kotlin/Swift ရဲ့ optional — ဖွင့်ထား။

### 16.5 Code agent နဲ့ type / lint

Code agent တွေ အတွက် ဒီ အလွှာ က **အထူး** အရေးကြီးတယ် —

- **Agent ရဲ့ hallucination ကို ဖမ်းတယ်** (အခန်း ၄ ရဲ့ mistake) — မရှိတဲ့ function, မှားတဲ့ parameter, version ဟောင်း API ကို type checker က ချက်ချင်း ဖမ်းတယ်။
- **Agent ကို feedback ပေးတယ်** — Agent က type error ကို ဖတ်ပြီး ကိုယ်တိုင် ပြင်နိုင်တယ်။ လူ က "ဒီ function မရှိဘူး" လို့ ပြောစရာ မလို။ Agent ရဲ့ loop (ရေး → စစ် → ပြင်) ထဲ မှာ type checker က **အခမဲ့ reviewer** ဖြစ်တယ်။
- **Context ကို ပေးတယ်** — Type definition က agent ကို "ဒီ data က ဘယ်လို ပုံစံ လဲ" ပြောပြ တယ်။ `status: string` ဆိုရင် agent က ခန့်မှန်း ရတယ်၊ `status: "pending" | "paid" | ...` ဆိုရင် အတိအကျ သိတယ်။
- **Automation bias ကို ချိုးတယ်** (အခန်း ၁) — Agent က "Done" လို့ ပြောပေမဲ့ type check fail ရင် done မဟုတ်ဘူး ဆိုတာ စက် က သက်သေ ပြ တယ်။

**ဒါပေမဲ့ သတိ** —

- **Agent က type ကို "ဖြေလျှော့" တတ်တယ်** — Error ပျောက်ဖို့ `any`, `# type: ignore`, `@ts-ignore`, `as unknown as X`, `!` (non-null assertion) ထည့်တတ်တယ်။ ဒါ က test ကို ဖျက်ပြီး pass ခိုင်းတာ (အခန်း ၁၉) နဲ့ အတူတူ ပဲ။
- **Lint rule ကို ပိတ်** တတ်တယ် — `// eslint-disable-next-line`။

**ကာကွယ်နည်း** —

- Instruction မှာ "Type error, lint error ကို suppress မလုပ်ရ။ `any`, `ignore`, `disable` ထည့်ရမယ် ဆိုရင် ရပ်ပြီး ဘာလို့ လဲ ရှင်းပြ" လို့ ထည့်။
- **စက် နဲ့ တား** — Lint rule တစ်ခု နဲ့ `any` နဲ့ `@ts-ignore` ကို တားမြစ် (`@typescript-eslint/no-explicit-any`, `ban-ts-comment`)။ ဒါမှမဟုတ် CI မှာ suppress comment အသစ် ရေတွက်ပြီး တိုးလာရင် fail။
- Review မှာ `git diff | grep -E "any|ignore|disable"` ကို ကြည့်။

### 16.6 Warning ကို သက်သေ အဖြစ် ယူ

Warning တွေ ကို "error မဟုတ်လို့" လျစ်လျူ ရှုတာ က အလွှာ ကို တဖြည်းဖြည်း ပါးစေ တယ် —

- Warning ၅ ခု ဆို ဖတ်တယ်။ ၅၀၀ ဆို ဘယ်သူ မှ မဖတ်ဘူး (alert fatigue, အခန်း ၁)။ Warning အသစ် တစ်ခု က warning ဟောင်း ၅၀၀ ကြား ပျောက်သွားတယ်။
- **Zero warning policy** — Warning ကို error လို ကိုင်တွယ် (`-Werror`, `--max-warnings 0`)။ Warning ဟောင်း တွေ များနေရင် အသစ် **မတိုး** စေဖို့ (ratchet) ကနေ စ။
- Deprecation warning — library ဟောင်း ရဲ့ function ဖြုတ်ခါနီး ပြီ ဆိုတဲ့ သတိပေးချက်။ လျစ်လျူ ရှုရင် upgrade တဲ့ နေ့ မှာ အကုန် တစ်ခါတည်း ကျိုး မယ်။

### 16.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| Type | Strict mode, shared type library | Strict mode ကနေ စ | Strict mode — agent ရဲ့ hallucination ကို ဖမ်းဖို့ အထူး လို |
| Lint | Central config, custom rule (company pattern) | Community preset | Preset + `any`/`ignore` တားမြစ် rule |
| Static analysis | SAST tool (အခန်း ၂၇), CodeQL | Free tier tool | CI မှာ free tool |
| Warning | Zero warning, ratchet | Zero warning ကနေ စ (codebase သေးတုန်း) | Zero warning |
| Domain type | Illegal states unrepresentable — design review မှာ | State machine type | Agent ကို "status ကို union type နဲ့" ခိုင်း |

## မှတ်ထားရန်

- Type, lint, static analysis — **မပင်ပန်း၊ မြန်၊ ကျော်ဖို့ ခက်** တဲ့ အလွှာ။ Slip ကို training ထက် ပိုကောင်းကောင်း ဖမ်းတယ်။
- Type checker က bug အကုန် မဖမ်းဘူး (လေ့လာမှု တစ်ခု မှာ ~၁၅%)၊ ဒါပေမဲ့ တခြား အလွှာ နဲ့ အပေါက် မတူတာ ကို ဈေးပေါ်ပေါ် နဲ့ ဖမ်းတယ်။
- **Make illegal states unrepresentable** — အမှား ကို ဖမ်းတာ ထက် ရေးလို့ မရ အောင်။ Union type, exhaustiveness check။
- Null ကို type ထဲ မှာ ပြ (strict mode)။
- Agent အတွက် type checker က အခမဲ့ reviewer — ဒါပေမဲ့ `any`/`ignore` နဲ့ ဖြေလျှော့ တတ်တယ်၊ စက် နဲ့ တား။
- Warning ကို error လို ကိုင်တွယ်။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. ကိုယ့် project မှာ strict type checking ဖွင့်ထား လား စစ်ပါ။ မဖွင့်ထား ရင် ဖွင့်ကြည့်ပြီး error ဘယ်နှခု ပေါ်လဲ ကြည့်ပါ (ချက်ချင်း မပြင်လည်း ရတယ် — အရေအတွက် ကို သိဖို့)။
2. Codebase ထဲ က `string` type နဲ့ ထားတဲ့ status / type / kind / role field တစ်ခု ကို ရှာပြီး union type ပြောင်းပါ။ Compile error တွေ က ဘယ် နေရာ တွေ ကို ပြလဲ — bug ရှာတွေ့ လား။
3. `git log -p | grep -c "@ts-ignore\|type: ignore\|eslint-disable"` (ဒါမှမဟုတ် ကိုယ့် language ရဲ့ ညီမျှ) နဲ့ suppress comment ဘယ်နှခု ရှိလဲ ရေတွက်ပါ။ Agent ထည့်ခဲ့တာ ဘယ်နှခု လဲ။

## Sources

- Gao, Z., Bird, C. & Barr, E. T. (2017). [To Type or Not to Type: Quantifying Detectable Bugs in JavaScript](https://discovery-pp.ucl.ac.uk/id/eprint/10064729/1/typestudy.pdf). *ICSE 2017*. အကျဉ်း: [the morning paper](https://blog.acolyer.org/2017/09/19/to-type-or-not-to-type-quantifying-detectable-bugs-in-javascript)။
- Minsky, Y. (2011). Effective ML (talk) နဲ့ "Effective ML Revisited", Jane Street Tech Blog.
- Hoare, T. (2009). [Null References: The Billion Dollar Mistake](https://www.infoq.com/presentations/Null-References-The-Billion-Dollar-Mistake-Tony-Hoare/). QCon London.
