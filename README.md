<div dir="rtl" align="center">

# تعريب Echoes of Mystralia — أصداء ميستراليا

تعريب عربي كامل لِـ Echoes of Mystralia (Steam): القوائم والحوارات والأسماء والوصوف بالعربية، مع خط Fira Sans معدّل بحروف عربية كاملة واتجاه صحيح.

![الإصدار](https://img.shields.io/github/v/release/yumorgan34-netizen/Echoes-of-Mystralia-Arabic?style=flat-square&label=version&color=2ea44f)
![المنصة](https://img.shields.io/badge/platform-Windows-0b6fc2?style=flat-square)
![السعر](https://img.shields.io/badge/price-free-2ea44f?style=flat-square)

[**⬇️ تحميل التعريب v1.0**](https://github.com/yumorgan34-netizen/Echoes-of-Mystralia-Arabic/releases/latest) · [سجل الإصدارات](https://github.com/yumorgan34-netizen/Echoes-of-Mystralia-Arabic/releases) · [الإبلاغ عن مشكلة](https://github.com/yumorgan34-netizen/Echoes-of-Mystralia-Arabic/issues/new) · [ملاحظات الحقوق](NOTICE.md)

</div>

<div dir="rtl">

## عن التعريب

رحلة عبر **ميستراليا** بين الغابات والقرى والأطلال، والحوارات والقرارات في كل مكان. التعريب يغطّي **7,669 نصًا فريدًا** في 20 جدول نصوص و13 قاعدة حوارات، مع 54 اسم شخصية و6 خطوط معدّلة بحروف عربية، وتظهر العربية مباشرة من قائمة اللغات باسم **«العربية»**.

| | | |
|---|---|---|
| **اللعبة** | Echoes of Mystralia |
| **المعرّف على Steam** | [974480](https://store.steampowered.com/app/974480) |
| **المنصة** | Steam · Windows |
| **الإصدار** | v1.0 — 2026-12-26 |
| **نسخة اللعبة المختبرة** | Steam (2026-12) — Unity 2022.3.62f3 IL2CPP |
| **حجم الحزمة** | 257.6 م.ب |
| **صيغة التوزيع** | حزمة ZIP — لانشر + ملفات ترجمة |

## ما الذي يشمله

- القوائم الرئيسية والإعدادات ورسائل اللعب والعناصر والمهارات والتعويذات والوصوف.
- الحوارات والمهام والسرد وأسماء الشخصيات والأماكن.
- خط Fira Sans بحروف عربية مشكّلة داخل اللعبة، واتجاه صحيح للعربية.
- لقطة اللانشر (من داخل الحزمة):

<table>
<tr>
<td align="center" width="100%"><a href="docs/screenshots/01-launcher.png"><img src="docs/screenshots/01-launcher.png" width="720"></a><br><sub>واجهة اللانشر — الإصدار 1.0</sub></td>
</tr>
</table>

## قبل التثبيت

- نسخة أصلية من **Echoes of Mystralia** على Steam (رقم اللعبة 974480) — Windows.
- إغلاق اللعبة تمامًا قبل التثبيت.
- ملفات اللعبة الأصلية يجب أن تكون غير معدّلة.
- أزل أي تعريب أو تعديل سابق يغيّر ملفات البيانات قبل التثبيت.

## التثبيت

1. نزّل الحزمة `Echoes_of_Mystralia_Arabic_v1.0.zip` وفك ضغطها في مجلد فارغ.
2. شغّل `EchoesOfMystraliaArabic.exe` — يمكنك تجربته بلا تثبيت عبر زر المعاينة، أو الضغط مباشرة على **«ثبّت التعريب»**.
3. تأكّد من مجلد اللعبة (يُكتشف تلقائيًا من Steam عادةً)، وإن لم يظهر اضغط **«استعراض»**.
4. بعد التثبيت، شغّل اللعبة من Steam ثم: **الإعدادات ← اللغة ← «العربية»**.
5. إن ظهرت رسالة عن ملفات ناقصة: Steam ← خصائص اللعبة ← الملفات المثبّتة ← **التحقق من سلامة ملفات اللعبة**، ثم أعد التثبيت.

بديل بسطر الأوامر من داخل مجلد الحزمة:

```bat
EchoesOfMystraliaArabic.exe --install --dir "مسار مجلد اللعبة"
EchoesOfMystraliaArabic.exe --check   --dir "مسار مجلد اللعبة"
```

البرنامج لا يحتاج Python ولا اتصالًا بالإنترنت. يتحقق من ملفات اللعبة، ويحفظ نسخة أصلية من كل ملف يستبدله، ثم يثبّت التعريب. ملفات الحفظ وتقدم اللاعب لا تُلمس.

> **ملاحظة الأداء:** التثبيت ينسخ نحو 250 م.ب وقد يحتاج دقيقة أو دقيقتين. أول تشغيل بعد التثبيت قد يكون أبطأ قليلًا لأن اللعبة تعيد فتح حزم البيانات المعدّلة.

## الإزالة والاستعادة

1. أغلق اللعبة.
2. شغّل `EchoesOfMystraliaArabic.exe` واضغط **«أزل التعريب»**، أو نفّذ:

```bat
EchoesOfMystraliaArabic.exe --uninstall --dir "مسار مجلد اللعبة"
```

3. تعيد الإزالة الملفات الأصلية الأربعة من النسخة الاحتياطية وتترك ملفات الحفظ كما هي.
4. بديل دائم: Steam ← خصائص اللعبة ← الملفات المثبتة ← **التحقق من سلامة ملفات اللعبة**.

> النسخة الاحتياطية تُحفظ في `%LOCALAPPDATA%\UglaMystraliaArabic`، وتُستعاد تلقائيًا عند الإزالة.

## التحقق من الحزمة

```bat
certutil -hashfile Echoes_of_Mystralia_Arabic_v1.0.zip SHA256
```

البصمة الصحيحة في `SHA256SUMS.txt`:

`c8315d9ad5f5786ce56d3de0c3a00307b8afdb7de9601f69f9328bc1fb0348f7`

## لقطات

- `docs/screenshots/01-launcher.png` — واجهة اللانشر.

## حدود التعريب

- **خانة اللغة:** اللعبة لا تحتوي خانة عربية أصلًا؛ يستخدم التعريب خانة اللغة الروسية (`ru-ru`) ويعرض اسمها في الإعدادات باسم **«العربية»**. لذلك اختر «العربية» من قائمة اللغة.
- **الصوت:** الحوار الصوتي يبقى بالإنجليزية؛ التعريب للنصوص والواجهة فقط.
- **الصور:** النصوص المطبوخة داخل الصور لا تتغير؛ التعريب يغطي النصوص داخل ملفات اللعبة.
- **فخ بصري بسيط معروف:** في بعض تلميحات التعويذات التي تحتوي أيقونات داخل السطر قد يظهر ترتيب الأيقونة/الرقم معكوسًا أحيانًا بسبب تشكيل الاتجاه من اليمين لليسار؛ النص نفسه عربي.
- الترجمة غير رسمية، أُعدّت لهذه اللعبة وحدها؛ وأي تحديث من المطوّر قد يحتاج نسخة جديدة.
- صفحة التعريب لا تقدّم دعمًا لأي نسخة مقرصنة.

## سجل التغييرات

### v1.0 — 2026-12-26

- الإصدار الأول: تعريب 7,669 نصًا فريدًا في 20 جدول نصوص و13 قاعدة حوارات + 54 اسم شخصية.
- خط Fira Sans معدّل بحروف عربية كاملة (6 خطوط)، وعرض «العربية» في قائمة اللغات.
- فحص جودة خفيف: توحيد أسماء الأعلام (أريميد، نيسيت، لوسيامي، جوانيس، فلغور، فولغوريا، زيا، الخالدة…) وتصحيح 130 وحدة (أسماء وأرقام عربية/غربية موحّدة وأخطاء إملائية ظاهرة).
- لانشر مستقل: تثبيت/إزالة/فحص مع نسخة احتياطية واستعادة، ومعاينة للواجهة.

## الاعتمادات والحقوق

- **اللعبة:** Echoes of Mystralia — تطوير Borealys Games، نشر Borealys Games.
- **القناة:** The Missing Level — ألعبني بالعربي · [يوتيوب](https://www.youtube.com/@TheMissingLevel) · [ريديت](https://www.reddit.com/user/playonarabic/)
- **التوزيع:** مجاني، ويُمنع بيعه أو الانتفاع منه ماديًا.
- **البلاغات:** Issues في المستودع

> [!NOTE]
> أسماء اللعبة وشعارها وأصولها ملك لأصحابها وناشريها. هذا المستودع يوزّع ملفات ترجمة من إنتاجنا فقط،
> ولا يحتوي أي أصل من أصول اللعبة. التفاصيل في [NOTICE.md](NOTICE.md).

</div>

---

## English

An Arabic localization for Echoes of Mystralia (Steam AppID 974480): menus, HUD, dialogue, quests, items, spells, descriptions and character names in Arabic, with 7,669 unique strings, 54 character names and six modified Fira Sans fonts with full Arabic glyphs.

Install: close the game, unzip `Echoes_of_Mystralia_Arabic_v1.0.zip`, run `EchoesOfMystraliaArabic.exe`, confirm the game folder and press **ثبّت التعريب** (install). Then open the game and choose **العربية** in Settings → Language. Uninstall from the same tool (restores original files) or verify game files in Steam.

The game has no native Arabic slot; the localization uses the Russian slot (`ru-ru`) and relabels it **العربية** in the language list. Voice-over stays English. Save files are never touched.
This pack contains translation files only — no game assets. The game and its assets belong to their owners.
