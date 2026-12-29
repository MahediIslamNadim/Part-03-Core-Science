# Lesson 19: Orbital Mechanics, Rocket Equation, Escape Velocity ও Kepler-এর সূত্র — স্যাটেলাইট নিচে পড়ে না কেন এবং রকেট মহাকাশে যায় কীভাবে?

> **এক লাইনের মূল কথা:** এই অধ্যায়টি শেষ করলে তুমি বুঝতে পারবে স্যাটেলাইট আসলে শূন্যে ঝুলে থাকে না বরং পৃথিবীর দিকে ক্রমাগত পড়তে পড়তে বাঁকা পৃথিবীকে মিস করে কক্ষপথে ঘুরতে থাকে, এবং `Tsiolkovsky Rocket Equation` ও `Kepler's Laws` দিয়ে রকেট ও স্যাটেলাইটের গতি নিখুঁতভাবে হিসাব করতে পারবে।

| মেটাডেটা | বিবরণ |
| :--- | :--- |
| **Repo Part** | `Part-03-Core-Science` |
| **Difficulty Tier** | `Level 0: Kids -> Level 3: Engineer / PhD+` |
| **আনুমানিক সময়** | `৫০ মিনিট পড়া + ৬০ মিনিট Build & Simulation Challenge` |
| **পূর্বশর্ত (Prerequisites)** | [Lesson 01: শক্তি ও গতির মূল সূত্র](../01-physics-first-principles/lesson-01-energy-conservation-newtons-laws-systems.md), [Lesson 03: Gravity ও Pressure](../03-forces-and-fluids/lesson-03-gravity-pressure-and-why-ships-float.md), [Lesson 18: Radioactivity ও Half-Life](../18-radioactivity-half-life-nuclear-decay-and-medical-imaging/lesson-18-radioactivity-half-life-carbon-dating-and-medical-imaging.md) |
| **সংশ্লিষ্ট অন্যান্য Part** | `Part-02-Thinking-Logic-Math`, `Part-05-Game-Theory-and-World`, `Part-11-Robotics-and-Control` |
| **Audio / Visual লিংক** | [Lesson 19 অডিও স্ক্রিপ্ট (Plain-Text বাংলা)](lesson-19-audio-script.txt) |

## ১. The Hook (বাস্তব ধাঁধা বা কৌতূহলের প্রশ্ন)

* **দৃশ্যপট / প্রশ্ন:** তুমি যখন আকাশের দিকে একটি ঢিল ছোড়ো, কয়েক সেকেন্ড পরেই সেটি পৃথিবীর মাধ্যাকর্ষণ (`Gravity`) টেনে নিচে নামিয়ে আনে। অথচ বাংলাদেশের `Bangabandhu-1` স্যাটেলাইট বা আন্তর্জাতিক মহাকাশ স্টেশন (`ISS`) কোনো ইঞ্জিন বা জ্বালানি ছাড়াই বছরের পর বছর পৃথিবীর চারপাশে ঘুরছে — নিচে পড়ে যাচ্ছে না কেন? আর মহাকাশচারীরা (`Astronauts`) ভেতরে বাতাসে ভাসেন কেন?
* **প্রচলিত ভুল ধারণা (Common Myth):** বেশিরভাগ মানুষ ভাবেন, মহাকাশে গেলে পৃথিবীর মাধ্যাকর্ষণ (`Gravity`) একদম শূন্য হয়ে যায়, তাই স্যাটেলাইট ও মহাকাশচারীরা ভাসে। এটি সম্পূর্ণ ভুল! `ISS` যেখানে ঘোরে (পৃথিবী থেকে মাত্র `400 km` ওপরে), সেখানে পৃথিবীর মাধ্যাকর্ষণ ভূপৃষ্ঠের প্রায় **৮৯%** শক্তিশালী থাকে! তারা ভাসে কারণ তারা ও তাদের মহাকাশযান দুজনেই একই সাথে পৃথিবীর দিকে **মুক্ত পতন (`Free Fall`)** অবস্থায় আছে।

## ২. ELI5 ও Read-Aloud Layer (৫ বছরের শিশু ও একদম নতুনদের জন্য)

* **সহজ গল্প / উপমা (Analogy):** ধরো, তুমি পৃথিবীর সবচেয়ে উঁচু পাহাড়ের চূড়ায় দাঁড়িয়ে একটি ক্রিকেট বল সোজা সামনের দিকে ছুড়লে। আস্তে ছুড়লে বলটা একটু দূরে গিয়ে মাটিতে পড়বে। আরও জোরে ছুড়লে আরও দূরে পড়বে। এবার ভাবো, আমাদের পৃথিবী তো চ্যাপ্টা নয় — এটি একটি বিশাল গোল বলের মতো বাঁকা! প্রতি `8 km` সামনে গেলে পৃথিবীর মাটি প্রায় `5 m` নিচে বেঁকে যায়। তুমি যদি বলটাকে অবিশ্বাস্যরকম জোরে (সেকেন্ডে প্রায় `7.8 km` গতিতে!) সামনের দিকে ছুড়তে পারো, তাহলে বলটা নিচে পড়তে থাকবে ঠিকই, কিন্তু বলটা যতটুকু নিচে নামবে, পৃথিবীর গোল মাটিও ঠিক ততটুকুই নিচে বেঁকে সরে যাবে! ফলে বলটা অনন্তকাল ধরে পড়তেই থাকবে, কিন্তু কোনোদিন মাটিকে ছুঁতে পারবে না। একে বলে **Newton's Cannonball** — ঠিক এভাবেই স্যাটেলাইট পৃথিবীকে ঘিরে ঘোরে!
* **Mentor / Parent Read-Aloud Script:**
  > "তুমি কি কখনো সুতোয় একটা ছোট্ট রাবার বেঁধে মাথার ওপর গোল করে ঘুরিয়েছ? ঘোরানোর সময় রাবারটা ছিটকে দূরে যেতে চায়, আর তোমার হাতের সুতোটা ওকে ভেতরের দিকে টেনে ধরে রাখে। আকাশের চাঁদ আর স্যাটেলাইটও ঠিক ওই রাবারের মতো! ওরা প্রচণ্ড গতিতে সামনের দিকে ছুটছে, আর পৃথিবীর অদৃশ্য মাধ্যাকর্ষণ সুতোর মতো ওদের টেনে ধরে রেখেছে।"

## ৩. First Principles Breakdown (গোড়া থেকে যুক্তি ও মূল কাঠামো)

1. **মৌলিক নিয়ম ১ (কক্ষপথ = গতির সাথে মাধ্যাকর্ষণের ভারসাম্য):** মহাকাশে যাওয়া মানে শুধু ওপরে ওঠা নয় — আসল চ্যালেঞ্জ হলো প্রচণ্ড **আড়াআড়ি গতি (`Horizontal Velocity`)** অর্জন করা। কক্ষপথে থাকতে হলে কেন্দ্রমুখী মাধ্যাকর্ষণ বল (`Gravitational Force`) এবং গতির কারণে তৈরি কেন্দ্রমুখী ত্বরণ (`Centripetal Acceleration`) সমান হতে হয়।
2. **মৌলিক নিয়ম ২ (Kepler-এর তিনটি সূত্র):** জ্যোতির্বিজ্ঞানী Johannes Kepler প্রমাণ করেন — (১) প্রতিটি গ্রহ ও স্যাটেলাইট উপবৃত্তাকার (`Elliptical`) পথে ঘোরে, (২) পৃথিবীর কাছে এলে স্যাটেলাইটের গতি বাড়ে আর দূরে গেলে কমে (কৌণিক ভরবেগ সংরক্ষণ), এবং (৩) কক্ষপথ যত বড় হয়, একবার ঘুরতে সময় (`Period`) তত দ্রুত বাড়ে ($T^2 \propto a^3$)। তাই `400 km` দূরের `ISS` মাত্র `92` মিনিটে পৃথিবী ঘুরে আসে, কিন্তু `35,786 km` দূরের `GEO` স্যাটেলাইটের লাগে পুরো `24` ঘণ্টা!
3. **মৌলিক নিয়ম ৩ (Tyranny of the Rocket Equation):** গাড়ি রাস্তায় চাকা ঠেলে এগোয়, কিন্তু মহাকাশে কোনো বাতাস বা রাস্তা নেই। রকেট এগোয় **Newton's Third Law** মেনে পেছনে গরম গ্যাস প্রচণ্ড গতিতে ছুড়ে দিয়ে। বিপদ হলো, জ্বালানি ওপরে তুলতে হলে আরও বেশি জ্বালানি লাগে! এই জ্যামিতিক ফাঁদকে বলে **Tyranny of the Rocket Equation**, যা ভাঙার একমাত্র উপায় হলো খালি জ্বালানি ট্যাংকগুলো পথে ফেলে দেওয়া (**Multi-Stage Rocket**)।

```mermaid
flowchart LR
    A["রকেট উৎক্ষেপণ (Vertical Lift)"] --> B["Gravity Turn (আড়াআড়ি গতি অর্জন)"]
    B --> C["Stage Separation (খালি ট্যাংক ফেলা)"]
    C --> D["Orbital Velocity অর্জন (v = 7.67 km/s)"]
    D --> E["মুক্ত পতন + পৃথিবীর বক্রতা (Stable Orbit)"]
    E --> F["Hohmann Transfer / Escape Velocity"]
```

## ৪. Deep Math, Science & Engineering Layer (গভীর তত্ত্ব — PhD+ মানদণ্ড)

* **মূল সমীকরণ / সূত্র:**
  1. **বৃত্তাকার কক্ষপথের গতি (`Circular Orbital Velocity`):**
     $$v_c = \sqrt{\frac{GM}{r}}$$
  2. **মুক্তিবেগ (`Escape Velocity` — পৃথিবীর টান চিরতরে ছাড়ার গতি):**
     $$v_e = \sqrt{\frac{2GM}{r}} = \sqrt{2}\,v_c$$
  3. **Kepler's Third Law (কক্ষপথের আবর্তনকাল):**
     $$T = 2\pi\sqrt{\frac{a^3}{GM}}$$
  4. **Tsiolkovsky Rocket Equation (রকেট সমীকরণ):**
     $$\Delta v = I_{sp}\,g_0 \ln\left(\frac{m_0}{m_f}\right)$$
     এখানে $m_0$ হলো জ্বালানিসহ প্রাথমিক ভর, $m_f$ হলো জ্বালানি শেষ হওয়ার পর ভর, এবং $I_{sp}$ হলো ইঞ্জিনের দক্ষতা (`Specific Impulse`)।

* **কক্ষপথের ধরন ও তুলনামূলক টেবিল:**

| কক্ষপথের ধরন | উচ্চতা (`Altitude`) | কক্ষপথ গতি (`v_orbit`) | আবর্তনকাল (`Period`) | বাস্তব ব্যবহার |
| :--- | :--- | :--- | :--- | :--- |
| **LEO (Low Earth Orbit)** | `160 – 2,000 km` | `~7.67 km/s` (400 km) | `~1.54 ঘণ্টা` | `ISS`, `Starlink`, পৃথিবী পর্যবেক্ষণ ক্যামেরা |
| **MEO (Medium Earth Orbit)** | `2,000 – 35,786 km` | `~3.87 km/s` (20,200 km) | `~11.97 ঘণ্টা` | `GPS`, `Galileo`, নেভিগেশন স্যাটেলাইট |
| **GEO (Geostationary Orbit)** | `35,786 km` | `~3.07 km/s` | `~23.93 ঘণ্টা` | `Bangabandhu-1`, টিভি ব্রডকাস্ট, আবহাওয়া |

* **কোড / হার্ডওয়্যার / সিস্টেম ডিজাইন (যাচাইকৃত Python সিমুলেশন):**

```python
import math

# Earth physical constants
G = 6.67430e-11          # Gravitational constant (m^3 kg^-1 s^-2)
M_EARTH = 5.9722e24      # Mass of Earth (kg)
R_EARTH = 6.371e6        # Mean radius of Earth (m)
MU = G * M_EARTH         # Standard gravitational parameter (m^3 / s^2)

def orbital_metrics(altitude_km):
    r = R_EARTH + altitude_km * 1000.0
    v_circ = math.sqrt(MU / r) / 1000.0            # km/s
    v_esc = math.sqrt(2.0 * MU / r) / 1000.0       # km/s
    period_min = (2.0 * math.pi * math.sqrt(r**3 / MU)) / 60.0
    return v_circ, v_esc, period_min

print("=== Orbital Velocities & Periods Around Earth ===")
for name, alt in [("ISS (LEO)", 400), ("GPS (MEO)", 20200), ("Bangabandhu-1 (GEO)", 35786)]:
    vc, ve, T = orbital_metrics(alt)
    print(f"{name:22s} | Alt={alt:5d} km | v_orbit={vc:.2f} km/s | v_escape={ve:.2f} km/s | Period={T/60:.2f} hr")

v_esc_surface = math.sqrt(2.0 * MU / R_EARTH) / 1000.0
print(f"Surface Escape Velocity: {v_esc_surface:.3f} km/s")

# Tsiolkovsky Rocket Equation: Delta-v = Isp * g0 * ln(m0 / mf)
g0 = 9.80665
Isp = 330.0          # Typical kerosene/LOX engine specific impulse (s)
v_exhaust = Isp * g0 # Effective exhaust velocity (m/s)
target_dv = 9400.0   # LEO launch budget including gravity & drag losses (m/s)

mass_ratio_sst = math.exp(target_dv / v_exhaust)
# Two-stage split (4700 m/s per stage)
mass_ratio_per_stage = math.exp((target_dv / 2.0) / v_exhaust)
print("\n=== Tsiolkovsky Rocket Equation (Target LEO Delta-v = 9400 m/s) ===")
print(f"Effective Exhaust Velocity: {v_exhaust:.1f} m/s")
print(f"Single-Stage Required Mass Ratio (m0/mf): {mass_ratio_sst:.2f} (Fuel = {(1 - 1/mass_ratio_sst)*100:.1f}%)")
print(f"Two-Stage Mass Ratio per Stage (m0/mf)  : {mass_ratio_per_stage:.2f} (Fuel per stage = {(1 - 1/mass_ratio_per_stage)*100:.1f}%)")
```

* **যাচাইকৃত আউটপুট (`Verified Output`):**

```text
=== Orbital Velocities & Periods Around Earth ===
ISS (LEO)              | Alt=  400 km | v_orbit=7.67 km/s | v_escape=10.85 km/s | Period=1.54 hr
GPS (MEO)              | Alt=20200 km | v_orbit=3.87 km/s | v_escape=5.48 km/s | Period=11.97 hr
Bangabandhu-1 (GEO)    | Alt=35786 km | v_orbit=3.07 km/s | v_escape=4.35 km/s | Period=23.93 hr
Surface Escape Velocity: 11.186 km/s

=== Tsiolkovsky Rocket Equation (Target LEO Delta-v = 9400 m/s) ===
Effective Exhaust Velocity: 3236.2 m/s
Single-Stage Required Mass Ratio (m0/mf): 18.26 (Fuel = 94.5%)
Two-Stage Mass Ratio per Stage (m0/mf)  : 4.27 (Fuel per stage = 76.6%)
```

* **ফলাফল বিশ্লেষণ:** দেখো, একটি মাত্র স্টেজে (`Single-Stage`) `LEO`-তে যেতে হলে রকেটের `94.5%` ভরই হতে হয় জ্বালানি (`m0/mf = 18.26`), ফলে কাঠামো আর স্যাটেলাইটের জন্য প্রায় কিছুই বাঁচে না! অথচ দুই স্টেজে (`Two-Stage`) ভাগ করে খালি প্রথম ট্যাংক পথে ফেলে দিলে প্রতি স্টেজের ভর-অনুপাত নেমে আসে মাত্র `4.27`-এ!

* **Edge Cases ও Failure Modes:**
  1. **Atmospheric Drag ও Orbital Decay:** `400 km` উচ্চতাতেও খুব পাতলা বাতাসের অণু থাকে। তাই `ISS` প্রতিদিন একটু একটু করে গতি হারায় ও নিচে নেমে আসে — মাঝে মাঝে থ্রাস্টার চালিয়ে একে আবার ওপরে তুলতে (`Reboost`) হয়।
  2. **Kessler Syndrome (মহাকাশ আবর্জনা):** `7.67 km/s` গতিতে একটি `1 cm` নাট-বোল্টও একটি হাতবোমার চেয়ে বেশি ধ্বংসশক্তি রাখে। একটি স্যাটেলাইট ভাঙলে তার টুকরোগুলো অন্য স্যাটেলাইট ভেঙে শৃঙ্খল বিক্রিয়া ঘটাতে পারে।
  3. **Max-Q (সর্বোচ্চ বায়ুচাপ):** উৎক্ষেপণের প্রায় `60–75` সেকেন্ড পর রকেটের গতি ও বাতাসের ঘনত্বের গুণফল সর্বোচ্চ হয়; তখন ইঞ্জিন থ্রটল কমিয়ে না আনলে রকেট ভেঙে যেতে পারে।

## ৫. Game Theory & World Lens (কৌশলগত বিশ্লেষণ ও বাস্তব দুনিয়া)

| Game Theory উপাদান | এই অধ্যায়ের সাথে বাস্তব সংযোগ |
| :--- | :--- |
| **Players & Incentives** | রাষ্ট্র, `SpaceX`-এর মতো প্রাইভেট কোম্পানি, টেলিকম অপারেটর ও গবেষকরা সীমিত `GEO` স্লট ও `LEO` ব্যান্ডউইথ দখল করতে প্রতিযোগিতা করে। |
| **Dominant Strategy** | রকেট একবার ব্যবহার করে সমুদ্রে ফেলে দেওয়ার বদলে পুনর্ব্যবহারযোগ্য (`Reusable Booster`) বানানোই উৎক্ষেপণ খরচ ১০ গুণ কমানোর দীর্ঘমেয়াদী জয়ী কৌশল। |
| **Red-Ocean / Exploitation Trap** | মহাকাশ আবর্জনা (`Space Debris`) পরিষ্কার করার দায়িত্ব কেউ না নিলে পুরো `LEO` কক্ষপথ ব্যবহারের অযোগ্য হয়ে পড়বে (`Tragedy of the Commons`)। |
| **Second-Order Effects** | সস্তা `LEO` স্যাটেলাইট ইন্টারনেট ও ফ্রি `Earth Observation` ডেটা প্রত্যন্ত গ্রামের কৃষক, জেলে ও শিক্ষার্থীদের বিশ্বমানের তথ্য ও শিক্ষায় যুক্ত করছে। |

## ৬. Ethical & Moral Anchor (ধার্মিকতা, নৈতিকতা ও চরিত্রের ভিত্তি)

* **সৃষ্টিতত্ত্ব ও বিনয়:** কোটি কোটি টন ওজনের পৃথিবী, চাঁদ ও গ্রহগুলো কোনো স্তম্ভ বা খুঁটি ছাড়াই নিখুঁত গাণিতিক কক্ষপথে (`কুল্লুন ফি ফালাকিন ইয়াসবাহুন`) কোটি বছর ধরে চলছে। এই সূক্ষ্ম ভারসাম্য আমাদের সৃষ্টিকর্তার অসীম প্রজ্ঞার সামনে বিনয়ী করে।
* **নৈতিক সীমারেখা (Red Lines):** মহাকাশ প্রযুক্তি যেন শুধু নজরদারি বা সমরাস্ত্রের (`Anti-Satellite Weapons`) প্রতিযোগিতায় পরিণত না হয়; বরং দুর্যোগ পূর্বাভাস, জলবায়ু রক্ষা, নেভিগেশন ও মানবকল্যাণে ব্যবহৃত হয়।
* **আত্মমূল্যায়ন প্রশ্ন:** আমি কি আমার জীবনেও রকেটের মতো অপ্রয়োজনীয় বোঝা (বদঅভ্যাস, অহংকার, সময় নষ্ট) ঝেড়ে ফেলে (`Stage Separation`) বড় লক্ষ্যের দিকে এগোচ্ছি?

## ৭. Ultra-Creativity & Cross-Domain Synthesis (জিনিয়াস সংযোগ)

* **Cross-Domain সংযোগ (`ESP` + TinyGS স্যাটেলাইট গ্রাউন্ড স্টেশন):** মাত্র অল্প খরচের একটি `ESP` বোর্ড ও `LoRa` মডিউল দিয়ে তুমি নিজের ছাদে বসেই `LEO` পকেট-কিউব (`PocketQube`) স্যাটেলাইটের রেডিও সিগন্যাল রিসিভ করতে পারো! স্যাটেলাইট মাথার ওপর দিয়ে `7.6 km/s` গতিতে যাওয়ার সময় `ESP` নিজেই `Doppler Shift` হিসাব করে ফ্রিকোয়েন্সি টিউন করে।
* **"What If?" চ্যালেঞ্জ:** যদি পৃথিবীর মাধ্যাকর্ষণ আজকের চেয়ে ২ গুণ বেশি হতো, তাহলে `Tsiolkovsky Rocket Equation` অনুযায়ী রাসায়নিক রকেট দিয়ে কি মানুষ কখনো মহাকাশে যেতে পারত? গাণিতিকভাবে ভেবে দেখো।

## ৮. Build-from-Scratch Challenge (হাতেকলমে প্রমাণ)

1. **Level 0–1 (৳০ হোম এক্সপেরিমেন্ট ও Feynman Test):**
   - **পরীক্ষা ১ (কক্ষপথ):** একটি ছোট্ট ইরেজার বা বোতামকে `50 cm` সুতোয় বেঁধে খোলা জায়গায় মাথার ওপর ঘোরাও। সুতোই হলো `Gravity`, আর ঘূর্ণনই হলো `Orbital Velocity`। গতি কমালেই বোতাম নিচে পড়ে যাবে, আর সুতো ছেড়ে দিলেই সোজা স্পর্শক (`Tangent`) বরাবর ছিটকে যাবে!
   - **পরীক্ষা ২ (রকেট):** একটি সাধারণ বেলুন ফুলিয়ে মুখ না বেঁধে ছেড়ে দাও। বেলুন ভেতরের বাতাস পেছনে ছুড়ে দিয়ে সামনের দিকে ছুটবে — এটাই `Newton's 3rd Law`।
   - **Feynman Test:** তোমার ছোট ভাই বা বন্ধুকে বলো, "স্যাটেলাইট আসলে নিচে পড়ছে, কিন্তু মাটি মিস করছে" — এই কথাটা একটি বল আর কাগজ এঁকে বোঝাও।
2. **Level 2–3 (Builder / Engineer):** ওপরের Python কোডটি বদলে **মঙ্গল গ্রহ (`Mars`)** ও **চাঁদের (`Moon`)** পৃষ্ঠের `Escape Velocity` এবং `100 km` উচ্চতার `Orbital Velocity` হিসাব করো। চাইলে `Hohmann Transfer Orbit`-এর দুটি $\Delta v$ বার্ন যোগ করে কোডটি বাড়াও।
3. **PhD+ (Research & Invention):** একটি `ESP`-ভিত্তিক অটোমেটেড ২-অক্ষের (`Azimuth + Elevation`) স্যাটেলাইট অ্যান্টেনা ট্র্যাকারের আর্কিটেকচার ডিজাইন করো, যা `SGP4` অ্যালগরিদম ব্যবহার করে `TLE` ডেটা থেকে `ISS`-এর অবস্থান রিয়েল-টাইমে ট্র্যাক করবে।

## ৯. Self-Check Questions (নিজেকে যাচাই করো)

1. **`ISS`-এ থাকা মহাকাশচারীরা ভাসেন কেন?**
   <details>
   <summary>উত্তর দেখো</summary>
   কারণ মহাকাশে Gravity শূন্য নয় (৪০০ কিমি ওপরেও প্রায় ৮৯% Gravity থাকে); বরং ISS ও মহাকাশচারী উভয়েই পৃথিবীর দিকে একই ত্বরণে অবিরাম মুক্ত পতন (Free Fall) অবস্থায় থাকায় তারা ওজনহীনতা অনুভব করেন।
   </details>
2. **রকেট কেন একটি বড় ট্যাংক না বানিয়ে ২ বা ৩টি স্টেজে (`Multi-Stage`) বানানো হয়?**
   <details>
   <summary>উত্তর দেখো</summary>
   Tsiolkovsky Rocket Equation অনুযায়ী কাঙ্ক্ষিত Delta-v পেতে প্রয়োজনীয় জ্বালানির পরিমাণ সূচকীয়ভাবে (Exponentially) বাড়ে। জ্বালানি শেষ হয়ে যাওয়া ভারী খালি ট্যাংক পথে ফেলে দিলে রকেটের ভর কমে যায় এবং কম জ্বালানিতেই কক্ষপথের গতি অর্জন করা সম্ভব হয়।
   </details>
3. **যদি একটি স্যাটেলাইটের কক্ষপথের উচ্চতা বাড়ানো হয়, তবে তার কক্ষপথ গতি (`v_orbit`) বাড়বে নাকি কমবে?**
   <details>
   <summary>উত্তর দেখো</summary>
   কমবে! কারণ v_c = sqrt(GM / r); দূরত্ব r যত বাড়ে, পৃথিবীর মাধ্যাকর্ষণ টান তত কমে যায়, ফলে কক্ষপথে টিকে থাকতে কম গতির প্রয়োজন হয় (যেমন ISS-এ 7.67 km/s, কিন্তু GEO-তে মাত্র 3.07 km/s)।
   </details>

## ১০. Mastery Checklist ও নেভিগেশন

- [ ] `Feynman Test` পাস করেছি (নিউটনের কামান ও মুক্ত পতনের ধারণা সহজ ভাষায় বোঝাতে পারি)।
- [ ] `Escape Velocity`, `Kepler's Laws` ও `Tsiolkovsky Rocket Equation`-এর মূল যুক্তি ও Python সিমুলেশন যাচাই করেছি।
- [ ] `Kessler Syndrome` ও `Max-Q`-এর মতো Failure Mode বুঝেছি।
- [ ] **৳০ হোম এক্সপেরিমেন্ট** সম্পন্ন করেছি।

| পূর্ববর্তী অধ্যায় | মূল সূচিপত্র | পরবর্তী অধ্যায় |
| :--- | :--- | :--- |
| [Lesson 18: Radioactivity, Half-Life ও Carbon Dating](../18-radioactivity-half-life-nuclear-decay-and-medical-imaging/lesson-18-radioactivity-half-life-carbon-dating-and-medical-imaging.md) | [Part-00-Master-Index](https://github.com/MahediIslamNadim/Part-00-Master-Index) | `Lesson 20 (আসছে)` |
