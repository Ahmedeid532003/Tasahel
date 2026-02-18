# إعداد المزامنة بين الديسكتوب والويب

كي يعمل التطبيق معًا (أي تعديل في أحدهما يظهر في الآخر):

## 1. قاعدة البيانات المشتركة

يجب أن يستخدم **الديسكتوب (Electron)** و**الباكند (Django)** نفس قاعدة بيانات PostgreSQL.

### إعداد الباكند (Django)

في ملف `.env` في مجلد `tasaheel_backend`:

```
DB_NAME=tasaheel
DB_USER=postgres
DB_PASSWORD=كلمة_مرور_قاعدة_البيانات
DB_HOST=127.0.0.1
DB_PORT=5432
```

تأكد أن `DB_USE_SQLITE` غير معرّف أو `false`.

### إعداد الديسكتوب (Electron)

التطبيق يخزّن إعدادات قاعدة البيانات. تأكد أن إعدادات الاتصال مطابقة للباكند (نفس الـ host، port، db_name، user، password).

## 2. تشغيل الخوادم

1. **PostgreSQL**: شغّل خادم قاعدة البيانات
2. **Django**: `cd tasaheel_backend && python manage.py runserver`
3. **Vite (الويب)**: `cd tasaheel_desktop && npm run dev`
4. **Electron (الديسكتوب)**: `cd tasaheel_desktop && npm run electron:dev`

## 3. طريقة العمل

- **الديسكتوب**: يقرأ ويكتب مباشرة على PostgreSQL عبر Electron
- **الويب (في المتصفح)**: يقرأ ويكتب عبر API الباكند على نفس PostgreSQL

أي إضافة أو تعديل في أحدهما سيظهر فوراً في الآخر عند التحديث/إعادة التحميل.
