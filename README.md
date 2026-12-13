# استودیوی شیشه — Glass Studio

ابزار طراحی UI فارسی و راست‌چین با اصول Liquid Glass سایت [glasscn.app](https://glasscn.app/)؛
پیاده‌سازی اوریجینال از مدل مستند آن، بدون کپی سورس.

**نسخه‌ی زنده:** https://magnetitedev.github.io/glass-studio/

## چی کار می‌کند؟

سه قدم ساده:

1. **ظاهر انتخاب کن** — کارت‌های ظاهر آماده (اقیانوس آرام، غروب گرم، نعنایی، تیره‌ی مینیمال…) یا شانسی.
2. **تنظیمش کن** — شش اسلایدر بزرگ و ساده: رنگ اصلی، بلور، شفافیت، گردی گوشه، سرعت حرکت، اندازه‌ی کنترل‌ها؛ به‌علاوه‌ی روشن/تیره و پس‌زمینه. پیش‌نمایش زنده با هر تغییر حرکت می‌کند.
3. **کد رو بگیر** — خروجی قابل کپی برای سایت معمولی (CSS)، برای React و shadcn، و دستور نصب کامپوننت‌ها.

پشت بخش «تنظیمات پیشرفته» همه‌ی تنظیمات ریز هم هست: حدود ۶۰ توکن در گروه‌های
Material و Liquid و Rim & Depth و Shape و Motion و Type، ۱۳ پالت + پالت سفارشی،
۷ متریال، ۴ فرم، ۴ موشن، ۸ تایپ، پریست شخصی و ایمپورت/اکسپورت JSON.

## کامپوننت‌ها

کاتالوگ هر ۸۷ کامپوننت وب + ۷ بلاک glasscn در ۸ گروه، با جستجو و دموی زنده.
روی هر کامپوننت کلیک کنی گونه، اندازه و برچسبش را عوض می‌کنی و به دستور نصب اضافه می‌شود.

## اجرا

یک فایل تکی خودکفاست؛ `index.html` را در مرورگر باز کن. هیچ بیلدی لازم نیست.

## نکته‌ها

- شکست نور لبه‌ها (refraction) فقط در Chromium است؛ Safari و Firefox نسخه‌ی diffuse را نشان می‌دهند و همین مبنای طراحی است.
- شیشه‌ی clear فقط روی عکس و ویدیو و با لایه‌ی تیره (dim) زیرش استفاده می‌شود.
- هیچ‌وقت liquid داخل liquid نمی‌آید؛ داخلش از fill ساده استفاده می‌شود.

---

A Persian RTL UI design tool based on the Liquid Glass principles of
[glasscn.app](https://glasscn.app/) — an original implementation of its documented
model, not a copy of its source. Pick a look, tune six friendly sliders, copy the
code (vanilla CSS, React/shadcn, or install commands). All 87 web components + 7
blocks in a searchable live catalog, ~60 advanced tokens behind a disclosure.
Single self-contained `index.html`, no build step.
