# Lesson 18: Radioactivity, Half-Life, Carbon Dating ও Medical Imaging — অস্থির পরমাণুর নিউক্লিয়াস কীভাবে শক্তি ছাড়ে এবং বিজ্ঞানীরা তা দিয়ে ক্যান্সার চিকিৎসা ও প্রাচীন ইতিহাস মাপেন? (Nuclear Decay, Radiation Safety & PET/MRI Physics)

> **এক লাইনের মূল কথা:** এই অধ্যায় শেষ করলে তুমি বুঝতে পারবে কেন কিছু পরমাণুর নিউক্লিয়াস স্বতঃস্ফূর্তভাবে ভেঙে **Alpha, Beta ও Gamma Radiation** ছোড়ে, কীভাবে **Half-Life** ও **Exponential Decay** কাজ করে, এবং কীভাবে ইঞ্জিনিয়ার ও চিকিৎসকেরা নিরাপদে তেজস্ক্রিয়তা ও **MRI/PET/X-Ray** ব্যবহার করে মানুষের জীবন বাঁচান।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-03-Core-Science` |
| **Difficulty Tier** | `Level 1: Foundation -> Level 3: Engineer -> PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৪০ মিনিট Half-Life এক্সপেরিমেন্ট` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 08: Materials, Semiconductors ও Nuclear Energy](../08-materials-and-nuclear-energy/lesson-08-materials-science-semiconductors-and-nuclear-energy.md), [Lesson 17: Spectroscopy ও Doppler Effect](../17-spectroscopy-astrophysics-and-measuring-the-invisible-universe/lesson-17-spectroscopy-doppler-effect-and-how-we-know-what-stars-are-made-of.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-01-Zero-to-Literacy`, `Part-02-Thinking-Logic-Math`, `Part-04-Faith-Ethics-Character` |
| **Audio / Visual লিংক** | [lesson-18-audio-script.txt](lesson-18-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তোমার রান্নাঘরে রাখা একটা সাধারণ **পাকা কলা (Banana)**-ও প্রতি সেকেন্ডে সামান্য তেজস্ক্রিয় রশ্মি (পটাশিয়াম-৪০ থেকে) ছোড়ে, আর হাসপাতালের **PET Scan**-এ রোগীর শরীরে তেজস্ক্রিয় গ্লুকোজ ইনজেকশন দিয়ে ক্যান্সার টিউমার নিখুঁতভাবে খুঁজে বের করা হয়! অথচ চেরনোবিলের মতো দুর্ঘটনায় তেজস্ক্রিয়তা মারাত্মক প্রাণঘাতী হয়ে ওঠে। একই পদার্থবিজ্ঞান কীভাবে এক জায়গায় সম্পূর্ণ নিরাপদ, আরেক জায়গায় জীবনদায়ী, আর ভুল মাত্রায় ভয়ংকর হয়ে ওঠে?
* **প্রচলিত ভুল ধারণা (Common Myth):** অনেকেই মনে করেন, সব ধরনের "Radiation" মানেই পারমাণবিক বোমার মতো মারাত্মক, আর তেজস্ক্রিয় কোনো জিনিস অন্ধকারে সবুজ আলো ছড়িয়ে জ্বলজ্বল করে! বাস্তবে তোমার মোবাইলের Wi-Fi, রোদের আলো আর মাইক্রোওয়েভ হলো **Non-Ionizing Radiation** (যা DNA ভাঙতে পারে না)। কেবল উচ্চ-শক্তির **Ionizing Radiation** (Alpha, Beta, Gamma, X-Ray) অতিরিক্ত মাত্রায় ক্ষতিকর—আর বাস্তবে তেজস্ক্রিয় ধাতু সাধারণত সবুজ আলো ছড়ায় না।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** মনে করো তুমি ২০টা চুম্বকের বল হাতের মুঠোয় চেপে ধরে একটা বড় লাড্ডু বানাতে চাইছ। বলগুলো যদি সংখ্যায় খুব বেশি হয় বা ভারসাম্য ঠিক না থাকে, তবে হঠাৎ করেই একটা-দুটো বল ছিটকে বেরিয়ে লাড্ডুটা শান্ত হয়ে যাবে! অস্থির পরমাণুর নিউক্লিয়াসও ঠিক এমনই। ভেতরে প্রোটন আর নিউট্রনের অনুপাত বেসামাল হলে নিউক্লিয়াস নিজেই একটা ছোট কণা বা শক্তির ঢেউ ছুড়ে দিয়ে শান্ত (**Stable**) হয়ে যায়—একেই বলে **Radioactive Decay**। আর একটা পুরো ঝুড়ি পপকর্ন চুলায় দিলে যেমন তুমি বলতে পারবে না *কোন নির্দিষ্ট দানাটা* পরের সেকেন্ডে ফুটবে, কিন্তু ঠিকই বলতে পারবে *কত সেকেন্ডে অর্ধেক দানা ফুটে যাবে*—তেজস্ক্রিয়তার **Half-Life** ঠিক তেমনই!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো কড়াইয়ে ভুট্টা ভাজতে দেখেছ? একটা নির্দিষ্ট দানা ঠিক কখন ফুটবে তা আগে থেকে বলা যায় না, কিন্তু দুই মিনিটে অর্ধেক দানা ফুটে যায়! পরমাণুর ভেতরেও এমন একটা অদৃশ্য ঘড়ি আছে, যা দিয়ে বিজ্ঞানীরা হাজার হাজার বছর পুরোনো মমি বা পাথরের বয়স বের করে ফেলেন!"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (কেন নিউক্লিয়াস ভাঙে — Strong Force বনাম Electrostatic Repulsion):** নিউক্লিয়াসের ভেতর ধনাত্মক চার্জের প্রোটনগুলো একে অপরকে বিকর্ষণ করে। এদের ধরে রাখে অত্যন্ত শক্তিশালী কিন্তু স্বল্প-পাল্লার **Strong Nuclear Force** (নিউট্রনগুলো এখানে "আঠা"র কাজ করে)। নিউক্লিয়াস খুব ভারী হলে ($Z > 82$, সীসার ওপরে) বা প্রোটন-নিউট্রনের অনুপাত ঠিক না থাকলে Strong Force আর ধরে রাখতে পারে না—তখনই শুরু হয় **Radioactive Decay**।
2. **মৌলিক নিয়ম ২ (তিন ধরনের Ionizing Radiation ও ভেদন ক্ষমতা):**
   * **Alpha ($\alpha$, $^{4}_{2}\text{He}$ নিউক্লিয়াস):** ভারী ও ধীর; এক টুকরো সাধারণ **কাগজ** বা মানুষের চামড়ার বাইরের স্তরই একে থামিয়ে দেয় (তবে শ্বাস বা খাবারের সাথে শরীরের ভেতর গেলে খুব ক্ষতিকর)।
   * **Beta ($\beta^-$ বা $\beta^+$, উচ্চগতির ইলেকট্রন/পজিট্রন):** মাঝারি ভেদন ক্ষমতা; কয়েক মিলিমিটার পুরু **অ্যালুমিনিয়াম** বা প্লাস্টিক শিট একে থামায়।
   * **Gamma ($\gamma$, উচ্চ-শক্তির ফোটন):** কোনো ভর নেই, আলোর বেগে চলে; একে কমাতে পুরু **সীসা (Lead)** বা কংক্রিটের দেয়াল লাগে।
3. **কারণ ও ফলাফল (Cause & Effect — Quantum Randomness ও Half-Life):** প্রতিটি পরমাণুর ভাঙন সম্পূর্ণ **Quantum Probabilistic**—অর্থাৎ তাপ, চাপ বা রাসায়নিক বিক্রিয়া দিয়ে Half-Life বদলানো যায় না! যেহেতু প্রতি সেকেন্ডে ভাঙনের হার অবশিষ্ট পরমাণুর সমানুপাতিক, তাই এর ক্ষয় সবসময় নিখুঁত **Exponential Curve** মেনে চলে।

```mermaid
flowchart LR
    A["অস্থির নিউক্লিয়াস (বেসামাল প্রোটন-নিউট্রন অনুপাত)"] --> B["Quantum Tunneling ও Weak Force ক্ষয়"]
    B --> C["Alpha কণা (কাগজে থামে)"]
    B --> D["Beta কণা (অ্যালুমিনিয়ামে থামে)"]
    B --> E["Gamma ফোটন (পুরু সীসা বা কংক্রিটে কমে)"]
    C --> F["স্থায়ী নিউক্লিয়াস (Stable Daughter Isotope)"]
    D --> F
    E --> F
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র (Decay Law, Activity ও Radiation Shielding):**
  ১. **Radioactive Decay ও Activity ($A$, একক Becquerel = ক্ষয়/সেকেন্ড):**
  $$\frac{dN}{dt} = -\lambda N \implies N(t) = N_0 e^{-\lambda t}, \quad A(t) = \lambda N(t), \quad t_{1/2} = \frac{\ln 2}{\lambda}$$
  ২. **Radiation Safety-র ALARA সূত্র (Time, Distance, Shielding):**
  বিন্দু উৎস থেকে $r$ দূরত্বে এবং $\mu$ (Linear Attenuation Coefficient) বিশিষ্ট $x$ পুরুত্বের ঢালের পেছনে Gamma রশ্মির তীব্রতা:
  $$I(r, x) = I_0 \left(\frac{r_0}{r}\right)^2 e^{-\mu x}$$
  অর্থাৎ দূরত্ব **দ্বিগুণ** করলে বিকিরণ কমে **৪ গুণ** (Inverse-Square Law), আর ঢালের পুরুত্ব বাড়ালে তা এক্সপোনেনশিয়ালি কমে!

### Medical Imaging প্রযুক্তির পদার্থবিজ্ঞান তুলনা

| প্রযুক্তি | ব্যবহৃত পদার্থবিজ্ঞান | Ionizing Radiation? | কোথায় সেরা? |
| :--- | :--- | :--- | :--- |
| **X-Ray / CT Scan** | উচ্চ-শক্তির ফোটন হাড়ে শোষিত হয়, নরম টিস্যু ভেদ করে | হ্যাঁ (নিয়ন্ত্রিত মাত্রা) | হাড় ভাঙা, ফুসফুস, জরুরি অভ্যন্তরীণ রক্তক্ষরণ |
| **PET Scan** | $^{18}\text{F-FDG}$ পজিট্রন নিঃসরণ করে ইলেকট্রনের সাথে মিলে দুটি $511\text{ keV}$ গামা ফোটন তৈরি করে | হ্যাঁ (স্বল্প Half-Life, $110\text{ মিনিট}$) | ক্যান্সার টিউমারের বিপাকীয় কার্যকলাপ ও মস্তিষ্ক |
| **MRI** | শক্তিশালী চুম্বক + Radio Waves দিয়ে পানির হাইড্রোজেন প্রোটনের Spin মাপা | **না (০% Ionizing)** | মস্তিষ্ক, স্নায়ু, লিগামেন্ট ও নরম টিস্যু |
| **Ultrasound** | উচ্চ-কম্পাঙ্কের শব্দ তরঙ্গ ($2\text{–}15\text{ MHz}$) | **না (০% Ionizing)** | গর্ভকালীন পরীক্ষা, হৃৎপিণ্ড ও রক্তপ্রবাহ |

* **কোড / সিমুলেশন (Python-এ Monte Carlo Half-Life ও Gamma Shielding সিমুলেশন):**

```python
import math
import random

def simulate_half_life(n0: int, half_lives: int, seed: int = 42):
    """প্রতি রাউন্ডে প্রতিটি পরমাণুর ভাঙার সম্ভাবনা ৫০% (মুদ্রা নিক্ষেপের মতো)।"""
    rng = random.Random(seed)
    n = n0
    results = [(0, n, float(n0))]
    for step in range(1, half_lives + 1):
        # প্রতিটি অবশিষ্ট পরমাণু ৫০% সম্ভাবনায় টিকে থাকে
        n = sum(1 for _ in range(n) if rng.random() >= 0.5)
        analytical = n0 * (0.5 ** step)
        results.append((step, n, analytical))
    return results

def gamma_dose_after_shield(dose_at_1m_usv_h: float, distance_m: float, lead_cm: float, hvl_cm: float = 1.2) -> float:
    """
    Inverse-Square Law + Exponential Shielding (Lead HVL ~ 1.2 cm for ~1 MeV Gamma).
    Returns dose rate in microSieverts/hour (uSv/h).
    """
    mu = math.log(2) / hvl_cm
    return dose_at_1m_usv_h * ((1.0 / distance_m) ** 2) * math.exp(-mu * lead_cm)

print("--- Monte Carlo বনাম তাত্ত্বিক Half-Life ক্ষয় (N0 = 10,000) ---")
for step, sim_n, theo_n in simulate_half_life(10000, 5):
    print(f"Half-Life {step}: সিমুলেশন = {sim_n:5d} | তাত্ত্বিক = {theo_n:8.1f}")

# নিরাপত্তা হিসাব: ১ মিটারে 1000 uSv/h গামা উৎস -> ৩ মিটার দূরে + 3.6 cm সীসার ঢাল
safe_dose = gamma_dose_after_shield(1000.0, distance_m=3.0, lead_cm=3.6, hvl_cm=1.2)
reduction_factor = 1000.0 / safe_dose
print(f"\n১ মিটারে ডোজ: 1000.00 uSv/h")
print(f"৩ মিটার দূরে + 3.6 cm সীসার পেছনে ডোজ: {safe_dose:.2f} uSv/h ({reduction_factor:.1f} গুণ কম!)")
```

* **যাচাইকৃত আউটপুট:**
  * `Half-Life 0: সিমুলেশন = 10000 | তাত্ত্বিক =  10000.0`
  * `Half-Life 1: সিমুলেশন =  5010 | তাত্ত্বিক =   5000.0`
  * `Half-Life 2: সিমুলেশন =  2508 | তাত্ত্বিক =   2500.0`
  * `Half-Life 3: সিমুলেশন =  1285 | তাত্ত্বিক =   1250.0`
  * `Half-Life 4: সিমুলেশন =   648 | তাত্ত্বিক =    625.0`
  * `Half-Life 5: সিমুলেশন =   342 | তাত্ত্বিক =    312.5`
  * `৩ মিটার দূরে + 3.6 cm সীসার পেছনে ডোজ: 13.89 uSv/h (72.0 গুণ কম!)`

* **Edge Cases ও Failure Modes:**
  1. **Biological Half-Life বনাম Physical Half-Life:** মানুষের শরীরে ঢোকা কোনো তেজস্ক্রিয় আইসোটোপ শুধু ক্ষয় হয়েই কমে না, প্রস্রাব/ঘামের মাধ্যমেও বেরিয়ে যায়। তাই কার্যকর অর্ধায়ু হলো $\frac{1}{T_{\text{eff}}} = \frac{1}{T_{\text{phys}}} + \frac{1}{T_{\text{bio}}}$। মেডিকেল ফিজিক্সে $^{18}\text{F}$-এর মতো স্বল্প অর্ধায়ুর ($110\text{ মিনিট}$) আইসোটোপ বেছে নেওয়া হয় যাতে কয়েক ঘণ্টার মধ্যেই রোগীর শরীর নিরাপদ হয়ে যায়।
  2. **Suess Effect ও Nuclear Bomb Pulse:** ১৯৫০-এর পর পারমাণবিক পরীক্ষার কারণে বাতাসে $^{14}\text{C}$ বেড়ে যায়, আর জীবাশ্ম জ্বালানি পোড়ানোয় প্রাচীন কার্বন মিশে যায়। তাই ১৯৫০ সালের পরের নমুনার বয়স নির্ণয়ে **IntCal Calibration Curve** ব্যবহার করা বাধ্যতামূলক।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | হাসপাতাল ও রেডিওলজিস্ট (নিখুঁত রোগ নির্ণয় বনাম রোগীর ডোজ কমানো), পারমাণবিক বিদ্যুৎকেন্দ্র (কম কার্বন বিদ্যুৎ বনাম বর্জ্য ব্যবস্থাপনা), এবং আন্তর্জাতিক পরমাণু সংস্থা (IAEA)। |
| **Dominant Strategy** | **ALARA নীতি (As Low As Reasonably Achievable):** সময় কমানো, দূরত্ব বাড়ানো, সঠিক ঢাল ব্যবহার করা—এবং যেখানে সম্ভব Ionizing X-Ray-এর বদলে Non-Ionizing MRI বা Ultrasound বেছে নেওয়া। |
| **Red-Ocean / Exploitation Trap** | "Anti-Radiation Sticker" বা "5G/Wi-Fi ব্লকিং পাথর" বলে বাজারে সাধারণ মানুষকে ঠকানো হয়। অথচ পদার্থবিজ্ঞান না জানায় অনেকেই অযথা আতঙ্কিত হয়ে এসব ভুয়া পণ্যে টাকা নষ্ট করেন। |
| **Second-Order Effects** | পারমাণবিক বর্জ্যের অর্ধায়ু হাজার হাজার বছর হতে পারে—তাই আজকের বিদ্যুতের সুবিধার বিনিময়ে দীর্ঘমেয়াদী নিরাপদ ভূগর্ভস্থ সংরক্ষণ (Deep Geological Repository) নিশ্চিত করা জরুরি। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** যে একই পারমাণবিক শক্তির নিয়ম সূর্যকে কোটি কোটি বছর আলো দিতে সাহায্য করে এবং হাসপাতালের PET স্ক্যানে মানুষের জীবন বাঁচায়, সেই একই নিয়ম মানুষের লোভ আর অবিচারের হাতে পড়লে ধ্বংসাত্মক অস্ত্র হয়ে ওঠে। জ্ঞান নিজে কখনো খারাপ নয়—জ্ঞানের প্রয়োগ ঠিক করে মানুষের চরিত্র ও তাকওয়া।
* **নৈতিক সীমারেখা (Red Lines):** অপ্রয়োজনীয় ডায়াগনস্টিক স্ক্যান (যেমন কমিশনের লোভে রোগীকে বাড়তি CT Scan করানো) সরাসরি রোগীর ক্ষতির কারণ এবং আমানতের খেয়ানত। তেমনি তেজস্ক্রিয় বর্জ্য গোপনে ফেলে দেওয়া চরম অনৈতিক।
* **আত্মমূল্যায়ন প্রশ্ন:** "আমি কি ভয়ের গুজব ছড়ানোর আগে বিজ্ঞানের আসল প্রমাণ যাচাই করি, এবং প্রযুক্তির শক্তিকে সবসময় মানুষের কল্যাণে ব্যবহার করার নিয়ত রাখি?"

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ:** **Radioactive Decay**-এর সমীকরণ $N(t) = N_0 e^{-\lambda t}$ আর ইলেকট্রনিক্সের **RC Capacitor Discharge** ($V(t) = V_0 e^{-t/RC}$), গরম চায়ের ঠান্ডা হওয়া (Newton's Law of Cooling), এমনকি মানুষের **স্মৃতি ভুলে যাওয়ার বক্ররেখা (Ebbinghaus Forgetting Curve)**—সবগুলোই হুবহু একই গাণিতিক নিয়ম মেনে চলে! একটি নিয়ম গভীরভাবে বুঝলে চারটি ভিন্ন জগত তোমার হাতের মুঠোয় চলে আসে।
* **"What If?" চ্যালেঞ্জ:** মঙ্গল গ্রহে বা গভীর মহাকাশে সূর্যের আলো খুব কম বলে সোলার প্যানেল ঠিকমতো কাজ করে না। তাহলে Voyager বা Curiosity রোভার কীভাবে দশকের পর দশক বিদ্যুৎ পায়? (ইঙ্গিত: **RTG — Radioisotope Thermoelectric Generator**, যা প্লুটোনিয়াম-২৩৮-এর ক্ষয়ের তাপকে Seebeck Effect দিয়ে বিদ্যুতে রূপান্তর করে!)

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ ঘরোয়া এক্সপেরিমেন্ট ও `Feynman Test`):**
   * **৫০টি কাগজের টুকরো দিয়ে Half-Life প্রমাণ:** ছোট ৫০টি চারকোণা কাগজের টুকরো কাটো এবং প্রতিটির **এক পিঠে** কলম দিয়ে ক্রস (`X`) দাও। সবগুলো একসাথে ঝাঁকিয়ে মেঝেতে ফেলো। যেগুলোর `X` ওপরের দিকে উঠেছে সেগুলো "ক্ষয় হয়ে গেছে" ধরে সরিয়ে রাখো। বাকিগুলো গুনে খাতায় লেখো। এভাবে ৫ বার করো—দেখবে সংখ্যাটা প্রায় $50 \to 25 \to 12 \to 6 \to 3$ হয়ে নিখুঁত **Exponential Half-Life Curve** তৈরি করছে!
   * **Feynman Test:** কাউকে ২ মিনিটে বোঝাও—"কেন মোবাইলের Wi-Fi আর হাসপাতালের X-Ray একই ধরনের Radiation নয়?"
2. **Level 2–3 (Builder / Engineer):** ওপরের Python কোডে `lead_cm` এর মান `0` থেকে `6 cm` পর্যন্ত পরিবর্তন করে দেখো ডোজ রেট `10 uSv/h`-এর নিচে নামাতে কত সেন্টিমিটার সীসা লাগে।
3. **PhD+ (Research & Invention):** **PET Scan**-এ পজিট্রন-ইলেকট্রন ধ্বংস (Annihilation) থেকে উৎপন্ন দুটি $511\text{ keV}$ গামা ফোটন কেন ঠিক $180^\circ$ বিপরীত দিকে ছোটে (ভরবেগ সংরক্ষণ সূত্র), এবং **Time-of-Flight (ToF) PET** কীভাবে পিকোসেকেন্ড সময়ের পার্থক্য মেপে টিউমারের অবস্থান আরও নিখুঁত করে তা ব্যাখ্যা করো।

## ৯. নিজেকে যাচাই করো (Self-Check Questions)

1. **প্রশ্ন ১:** Alpha, Beta ও Gamma—এই তিনটির মধ্যে কোনটি সবচেয়ে বেশি ভেদন ক্ষমতাসম্পন্ন এবং একে কমাতে কী লাগে?
   <details><summary>উত্তর দেখো</summary>**Gamma Radiation** সবচেয়ে বেশি ভেদন ক্ষমতাসম্পন্ন, কারণ এর কোনো ভর বা চার্জ নেই এবং এটি উচ্চ-শক্তির তড়িৎ-চুম্বকীয় তরঙ্গ। একে কমাতে পুরু সীসা (Lead) বা ঘন কংক্রিটের ঢাল লাগে।</details>

2. **প্রশ্ন ২:** কোনো তেজস্ক্রিয় উৎসের দূরত্ব ১ মিটার থেকে বাড়িয়ে ৪ মিটার করলে বিকিরণের তীব্রতা কত গুণ কমবে?
   <details><summary>উত্তর দেখো</summary>Inverse-Square Law অনুযায়ী $(1/4)^2 = 1/16$, অর্থাৎ বিকিরণের তীব্রতা **১৬ গুণ** কমে যাবে।</details>

3. **প্রশ্ন ৩:** গর্ভবতী মায়ের পরীক্ষার জন্য কেন X-Ray বা CT Scan-এর বদলে Ultrasound ব্যবহার করা হয়?
   <details><summary>উত্তর দেখো</summary>কারণ X-Ray ও CT Scan হলো Ionizing Radiation যা দ্রুত বিভাজনশীল ভ্রূণের DNA-র ক্ষতি করতে পারে; অন্যদিকে Ultrasound হলো নিরাপদ উচ্চ-কম্পাঙ্কের শব্দ তরঙ্গ (Non-Ionizing)।</details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (Non-Ionizing বনাম Ionizing Radiation ও Half-Life সহজ বাংলায় বোঝাতে পারি)।
- [ ] `Alpha / Beta / Gamma`, `Inverse-Square Law` ও `ALARA` নিরাপত্তা নীতি বুঝেছি।
- [ ] `X-Ray`, `PET`, `MRI` ও `Ultrasound`-এর পদার্থবিজ্ঞানের পার্থক্য আয়ত্ত করেছি।
- [ ] **৫০টি কাগজের টুকরো দিয়ে ৳০ Half-Life এক্সপেরিমেন্ট** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 17: Spectroscopy, Doppler Effect ও Redshift](../17-spectroscopy-astrophysics-and-measuring-the-invisible-universe/lesson-17-spectroscopy-doppler-effect-and-how-we-know-what-stars-are-made-of.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 19 (আসছে)` |
