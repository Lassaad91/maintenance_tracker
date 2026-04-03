# ⚙️ نظام متابعة أعمال الصيانة
### Maintenance Tracker — SONATRACH-ENI

> تطبيق ويب لمتابعة أعمال الصيانة مرتبط بقاعدة بيانات سحابية (Supabase) ومنشور على GitHub Pages

---

## 🚀 خطوات النشر الكاملة

### الخطوة 1 — إنشاء مستودع GitHub

1. اذهب إلى [github.com](https://github.com) وسجّل دخولك
2. اضغط **New repository** (الزر الأخضر)
3. سمِّه: `maintenance-tracker`
4. اختر **Public**
5. اضغط **Create repository**

---

### الخطوة 2 — رفع الملف

#### الطريقة السهلة (من المتصفح):
1. افتح المستودع الجديد
2. اضغط **Add file** → **Upload files**
3. ارفع ملف `index.html` (أعِد تسمية الملف من `maintenance_tracker_supabase.html` إلى `index.html`)
4. اكتب في خانة الرسالة: `Initial commit`
5. اضغط **Commit changes**

---

### الخطوة 3 — تفعيل GitHub Pages

1. في المستودع اضغط **Settings** (أعلى الصفحة)
2. من القائمة الجانبية اختر **Pages**
3. تحت **Source** اختر:
   - Branch: `main`
   - Folder: `/ (root)`
4. اضغط **Save**
5. انتظر دقيقة واحدة ← ستظهر رسالة:

```
Your site is live at: https://اسمك.github.io/maintenance-tracker
```

🎉 **التطبيق منشور الآن!**

---

### الخطوة 4 — إنشاء قاعدة بيانات Supabase

1. اذهب إلى [supabase.com](https://supabase.com)
2. اضغط **Start your project** → سجّل بحساب GitHub
3. اضغط **New project**:
   - اختر اسماً (مثل: `maintenance-eni`)
   - أدخل كلمة مرور قوية
   - اختر المنطقة: `West EU (Ireland)` أو `US East`
4. انتظر ~2 دقيقة لإنشاء المشروع

---

### الخطوة 5 — إنشاء الجداول في Supabase

1. من القائمة الجانبية اختر **SQL Editor**
2. اضغط **New query**
3. انسخ والصق هذا الكود كاملاً:

```sql
-- جدول الوحدات
create table units (
  id text primary key,
  num text,
  name text,
  equip text,
  collapsed boolean default false,
  created_at timestamptz default now()
);

-- جدول المهام
create table tasks (
  id text primary key,
  unit_id text references units(id) on delete cascade,
  num int,
  desc text,
  unit_type text,
  status text default 'pending',
  assign text default '',
  task_date text default '',
  comments int default 0,
  created_at timestamptz default now()
);

-- السماح بالوصول العام (للفريق)
alter table units enable row level security;
alter table tasks enable row level security;

create policy "public_all" on units
  for all using (true) with check (true);

create policy "public_all" on tasks
  for all using (true) with check (true);
```

4. اضغط **Run** (أو Ctrl+Enter)

---

### الخطوة 6 — الحصول على بيانات الاتصال

1. في Supabase اضغط على ⚙️ **Settings** (أسفل القائمة)
2. اختر **API**
3. انسخ:
   - **Project URL**: `https://xxxxxxxxxxxx.supabase.co`
   - **anon public**: `eyJhbGci...` (المفتاح الطويل)

---

### الخطوة 7 — الربط

1. افتح التطبيق على الرابط: `https://اسمك.github.io/maintenance-tracker`
2. ستظهر شاشة الإعداد تلقائياً
3. الصق **Project URL** و **anon key**
4. اضغط **اتصال وابدأ**
5. ✅ التطبيق الآن متصل بالسحابة!

---

## 🔄 تحديث التطبيق لاحقاً

عند تعديل الملف، ارفعه مجدداً على GitHub:
1. افتح المستودع
2. اضغط على `index.html`
3. اضغط على أيقونة القلم ✏️ (Edit)
4. أو ارفع الملف الجديد مباشرة

GitHub Pages يتحدث تلقائياً خلال ~1 دقيقة.

---

## 👥 مشاركة الفريق

بمجرد نشر التطبيق وربطه بـ Supabase:
- شارك الرابط `https://اسمك.github.io/maintenance-tracker` مع الفريق
- جميع التغييرات تُزامَن كل 8 ثوانٍ تلقائياً
- كل مستخدم يرى نفس البيانات في الوقت الفعلي

---

## 📁 هيكل الملفات

```
maintenance-tracker/
└── index.html          ← التطبيق كاملاً (ملف واحد)
└── README.md           ← هذا الملف
```

---

## 🔧 التقنيات المستخدمة

| التقنية | الاستخدام | التكلفة |
|---------|-----------|---------|
| GitHub Pages | استضافة التطبيق | مجاني |
| Supabase | قاعدة البيانات السحابية | مجاني (حتى 500MB) |
| HTML/CSS/JS | واجهة المستخدم | — |

---

*SONATRACH-ENI Maintenance Tracker • 2026*
