# 📖 101 - System Architecture (معماری سیستم)

این فصل مربوط به بخش اول آزمون **LPIC-1** است و مفاهیم پایه‌ای در مورد معماری سیستم، پردازنده‌ها، پروسه بوت و سطوح اجرا (Runlevels/Targets) را پوشش می‌دهد.

---

## 🎯 اهداف یادگیری
- شناخت انواع معماری سخت‌افزاری (x86, x86_64, ARM, RISC-V)
- درک مراحل بوت سیستم لینوکسی
- آشنایی با **BIOS** و **UEFI**
- کار با **bootloader**‌ها (GRUB2)
- درک مفهوم **runlevels** (SysVinit) و **targets** (systemd)

---

## 📝 توضیحات تئوری

### 🔹 معماری CPU
- **x86 (32-bit)** → معماری قدیمی‌تر
- **x86_64 (64-bit)** → معماری رایج در سرورها و دسکتاپ‌ها
- **ARM** → معماری سبک (اغلب در موبایل‌ها و Raspberry Pi)
- **RISC-V** → معماری متن‌باز در حال رشد

برای مشاهده معماری سیستم:
```bash
uname -m
lscpu

🔹 فرآیند بوت (Boot Process)

BIOS/UEFI → سخت‌افزار اولیه را مقداردهی می‌کند.

Bootloader (GRUB2) → انتخاب کرنل لینوکس یا OS دیگر.

Kernel Initialization → بارگذاری درایورها و راه‌اندازی سیستم فایل root.

Init/Systemd → اجرای سرویس‌ها و آماده‌سازی سیستم برای کاربر.

🔹 Runlevels و Targets

در SysVinit:

0 → Halt

1 → Single user mode

3 → Multi-user, CLI

5 → Multi-user, GUI

6 → Reboot

تغییر runlevel:

init 3

در systemd معادل targets داریم:

systemctl get-default
systemctl isolate multi-user.target
systemctl isolate graphical.target

💻 دستورات مهم

# نمایش معماری سیستم
uname -m

# نمایش جزئیات CPU
lscpu

# بررسی وضعیت بوت و target فعلی
systemctl get-default

# لیست همه targets
systemctl list-units --type=target

# تغییر حالت سیستم به CLI
systemctl isolate multi-user.target

🏋️ تمرین عملی

روی یک VM (مثلاً Ubuntu Server) دستور lscpu را اجرا کن و مشخصات CPU را یادداشت کن.

پیش‌فرض boot target سیستم را بررسی کن (systemctl get-default).

سیستم را به حالت CLI (بدون محیط گرافیکی) ببر و دوباره به GUI برگرد.

فایل پیکربندی GRUB را در /etc/default/grub باز کن و مقدار GRUB_TIMEOUT را تغییر بده، سپس update-grub اجرا کن.

❓ نمونه سوالات تستی

دستور زیر چه کاری انجام می‌دهد؟

uname -m


A) نمایش نام کاربر جاری

B) نمایش معماری ماشین

C) نمایش نسخه کرنل

D) نمایش لیست ماژول‌ها

کدام runlevel در SysVinit برای حالت تک کاربره (Single User) است؟

A) 1

B) 3

C) 5

D) 6

در systemd، معادل runlevel 3 کدام target است؟

A) rescue.target

B) graphical.target

C) multi-user.target

D) reboot.target

✅ پاسخ‌ها: 1-B، 2-A، 3-C


---

این فایل نمونه شامل همه بخش‌های لازم هست:  
- توضیح تئوری  
- دستورات کلیدی  
- تمرین عملی  
- تست‌های چهارگزینه‌ای با جواب  

