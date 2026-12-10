# مسارات الذكاء العاطفي — نسخة GitHub Pages

تطبيق ويب ثابت فيه المسارات الستة والـ١٢٠ نشاطًا. يفتح على الموبايل والكمبيوتر، ويشتغل بلا إنترنت بعد أول زيارة، ويحفظ التقدّم في متصفح الجهاز.

## الملفات ومساراتها

| الملف اللي وصلك | مكانه في المشروع |
| --- | --- |
| 1-index.html.txt | `index.html` |
| 2-style.css.txt | `assets/style.css` |
| 3-manifest.webmanifest.txt | `manifest.webmanifest` |
| 4-sw.js.txt | `sw.js` |
| 5-icon.svg.txt | `icon.svg` |
| 6-fonts.css.txt | `fonts/fonts.css` |
| 7-data-1.js.txt | `assets/data-1.js` |
| 8-data-2.js.txt | `assets/data-2.js` |
| 9-data-3.js.txt | `assets/data-3.js` |
| 10-data-4.js.txt | `assets/data-4.js` |
| 11-app.js.txt | `assets/app.js` |
| 12-README.md.txt | `README.md` |

لازم الأسماء والمسارات تفضل زي ما هي بالظبط، لأن `index.html` بيشير ليهم.

## الخطوات من الموبايل

1. نزّل تطبيق **GitHub** من المتجر، أو افتح `github.com` من المتصفح، واعمل حساب بإيميلك.
2. من علامة **+** فوق: **New repository**.
3. الاسم: `eq-paths`، واختار **Public**، وبعدين **Create repository**.
4. لكل ملف من الملفات اللي وصلك:
   - **Add file** → **Create new file**
   - في خانة الاسم اكتب المسار اللي في الجدول فوق بالظبط (لو فيه `/` هو هيعمل المجلد لوحده)
   - الصق محتوى الملف كله
   - **Commit changes** → **Commit changes**
5. بعد ما تخلص كل الملفات: **Settings** → **Pages** → تحت **Source** اختار **Deploy from a branch** → **Branch**: `main` → **Folder**: `/ (root)` → **Save**.
6. استنى دقيقة، والرابط هيبقى: `https://<اسم-حسابك>.github.io/eq-paths/`

أول فتحة محتاجة إنترنت. بعد كده الصفحة بتتخزن على الجهاز وتفتح أوفلاين.

## خطوة الخط (Almarai)

1. افتح `fonts.google.com` وابحث عن **Almarai**.
2. **Get font** → **Download all**، وفك ضغط الملف.
3. من صفحة المستودع: **Add file** → **Upload files**، وارفع التلات ملفات دول جوه مجلد `fonts`:
   - `Almarai-Regular.ttf`
   - `Almarai-Bold.ttf`
   - `Almarai-ExtraBold.ttf`
4. لو أسماء الملفات عندك مختلفة، أعد تسميتها بالظبط كده.
5. لو الخط مش موجود، التطبيق بيشتغل عادي بخط الجهاز العربي، بس مش هيبان بتخن Almarai.

## الحفظ

- التقدّم والملاحظات وتسجيل اليوم واختيار «بطل / بطلة» بيتحفظوا في `localStorage` على نفس المتصفح ونفس الجهاز.
- مسح بيانات الموقع من إعدادات المتصفح بيمسح التقدّم.

## لو عدّلت حاجة بعدين

- عدّل الملف اللي عايزه وارفعه من جديد.
- ولو غيّرت أي ملف من الملفات المخزّنة، غيّر رقم النسخة في أول `sw.js`:
  `var CACHE = 'eq-paths-v1';` → `'eq-paths-v2'`، عشان المتصفح ينزّل النسخة الجديدة.
