# LAB 61 — Electric Vehicle, Battery & Charging Engineering Lab
# مختبر هندسة المركبات الكهربائية والبطاريات والشحن

**المطور مرتضى / Developer Mortada · Developer: MURTAZA**
MURTAZA ENGINEERING & TECHNOLOGY LABS

- Preview / المعاينة: https://murtaza-omr.github.io/lab-electric-vehicle-battery-charging/
- Unified labs platform / المنصة الموحدة: https://murtaza-omr.github.io/murtaza-engineering-labs/
- Mortada Platform / منصة المطور مرتضى: https://murtaza-omr.github.io/
- Repository / المستودع: https://github.com/Murtaza-omr/lab-electric-vehicle-battery-charging

## English

An interactive, bilingual (Arabic RTL / English) university lab that computes for real in your browser:

1. **Battery pack sizing** — nominal cell V/Ah and series/parallel counts → pack V, Ah, kWh, cell count, mass with a labelled overhead factor, specific energy Wh/kg, C-rate at a given power, usable kWh inside an SOC window. Defaults: 96S46P of 3.7 V/5 Ah cells → 355.2 V, 81.70 kWh, 65.36 kWh usable (10–90% SOC).
2. **Range & consumption** — direct Wh/km or a labelled simplified steady-speed road load (rolling + aero + grade, drivetrain efficiency, auxiliaries); range, kWh/100 km, cost/100 km and CO₂ g/km from your price and grid factor. Defaults: 160 Wh/km → 408 km, $2.40/100 km, 64 g/km.
3. **Motor & performance (simplified, labelled)** — wheel torque, tractive force, top-speed estimate from power vs road-load balance (bisection), labelled simplified 0–100 km/h integration, low-speed gradeability.
4. **Charging** — energy added, constant-power time and a labelled simplified CC–CV taper estimate (full power to 80% SOC, linear taper to 25% at 100%), average C-rate, charge cost, range km added per hour. Defaults: 150 kW, 10→90% SOC → 0.48 h tapered.
5. **Thermal (simplified lumped, labelled)** — I²R Joule heat, steady ΔT = Q/hA and a lumped-capacitance transient curve. Not a thermal design or safety tool.
6. **Degradation (empirical simplified, labelled)** — equivalent full cycles with your fade coefficient plus simplified Arrhenius-style calendar aging vs temperature/SOC → estimated SOH. Not a life prediction or warranty.
7. **Regenerative braking** — kinetic-energy recovery per stop with your regen efficiency and brake-blending share, stops per kWh, descent potential-energy recovery.
8. **Strict drive-cycle CSV** — `time_s,speed_kmh` with optional `elevation_m`; strict rejection (non-increasing time, out-of-range speed, non-numeric/formula cells, blank lines, wrong columns, >5000 rows) with line numbers and no silent normalization; trapezoidal distance and a labelled road-load model energy estimate (not a measurement). Labelled synthetic sample included.

A live 14-indicator dashboard with animated charts sits at the top, and Sabouna AI answers questions about your current data locally (general questions go to the Sabouna assistant endpoint; no API key is ever requested; battery-building/BMS-bypass questions are refused locally). CSV/JSON export carries units and a labelled source per row.

**Honest limits:** educational only — not battery/BMS/charging design, not safety certification, and no substitute for a qualified engineer, manufacturer documents or standards. No instructions for building/modifying battery packs or bypassing protection systems. Every simplified model is labelled in place; see `docs/MODEL_NOTES.md`.

### How to use
1. Open the preview link; the labelled synthetic CSV sample loads with the dashboard.
2. Edit any input — all 14 indicators and the charts recompute immediately (no calculate button).
3. Work through sections 1–7, or paste/import your own strict CSV in section 8 and press Analyze.
4. Export CSV/JSON (units + labelled source) from the dashboard; ask Sabouna AI about the current range, charge time or SOH.

## العربية

مختبر جامعي تفاعلي ثنائي اللغة (عربي RTL / إنجليزي) يحسب حقيقياً في متصفحك:

1. **تحجيم حزمة البطارية** — جهد وسعة الخلية الاسميان وعدد التوالي/التوازي ← جهد الحزمة وسعتها وطاقتها وعدد الخلايا وكتلتها بعامل عبء موسوم، طاقة نوعية Wh/kg، معدل C عند قدرة معطاة، وطاقة قابلة للاستخدام ضمن نافذة SOC. افتراضياً: 96S46P من خلايا 3.7V/5Ah ← ‏355.2V و81.70kWh وقابلة للاستخدام 65.36kWh ‏(SOC ‏10–90%).
2. **المدى والاستهلاك** — Wh/km مباشر أو حمل طريق بسرعة ثابتة مبسّط موسوم (تدحرج + هواء + ميل، كفاءة دفع، أحمال مساعدة)؛ مدى وkWh/100km وكلفة/100km وCO₂ g/km بسعرك وعامل شبكتك. افتراضياً: 160Wh/km ← مدى 408km وكلفة $2.40/100km و64g/km.
3. **المحرك والأداء (مبسّط موسوم)** — عزم عجلة وقوة جر وسرعة قصوى تقديرية من توازن القدرة مع حمل الطريق (تنصيف) وزمن 0–100 بتكامل مبسّط موسوم وقابلية صعود عند سرعة واطئة.
4. **الشحن** — طاقة مضافة وزمن قدرة ثابتة وزمن تناقص CC–CV مبسّط موسوم (قدرة كاملة حتى 80% SOC ثم تناقص خطي إلى 25% عند 100%) ومتوسط C وكلفة شحنة وكم مدى بالساعة. افتراضياً: 150kW من 10 إلى 90% SOC ← ‏0.48 ساعة بالتناقص.
5. **الحرارة (مجمّع مبسّط موسوم)** — حرارة جول I²R وΔT مستقر = Q/hA ومنحنى عابر بسعة مجمّعة. ليس تصميماً حرارياً ولا أداة سلامة.
6. **التدهور (تجريبي مبسّط موسوم)** — دورات مكافئة كاملة بمعامل فقد تدخله زائد شيخوخة تقويمية بأسلوب أرينيوس مبسّط مقابل الحرارة/SOC ← SOH تقديري. ليس تنبؤ عمر ولا ضماناً.
7. **الكبح الاسترجاعي** — استرجاع طاقة حركية لكل توقف بكفاءة استرجاع وحصة مزج تدخلهما، توقفات لكل kWh، واسترجاع طاقة وضع النزول.
8. **CSV دورة قيادة صارم** — `time_s,speed_kmh` مع `elevation_m` اختيارياً؛ رفض صارم (زمن غير متزايد، سرعة خارج النطاق، خلايا غير رقمية/معادلات، سطور فارغة، أعمدة خاطئة، أكثر من 5000 صف) برقم السطر وبلا تطبيع صامت؛ مسافة شبه منحرف وطاقة تقدير نموذج حمل طريق موسوم (ليست قياساً). عيّنة اصطناعية موسومة مضمّنة.

لوحة حية بـ14 مؤشراً ورسوم متحركة في الصدارة، وصابونة AI تجيب عن أسئلة بياناتك الحالية محلياً (الأسئلة العامة تذهب لنقطة مساعد صابونة؛ لا يُطلب مفتاح API أبداً؛ أسئلة بناء البطاريات/تجاوز BMS تُرفض محلياً). تصدير CSV/JSON بالوحدات ومصدر موسوم لكل صف.

**حدود صريحة:** تعليمي فقط — ليس تصميم بطارية/BMS/شحن ولا اعتماد سلامة ولا بديلاً عن مهندس مؤهل أو وثائق مصنّع أو معايير. لا تعليمات لبناء/تعديل حزم بطاريات أو تجاوز أنظمة الحماية. كل نموذج مبسّط موسوم في مكانه؛ انظر `docs/MODEL_NOTES.md`.

### طريقة الاستخدام
1. افتح رابط المعاينة؛ تُحمَّل عيّنة CSV الاصطناعية الموسومة مع اللوحة.
2. عدّل أي مدخل — تُعاد حسابات المؤشرات الـ14 والرسوم فوراً (بلا زر حساب).
3. اعمل في الأقسام 1–7، أو الصق/استورد CSV صارماً خاصاً بك في القسم 8 واضغط تحليل.
4. صدّر CSV/JSON (بالوحدات والمصدر الموسوم) من اللوحة؛ واسأل صابونة AI عن المدى الحالي أو زمن الشحن أو SOH.

## Equations & limits / المعادلات والحدود
Full equations, references and model limits are documented in the page itself and in `docs/MODEL_NOTES.md` and `docs/REFERENCES.md`.
المعادلات والمراجع وحدود النموذج الكاملة موثقة في الصفحة نفسها وفي `docs/MODEL_NOTES.md` و`docs/REFERENCES.md`.

## Contact / تواصل
📸 Instagram [@hd34](https://instagram.com/hd34) · 📞 [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

المطور مرتضى / Developer Mortada · Developer: MURTAZA
