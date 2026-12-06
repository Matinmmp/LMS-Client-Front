<div align="center">

# 🎓 پلتفرم آموزش آنلاین و فروش دوره (LMS — کلاینت کاربری)

**رابط کاربری سمت دانشجو و کاربر نهایی سامانه مدیریت یادگیری، توسعه‌یافته با Next.js 14 و TypeScript**

<p>
  <img src="https://img.shields.io/badge/Next.js-14.2-000000?style=for-the-badge&logo=nextdotjs&logoColor=white" alt="Next.js" />
  <img src="https://img.shields.io/badge/React-18.3-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?style=for-the-badge&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/Redux_Toolkit-764ABC?style=for-the-badge&logo=redux&logoColor=white" alt="Redux Toolkit" />
  <img src="https://img.shields.io/badge/TanStack_Query-FF4154?style=for-the-badge&logo=reactquery&logoColor=white" alt="TanStack Query" />
</p>

<p>
  <a href="https://github.com/Matinmmp/LMS-Client-Server">⚙️ مخزن بک‌اند (Server)</a>
   • 
  <a href="https://github.com/Matinmmp/LMS-Admin-Front">📊 مخزن پنل مدیریت (Admin)</a>
</p>

<br />

![نمای کلی صفحه اصلی - حالت تاریک](https://github.com/user-attachments/assets/a895263b-e104-4b06-ab6c-811337d9d317)

</div>

---

<div dir="rtl">

## 📌 معرفی پروژه

**LMS-Client-Front** بخش فرانت‌اند کاربری یک سامانه جامع آموزش آنلاین و فروش دوره است. این اپلیکیشن با تمرکز بر **معماری کامپوننت‌محور**، **طراحی کاملاً واکنش‌گرا (Responsive)**، **بهینه‌سازی سرعت بارگذاری (SSR/SSG)** و **تجربه کاربری مدرن** با پشتیبانی کامل از حالت تاریک و روشن پیاده‌سازی شده است.

> **⚠️ پیش‌نیاز اجرا:** این پروژه برای دریافت اطلاعات و احراز هویت به سرویس بک‌اند ([LMS-Client-Server](https://github.com/Matinmmp/LMS-Client-Server)) متصل است. لطفاً پیش از اجرای فرانت‌اند، سرور و دیتابیس MongoDB را راه‌اندازی کنید.

---

## ✨ ویژگی‌ها و امکانات کلیدی

- **پشتیبانی کامل از Dark & Light Mode:** تغییر روان تم در تمام صفحات با `next-themes` و استایل‌دهی یکپارچه با Tailwind CSS.
- **صفحات کامل و ماژولار:** صفحه اصلی، لیست و جزئیات دوره‌ها، پروفایل اساتید، معرفی آکادمی‌ها و بخش وبلاگ تخصصی.
- **پخش‌کننده ویدیوی پیشرفته:** پخش روان جلسات آموزشی با `@vidstack/react` و `plyr-react`.
- **مدیریت هوشمند State و کشینگ:** تفکیک Server State (با `TanStack React Query`) از Client State (با `Redux Toolkit`).
- **احراز هویت مدرن:** پشتیبانی از ورود با حساب گوگل (`@react-oauth/google`) و مدیریت نشست‌ها با `js-cookie`.
- **جستجوی سریع (Fuzzy Search):** جستجوی آنی و هوشمند میان دوره‌ها و محتوا با `fuse.js`.
- **فرم‌ها، انیمیشن و بومی‌سازی:** اعتبارسنجی دقیق با `Formik` و `Yup`، انیمیشن‌های نرم با `Framer Motion`، پشتیبانی از تاریخ شمسی (`moment-jalaali`)، سیستم امتیازدهی، هایلایت کد در مقالات و تحلیل رفتار کاربر با `PostHog`.

---

## 🛠 تکنولوژی‌ها و کتابخانه‌ها

| لایه | ابزارها و کتابخانه‌های استفاده‌شده |
| :--- | :--- |
| **هسته و فریم‌ورک** | `Next.js 14.2` · `React 18.3` · `TypeScript 5.6` |
| **مدیریت داده و وضعیت** | `TanStack React Query v5` · `Redux Toolkit` · `Axios` |
| **استایل و انیمیشن** | `Tailwind CSS` · `tailwind-merge` · `tailwindcss-animate` · `Framer Motion` · `next-themes` |
| **فرم و اعتبارسنجی** | `Formik` · `Yup` |
| **رسانه و رابط کاربری** | `Vidstack` · `Plyr` · `Swiper` · `React Syntax Highlighter` · `React Rating` · `React Icons` · `React Toastify` · `NextJS TopLoader` |
| **احراز هویت و ابزارها** | `Google OAuth` · `Fuse.js` · `moment-jalaali` · `js-cookie` · `PostHog` · `Sharp` |

---

## 📸 گالری تصاویر رابط کاربری

### 🌓 مقایسه تم تاریک و روشن (صفحه اصلی)

| حالت تاریک (Dark Mode) | حالت روشن (Light Mode) |
| :---: | :---: |
| ![home-dark2](https://github.com/user-attachments/assets/57601757-0800-4174-acea-013545143a57) | ![home-light](https://github.com/user-attachments/assets/6d37f0e6-fccd-4ae6-8ad9-3a04ca652c5c) |
| ![home-dark3](https://github.com/user-attachments/assets/76459877-63b8-42b7-b602-be3c6faaee00) | ![home-light2](https://github.com/user-attachments/assets/c11ea7f7-b11e-4836-952a-837039e9e97d) |

### 📚 صفحات دوره‌ها، اساتید و آکادمی‌ها

| فهرست و جزئیات دوره‌ها | اساتید و آکادمی‌ها |
| :---: | :---: |
| ![courses-dark](https://github.com/user-attachments/assets/405fd117-6e75-45f9-9324-c3697af422c5) | ![teachers-dark](https://github.com/user-attachments/assets/8abf0b03-d3d5-4e1d-8bc8-8b2c94ff4305) |
| ![courses-dark2](https://github.com/user-attachments/assets/4f6189ee-4e83-42fc-aae0-c83a8b46de11) | ![academies-dark](https://github.com/user-attachments/assets/9330d3af-fac2-40eb-9e01-f909d479107c) |

### 📝 بخش وبلاگ

| صفحه مقالات | نمای محتوای وبلاگ |
| :---: | :---: |
| ![blog-dark1](https://github.com/user-attachments/assets/b4729b05-d595-470f-b96d-81f826dcd062) | ![blog-dark2](https://github.com/user-attachments/assets/018349f2-a1db-4c2d-b649-617fbd29f965) |

<details>
<summary><b>🖼️ مشاهده تصاویر بیشتر (بخش‌های تکمیلی صفحه اصلی، دوره‌ها و وبلاگ)</b></summary>
<br />

| صفحه اصلی (تاریک و روشن) | جزئیات بیشتر دوره‌ها و وبلاگ |
| :---: | :---: |
| ![home-dark4](https://github.com/user-attachments/assets/c6bc97c9-2df8-45a9-9362-09fdd87d67bb) | ![courses-dark-3](https://github.com/user-attachments/assets/40684a3e-5e31-43da-b70a-170f8b03499d) |
| ![home-light3](https://github.com/user-attachments/assets/8835aae8-9716-4e3c-8871-9c2fc656513c) | ![courses-dark-4](https://github.com/user-attachments/assets/f15fdc6f-3862-47a2-8fad-c65be9abb016) |
| ![home-light4](https://github.com/user-attachments/assets/b447e128-3174-4cea-b3a3-badb1da80e03) | ![blog-dark-4](https://github.com/user-attachments/assets/7c933701-55d1-45ca-abb2-2004c25968b6) |

</details>

---

## 🚀 راه‌اندازی و اجرا

ابتدا از اجرای سرویس بک‌اند ([LMS-Client-Server](https://github.com/Matinmmp/LMS-Client-Server)) اطمینان حاصل کنید، سپس مراحل زیر را اجرا نمایید:

</div>

~~~bash
# ۱. کلون کردن مخزن
git clone https://github.com/Matinmmp/LMS-Client-Front.git
cd LMS-Client-Front

# ۲. نصب پکیج‌ها
npm install

# ۳. اجرای پروژه در محیط توسعه
npm run dev
~~~

<div dir="rtl">

پروژه پس از اجرا روی آدرس `http://localhost:3000` در دسترس خواهد بود.

---

## 🧭 اکوسیستم کامل پروژه LMS

| بخش | مخزن | تکنولوژی اصلی |
| :--- | :--- | :--- |
| **کلاینت کاربری (مخزن فعلی)** | [LMS-Client-Front](https://github.com/Matinmmp/LMS-Client-Front) | Next.js · TypeScript · React Query · Tailwind CSS |
| **سرویس بک‌اند و API** | [LMS-Client-Server](https://github.com/Matinmmp/LMS-Client-Server) | Node.js · Express · TypeScript · MongoDB |
| **پنل مدیریت (Admin)** | [LMS-Admin-Front](https://github.com/Matinmmp/LMS-Admin-Front) | React · Redux Toolkit · Tailwind CSS · DaisyUI |

</div>
