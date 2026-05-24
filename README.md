# RSI Scanner Pro

## خطوات الرفع على GitHub و Render

### 1️⃣ رفع الملفات على GitHub

افتح terminal أو Git Bash وشغّل هذه الأوامر:

```bash
cd rsi-scanner
git init
git add .
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO_NAME.git
git push -u origin main
```

استبدل `YOUR_USERNAME` و `YOUR_REPO_NAME` باسمك واسم الريبو.

---

### 2️⃣ إعداد Render (مجاني 24/7)

1. افتح [render.com](https://render.com) وسجّل دخول
2. اضغط **New → Web Service**
3. اختر **Connect a repository** وربط حسابك بـ GitHub
4. اختر الريبو `rsi-scanner`
5. اضبط الإعدادات:
   - **Name:** rsi-scanner-pro (أو أي اسم)
   - **Region:** أقرب منطقة
   - **Branch:** main
   - **Runtime:** Node
   - **Build Command:** `npm install`
   - **Start Command:** `npm start`
   - **Plan:** Free
6. اضغط **Create Web Service**

بعد 2-3 دقائق يعطيك رابط مثل:
`https://rsi-scanner-pro.onrender.com`

---

### 📁 هيكل الملفات

```
rsi-scanner/
├── public/
│   └── index.html    ← التطبيق كله هنا
├── server.js         ← سيرفر Express
├── package.json      ← إعدادات Node.js
├── .gitignore
└── README.md
```

---

### ⚠️ ملاحظة مهمة

الخطة المجانية في Render تُوقف السيرفر بعد 15 دقيقة من عدم الاستخدام.
لتشغيله 24/7 مجاناً، استخدم [UptimeRobot](https://uptimerobot.com):
1. سجّل في UptimeRobot مجاناً
2. أضف Monitor من نوع HTTP
3. ضع رابط Render الخاص بك
4. اضبط الفاصل الزمني على 5 دقائق
