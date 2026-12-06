آدرس لینکدین
توی کد قرار داره
تاریخ دقیق فارغ‌التحصیلی و ترادینو 1 مهر 1404 فارغ تحصیل شدم
تریدینو هم مرداد 1403

ببین یه موضوعی هست اینکه ریدمی گیتهاب هایی که بهت دادم اصلاه قشنگ نیست من کد هاشون رو برات میفرستم ازت میخوام بهترین و جذاب ترین مرتب ترین ریدمی ممکن رو بزنی

https://github.com/Matinmmp/LMS-Client-Server/blob/main/README.md

این مخزن شامل بک‌اند پروژه LMS به همراه یک فولدر با نام my-app است که در آن فایل‌های مربوط به دیتابیس MongoDB قرار دارند.

⚠️ این پروژه مرتبط با بخش فرانت‌اند به نام LMS-Client-Front است که در همین ریپوزیتوری قرار دارد. لطفاً اطمینان حاصل کنید که آن نیز اجرا شده و روی پورت 3000 در حال اجرا باشد.

⚙️ پیش‌نیازها
برای اجرای این پروژه نیاز به موارد زیر دارید:

Node.js (نسخه 18 یا بالاتر)

MongoDB (نصب‌شده روی سیستم یا در حالت Docker)

Git

ابزار MongoDB Database Tools (برای mongorestore)

🛠 مراحل راه‌اندازی
1. کلون کردن پروژه

git clone https://github.com/your-username/your-repo-name.git
cd your-repo-name
2. نصب پکیج‌ها

npm install


🧩 بازیابی دیتابیس MongoDB
برای راه‌اندازی دیتابیس با داده‌های موجود در پوشه my-app، ابتدا مطمئن شوید که MongoDB در حال اجراست، سپس از دستور زیر استفاده کنید:

mongorestore --db my-app ./my-app
این دستور اطلاعات موجود در فولدر my-app را به دیتابیس my-app روی localhost وارد می‌کند.

🚀 اجرای پروژه
برای اجرای پروژه در حالت توسعه:
npm run dev
📦 کتابخانه‌های مهم استفاده‌شده
در این پروژه از کتابخانه‌های زیر استفاده شده است:

📁 ارتباط با پایگاه‌داده و احراز هویت
mongoose — اتصال به MongoDB

express-session + connect-mongo — مدیریت سشن

bcryptjs — هش کردن رمز عبور

jsonwebtoken — توکن‌های JWT

🌐 ارتباط با کلاینت و سرور
express — فریم‌ورک اصلی سرور

cors, cookie-parser, dotenv — تنظیمات اتصال

axios — ارسال درخواست HTTP

🧠 سایر کتابخانه‌ها
fuse.js — جستجوی هوشمند

lodash — توابع کمکی

moment — مدیریت تاریخ

zarinpal-checkout — پرداخت آنلاین

🛠 ابزارهای توسعه
typescript, ts-node, ts-node-dev — پشتیبانی از تایپ‌اسکریپت

@types/... — تایپ‌های مربوط به کتابخانه‌ها

https://github.com/Matinmmp/LMS-Client-Front/edit/main/README.md
پروژه ی فرنت اند سایت فروش دوره برای استارت پروژه نیاز به بک اند این پروژه با نام LMS-Client-Server دارید داخل اون فایل دیتابیس مونگو هم وجود داره 
این پروژه با استفاده از کتابخانه های زیر زده شده.

	
		
"@react-oauth/google": "^0.12.1",
"@reduxjs/toolkit": "^2.2.7",
"@smastrom/react-rating": "^1.5.0",
"@tanstack/react-query": "^5.56.0",
"@vidstack/react": "^1.12.12",
"axios": "^1.7.9",
"formik": "^2.4.6",
"framer-motion": "^12.5.0",
"fuse.js": "^7.0.0",
"js-cookie": "^3.0.5",
"moment-jalaali": "^0.10.4",
"next": "14.2.4",
"next-themes": "^0.2.1",
"nextjs-toploader": "^3.7.15",
"plyr-react": "^5.3.0",
"posthog-js": "^1.236.6",
"react": "18.3.1",
"react-dom": "18.3.1",
"react-icons": "^5.3.0",
"react-redux": "^9.1.2",
"react-syntax-highlighter": "^15.6.1",
"react-toastify": "^10.0.5",
"redux": "^5.0.1",
"sharp": "^0.33.5",
"swiper": "^11.1.15",
"tailwind-merge": "^2.5.2",
"tailwindcss-animate": "^1.0.7",
"yup": "^1.4.0"
"typescript": "5.6.3"
  
  

![home-dark](https://github.com/user-attachments/assets/a895263b-e104-4b06-ab6c-811337d9d317)
![home-dark2](https://github.com/user-attachments/assets/57601757-0800-4174-acea-013545143a57)
![home-dark3](https://github.com/user-attachments/assets/76459877-63b8-42b7-b602-be3c6faaee00)
![home-dark4](https://github.com/user-attachments/assets/c6bc97c9-2df8-45a9-9362-09fdd87d67bb)
![home-light](https://github.com/user-attachments/assets/6d37f0e6-fccd-4ae6-8ad9-3a04ca652c5c)
![hom-light2](https://github.com/user-attachments/assets/c11ea7f7-b11e-4836-952a-837039e9e97d)
![hoem-light3](https://github.com/user-attachments/assets/8835aae8-9716-4e3c-8871-9c2fc656513c)
![home-light4](https://github.com/user-attachments/assets/b447e128-3174-4cea-b3a3-badb1da80e03)
![teachers-dark](https://github.com/user-attachments/assets/8abf0b03-d3d5-4e1d-8bc8-8b2c94ff4305)
![academies-dark](https://github.com/user-attachments/assets/9330d3af-fac2-40eb-9e01-f909d479107c)
![blog-dark2](https://github.com/user-attachments/assets/018349f2-a1db-4c2d-b649-617fbd29f965)
![blog-dark1](https://github.com/user-attachments/assets/b4729b05-d595-470f-b96d-81f826dcd062)
![courses-dark-4](https://github.com/user-attachments/assets/f15fdc6f-3862-47a2-8fad-c65be9abb016)
![courses-dark-3](https://github.com/user-attachments/assets/40684a3e-5e31-43da-b70a-170f8b03499d)
![courses-dark2](https://github.com/user-attachments/assets/4f6189ee-4e83-42fc-aae0-c83a8b46de11)
![blog-dark-4](https://github.com/user-attachments/assets/7c933701-55d1-45ca-abb2-2004c25968b6)
![courses-dark](https://github.com/user-attachments/assets/405fd117-6e75-45f9-9324-c3697af422c5)

پروژه بالا عکس هم داره که لینکش اخر ریدمی اومده از اون حتما استفاده کن نیاز شد باز کن بررسی کن عکسا چی هستن و جای مناسب بذار اگه نشد فقط یه گالری مرتب به بهترین شکل ممکن بساز برای استفاده

یه ریپو دیگه هم هست به نظرم خوبه توی رزومه هم اشاره بشه اونم اینه
https://github.com/Matinmmp/LMS-Admin-Front/blob/main/README.md

1. Matinmmp
2. LMS-Admin-Front


Repository navigation
- 
- Code
- Issues
- Pull requests
- Agents
- Actions
- Projects
- Security and quality
- Insights
- Settings
   Files

 tT
- 
- 
- .vscode
- 
- 
- public
- 
- 
- src
- 
- .env
- 
- .env.template
- 
- .gitignore
- 
- LICENSE.md
- 
- README.md
- 
- package-lock.json
- 
- package.json
- 
- postcss.config.js
- 
- tailwind.config.js
1.   LMS-Admin-Front

/
README.md


 Matinmmp
first commit
3f08084 · last year
- Preview
- Code
- Blame
98 lines (54 loc) · 3.47 KB



![Logo](https://ik.imagekit.io/vu5t8xb15vzcx/tr:h-100/android-chrome-512x512_EiumvYoXeA.png?ik-sdk-version=javascript-1.4.3&updatedAt=1669548997842)

# Daisy UI Admin Dashboard Template - DashWind 
[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)

This is a free admin dashboard template that uses **Daisy UI** and React js. It has **fully customizable and themable CSS**  CSS and is powered by Tailwind CSS utility classes. Additionally, it comes with **redux toolkit** and other libraries already set up.


## Preview

🚀 [Live preview](https://tailwind-dashboard-template-dashwind.vercel.app/)


![App Screenshot](https://ik.imagekit.io/vu5t8xb15vzcx/tr:h-600/Screenshot_2023-05-09_at_12.57.37_PM_z94SiShUDS.png?updatedAt=1683617550144)



## Features

- **Light/dark** mode toggle
- Token based user **authentication**
- **Submenu support** in sidebar
- Store management using **redux toolkit**
- **Daisy UI** components and **Tailwind** support
- **Right and left sidebar**, Universal loader, notifications
- **Calendar**, global modal, **chart js 2**  and other components

## Typescript Nest Js Version

[Link](https://github.com/robbins23/admin-dashboard-nextjs-typescript-daisyui)


## Installation

Go to project directory and run (make sure you have node installed first)

```bash
  npm install
  npm start
```
    
## Core Libraries Used

- [React JS v18.2.0](
https://reactjs.org/)
- [React Router v6.4.3](
https://reactrouter.com/en/main)
- [Tailwind CSS v3.3.6](
https://tailwindcss.com/)
- [Daisy UI v4.4.19](
https://daisyui.com/)
- [HeroIcons](
https://heroicons.com/)
- [Redux toolkit v1.9](
https://redux-toolkit.js.org/)
- [React ChartJS 2 v5](
https://react-chartjs-2.js.org/)

## Documentation

[Documentation](https://tailwind-dashboard-template-dashwind.vercel.app/documentation)

## Page Examples

|                          |                               |
:-------------------------:|:-------------------------:
![Dark Mode](https://ik.imagekit.io/vu5t8xb15vzcx/tr:h-600/Screenshot_2023-05-09_at_12.57.37_PM_z94SiShUDS.png?updatedAt=1683617550144) | ![Transations Screenshot](https://ik.imagekit.io/vu5t8xb15vzcx/Screenshot_2023-05-09_at_1.01.54_PM_YiG__JTFu.png?updatedAt=1683619541458) 
![Leads Screenshot](https://ik.imagekit.io/vu5t8xb15vzcx/Screenshot_2023-05-09_at_1.34.56_PM_cdSamaaCmA.png?updatedAt=1683619597855) | ![Setting Screenshot](https://ik.imagekit.io/vu5t8xb15vzcx/Screenshot_2023-01-20_at_12.43.25_PM_xZBThuZdU.png?ik-sdk-version=javascript-1.4.3&updatedAt=1674198832089) 
![Calendar Screenshot](https://ik.imagekit.io/vu5t8xb15vzcx/Screenshot_2023-05-09_at_1.02.03_PM_pObZm43gl.png?updatedAt=1683617549958) | ![Register Screenshot](https://ik.imagekit.io/vu5t8xb15vzcx/Screenshot_2023-01-20_at_12.43.00_PM_1fkpMRG90.png?ik-sdk-version=javascript-1.4.3&updatedAt=1674198831908)





## Preview

🚀 [Live preview](https://tailwind-dashboard-template-dashwind.vercel.app/)


## Roadmap

- Addition of users, chat/ inbox page
- Calendar improments
- Seperate templates based on business functions like CRM, Sales, Project Management


## Contributing

Contributions are always welcome!

## License

[![MIT License](https://img.shields.io/badge/License-MIT-green.svg)](https://choosealicense.com/licenses/mit/)


## Feedback

If you have any feedback, please reach out [here](https://forms.gle/8G7PsvQp8X1Swcf29)



# LMS-Admin-Front
 
  
   به بخش تمپلیت اماده و اینجور چیزا خیلی اشاره نکن

حالا بیا اول ریدمی هارو بده بهم بهد میریم سراغ رزومه
