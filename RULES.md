<div dir="rtl">

# ملف القواعد — كيف أحدّثه؟

التطبيق يقرأ الملف [`rules/fetch-rules.json`](rules/fetch-rules.json) **فقط** لما يفشل في جلب رابط.
إذا تغيّر موقع وصار التطبيق ما يجيب محتواه، تقدر تضيف أو تعدّل قاعدة هنا، والجوالات تاخذها بدون تحديث للتطبيق (خلال ٦ ساعات تقريباً، وأول ما يفشل جلب رابط من ذاك الموقع).
إذا الملف فيه خطأ أو ما وصل له التطبيق، يكمّل التطبيق بطرقه العادية بدون أي رسالة.

## التعديل من الجوال

1. افتح المستودع في المتصفح: `github.com/hani-sul/BookmarkHub` (وأنت مسجّل دخول).
2. ادخل مجلد **rules** ثم الملف **fetch-rules.json**.
3. اضغط القلم ✏️ (Edit). إذا ما ظهر، اختر «Desktop site» من قائمة المتصفح.
4. عدّل، ثم اضغط **Commit changes** ثم **Commit changes** مرة ثانية.
5. غيّر رقم `"updated"` لتاريخ اليوم (مو ضروري، بس يساعدك تتذكر).

> ⚠️ انتبه للفواصل `,` والأقواس `{ }` `[ ]` وعلامات التنصيص `" "`. خطأ صغير يخلي التطبيق يتجاهل الملف كله (ما يخرب شي، بس ما يستفيد منه).
> تقدر تتأكد إن الملف سليم بلصقه في أي موقع «JSON validator».

## شكل القاعدة

```json
{
  "name": "اسم الموقع (للتذكير فقط)",
  "hosts": ["example.com"],
  "via": "browser",
  "fields": {
    "title": ["meta:og:title", "css:h1"],
    "text":  ["css:article"],
    "images": ["meta:og:image"]
  }
}
```

| الخانة | معناها |
|---|---|
| `hosts` | أسماء المواقع اللي تنطبق عليها القاعدة (بدون www). |
| `via` | `plain` = طلب عادي (أسرع)، `browser` = المتصفح المخفي (للمواقع اللي تحتاج جافاسكربت). |
| `url` | (اختياري) عنوان ثاني نفتحه بدل الرابط. يقبل: `{url}` `{host}` `{path}` `{last}` `{id}`. لازم يبدأ بـ `https://`. |
| `userAgent` | (اختياري) `browser` أو `desktop` أو `bot`. |
| `format` | (اختياري) `html` (الافتراضي) أو `json`. |
| `contentType` | (اختياري) `ARTICLE` أو `POST` أو `IMAGE` أو `VIDEO`. |
| `fields` | وين تلقى كل معلومة. لكل خانة أكثر من طريقة، ويُستخدم أول واحد ينجح. |

**الخانات:** `title` العنوان · `text` النص · `images` الصور · `video` الفيديو · `author` الكاتب · `avatar` صورة الحساب · `thumbnail` الصورة المصغرة · `site` اسم الموقع · `icon` شعار الموقع · `price` السعر · `rating` التقييم.

**طرق البحث:**

| الطريقة | مثال | معناها |
|---|---|---|
| `meta:` | `meta:og:title` | قيمة وسم meta بهذا الاسم. |
| `css:` | `css:h1` أو `css:img.main@src` | عنصر في الصفحة. `@` تاخذ خاصية بدل النص. |
| `regex:` | `regex:"price":"([^"]+)"` | نمط بحث؛ ياخذ أول قوس. |
| `json:` | `json:data.items.*.title` | مسار داخل JSON (`*` = كل العناصر). |

> القواعد بيانات فقط: ما تقدر تشغّل أي كود داخل التطبيق، فهي آمنة.
> لا تحط في هذا الملف أي مفتاح أو كلمة سر أبداً — المستودع عام.

</div>

---

# Rules file — how to update it

The app reads [`rules/fetch-rules.json`](rules/fetch-rules.json) **only** when fetching a link fails. Edit it on github.com (pencil ✏️ → Commit changes); phones pick it up within about 6 hours, the next time a fetch from that site fails. If the file is broken or unreachable, the app silently carries on with its own methods.

Each rule has `hosts`, optional `url` (https only, with `{url}` `{host}` `{path}` `{last}` `{id}`), `userAgent` (`browser`/`desktop`/`bot`), `via` (`plain`/`browser`), `format` (`html`/`json`), `contentType`, and `fields` — each field is a list of specs tried in order: `meta:NAME`, `css:SELECTOR[@attr]`, `regex:PATTERN` (group 1), `json:a.b.*.c`.

Rules are data only and cannot run code in the app. Never put a key or password in this file — the repository is public.
