# داشبورد مانیتورینگ فولدرهای VMware vCenter در گرافانا و زبیکس

[![Grafana](https://img.shields.io/badge/Grafana-v13%2B%20(Schema%20v2)-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![Zabbix](https://img.shields.io/badge/Zabbix-7.0%20%7C%207.x%20%7C%208.0-D40000?logo=zabbix&logoColor=white)](https://www.zabbix.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](./LICENSE)

> **Language:** [English](./README.md) | فارسی (Persian)

یک داشبورد **کاملاً خودکار (Auto-Discovery)** برای **Grafana v13+ (Schema v2)** که با انتخاب هر فولدر **VMware vCenter** از منوی بالا، تمام ماشین‌های مجازی آن فولدر و زیرفولدرهایش را از زبیکس جمع‌آوری کرده و برای هر زیرفولدر یک تب اختصاصی به صورت داینامیک می‌سازد.

---

## دو نسخه مجزا (Default و Better)

| ویژگی | 🟢 نسخه Default (آماده و بدون پیش‌نیاز اضافه) | 🚀 نسخه Better (کامل و حرفه‌ای) |
| :--- | :--- | :--- |
| **فایل داشبورد** | [`dashboards/vcenter-folder-overview-default.json`](./dashboards/vcenter-folder-overview-default.json) | [`dashboards/vcenter-folder-overview-better.json`](./dashboards/vcenter-folder-overview-better.json) |
| **تمپلیت زبیکس مورد نیاز** | **۱۰۰٪ تمپلیت رسمی `VMware Guest`** (صفر آیتم کاستوم) | تمپلیت رسمی `VMware Guest` + ۲ ریپازیتوری مکمل |
| **Dropdown خودکار فولدرها** | ✅ بله (`QueryVariable`) | ✅ بله (`QueryVariable`) |
| **تب‌های داینامیک زیرفولدر** | ✅ بله | ✅ بله |
| **دقت مصرف مموری** | آیتم‌های رسمی vCenter (`Guest memory usage` و `Host memory usage in percent`) | **مصرف واقعی معادل `htop` / Task Manager** از طریق [ریپازیتوری Aria Operations Memory](https://github.com/AmirHesamNiami/zabbix-vmware-aria-operations-memory) |
| **نمایش Datastore هر دیسک (`scsi0:0`–`scsi0:15`)** | — *(حذف شده برای تمیزی جدول)* | ✅ کامل از طریق [ریپازیتوری VM Datastore Mapping](https://github.com/AmirHesamNiami/zabbix-vmware-vm-datastore-mapping) |
| **سازگاری با Zabbix 7.x / 8.0** | ✅ بله (`useTrends: false`) | ✅ بله (`useTrends: false`) |

### ریپازیتوری‌های مکمل برای **نسخه Better**:
1. **دریافت مموری دقیق ماشین‌ها از VMware Aria Operations (vROps):**
   👉 [**`AmirHesamNiami/zabbix-vmware-aria-operations-memory`**](https://github.com/AmirHesamNiami/zabbix-vmware-aria-operations-memory)
2. **نگاشت دیسک‌های مجازی (`scsi0:0` تا `scsi0:15`) به Datastore در زبیکس:**
   👉 [**`AmirHesamNiami/zabbix-vmware-vm-datastore-mapping`**](https://github.com/AmirHesamNiami/zabbix-vmware-vm-datastore-mapping)

---

## پیش‌نمایش‌ها

![Overview Tab Preview](./docs/images/overview-tab-preview.png)

![Subfolder Table Preview](./docs/images/subfolder-table-preview.png)

---

## نحوه نصب سریع

1. **نسخه دلخواه را دانلود کنید:**
   - برای راه‌اندازی سریع فقط با تمپلیت رسمی زبیکس: [`dashboards/vcenter-folder-overview-default.json`](./dashboards/vcenter-folder-overview-default.json)
   - برای امکانات کامل (مموری واقعی Aria Operations + ستون‌های Datastore): ابتدا دو ریپازیتوری مکمل بالا را در زبیکس راه‌اندازی کنید و سپس [`dashboards/vcenter-folder-overview-better.json`](./dashboards/vcenter-folder-overview-better.json) را ایمپورت کنید.
2. در گرافانا (`v13.0+`) به مسیر **Dashboards → New → Import** بروید و فایل JSON را بارگذاری کنید.
3. از منوهای بالای داشبورد، **Zabbix Datasource** و **vCenter Folder** مورد نظر را انتخاب کنید.

---

## لایسنس و سازنده

منتشر شده تحت لایسنس **MIT** ([LICENSE](./LICENSE)).
**سازنده:** [AmirhesamNiami](https://github.com/AmirHesamNiami)
