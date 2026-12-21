# مخطّط مهمات التصوير المساحي بالمسيّرات | Drone Photogrammetry Mission Planner

**المبرمج مرتضى / Programmer Mortada** · هندسة طائرات مسيّرة / Drone Engineering

▶️ المعاينة / Live preview: https://murtaza-omr.github.io/drone-photogrammetry-mission-planner/
💻 المستودع / Repository: https://github.com/Murtaza-omr/drone-photogrammetry-mission-planner
🌐 منصة المبرمج مرتضى / Mortada Platform: https://murtaza-omr.github.io/

## الوصف (عربي)
مخطّط حقيقي لمهمات التصوير المساحي (الفوتوغرامتري) بالمسيّرات — من أدوات تخطيط المسح الجوي المنتشرة في أمريكا وأوروبا والنادر بالعربية. اختر حساس كاميرتك من قيم جاهزة حقيقية (Full-frame، APS-C، 4/3″، 1-inch، 1/2.3″) أو أدخل أبعاداً مخصصة، ثم أدخل الارتفاع والتداخل الأمامي والجانبي ومساحة المسح والسرعة والبطارية والرياح والغالق وRTK ونقاط التحكم، فيحسب المخطّط محلياً بالكامل وبمعادلات معروضة: GSD، بصمة الصورة، التقدّم بين الصور، تباعد الخطوط، عدد خطوط الطيران والصور، مسافة الطيران، زمن الطيران مع خصم الرياح والالتفافات، البطاريات المطلوبة، معدل التغطية هكتار/ساعة، ضبابية الحركة بالبكسل، فاصل التصوير المطلوب مقابل قدرة الكاميرا، حجم البيانات، ودقة أفقية/عمودية تقديرية بنموذج معلن الفرضيات (تقدير تخطيطي لا ضمان). يتضمن لوحة تحكم بارزة من 8 مؤشرات متحركة، خريطة علوية SVG بخطوط ذهاب وإياب وبصمات صور ومسيّرة متحركة على المسار المحسوب، حلّال ارتفاع لهدف GSD، مسح ارتفاع يقارن 30–150م، تحذيرات حقيقية (تداخل ناقص، ضبابية، فاصل أسرع من الكاميرا، ارتفاع فوق 120م، بطاريات متعددة، GSD أخشن من الهدف)، حفظ خطط مسماة، وتصدير JSON/CSV ونسخ ملخص. مساعد صابونة AI داخل المشروع يجيب عن أسئلة GSD والتداخل وخطتك الحالية من بياناتك الحية. ثنائي اللغة عربي RTL / إنجليزي LTR.

## Description (English)
A real drone photogrammetry (aerial survey) mission planner — the kind of survey-planning tool common in the US and Europe and rare in Arabic. Pick your camera sensor from real presets (Full-frame, APS-C, 4/3″, 1-inch, 1/2.3″) or enter custom dimensions, then set altitude, front/side overlap, survey area, speed, battery, wind, shutter, RTK and GCP count. The planner computes fully locally with disclosed formulas: GSD, photo footprint, photo advance, line spacing, flight lines and photo count, flight distance, flight time with wind derate and turnarounds, batteries needed, coverage rate in ha/hour, motion blur in pixels, required photo interval vs camera capability, data volume, and estimated horizontal/vertical accuracy from a disclosed-assumption model (planning estimate, not a guarantee). It includes a prominent animated 8-KPI dashboard, a top-down SVG map with boustrophedon lines, photo footprints and a drone moving along the computed path, a target-GSD altitude solver, an altitude sweep comparing 30–150 m, real warnings (low overlap, blur, interval faster than the camera, altitude over 120 m, multiple batteries, GSD coarser than target), named plan saving, and JSON/CSV export plus copy-summary. The Sabouna AI assistant inside answers GSD, overlap and live-plan questions from your data. Fully bilingual Arabic RTL / English LTR.

## طريقة الاستخدام (عربي)
1. اختر حساس كاميرتك الجاهز، أو عدّل أبعاد الحساس ودقة الصورة والبعد البؤري لقيم كاميرتك الفعلية (يتحول الاختيار إلى «مخصص»).
2. أدخل ارتفاع الطيران فوق الأرض، التداخل الأمامي والجانبي (الشائع 75٪/65٪)، طول منطقة المسح وعرضها، السرعة الأرضية، دقائق البطارية القابلة للاستخدام، ثواني الالتفاف، خصم الرياح، سرعة الغالق، أقل فاصل تصوير لكاميرتك، حجم الصورة، وحالة RTK وعدد نقاط التحكم.
3. راقب لوحة التحكم والخريطة العلوية والتحذيرات — كل شيء يتحدث فوراً من أرقامك.
4. لهدف دقة معين: أدخل GSD المستهدف واضغط «احسب الارتفاع وطبّقه».
5. قارن بدائل الارتفاع في مسح الارتفاع قبل أن تقرر.
6. احفظ خطتك باسم، وصدّر JSON/CSV أو انسخ الملخص لمشاركته مع فريقك.
7. اسأل صابونة AI (الكرة الحمراء) عن خطتك الحالية أو معنى GSD والتداخل.
8. قبل الطيران: تحقق من قوانين بلدك وحدود الارتفاع وتصاريح المسح، ومن دليل طائرتك وكاميرتك.

## How to use (English)
1. Pick your camera sensor preset, or edit sensor size, image resolution and focal length to your camera's actual values (the preset switches to Custom).
2. Enter altitude AGL, front/side overlap (75%/65% is typical), survey length and width, ground speed, usable battery minutes, turnaround seconds, wind derate, shutter speed, your camera's minimum photo interval, MB per photo, RTK state and GCP count.
3. Watch the dashboard, top-down map and warnings — everything updates instantly from your numbers.
4. For a target resolution: enter the target GSD and press "Compute & apply altitude".
5. Compare altitude options in the altitude sweep before deciding.
6. Save your plan by name, export JSON/CSV, or copy the summary to share with your team.
7. Ask Sabouna AI (the red ball) about your current plan or what GSD and overlap mean.
8. Before flying: check your country's drone laws, altitude limits and survey permits, plus your aircraft and camera manuals.

## المعادلات / Formulas
- بصمة الصورة / Footprint = sensor (mm) × altitude (m) ÷ focal (mm) → m
- GSD (cm/px) = sensorW × altitude × 100 ÷ (focal × imageW)
- التقدّم / Advance = footprint length × (1 − front overlap) · تباعد الخطوط / Spacing = footprint width × (1 − side overlap)
- خطوط وصور / Lines & photos: first line/photo covers the full footprint, each extra adds spacing/advance (ceiling)
- المسافة / Distance = lines × length + (lines − 1) × spacing (turn arcs excluded)
- الزمن / Time = distance ÷ (speed × (1 − wind derate)) + (lines − 1) × turnaround
- البطاريات / Batteries = ceil(flight minutes ÷ usable battery minutes)
- ضبابية الحركة / Motion blur (px) = speed × shutter time ÷ along-track GSD
- فاصل التصوير / Photo interval = advance ÷ speed · حجم البيانات / Data = photos × MB ÷ 1000 (decimal GB)
- الدقة / Accuracy: disclosed planning model — RTK + ≥3 GCP: H 0.8–1.5×GSD, V 1.5–2.5×GSD; RTK alone or ≥5 GCP: 1–2× / 2–3×; 1–4 GCP: 1.5–3× / 3–5×; neither: GNSS-limited ≈1.5–3 m H, 3–6 m V. Estimate only, not a guarantee.

## التواصل / Contact
- Instagram: [@hd34](https://instagram.com/hd34)
- Phone: [+17633422732](tel:+17633422732) · [+447576061496](tel:+447576061496)

**المبرمج مرتضى / Programmer Mortada**
