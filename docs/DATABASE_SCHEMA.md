# هيكل قاعدة البيانات
## Database Schema

### جدول الموظفين (Employees)
```sql
CREATE TABLE employees (
    id UUID PRIMARY KEY,
    employee_id VARCHAR(50) UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    email VARCHAR(255) UNIQUE,
    phone VARCHAR(20),
    department_id UUID,
    position VARCHAR(100),
    hire_date DATE,
    status ENUM('active', 'inactive', 'suspended'),
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### جدول السجلات (Attendance Records)
```sql
CREATE TABLE attendance_records (
    id UUID PRIMARY KEY,
    employee_id UUID NOT NULL,
    check_in_time TIMESTAMP,
    check_out_time TIMESTAMP,
    date DATE NOT NULL,
    total_hours DECIMAL(5,2),
    status ENUM('present', 'absent', 'late', 'early_departure'),
    notes TEXT,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(id)
);
```

### جدول الأقسام (Departments)
```sql
CREATE TABLE departments (
    id UUID PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    description TEXT,
    manager_id UUID,
    created_at TIMESTAMP,
    updated_at TIMESTAMP
);
```

### جدول الإجازات (Leaves)
```sql
CREATE TABLE leaves (
    id UUID PRIMARY KEY,
    employee_id UUID NOT NULL,
    leave_type ENUM('sick', 'vacation', 'personal', 'unpaid'),
    start_date DATE NOT NULL,
    end_date DATE NOT NULL,
    reason TEXT,
    status ENUM('pending', 'approved', 'rejected'),
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(id)
);
```

### جدول التنبيهات (Alerts)
```sql
CREATE TABLE alerts (
    id UUID PRIMARY KEY,
    employee_id UUID NOT NULL,
    alert_type ENUM('late', 'absent', 'early_departure'),
    message TEXT,
    is_read BOOLEAN DEFAULT FALSE,
    created_at TIMESTAMP,
    FOREIGN KEY (employee_id) REFERENCES employees(id)
);
```