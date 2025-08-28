📖 104 - Devices, Filesystems, FHS
🎯 اهداف

مدیریت دیسک‌ها و پارتیشن‌ها

mount و umount

سیستم فایل‌ها

آشنایی با FHS (Filesystem Hierarchy Standard)

💻 دستورات
lsblk
fdisk -l
mount /dev/sdb1 /mnt
umount /mnt
df -h
du -sh /var/*

🏋️ تمرین

ایجاد یک پارتیشن جدید با fdisk

mount کردن دیسک به /mnt/test

بررسی پرمصرف‌ترین دایرکتوری‌ها با du -sh

❓ تست

دایرکتوری /var/log چه چیزی ذخیره می‌کند؟
✅ فایل‌های لاگ سیستم