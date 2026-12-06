# مستندات کامل ساختار پروژه `date`

این پروژه یک وب‌اپلیکیشن تعاملی و تک‌صفحه‌ای (SPA) با **React** و **Vite**، طراحی‌شده با چیدمان راست‌به‌چپ (`dir="rtl"`) و زبان فارسی (`lang="fa"`) است که برای ثبت دعوت‌نامه قرار، انتخاب تاریخ شمسی و ساعت، انتخاب خوراکی/نوشیدنی، نمایش انیمیشن نامه و مهر موم، و ارسال خودکار جزئیات به ایمیل ساخته شده است.

---

## ۱. فناوری‌ها و وابستگی‌ها

بر اساس فایل [`package.json`](package.json):

| دسته | پکیج / ابزار | نسخه | کاربرد |
| --- | --- | --- | --- |
| هسته رابط کاربری | `react`, `react-dom` | `^19.2.8` | رندر کامپوننت‌ها و مدیریت وضعیت (Hooks) |
| تقویم و تاریخ شمسی | `react-multi-date-picker` | `^4.5.2` | انتخابگر تاریخ شمسی در مرحله تاریخ |
| تبدیل و آبجکت تاریخ | `react-date-object` | `^2.1.9` | تبدیل تاریخ میلادی/ISO به تقویم `persian` و بالعکس |
| ابزار بیلد و سرور توسعه | `vite`, `@vitejs/plugin-react` | `^8.2.2` / `^6.1.0` | باندلینگ، HMR و ساخت خروجی نهایی |
| دیپلوی | `gh-pages` | `^6.3.0` | انتشار پوشه `dist` روی GitHub Pages |
| کیفیت کد | `eslint`, `@eslint/js`, `eslint-plugin-react-hooks`, `eslint-plugin-react-refresh` | `^10.9.0` | بررسی قوانین جاوااسکریپت و React |
| سرویس خارجی | `formsubmit.co` (AJAX API) | — | ارسال خودکار ایمیل بدون نیاز به بک‌اند اختصاصی |
| فونت‌ها | Google Fonts (`Vazirmatn`, `Amiri`) | — | فونت اصلی رابط کاربری و فونت دست‌نویس نامه |

---

## ۲. اسکریپت‌های پروژه (`npm` / `pnpm`)

- `dev`: اجرای سرور توسعه Vite (`vite`)
- `build`: ساخت نسخه نهایی پروداکشن در پوشه `dist/` (`vite build`)
- `lint`: اجرای ESLint روی کل پروژه (`eslint .`)
- `preview`: پیش‌نمایش محلی بیلد نهایی (`vite preview`)
- `predeploy`: اجرای خودکار `npm run build` پیش از دیپلوی
- `deploy`: انتشار محتوای `dist/` روی GitHub Pages (`gh-pages -d dist`)

---

## ۳. ساختار کامل پوشه‌ها و فایل‌ها

```text
date/
├── .gitignore                  # فایل‌ها و پوشه‌های نادیده‌گرفته‌شده در Git
├── eslint.config.js            # پیکربندی ESLint (Flat Config)
├── index.html                  # قالب اصلی HTML، فونت‌ها و ریشه #root
├── package.json                # وابستگی‌ها و اسکریپت‌های پروژه
├── pnpm-lock.yaml              # فایل قفل نسخه‌های pnpm
├── README.md                   # راهنمای پیش‌فرض قالب React + Vite
├── vite.config.js              # تنظیمات Vite و مسیر پایه /date/
├── PROJECT_STRUCTURE.md        # همین فایل مستندات ساختار پروژه
├── agent/
│   └── agent.md                # فایل خالی در پوشه agent
├── dist/                       # خروجی بیلد پروداکشن (تولیدشده با vite build)
├── public/
│   └── favicon.png             # آیکون استاتیک در پوشه public
└── src/
    ├── main.jsx                # نقطه ورود React و مانت کردن App در #root
    ├── App.jsx                 # کامپوننت ریشه، مدیریت مراحل، تم فصلی و افکت کلیک
    ├── config.js               # متن‌ها، ایمیل مقصد، لیست خوراکی‌ها و ثابت‌ها
    ├── index.css               # کل استایل‌ها، متغیرهای ۴ فصل، انیمیشن‌ها و ریسپانسیو
    ├── assets/
    │   ├── hero.png            # تصویر استاتیک در assets
    │   ├── react.svg           # لوگوی پیش‌فرض React
    │   └── vite.svg            # لوگوی پیش‌فرض Vite
    ├── components/
    │   ├── AskStep.jsx         # مرحله ۰: سوال دعوت با دکمه فراری «نه» و دکمه «آره»
    │   ├── DateStep.jsx        # مرحله ۱: انتخاب تاریخ شمسی و ساعت
    │   ├── FoodStep.jsx        # مرحله ۲: انتخاب خوراکی یا نوشیدنی در ۲ دسته‌بندی
    │   ├── LetterStep.jsx      # مرحله ۳: انیمیشن تایپ نامه با پر، تا شدن، پاکت و موم داغ
    │   ├── ConfirmStep.jsx     # مرحله ۴: تایید نهایی و ارسال خودکار ایمیل
    │   ├── Progress.jsx        # نمایشگر ۴ نقطه‌ای پیشرفت مراحل
    │   ├── SeasonBar.jsx       # نوار تغییر دستی فصل (فقط در حالت dev یا ?dev)
    │   ├── Sky.jsx             # پس‌زمینه متحرک (ابرها، برگ‌ها/عناصر در حال سقوط و ایموجی‌ها)
    │   └── ClickFx.jsx         # رندر ذرات ایموجی هنگام کلیک روی صفحه
    ├── lib/
    │   ├── email.js            # منطق ارسال ایمیل از طریق formsubmit.co و جلوگیری از ارسال تکراری
    │   └── jalali.js           # توابع تبدیل و فرمت تاریخ شمسی/میلادی
    └── theme/
        └── seasons.js          # تنظیمات ۴ فصل و تشخیص خودکار فصل فعلی ایران
```

---

## ۴. توضیح فایل‌های ریشه و پیکربندی

- **[`index.html`](index.html)**:
  - تگ `<html>` با `lang="fa"` و `dir="rtl"` تنظیم شده است.
  - آیکون SVG اینلاین (`🍁`)، متای `viewport`، متای `theme-color` (`#c2410c`)، عنوان صفحه و فونت‌های گوگل `Vazirmatn` و `Amiri` را بارگذاری می‌کند.
  - شامل `<div id="root"></div>` و اسکریپت ورودی `/src/main.jsx` است.
- **[`vite.config.js`](vite.config.js)**:
  - از پلاگین `@vitejs/plugin-react` استفاده می‌کند و `base: "/date/"` را برای استقرار صحیح روی GitHub Pages تنظیم کرده است.
- **[`eslint.config.js`](eslint.config.js)**:
  - پوشه‌های `dist` و `raw` را نادیده می‌گیرد و قوانین پیشنهادی `@eslint/js`، `eslint-plugin-react-hooks` و `eslint-plugin-react-refresh` را روی فایل‌های `**/*.{js,jsx}` اعمال می‌کند.
- **[`public/favicon.png`](public/favicon.png)**: فایل تصویر آیکون در پوشه `public`.
- **[`README.md`](README.md)**: متن پیش‌فرض قالب Vite + React.
- **[`agent/agent.md`](agent/agent.md)**: در حال حاضر خالی است.

---

## ۵. معماری برنامه و جریان مراحل (`src/App.jsx`)

نقطه شروع برنامه در [`src/main.jsx`](src/main.jsx) است که [`App`](src/App.jsx) را داخل `StrictMode` رندر می‌کند.

در [`src/App.jsx`](src/App.jsx):
1. **تشخیص و مدیریت فصل (`season`)**:
   - در ابتدا فصل کنونی ایران با `getCurrentIranSeason()` محاسبه و در `iranSeason` ذخیره می‌شود.
   - یک `useEffect` بر اساس `season` و `activeTheme` موارد زیر را به‌صورت پویا به‌روزرسانی می‌کند:
     - صفت `data-theme` روی `document.documentElement`
     - `document.title`
     - متا تگ `meta[name="theme-color"]`
     - آیکون تب مرورگر (`link[rel="icon"]`) با ایموجی فصل فعال
2. **مدیریت وضعیت مراحل (`step`)**:
   - `step`: از `0` تا `4`
   - `date` و `time`: تاریخ (فرمت ISO `YYYY-MM-DD`) و ساعت انتخابی
   - `food`: شناسه خوراکی انتخاب‌شده (`id` از `CONFIG.foods`)
   - `bits`: آرایه‌ای از ذرات ایموجی برای افکت کلیک (`burst(x, y)`)
3. **جریان ۵ مرحله‌ای برنامه**:

```mermaid
flowchart LR
    S0["مرحله 0: AskStep<br/>پیشنهاد قرار"] -->|"کلیک روی آره"| S1["مرحله 1: DateStep<br/>انتخاب تاریخ شمسی و ساعت"]
    S1 -->|"تایید تاریخ و ساعت"| S2["مرحله 2: FoodStep<br/>انتخاب خوراکی / نوشیدنی"]
    S2 -->|"انتخاب آیتم و ادامه"| S3["مرحله 3: LetterStep<br/>مراسم نوشتن و مهر نامه"]
    S3 -->|"پایان انیمیشن یا دکمه رد شدن"| S4["مرحله 4: ConfirmStep<br/>خلاصه قرار و ارسال ایمیل"]
```

---

## ۶. جزئیات کامپوننت‌ها (`src/components/`)

| کامپوننت | مسیر | نقش و رفتار |
| --- | --- | --- |
| `AskStep` | [`src/components/AskStep.jsx`](src/components/AskStep.jsx) | نمایش عنوان دعوت و دو دکمه «آره» و «نه». با نزدیک شدن ماوس یا لمس دکمه «نه» (`onMouseEnter`, `onPointerDown`, `onClick`)، تابع `dodgeNo` دکمه «نه» را به موقعیت تصادفی بدون همپوشانی با «آره» جابه‌جا و کوچک‌تر می‌کند (`noScale`) و دکمه «آره» را بزرگ‌تر می‌کند (`yesScale`). پس از ۶ تلاش یا کوچک شدن بیش‌ازحد، دکمه «نه» غیرفعال (`بیخیال 😅`) می‌شود. |
| `DateStep` | [`src/components/DateStep.jsx`](src/components/DateStep.jsx) | انتخابگر تاریخ شمسی با `DatePicker.default` از `react-multi-date-picker` (تقویم `persian` و لوکال `persian_fa`) و دو `<select>` برای ساعت (۰۰ تا ۲۳) و دقیقه (۰۰ تا ۵۹) با مقدار پیش‌فرض فردا و ساعت `16:21`. |
| `FoodStep` | [`src/components/FoodStep.jsx`](src/components/FoodStep.jsx) | نمایش خوراکی‌های `CONFIG.foods` در دو دسته‌بندی (`food` و `diet`) با عنوان‌های متناسب با فصل فعال. دکمه ادامه تا زمان انتخاب یک مورد غیرفعال است. |
| `LetterStep` | [`src/components/LetterStep.jsx`](src/components/LetterStep.jsx) | اجرای سکانس انیمیشنی ۶ مرحله‌ای: ورود کاغذ و قلم پر (`🪶`)، تایپ خط‌به‌خط متن نامه (`typeLine`)، تا شدن کاغذ، قرارگیری در پاکت، بسته شدن در پاکت، ریختن موم داغ و زدن مهر فصل. در صورت فعال بودن `prefers-reduced-motion: reduce` یا کلیک روی دکمه «بپر جلو»، مستقیماً `onDone()` صدا زده می‌شود. |
| `ConfirmStep` | [`src/components/ConfirmStep.jsx`](src/components/ConfirmStep.jsx) | نمایش خلاصه تاریخ شمسی و غذای انتخاب‌شده، پیام آماده شدن و ارسال خودکار ایمیل در `useEffect` با `sendInviteOnce`. وضعیت ارسال (در حال ارسال، ارسال‌شده، نیاز به فعال‌سازی FormSubmit، یا خطا با امکان تلاش مجدد) را نمایش می‌دهد. |
| `Progress` | [`src/components/Progress.jsx`](src/components/Progress.jsx) | رندر ۴ نقطه وضعیت (`dot`) در بالای کارت؛ برای مراحل ۳ و ۴ نقطه چهارم (`index = 3`) فعال می‌ماند. |
| `SeasonBar` | [`src/components/SeasonBar.jsx`](src/components/SeasonBar.jsx) | نوار شناور انتخاب فصل (`spring`, `summer`, `autumn`, `winter`) با نشان «ایران» روی فصل واقعی. **فقط** زمانی رندر می‌شود که `import.meta.env.DEV` برقرار باشد یا پارامتر `?dev` در URL وجود داشته باشد. |
| `Sky` | [`src/components/Sky.jsx`](src/components/Sky.jsx) | پس‌زمینه تمام‌صفحه شامل ۷ ابر متحرک (`CLOUD_SLOTS`)، ۹ عنصر در حال سقوط (`FALLING_SLOTS`) و ۱۴ ایموجی شناور (`EMOJI_SLOTS`) بر اساس تم فصل فعال. |
| `ClickFx` | [`src/components/ClickFx.jsx`](src/components/ClickFx.jsx) | رندر ذرات انفجاری (`click-bit`) در مختصات کلیک کاربر با متغیرهای CSS `--dx` و `--dy`. |

---

## ۷. ماژول‌های کمکی، تنظیمات و تم

### [`src/config.js`](src/config.js)
- **`CONFIG`**: شامل ایمیل مقصد (`email`)، متن‌های پیش‌فرض مراحل، متن‌های مراسم نامه (`letterGreeting`, `letterSign`, `letterCaption*`)، دسته‌بندی‌های غذا (`foodCategories`) و آرایه ۲۲ تایی `foods` (شامل `id`, `name`, `emoji`, `category`).
- **`MONTHS`**: نام ۱۲ ماه شمسی.
- **`WEEKDAYS`**: نام ۷ روز هفته به ترتیب `Date.getDay()` (از یکشنبه تا شنبه).
- **`CLICK_EMOJIS`** و **`NO_TEASES`**: مقادیر پیش‌فرض ایموجی کلیک و متن‌های شوخی دکمه «نه».

### [`src/theme/seasons.js`](src/theme/seasons.js)
- **`SEASONS`**: آبجکت تنظیمات کامل ۴ فصل (`spring`, `summer`, `autumn`, `winter`) شامل `name`, `icon`, `themeColor`, `title`، برچسب دکمه‌ها، متن‌های متناسب با فصل، ایموجی‌های آسمان/سقوط/کلیک و دسته‌بندی غذاها.
- **`getCurrentIranMonth()`**: دریافت شماره ماه شمسی فعلی با منطقه زمانی `Asia/Tehran` از طریق `Intl.DateTimeFormat("en-US-u-ca-persian")` (با الگوریتم جایگزین در صورت عدم پشتیبانی مرورگر).
- **`getCurrentIranSeason()`**: نگاشت ماه ۱–۳ به `spring`، ۴–۶ به `summer`، ۷–۹ به `autumn` و ۱۰–۱۲ به `winter`.

### [`src/lib/jalali.js`](src/lib/jalali.js)
- **`toISODate(date)`**: تبدیل `Date` به رشته `YYYY-MM-DD`.
- **`gregorianToJalali(gy, gm, gd)`**: تبدیل تاریخ میلادی به آرایه `[jy, jm, jd]`.
- **`formatDateTime(dateValue, timeValue)`**: تولید متن خوانای فارسی مثل «پنجشنبه ۱۵ آبان ساعت 16:21».
- **`defaultDate()`**: تاریخ فردا به فرمت ISO.
- **`defaultPickerDate()`**, **`dateObjectFromISO(iso)`**, **`isoFromDateObject(value)`**: تبدیل بین رشته ISO و `DateObject` با تقویم `persian` و لوکال `persian_fa`.

### [`src/lib/email.js`](src/lib/email.js)
- **`sendKey({ email, date, time, food })`**: ساخت کلید یکتا برای جلوگیری از ارسال تکراری در یک نشست.
- **`alreadySent(key)` / `markSent(key)`**: بررسی و ثبت وضعیت ارسال در `sessionStorage`.
- **`mailBody({ date, time, food })`**: ساخت متن فارسی بدنه ایمیل.
- **`sendInviteEmail({ date, time, food })`**: ارسال درخواست `POST` به `https://formsubmit.co/ajax/${CONFIG.email}` و تشخیص وضعیت موفقیت یا نیاز به فعال‌سازی ایمیل (`needsActivation`).
- **`sendInviteOnce({ date, time, food })`**: مدیریت همزمانی با `inflight` Map و بررسی `alreadySent` تا در رندرهای تکراری یا کلیک‌های پی‌درپی فقط یک درخواست ارسال شود.

---

## ۸. استایل‌ها و دارایی‌ها (`src/index.css` و `src/assets/`)

- **[`src/index.css`](src/index.css)** (۱۱۶۰ خط):
  - تعریف پالت رنگی هر ۴ فصل از طریق `[data-theme="autumn"]` (پیش‌فرض `:root`)، `[data-theme="spring"]`، `[data-theme="summer"]` و `[data-theme="winter"]` شامل رنگ‌های اصلی، سایه‌ها، پس‌زمینه کارت، ورودی‌ها و موم مهر.
  - استایل نوار سوئیچر فصل (`.season-bar`), کارت اصلی (`.card`), دکمه‌ها، انتخابگر تاریخ و ساعت (`.shamsi-picker`, `.time-picker`), شبکه انتخاب غذا (`.food-grid`) و اجزای گرافیکی نامه/پاکت/موم (`.desk`, `.paper`, `.envelope`, `.wax-drop`, `.wax-seal`).
  - انیمیشن‌های `@keyframes` شامل `drift`, `floatLeaf`, `fallDown`, `burst`, `cardIn`, `scribble`, `waxDrip`, `stampIn`, `settle`.
  - پشتیبانی از `@media (prefers-reduced-motion: reduce)` برای غیرفعال‌سازی انیمیشن‌ها.
- **`src/assets/`**: شامل [`hero.png`](src/assets/hero.png)، [`react.svg`](src/assets/react.svg) و [`vite.svg`](src/assets/vite.svg).
