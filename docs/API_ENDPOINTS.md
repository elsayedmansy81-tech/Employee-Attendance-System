# API Endpoints
## نقاط نهاية واجهة البرمجة

### المصادقة (Authentication)
- `POST /api/auth/login` - تسجيل الدخول
- `POST /api/auth/register` - إنشاء حساب جديد
- `POST /api/auth/logout` - تسجيل الخروج
- `POST /api/auth/refresh` - تحديث التوكن

### الموظفين (Employees)
- `GET /api/employees` - الحصول على قائمة الموظفين
- `GET /api/employees/:id` - الحصول على بيانات موظف
- `POST /api/employees` - إضافة موظف جديد
- `PUT /api/employees/:id` - تحديث بيانات موظف
- `DELETE /api/employees/:id` - حذف موظف

### الحضور والانصراف (Attendance)
- `POST /api/attendance/check-in` - تسجيل الحضور
- `POST /api/attendance/check-out` - تسجيل الانصراف
- `GET /api/attendance/records` - الحصول على السجلات
- `GET /api/attendance/records/:employeeId` - سجلات موظف محدد
- `GET /api/attendance/daily-report` - التقرير اليومي
- `GET /api/attendance/monthly-report` - التقرير الشهري

### الأقسام (Departments)
- `GET /api/departments` - قائمة الأقسام
- `POST /api/departments` - إنشاء قسم جديد
- `PUT /api/departments/:id` - تحديث قسم
- `DELETE /api/departments/:id` - حذف قسم

### الإجازات (Leaves)
- `GET /api/leaves` - قائمة الإجازات
- `POST /api/leaves/request` - طلب إجازة
- `PUT /api/leaves/:id/approve` - الموافقة على إجازة
- `PUT /api/leaves/:id/reject` - رفض إجازة

### التنبيهات (Alerts)
- `GET /api/alerts` - التنبيهات
- `POST /api/alerts/:id/mark-as-read` - تأشير التنبيه كمقروء