# CRM System - نظام إدارة العملاء

## 🚀 للتشغيل على Replit (مجاني)

### الخطوة 1: إنشاء مشروع
1. اذهب إلى [replit.com](https://replit.com)
2. انقر **Create** → **Node.js**
3. ارفع جميع ملفات هذا المشروع

### الخطوة 2: تثبيت التبعيات
```bash
npm install
```

### الخطوة 3: إعداد البيئة
```bash
# أنشئ ملف .env
cp .env.example .env
```

### الخطوة 4: إعداد قاعدة البيانات
```bash
# توليد Prisma Client
npx prisma generate

# إنشاء قاعدة البيانات
npx prisma migrate dev --name init

# إدخال البيانات التجريبية
npx prisma db seed
```

### الخطوة 5: التشغيل
```bash
npm run dev
```

## 🔑 الحسابات التجريبية

| الدور | البريد | كلمة المرور |
|-------|--------|-------------|
| مدير عام | `admin@crm.com` | `Admin123!` |
| إدارة عليا | `exec@crm.com` | `Exec123!` |
| مدير قسم | `cs.manager@crm.com` | `Manager123!` |
| موظف | `cs1@crm.com` | `Employee123!` |

## 📁 هيكل المشروع

```
├── prisma/
│   ├── schema.prisma      ← قاعدة البيانات (SQLite)
│   └── seed.ts            ← بيانات تجريبية
├── src/
│   ├── app/               ← Next.js App Router
│   ├── components/        ← مكونات React
│   ├── lib/               ← المكتبات والأدوات
│   └── types/             ← أنواع TypeScript
├── package.json
└── .env.example
```

## 🛡️ الأمان

- تشفير كلمات المرور بـ Argon2
- JWT Sessions
- CSRF Protection
- XSS Headers
- Role-based Access Control
- Audit Logging

## 🤖 ميزات AI

- اقتراح ردود تلقائية
- البحث في قاعدة المعرفة
- تصنيف التذاكر
- Insights بين الأقسام

## ⚠️ ملاحظات

- قاعدة البيانات SQLite (مناسبة للتجربة)
- للإنتاج: استخدم PostgreSQL
- لتفعيل AI: أضف `OPENAI_API_KEY` في `.env`
