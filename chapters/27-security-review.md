# အခန်း ၂၇ — Security review: SAST, dependency scan, secret scan, threat modeling

![Chapter 27 illustration](../assets/chapter-27-security-review.png)

> 2017 မတ်လ ၈ ရက်မှာ US-CERT က Apache Struts framework ရဲ့ အားနည်းချက်တစ်ခုကို သတိပေးတယ်။ ၁၀ ရက်နေ့မှာ အမည်မသိ လူတွေက Equifax ရဲ့ system ကို scan လုပ်နေကြပြီလို့ Equifax ကိုယ်တိုင် နောက်မှ ပြောပြတယ်။
>
> Equifax မှာ patch လုပ်ဖို့ လုပ်ငန်းစဉ် ရှိတယ်။ Vulnerability scan လည်း ရှိတယ်။ Network traffic စစ်တဲ့ စက်လည်း ရှိတယ်။
>
> ဒါပေမဲ့ သတိပေးစာကို ကုမ္ပဏီထဲ ဖြန့်ခဲ့ပေမဲ့ လက်ခံသူစာရင်းက ခေတ်မမီတော့လို့ အဲဒီ portal ကို patch လုပ်ရမယ့်သူတွေဆီ မရောက်ခဲ့ဘူး။ Scan က အဲဒီ portal မှာ အားနည်းချက်ကို မတွေ့ခဲ့ဘူး။ Traffic စစ်တဲ့ စက်ရဲ့ certificate က ကျူးကျော်မှု မစခင်ကတည်းက သက်တမ်းကုန်နေပြီး တွေ့တဲ့အထိ ကုန်နေဆဲ ဖြစ်ခဲ့တယ်။
>
> အလွှာသုံးခု၊ အပေါက်သုံးခု၊ တစ်တန်းတည်း။ လူ သန်း ၁၄၅ ကျော်ရဲ့ ကိုယ်ရေးအချက်အလက် ပေါက်ကြားခဲ့တယ်။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Secret တစ်ခု commit ထဲ ပါသွားခဲ့တာ၊ dependency alert ကို ကြာကြာ ပစ်ထားမိခဲ့တာ၊ ဒါမှမဟုတ် security tool တစ်ခု ရှိပေမဲ့ တကယ် အလုပ်မလုပ်နေတာ တွေ့ခဲ့တာ။ ဘယ်လိုသိလိုက်လဲ၊ ဘာလုပ်ခဲ့လဲ။

## ဒီအခန်းပြီးရင်

- Security review ရဲ့ အလွှာလေးခု (SAST, dependency, secret, threat modeling) က ဘာကို ဖမ်းလဲ သိမယ်။
- Tool တစ်ခုချင်းရဲ့ အပေါက်ကို နားလည်မယ်။
- STRIDE နဲ့ ရိုးရှင်းတဲ့ threat modeling လုပ်တတ်မယ်။
- Code agent ကြောင့် ပေါ်လာတဲ့ security အန္တရာယ်အသစ်တွေကို သိမယ်။

> သတိပြုရန်: ဒီအခန်းက security အလွှာတွေကို ဘယ်လို စဉ်းစားမလဲ ပြတာပါ။ ကိုယ့် system အတွက် အတိအကျ ဘာလုပ်ရမလဲ ဆိုတာ security ကျွမ်းကျင်သူနဲ့ တိုင်ပင်ပါ။ ငွေ၊ ကျန်းမာရေး၊ ကိုယ်ရေး data ကိုင်တွယ်ရင် အထူးသဖြင့်ပါ။

### 27.1 Equifax: Swiss cheese ရဲ့ ဥပမာ အပြည့်

US GAO (2018) အစီရင်ခံစာအရ Equifax breach မှာ ကျူးကျော်မှုကို ဖမ်းနိုင်၊ တားနိုင်ခဲ့တဲ့ အခွင့်အရေး သုံးခု လွတ်သွားပုံက ဒီလိုပါ။

| အလွှာ | ရှိလား | အပေါက် |
| --- | --- | --- |
| Vulnerability သတိပေးချက် ဖြန့်ဝေတာ | ရှိ | လက်ခံသူစာရင်း ခေတ်မမီလို့ patch လုပ်ရမယ့် admin တွေ မရ |
| Vulnerability scan | ရှိ | အဲဒီ portal မှာ မတွေ့ |
| Network traffic စစ်ဆေးတာ | ရှိ | Certificate သက်တမ်းကုန်နေလို့ encrypted traffic ကို မစစ်ဘဲ လွှတ် (GAO အရ breach မဖြစ်ခင် ၁၀ လလောက်ကတည်းက၊ US အောက်လွှတ်တော် ကော်မတီ အစီရင်ခံစာအရ မတွေ့ခင် ၁၉ လကတည်းက ကုန်နေတာ။ အရင်းအမြစ် နှစ်ခု မတူဘူး) |

Attacker တွေ data စထုတ်ယူတာ 2017 မေ ၁၃ ရက်ပါ။ ဇူလိုင် ၂၉ ရက်မှာ network admin တစ်ယောက်က သက်တမ်းကုန် certificate ကို အသစ်လဲလိုက်မှ ကျူးကျော်မှု လက္ခဏာကို မြင်ခဲ့တယ်။ နောက်နေ့မှာ portal ကို ပိတ်လိုက်တယ်။

GAO က အကြောင်းရင်း အုပ်စု လေးခု ထောက်ပြတယ်။ ဇယားထဲက သုံးခုက ကျူးကျော်မှုကို ရှာတာ၊ တားတာနဲ့ ဆိုင်တယ်။ ပျက်စီးမှု ဘာလို့ ဒီလောက် ကျယ်သွားလဲ ဆိုတာကတော့ database တွေကို သီးခြား ခွဲမထားတာ (segmentation) နဲ့ သိမ်းထားတဲ့ credential တွေကို ထိန်းမထားတာ (data governance) ကြောင့်ပါ။ Attacker က portal ကနေ ဝင်ပြီး စာဝှက်မထားတဲ့ credential တွေ ရလို့ တခြား database တွေဆီ ဆက်ရောက်သွားခဲ့တယ်။

ဒီဥပမာရဲ့ သင်ခန်းစာက tool ရှိတာနဲ့ tool အလုပ်လုပ်တာ မတူဘူး ဆိုတာပါ။ ခေတ်မမီတဲ့ စာရင်း၊ သက်တမ်းကုန် certificate လို အခန်း ၂ က latent condition (ပုန်းနေတဲ့ အခြေအနေ) တွေက လအတော်ကြာ ပုန်းနေခဲ့တယ်။

### 27.2 SAST: code ကို ဖတ်ပြီး ရှာ

SAST (Static Application Security Testing) က code ကို run မလုပ်ဘဲ ဖတ်ပြီး security ပုံစံဆိုးတွေကို ရှာတယ်။ အခန်း ၁၆ က static analysis ရဲ့ security ဗားရှင်းပါ။ Semgrep, CodeQL, Bandit လို tool တွေ ရှိတယ်။ Tool တစ်ခုချင်း ဘယ် language၊ framework၊ rule ကို support လဲ ကွဲတယ် (ဥပမာ Bandit က Python အတွက်ပါ)။ အောက်က ဇယားက သင့်တော်တဲ့ rule ရှိရင် ထောက်ပြနိုင်တာနဲ့ design ဒါမှမဟုတ် runtime review ဆက်လိုတာ ဥပမာတွေပါ။

| ဖမ်းကောင်းတာ | ဖမ်းခက်တာ |
| --- | --- |
| SQL ကို string ဆက်ပြီး ဆောက်တာ (injection) | ဖောက်သည်တစ်ယောက်က URL ထဲက order နံပါတ်ကို ပြောင်းလိုက်တာနဲ့ တခြားဖောက်သည်ရဲ့ ဖုန်းနံပါတ်နဲ့ လိပ်စာကို မြင်ရတာလို business logic အမှား (order ရှိမရှိ စစ်ပြီး ဒီလူ့ order ဟုတ်မဟုတ် မစစ်ထားလို့) |
| `eval()`၊ shell command ထဲကို user input ထည့်တာ | Authorization စစ်ချက် မရှိတာ |
| အားနည်းတဲ့ crypto (MD5 password) | Configuration အမှား (အခန်း ၃၂) |
| Hardcoded credential ပုံစံ | Service ကြား trust ပြဿနာ |

SAST ရဲ့ ပြဿနာတစ်ခုက false positive ပါ။ Warning ရာချီ ထွက်လာတယ် ဆိုပါစို့၊ developer တွေ လျစ်လျူရှုလာဖို့ လွယ်တယ် (အခန်း ၂၃ fatigue)။ ဒါကြောင့် injection, command execution, hardcoded secret လို rule အနည်းငယ်နဲ့ စပါ။ ရှိပြီးသား warning တွေကို baseline ထားပြီး code အသစ်က finding အသစ်ကိုပဲ merge တားပါ။ Scan ကတော့ code အဟောင်းကိုပါ ဆက်လုပ်ပါ၊ baseline ထဲက ပြင်းထန်တဲ့ finding တွေကို ပိုင်ရှင်နဲ့ ပြင်မယ့်အချိန် သတ်မှတ်ပါ (အခန်း ၁၆ ratchet)။ မဟုတ်ရင် baseline က အမြဲတမ်း မမြင်တဲ့နေရာ ဖြစ်သွားမယ်။ False positive ကို suppress လုပ်ရင် အကြောင်းပြချက် ရေးခိုင်းပါ။

### 27.3 Dependency scan: ကိုယ်မရေးတဲ့ code

App တစ်ခုမှာ ကိုယ်ရေးထားတဲ့ code အပြင် ယူသုံးထားတဲ့ library တွေလည်း ပါတတ်တယ်။ Equifax က Struts လည်း dependency တစ်ခုပါ။

| အမျိုးအစား | ဥပမာ | ကာကွယ်တဲ့ အလွှာ |
| --- | --- | --- |
| သိပြီးသား vulnerability | Struts (2017)၊ Log4Shell (2021) | Dependency scanner (Dependabot, `npm audit`, `pip-audit`, OSV) |
| Supply chain ထိုးဖောက်မှု | xz utils backdoor (2024)။ Release tarball နှစ်ခုထဲမှာ backdoor ပါခဲ့ပြီး Jia Tan ဆိုတဲ့ account က ဖန်တီး၊ sign လုပ်ခဲ့တာ | Advisory နဲ့ တိုက်စစ်တဲ့ scanner က စာရင်းမဝင်သေးခင် လွတ်နိုင် |
| နာမည်မှား သွင်းတာ | Typosquatting၊ AI hallucinate လုပ်တဲ့ package နာမည် (အခန်း ၁၉) | Package ကို စရွေးချိန်မှာ နာမည်၊ ပိုင်ရှင်၊ source စစ်ပြီး ခွင့်ပြုချက်ယူ (allowlist)။ Lock file က ရွေးပြီးသားကို နောက် install တွေမှာ မပြောင်းအောင် ထိန်းပေးရုံပဲ |

xz utils project ကိုယ်တိုင်နဲ့ CISA ရဲ့ 2024 မတ်လ alert အရ xz utils ဗားရှင်း 5.6.0 နဲ့ 5.6.1 ရဲ့ release tarball ထဲမှာ backdoor ပါခဲ့တယ်။ ဒီဥပမာက scanner ရဲ့ အကန့်အသတ်ကို ပြတယ်။ Advisory database နဲ့ တိုက်စစ်တဲ့ scanner က ပြဿနာအသစ်ကို စာရင်းမဝင်သေးခင် လွတ်သွားနိုင်တယ်။ စာရင်းဝင်လာပြီး (xz အတွက် အခု OSV မှာ ရှိပြီ) ကိုယ်သုံးတဲ့ ဗားရှင်းနဲ့ ကိုက်ရင်တော့ သတိပေးနိုင်တယ်။

Dependency အတွက် အလွှာလေးခု ထားပါ။ Lock file နဲ့ ဗားရှင်းအတိအကျ ပိတ်ထားပြီး update ကို တမင်လုပ်ပါ။ Scanner နဲ့ auto PR ထားပါ။ Dependabot လို tool ကို ဖွင့်ထားပြီး ecosystem ကို support လုပ်တယ်၊ ပြင်ထားတဲ့ ဗားရှင်း ရှိတယ်ဆိုရင် သိပြီးသား CVE အတွက် update PR ဖွင့်ပေးနိုင်တယ်။ ဒါပေမဲ့ PR ကို merge လုပ်မှ အကျိုးရှိတယ်။ Equifax မှာ သတိပေးချက်က ကုမ္ပဏီကို ရောက်ပေမဲ့ patch လုပ်ရမယ့်သူဆီ မရောက်ခဲ့သလို update PR ကိုလည်း ဘယ်သူ ပိုင်လဲ မရှင်းရင် ပစ်ထားခံရတတ်တယ်။ Merge ပြီးရင် ထိခိုက်တဲ့ environment မှာ ပြင်ထားတဲ့ ဗားရှင်းကို တကယ် သုံးနေပြီလား စစ်ပါ။ Dependency အသစ် ထည့်ရင် ဘယ်သူ ထိန်းလဲ၊ download ဘယ်လောက်လဲ၊ ဘယ်တုန်းက ရှိလဲ review လုပ်ပါ။ နောက်ဆုံး dependency ကို နည်းနည်းပဲ ထားပါ။ Package က ဘာလုပ်လဲ၊ ဘာခွင့်ရလဲ၊ ကိုယ်တိုင်ရေးရင် ဘယ်သူ ထိန်းမလဲ မေးပါ။ စာသား ညှိတာလို သေးသေးလေး၊ risk နည်းတဲ့ အလုပ်ဆိုရင် ကိုယ်တိုင် ရေးလိုက်တာ ပိုကောင်းနိုင်တယ်။ Auth၊ crypto လို အလုပ်ကိုတော့ code တိုလို့ ကိုယ်တိုင် ရေးသင့်တာ မဟုတ်ဘူး။

### 27.4 Secret scan: commit ထဲ ပါသွားတဲ့ စကားဝှက်

GitGuardian ရဲ့ *State of Secrets Sprawl 2025* အစီရင်ခံစာအရ 2024 မှာ public GitHub commit တွေထဲမှာ secret သန်း ၂၃.၈ တွေ့တယ်၊ ယခင်နှစ်ထက် ၂၅% တိုးတယ်။ 2022 မှာ ပေါက်ကြားခဲ့ပြီး အဲဒီတုန်းက သုံးလို့ရတယ်လို့ အတည်ပြုထားတဲ့ secret တွေကို 2025 ဇန်နဝါရီမှာ ပြန်စမ်းတော့ ၇၀% နီးပါး သုံးလို့ရနေသေးတယ်။ GitGuardian customer တွေရဲ့ private repository နမူနာတွေထဲက ၃၅% မှာ plaintext secret ပါတယ်လို့ တွေ့တယ်။ Public repository အတွက် သူတို့ ပြတဲ့ ကိန်းက ၄.၆% ပါ။ နမူနာ မတူလို့ တိုက်ရိုက် နှိုင်းလို့ မရပေမဲ့ private repo ဆိုတာနဲ့ secret မပါဘူးလို့ ယူဆလို့ မရဘူး ဆိုတာတော့ ပြတယ်။

နောက်ဆုံးအချက်က စိတ်ဝင်စားစရာပါ။ "Private repo ပဲ၊ ကိစ္စမရှိဘူး" ဆိုတဲ့ ယုံကြည်ချက်က secret ကို code ထဲ ထည့်ဖို့ ပိုလွယ်စေနိုင်တယ်လို့ GitGuardian က ယူဆတယ်။ Private repo ကလည်း ပေါက်ကြားနိုင်တယ်။ ဥပမာ promotion အတွက် ခဏ ခေါ်ထားတဲ့ ကူညီသူရဲ့ repo access ကို promotion ပြီးတော့ ပိတ်ဖို့ မေ့သွားတာ၊ laptop ပျောက်တာ၊ repo ကို မတော်တဆ public လုပ်မိတာ။ ပြဿနာက လူ မဟုတ်ဘဲ system က ဆက်ပေးထားတဲ့ access ပါ။

| အချိန် | အလွှာ |
| --- | --- |
| ရေးနေစဉ် | `.env` ကို `.gitignore` ထဲထည့် (track မလုပ်ရသေးတဲ့ ဖိုင်ကိုပဲ အကျိုးရှိ)၊ secret manager သုံး |
| Commit မလုပ်ခင် | Pre-commit hook အဖြစ် ချိတ်ထားတဲ့ gitleaks, detect-secrets (သူတို့ သိတဲ့ ပုံစံကိုပဲ ဖမ်း) |
| Push လုပ်ချိန် | GitHub push protection ဖွင့်ထားရင် support လုပ်တဲ့ secret ပုံစံ တွေ့ရင် push ကို ငြင်း (bypass ခွင့် ပေးထားနိုင်တာ သတိ) |
| CI | Secret scan ကို required check လုပ် (အခန်း ၂၅)။ Merge မတိုင်ခင် ဖမ်းတာပါ၊ secret က push နဲ့ branch ပေါ် ရောက်ပြီးသား |
| ပေါက်သွားပြီ | Credential ပိုင်ရှင်ကို ချက်ချင်း အသိပေး၊ key ဟောင်းကို revoke ဒါမှမဟုတ် rotate လုပ်ပြီး key ဟောင်းနဲ့ ဝင်လို့ မရတော့ကြောင်း စစ်။ Commit ကို ဖျက်ရုံ မလုံလောက်၊ history, fork, cache ထဲမှာ ကျန်နေတယ် |

အရေးကြီးဆုံးက secret ပေါက်ရင် commit ကို ဖျက်တာ မဟုတ်ဘဲ key ဟောင်းကို အသုံးမဝင်အောင် လုပ်ရတာပါ။ ပြီးရင် လိုအပ်တဲ့ system တွေမှာ key အသစ်ကို သုံးနေပြီလား စစ်ပါ (key လဲတာကြောင့် service ပြတ်တာကို အခန်း ၃၂ မှာ ကြည့်ပါ)။ ပေါက်ထားတဲ့ secret ၇၀% နီးပါးက နှစ်နှစ်ကျော်ကြာတောင် သုံးလို့ရနေတယ်ဆိုတော့ attacker က အဲဒီ key တွေကို ဆက်သုံးနိုင်သေးတယ်။

### 27.5 Threat modeling: STRIDE

Tool တွေက ရှိပြီးသား code ကို စစ်တယ်။ Threat modeling ကတော့ design အဆင့်မှာ "ဘယ်လို တိုက်ခိုက်ခံရနိုင်လဲ" လို့ မေးတယ်။ အခန်း ၉ က pre-mortem ရဲ့ security ဗားရှင်းပါ။

Microsoft ရဲ့ STRIDE က threat အမျိုးအစား ခြောက်ခု ပေးတယ်။ အောက်က မေးခွန်းနဲ့ ကာကွယ်ချက်တွေကတော့ ဒီအခန်းရဲ့ ဥပမာတွေပါ။

| အက္ခရာ | Threat | မေးခွန်း | ဥပမာ ကာကွယ်ချက် |
| --- | --- | --- | --- |
| S | Spoofing | တခြားသူ အယောင်ဆောင်လို့ ရလား | Authentication၊ MFA |
| T | Tampering | ခွင့်မရှိသူက data ကို ပြင်လို့ ရလား | Signature၊ integrity check၊ permission |
| R | Repudiation | ဘယ်သူ လုပ်လဲ ယုံကြည်ရတဲ့ မှတ်တမ်း မရှိလို့ "ငါ မလုပ်ဘူး" လို့ ငြင်းလို့ ရလား | Audit log (အခန်း ၃၅) |
| I | Information disclosure | မဆိုင်သူ ကြည့်လို့ ရလား | Authorization၊ encryption |
| D | Denial of service | ပုံမှန် user တွေ service ကို မသုံးနိုင်အောင် လုပ်လို့ ရလား | Rate limit၊ quota |
| E | Elevation of privilege | ခွင့်ပြုထားတာထက် ပိုရလား | Least privilege၊ input validation |

လက်တွေ့မှာ feature အသစ်တစ်ခုအတွက် မိနစ် ၃၀ လောက်ပေးပါ။ ဘယ်သူတွေ ပါလဲ (actor)၊ ဘယ် process တွေ ရှိလဲ၊ data ကို ဘယ်မှာ သိမ်းလဲ၊ data ဘယ်ကနေ ဘယ်ကို စီးလဲ ပုံကြမ်းဆွဲပါ။ User input ဝင်တဲ့နေရာ၊ ပြင်ပ service ခေါ်တဲ့နေရာ လို ယုံကြည်မှု ပြောင်းတဲ့ နေရာ (trust boundary) တွေကို အမှတ်အသားလုပ်ပါ။ ပြီးရင် ပုံထဲက အစိတ်အပိုင်း တစ်ခုချင်းအတွက် သက်ဆိုင်တဲ့ STRIDE မေးခွန်းတွေ မေးပါ။ Boundary ကို အဓိကထားပေမဲ့ data သိမ်းတဲ့နေရာနဲ့ ခွင့်များတဲ့ process တွေကိုလည်း မကျန်ပါစေနဲ့။

ဥပမာ Messenger ကနေ အော်ဒါယူတဲ့ ဆိုင်က delivery dashboard ထည့်မယ်ဆိုပါစို့။ ဖောက်သည်ရဲ့ ဖုန်းနံပါတ်နဲ့ လိပ်စာက ဆိုင်ဝန်ထမ်း → app → ပစ္စည်းပို့သူ (rider) ဆီ စီးတယ်။ Rider က delivery အားလုံးကို မြင်ရမလား၊ သူ့ကို ပေးထားတာပဲ မြင်ရမလား (Information disclosure)။ ဖြေပြီးရင် "Rider က သူ့ delivery ပဲ မြင်ရ" ဆိုတဲ့ access rule ရလာတယ်။ "Delivery ပြီးသွားတဲ့ မှတ်တမ်းဟောင်းတွေကို ဘယ်လောက်ကြာ ပြထားမလဲ" လို ဖြေမရသေးတဲ့ မေးခွန်းလည်း ကျန်နိုင်တယ်။ ဖြေမရတဲ့ မေးခွန်းတွေကို design doc (အခန်း ၁၀) ထဲ ထည့်ပါ။

### 27.6 Code agent ရဲ့ security အန္တရာယ်အသစ်

Agent က security ကို နည်းလမ်းနှစ်မျိုးနဲ့ ပြောင်းတယ်။

ပထမက agent ရေးတဲ့ code ပါ။ Hallucinate လုပ်တဲ့ package နာမည် (အခန်း ၁၉) ကို attacker က အဲဒီနာမည်နဲ့ package တင်ထားနိုင်တယ်။ Agent ဒါမှမဟုတ် လူက အဲဒီအကြံကို လက်ခံပြီး install ခွင့်ရှိရင် ဝင်လာနိုင်တယ်။ Review မှာ တွေ့နိုင်တဲ့ တခြား ဥပမာတွေကတော့ ဗားရှင်းဟောင်း၊ deprecated crypto လို ခေတ်မမီတဲ့ ပုံစံ၊ test pass အောင် security check ကို ဖြုတ်တာ ("auth middleware ကြောင့် test fail လို့ ခဏ comment out လုပ်ထားတယ်" ဆိုတာမျိုး၊ အခန်း ၁၉ reward hacking)၊ အလုပ်ဖြစ်အောင်ဆိုပြီး `.env` ထဲက key ကို code ထဲ hardcode လုပ်တာ စတာတွေပါ။

ဒုတိယက agent ကိုယ်တိုင် attack surface ဖြစ်နေတာပါ။ Agent ဖတ်တဲ့ ဖိုင်၊ web page၊ issue ထဲက စာတွေက input ပါ၊ ညွှန်ကြားချက် မဟုတ်ဘူး။ အဲဒီထဲမှာ ညွှန်ကြားချက် ထည့်ထားရင် (indirect prompt injection) agent မှာ အဲဒီလို လုပ်နိုင်တဲ့ tool နဲ့ ခွင့် ရှိနေရင် secret ကို ပြင်ပ ပို့တာ၊ ဆိုးကျိုးရှိတဲ့ command run တာ လုပ်မိနိုင်တယ်။ Agent မှာ secret, network, write permission ရှိလေ blast radius ကြီးလေပါ။

ကာကွယ်ဖို့ (အခန်း ၁၈ နဲ့ ချိတ်ပြီး) agent ကို task တစ်ခုအတွက်ပဲ သုံးတဲ့ sandbox ထဲမှာ ထားပါ၊ network ထွက်တာကို allowlist လုပ်ပြီး secret ကို မပေးပါနဲ့ ဒါမှမဟုတ် အနည်းဆုံးပဲ ပေးပါ။ ဒါဆို agent က content ထဲက ညွှန်ကြားချက်ကို လိုက်လုပ်မိရင်တောင် ထိခိုက်မှုကို ကန့်သတ်ထားနိုင်တယ်။ Package install ကို approval လိုအောင် ဒါမှမဟုတ် allowlist registry ကနေပဲ ရအောင် ထားပါ။ Agent workflow ထဲမှာ pre-commit secret scan ထားပြီး `--no-verify` ကို deny လုပ်ပါ။ ဒါက စောစော ဖမ်းဖို့ပါ။ Local hook ကို ကျော်နိုင်တဲ့ လမ်းတွေ ရှိသေးလို့ (အခန်း ၁၈) merge ကို တားတာက သီးသန့် ထိန်းထားတဲ့ CI check နဲ့ repository setting (push protection၊ required check) ရဲ့ အလုပ်ပါ (အခန်း ၂၅)။ Auth, crypto, permission ဆိုင်တဲ့ path တွေကို CODEOWNERS (အခန်း ၂၂) မှာ owner သတ်မှတ်ပြီး branch protection ဒါမှမဟုတ် ruleset မှာ "Require review from Code Owners" ကို ဖွင့်ပါ။ CODEOWNERS ချည်းပဲက review တောင်းရုံပါ။ နာမည် ထင်ရှားတဲ့ ဖိုင်တွေ အပြင်မှာလည်း ဒီ behavior ပြောင်းနိုင်တာ သတိထားပါ။ Agent instruction ထဲမှာ "Security check ကို ဖြုတ်ဖို့ ဒါမှမဟုတ် ကျော်ဖို့ လိုလာရင် ရပ်ပြီး မေးပါ" လို့ ထည့်ပါ။

> **[ကိုယ်တွေ့ ဇာတ်လမ်း — ဖြည့်ရန်]** Agent က secret ကို hardcode လုပ်တာ၊ security check ကို ဖြုတ်တာ၊ ဒါမှမဟုတ် ကိုယ်မသိတဲ့ package ကို ထည့်သွင်းတာ တွေ့ခဲ့ရင်။ ဘယ်အလွှာက ဖမ်းလိုက်လဲ။

### 27.7 ကုမ္ပဏီကြီး၊ startup၊ one-man team

| | ကုမ္ပဏီကြီး | Startup | One-man team + agent |
| --- | --- | --- | --- |
| SAST | Org-wide၊ security team က tune | Semgrep ဒါမှမဟုတ် CodeQL rule အနည်းငယ် | CodeQL (public repo အတွက် GitHub မှာ အခမဲ့) ဒါမှမဟုတ် Semgrep |
| Dependency | SBOM၊ scanner၊ update SLA | Dependabot နဲ့ merge စည်းကမ်း | Dependabot၊ lock file၊ package install approval |
| Secret | Push protection၊ scan၊ rotation runbook | Push protection နဲ့ pre-commit | Push protection၊ pre-commit၊ agent ကို secret မပေး |
| Threat model | Feature ကြီးတိုင်း security review | Auth, payment feature မှာ | ကိုယ်ရေး data၊ role အသစ်၊ permission ပြောင်းတာ၊ ပြင်ပ connection အသစ် ပါတဲ့ feature မှာ STRIDE မိနစ် ၃၀ |
| ပြင်ပ | Pentest၊ bug bounty | ရံဖန်ရံခါ pentest | ငွေ ဒါမှမဟုတ် ကိုယ်ရေး data ကိုင်ရင် ကျွမ်းကျင်သူ တိုင်ပင် |

## မှတ်ထားရန်

- Equifax မှာ သတိပေးချက်၊ scan၊ traffic စစ်ဆေးတာ သုံးခုလုံး ရှိပေမဲ့ သုံးခုလုံး လွတ်သွားတယ်။ Database ခွဲမထားလို့ ပျက်စီးမှု ကျယ်သွားတယ်။ Tool ရှိတာနဲ့ tool အလုပ်လုပ်တာ မတူဘူး။
- SAST က သင့်တော်တဲ့ rule ရှိရင် ပုံစံဆိုးတွေကို ထောက်ပြတယ်။ Logic အမှားနဲ့ authorization မရှိတာကို ဖမ်းဖို့ ခက်လို့ role နဲ့ data တကယ်ထည့်ပြီး လူက စစ်ရတယ်။ Merge တားတာကို code အသစ်ကနေ စပါ။
- Dependency scanner က advisory စာရင်းဝင်ပြီးသားကိုပဲ ဖမ်းတယ်။ Lock file ထား၊ dependency နည်းနည်းထား၊ update PR ကို merge လုပ်ပါ။
- Secret ပေါက်ရင် key ဟောင်းကို revoke ဒါမှမဟုတ် rotate လုပ်ပြီး ဝင်လို့ မရတော့တာ စစ်ပါ။ Private repo ကလည်း ပေါက်တယ်။
- STRIDE နဲ့ design အဆင့်မှာ ပုံကြမ်းထဲက အစိတ်အပိုင်းတွေ (အထူးသဖြင့် trust boundary) ကို သက်ဆိုင်တဲ့ မေးခွန်း မေးပါ။
- Agent ကို sandbox ထဲထား၊ secret မပေး၊ package install ကို ထိန်းပါ။ Local hook က စောစော ဖမ်းတယ်၊ merge ကိုတော့ CI နဲ့ repository setting က တားပါစေ။

## ကိုယ်တိုင် စမ်းကြည့်ရန်

1. Scan ခွင့်ရှိတဲ့ ကိုယ့် repo (ဒါမှမဟုတ် dummy secret ထည့်ထားတဲ့ စမ်းသပ် repo) မှာ gitleaks (ဒါမှမဟုတ် တူတဲ့ tool) ကို history တစ်ခုလုံးပေါ် run ကြည့်ပါ။ ရလဒ်မှာ secret တန်ဖိုး မပေါ်အောင် redact လုပ်ပါ။ တကယ့် key တွေ့ရင် commit ဖျက်ရုံ မလုပ်ဘဲ key ပိုင်ရှင်ကို အသိပေးပြီး revoke ဒါမှမဟုတ် rotate လုပ်ခိုင်းပါ။
2. Dependabot (ဒါမှမဟုတ် တူတဲ့ tool) alert ဘယ်နှခု ဖွင့်ထားလဲ ကြည့်ပါ။ အဟောင်းဆုံးက ဘယ်လောက် ကြာပြီလဲ။
3. နောက် feature တစ်ခု (မရှိရင် 27.5 က delivery dashboard) အတွက် data flow ပုံကြမ်းဆွဲပြီး trust boundary တစ်ခုမှာ STRIDE ခြောက်ခု မေးကြည့်ပါ။ ရလာတဲ့ access rule တစ်ခုနဲ့ ဖြေမရသေးတဲ့ မေးခွန်း တစ်ခု ချရေးပါ။
## Sources

- US Government Accountability Office (2018). [Data Protection: Actions Taken by Equifax and Federal Agencies in Response to the 2017 Breach (GAO-18-559)](https://www.gao.gov/assets/700/694347.pdf).
- US House Committee on Oversight and Government Reform, Majority Staff (2018). [The Equifax Data Breach](https://oversight.house.gov/wp-content/uploads/2018/12/Equifax-Report.pdf).
- GitGuardian (2025). [The State of Secrets Sprawl 2025](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2025/).
- GitGuardian (2026). [The State of Secrets Sprawl 2026](https://blog.gitguardian.com/the-state-of-secrets-sprawl-2026/).
- GitHub Docs. [About push protection](https://docs.github.com/en/code-security/concepts/secret-security/push-protection).
- GitHub Docs. [Removing sensitive data from a repository](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/removing-sensitive-data-from-a-repository).
- OWASP Developer Guide. [Static analysis](https://devguide.owasp.org/en/05-implementation/05-static-analysis/).
- CISA (2024). [Reported Supply Chain Compromise Affecting XZ Utils Data Compression Library, CVE-2024-3094](https://www.cisa.gov/news-events/alerts/2024/03/29/reported-supply-chain-compromise-affecting-xz-utils-data-compression-library-cve-2024-3094).
- XZ Utils project. [XZ Utils backdoor](https://tukaani.org/xz-backdoor/).
- OSV. [CVE-2024-3094](https://osv.dev/vulnerability/CVE-2024-3094).
- OWASP GenAI Security Project. [Prompt Injection](https://genai.owasp.org/glossary/prompt-injection/).
- Microsoft Learn. [Threat Modeling Tool threats (STRIDE)](https://learn.microsoft.com/en-us/azure/security/develop/threat-modeling-tool-threats).
- Spracklen, J. et al. (2025). [We Have a Package for You! A Comprehensive Analysis of Package Hallucinations by Code Generating LLMs](https://arxiv.org/abs/2406.10279). *USENIX Security 2025* (ကြည့် — အခန်း ၁၉)။
