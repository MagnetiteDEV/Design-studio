# استودیوی شیشه — Glass Studio

ابزار طراحی UI فارسی و راست‌چین با اصول Liquid Glass سایت [glasscn.app](https://glasscn.app/)؛
پیاده‌سازی اوریجینال از مدل مستند آن، بدون کپی سورس.

**نسخه‌ی زنده:** https://magnetitedev.github.io/Design-studio/

## چی کار می‌کند؟

سایت با تب «طراحی» (صفحه‌ساز) باز می‌شود؛ ناوبری: طراحی، ظاهر، کتابخانه، خروجی تم. سه قدم ساده:

1. **ظاهر انتخاب کن** — کارت‌های ظاهر آماده (اقیانوس آرام، غروب گرم، نعنایی، تیره‌ی مینیمال…) یا شانسی.
2. **تنظیمش کن** — شش اسلایدر بزرگ و ساده: رنگ اصلی، بلور، شفافیت، گردی گوشه، سرعت حرکت، اندازه‌ی کنترل‌ها؛ به‌علاوه‌ی روشن/تیره و پس‌زمینه. پیش‌نمایش زنده با هر تغییر حرکت می‌کند.
3. **کد رو بگیر** — خروجی قابل کپی برای سایت معمولی (CSS)، React و shadcn، دستور نصب کامپوننت‌ها، اندروید (Compose)، iOS (SwiftUI) و Design Tokens.
4. **صفحه بساز** — در تب «صفحه‌ساز» کامپوننت‌ها را داخل قاب اندروید، iOS یا وب بچین، جابه‌جا و حذف کن و برای HTML، React، Compose، SwiftUI یا Flutter کد بگیر (ساده، MVVM یا MVI)؛ کامپوننت سفارشی، Undo/Redo و دانلود/باز کردن پروژه هم هست. سه قالب آماده (ورود، پروفایل، تنظیمات) و چیدمان سه‌ستونه در دسکتاپ و پنل‌های پایین‌صفحه در موبایل دارد؛ دکمه‌ها با «رفتن به صفحه» به صفحه‌های دیگر وصل می‌شوند و «امتحان کن» قاب را زنده می‌کند (ناوبری، برگشت، ورودی و سوییچ واقعی)؛ وقتی لینکی هست، خروجی کد همه‌ی صفحه‌ها را با پوسته‌ی ناوبری می‌دهد.

پشت بخش «تنظیمات پیشرفته» همه‌ی تنظیمات ریز هم هست: حدود ۶۰ توکن در گروه‌های
Material و Liquid و Rim & Depth و Shape و Motion و Type، ۱۳ پالت + پالت سفارشی،
۷ متریال، ۴ فرم، ۴ موشن، ۸ تایپ، پریست شخصی و ایمپورت/اکسپورت JSON.

## کامپوننت‌ها

کاتالوگ هر هر ۱۰۹ توکن glasscn در ۱۱ گروه، افکت شکست نور (Chromium) با فال‌بک diffuse، کامپوننت‌های داده و تخمین خوانایی؛ ۸۷ کامپوننت وب + ۷ بلاک glasscn در ۸ گروه، با جستجو و دموی زنده.
روی هر کامپوننت کلیک کنی گونه، اندازه و برچسبش را عوض می‌کنی و به دستور نصب اضافه می‌شود.

## معماری ماژولار

پلتفرم طوری ساخته شده که کامپوننت و سیستم طراحی تازه بدون دست زدن به هسته اضافه شوند:

- **Core** — رجیستری‌ها، زمان‌بند rAF، استور وضعیت، ذخیره‌سازی پریست و JSON
- **Gauges** — اسکیمای اعلانی گیج‌ها (اسلایدر، رنگ، سگمنت، چیپس، تاگل، انتخاب، متن)؛ یک رندرر برای گیج‌های تم و کامپوننت
- **Tokens** — اسکیمای توکن‌ها، رابط تنظیمات پیشرفته و خروجی CSS را تولید می‌کند؛ پریست = پچ توکن
- **Systems** — `registerDesignSystem({...})`؛ glasscn اولین سیستم است و رابط از سیستم فعال ساخته می‌شود
- **Components** — `registerComponent({...})` با دمو، گیج‌ها و خروجی کد؛ کاتالوگ و جستجو و شیت و دستور نصب از ثبت‌ها ساخته می‌شوند
- **Preview** — صحنه‌ی کامپوننت، پیش‌نمایش ترکیبی و پس‌زمینه‌ها
- **Exporters** — `registerExporter({...})`؛ هر هشت خروجی ثبت‌شده‌اند و تب‌های کد از رجیستری می‌آیند
- **Builder** — صفحه‌ساز: صفحه‌ها و گره‌های کامپوننت، قاب دستگاه، قالب کد هر کامپوننت برای پنج پلتفرم
- **Shell** — همان UX ساده‌ی سه‌تبی برای کاربر آماتور

API عمومی روی `window.GlassStudio` است؛ مثال آماده‌ی کپی برای افزودن کامپوننت،
سیستم طراحی و خروجی داخل خود ابزار، بخش «برای توسعه‌دهنده» در تنظیمات پیشرفته هست.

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
code (vanilla CSS, React/shadcn, install commands, Android Compose, iOS SwiftUI,
design tokens), or compose screens in the page builder and export HTML, React,
Compose, SwiftUI or Flutter. All 87 web components + 7 blocks in a searchable
live catalog, ~60 advanced tokens behind a disclosure. Imported/stored config
is sanitised, the working theme autosaves, and accessibility preferences
survive look changes and reset.
Single self-contained `index.html`, no build step.


## منابع و مجوز

برداشت از ریپوی رسمی [TimMikeladze/glasscn](https://github.com/TimMikeladze/glasscn) با مجوز MIT و ذکر منبع؛ پیاده‌سازی به‌صورت vanilla CSS/JS.

دو سیستم طراحی دیگر (MIT، با ذکر منبع): [Liquid Glass UI](https://github.com/bilalgursen/liquid-glass) و [Liquid UI](https://github.com/vwakesahu/liquid-components) — هرکدام ۲۱ کامپوننت با دموی زنده و گیج؛ سوییچر سه‌سیستمی در کتابخانه.

سیستم چهارم: [shadcn/ui](https://github.com/shadcn-ui/ui) (MIT) — ۶۶ کامپوننت، منوی گروهی کتابخانه به سبک مستنداتش، معماری ساده‌شده در سه انتخاب (پایه‌ی رفتار، سبک، جهت متن).

سیستم پنجم: [Radix Primitives](https://github.com/radix-ui/primitives) (MIT) — ۳۰ کامپوننت + ۵ ابزار کمکی، بدون ظاهر (رفتار و دسترس‌پذیری)؛ نصب با پکیج radix-ui.

انتخابگر ایموجی: [emoji-picker-react](https://github.com/ealush/emoji-picker-react) (MIT) — در کتابخانه‌ی glasscn و shadcn/ui و نود «ایموجی» صفحه‌ساز؛ دموی داخلی زیرمجموعه‌ی ۳۹۶ ایموجی بومی است و مجموعه‌ی کامل با نصب پکیج می‌آید.

بخش «منابع بیشتر» کتابخانه از فهرست [awesome-design-systems](https://github.com/alexpate/awesome-design-systems) (Unlicense) گزیده شده: ۲۴ سیستم معروف هنوز اضافه‌نشده با لینک رسمی.

استودیو دو زبانه است: دکمه‌ی «فارسی | EN» رابط را بین فارسی راست‌چین و انگلیسی چپ‌چین عوض می‌کند؛ متن پیش‌فرض جزءها و قالب‌های صفحه‌ساز و جهت خروجی HTML از زبان پیروی می‌کنند.

جلوه‌ی Liquid Glass از کد اصلی [bilalgursen/liquid-glass](https://github.com/bilalgursen/liquid-glass) (MIT) است: `engine.ts` و `dom-snapshot.ts` عیناً داخل تک‌فایل آمده‌اند (شیدر WebGL2 بایت‌به‌بایت) و لایه‌ی React با آداپتر وانیلا جایگزین شده؛ بدون WebGL2 متریال CSS جایگزین می‌شود.

خروجی React صفحه‌ساز کامپوننت واقعی سیستم فعال را ایمپورت می‌کند و دستور نصب دقیق همان‌ها را بالای کد می‌گذارد؛ خروجی HTML موتور لنز را داخل فایل می‌برد؛ خروجی‌های Compose/SwiftUI/Flutter معادل نیتیو هستند.

چیدمان تودرتو: جزءهای ردیف، ستون و شبکه (۲ یا ۳ ستون) تا سه لایه، با قالب داشبورد و خروجی برای HTML، React، Compose، SwiftUI و Flutter؛ پروژه‌های قبلی بدون تغییر باز می‌شوند.

حالت سبک پیش‌فرض است: بدون لنز WebGL، شکست نور SVG، انیمیشن پس‌زمینه و blur سراسری؛ دکمه‌ی ⚡ در نوار بالا جلوه‌ی کامل را برمی‌گرداند و انتخاب ذخیره می‌شود.
