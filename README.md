<div align="center" dir="rtl">

<img src="banner.png" alt="Prodeus — التعريب العربي الكامل" width="100%" />

# 🎮 تعريب لعبة Prodeus الكامل إلى اللغة العربية

**ترجمة عربية شاملة لـ 1,678 نصاً داخل اللعبة مع دمج خط عربي هندسي واضح (Noto Sans Arabic Bold) وأداة تثبيت واستعادة بضغطة واحدة.**

<p align="center">
  <a href="https://store.steampowered.com/app/964800/Prodeus/">
    <img src="https://img.shields.io/badge/Steam-اشترِ_اللعبة_الأصلية-1b2838?style=for-the-badge&logo=steam&logoColor=white" alt="شراء Prodeus من Steam" />
  </a>
  <a href="https://www.prodeusgame.com/">
    <img src="https://img.shields.io/badge/الموقع_الرسمي-ProdeusGame.com-c62828?style=for-the-badge&logo=googlechrome&logoColor=white" alt="الموقع الرسمي للعبة Prodeus" />
  </a>
  <a href="https://www.boundingboxsoftware.com/">
    <img src="https://img.shields.io/badge/المطور-Bounding_Box_Software-263238?style=for-the-badge" alt="موقع المطور" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/النصوص_المترجمة-1,678_نص_(100%25)-2e7d32?style=flat-square" />
  <img src="https://img.shields.io/badge/الخط_العربي-Noto_Sans_Arabic_Bold-1565c0?style=flat-square" />
  <img src="https://img.shields.io/badge/المحرك-Unity_TextMeshPro_SDF-6a1b9a?style=flat-square" />
  <img src="https://img.shields.io/badge/النظام-Windows_10%2F11-0078d4?style=flat-square" />
  <img src="https://img.shields.io/badge/الترخيص-MIT_%2F_OFL_1.1-f57c00?style=flat-square" />
</p>

</div>

---

<div dir="rtl">

## ✨ مميزات التعريب

| الجانب | التفاصيل |
| :--- | :--- |
| **نطاق الترجمة** | ترجمة كاملة لـ **1,678** نصاً تشمل القوائم، الإعدادات، الأسلحة والقدرات، شاشات التحميل، الأدلة التعليمية، أسماء الخرائط ووصفها، سجلات القصة والراديو، اللعب الجماعي، الإنجازات، ومحتوى التوسعة. |
| **الخط العربي** | دمج خط **Noto Sans Arabic Bold** مباشرة داخل محرك **TextMeshPro** مع تهيئة ديناميكية كاملة لأطلس الحروف لضمان وضوح مثالي دون مربعات أو تداخل حروف. |
| **معالجة العربية (RTL)** | تشكيل وربط الحروف وعكس اتجاه القراءة آلياً مع الحفاظ التام على وسوم الألوان والتنسيق (`<color>`, `<br>`, `<sprite>`) ومتغيرات اللعبة. |
| **النسخ الاحتياطي الآمن** | تنشئ أداة التثبيت تلقائياً مجلد `_ArabicBackup` داخل مجلد اللعبة للعودة إلى الإنجليزية الأصلية في أي لحظة بضغطة واحدة. |
| **خلوّ المستودع من ملفات اللعبة** | لا يحتوي المستودع على أي ملفات محمية من اللعبة الأصلية؛ بل يطبّق التعريب محلياً على نسختك القانونية من **Prodeus**. |

---

## 🛒 ادعم المطورين واشترِ اللعبة الأصلية

هذا التعريب هو مشروع مجتمعي غير رسمي ويتطلب امتلاك نسخة أصلية من اللعبة على الحاسب:

- 🎮 **صفحة الشراء على Steam:** [https://store.steampowered.com/app/964800/Prodeus/](https://store.steampowered.com/app/964800/Prodeus/)
- 🌐 **الموقع الرسمي للعبة:** [https://www.prodeusgame.com/](https://www.prodeusgame.com/)
- 🏢 **الموقع الرسمي للمطور (Bounding Box Software):** [https://www.boundingboxsoftware.com/](https://www.boundingboxsoftware.com/)

---

## 📥 طريقة تثبيت التعريب

### المتطلبات قبل البدء
1. نسخة أصلية مثبّتة من لعبة **Prodeus** على نظام Windows (تأكد من إغلاق اللعبة تماماً قبل التثبيت).
2. تثبيت حزمة **[.NET 6.0 SDK](https://dotnet.microsoft.com/download/dotnet/6.0)** (مجانية ورسمية من مايكروسوفت — تُستخدم لمرة واحدة فقط لتشغيل أداة دمج الخط والنصوص).

### خطوات التثبيت (بضغطة واحدة)
1. اضغط على الزر الأخضر **`Code`** أعلى الصفحة ثم اختر **`Download ZIP`** وفك الضغط في أي مجلد على جهازك.
2. شغّل الملف **`Install_Arabic.bat`** بالنقر المزدوج عليه.
3. ستكتشف الأداة مسار تثبيت **Prodeus** تلقائياً (أو يمكنك لصق مسار مجلد اللعبة يدوياً مثل `C:\Program Files (x86)\Steam\steamapps\common\Prodeus`).
4. انتظر **30 إلى 60 ثانية** حتى تنتهي الأداة من:
   - إنشاء نسخة احتياطية آمنة داخل `_ArabicBackup`.
   - تطبيق النصوص العربية الـ **1,678** على ملفي `StreamingAssets` و`AppData` لضمان عدم استبدالها بالتحديثات السحابية.
   - دمج خط **Noto Sans Arabic Bold** وتهيئة أطلس الخطوط داخل `data.unity3d`.
5. عند ظهور رسالة النجاح، شغّل لعبة **Prodeus** واستمتع بها باللغة العربية!

---

## 🔄 استعادة اللغة الإنجليزية الأصلية

في أي وقت تريد فيه إزالة التعريب والعودة إلى النسخة الأصلية، شغّل الملف **`Restore_Original_English.bat`** ليقوم باستعادة جميع الملفات الأصلية فوراً من مجلد `_ArabicBackup` (أو استخدم خيار **Verify integrity of game files** في Steam).

---

## 📂 محتويات المستودع

| الملف | الوظيفة |
| :--- | :--- |
| `Install_Arabic.bat` | أداة التثبيت التلقائية بضغطة واحدة على Windows |
| `Restore_Original_English.bat` | أداة استعادة الملفات الإنجليزية الأصلية بضغطة واحدة |
| `Program.cs` & `ProdeusArabicPatcher.csproj` | الكود المصدري المفتوح لأداة دمج الخط وتطبيق الترجمة |
| `prodeus_ar_shaped_full.json` | قاعدة النصوص العربية المعرّبة والمشكّلة بالكامل (1,678 نصاً) |
| `NotoSansArabic-Bold.ttf` | ملف الخط العربي مفتوح المصدر (ترخيص SIL OFL 1.1) |
| `banner.png` | الغلاف البصري لصفحة المشروع |
| `LICENSE` | رخصة MIT للبرمجيات والترجمة |

---

## ⚖️ إخلاء مسؤولية قانونية

- جميع حقوق لعبة **Prodeus** وعلامتها التجارية وأصولها محفوظة للمطور **Bounding Box Software** والناشر **Humble Games**.
- هذا المشروع جهد مجتمعي غير رسمي للتعريب، ولا يحتوي على أي ملفات تنفيذية أو أصول محمية من اللعبة.

</div>
