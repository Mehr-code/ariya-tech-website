# ساختار پوشه‌ها و توضیحات

این سند نقش هر فولدر و فایل پروژه را توضیح می‌دهد.

---

## ریشه پروژه

### README.md

توضیحات کلی پروژه و نحوه اجرای آن.

### index.html

نقطه ورود اپلیکیشن (دارای div با id="root").

### vite.config.js

تنظیمات Vite.

### package.json

لیست پکیج‌ها، اسکریپت‌ها و مشخصات پروژه.

---

## فولدر public/

شامل فایل‌هایی که مستقیماً توسط مرورگر قابل دسترسی هستند:

- favicon.svg
- icons.svg

---

## فولدر src/

هسته‌ اصلی کد پروژه.

### App.jsx

مدیریت ساختار کلی اپ، نمایش Layout و تعریف Routes.

### main.jsx

ریشه React و Mount کردن App در DOM.

### App.css و index.css

استایل‌های کلی پروژه، تنظیمات اولیه، Reset و Fonts.

---

## فولدر src/assets/

حاوی تصاویر و منابع گرافیکی پروژه.

---

## فولدر src/components/

### layout/

اجزای ثابت و تکرارپذیر UI:

- Header.jsx
- Navbar.jsx
- Footer.jsx

این عناصر معمولاً در App.jsx قرار داده می‌شوند.

### ui/

کامپوننت‌های کوچک، عمومی و قابل استفاده مجدد:

- Button.jsx
- Card.jsx
- Loader.jsx

مثلاً Shop.jsx برای نمایش محصولات از Card.jsx استفاده می‌کند.

---

## فولدر src/pages/

صفحات اصلی اپلیکیشن:

- Home.jsx
- Shop.jsx
- ProductDetail.jsx

---

## فولدر src/data/

داده‌های استاتیک پروژه.

مثال:  
`products.js` شامل لیست محصولات.
