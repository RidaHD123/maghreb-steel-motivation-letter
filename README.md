# موقع رسالة التحفيز — رضا حمادة

موقع تعريفي بلغة واحدة من 7 لغات (العربية، الفرنسية، الإنجليزية، الألمانية، النرويجية، الهولندية/الفلامنكية، الإسبانية)، مبني بملف واحد `index.html` (بدون أي أدوات بناء أو تبعيات) — جاهز مباشرة للنشر على GitHub Pages.

## المحتوى
- `index.html` — الموقع كاملاً (HTML + CSS + JavaScript في ملف واحد).
- مبدّل لغات في الأعلى، مع اتجاه RTL تلقائي عند اختيار العربية.
- تصميم بطابع "غرفة تحكم صناعية" (HMI) يعكس خلفيتك في الأتمتة والموثوقية.

## طريقة النشر على GitHub Pages (خطوة بخطوة)

1. أنشئ مستودعًا (Repository) جديدًا على GitHub، مثلاً باسم `rida-hamada-portfolio`.
2. ارفع ملف `index.html` (وهذا الملف `README.md` إن أردت) إلى جذر المستودع (root)، إما عبر السحب والإفلات في واجهة GitHub، أو عبر الأوامر التالية:

```bash
git init
git add index.html README.md
git commit -m "Initial site"
git branch -M main
git remote add origin https://github.com/USERNAME/rida-hamada-portfolio.git
git push -u origin main
```

3. في المستودع، اذهب إلى **Settings → Pages**.
4. تحت **Build and deployment**، اختر **Deploy from a branch**.
5. اختر الفرع **main** والمجلد **/(root)**، ثم اضغط **Save**.
6. بعد دقيقة أو دقيقتين، سيصبح الموقع متاحًا على الرابط:
   `https://USERNAME.github.io/rida-hamada-portfolio/`

## ملاحظات
- لا حاجة لأي خطوة بناء (build step) — الملف يعمل كما هو.
- إذا أردت ربط اسم نطاق خاص بك (Custom Domain)، أضف ملف `CNAME` يحتوي على اسم النطاق، ثم فعّله من نفس صفحة **Settings → Pages**.
- لتعديل النصوص لاحقًا، افتح `index.html` وابحث عن الكائن `const DATA = {...}` في نهاية الملف؛ كل لغة لها قسم منفصل (`fr`, `en`, `de`, `no`, `nl`, `es`, `ar`) يمكنك تعديله مباشرة.
