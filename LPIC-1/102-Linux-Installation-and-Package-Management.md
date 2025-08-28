📖 102 - Linux Installation & Package Management
🎯 اهداف

نصب و مدیریت بسته‌ها (dpkg, rpm, apt, yum, dnf)

مدیریت ریپوزیتوری‌ها

مدیریت shared libraries

📝 تئوری

Debian-based: dpkg, apt

RedHat-based: rpm, yum, dnf

مدیریت مخازن: /etc/apt/sources.list, /etc/yum.repos.d/

💻 دستورات
# Debian
dpkg -i package.deb
apt install vim

# RedHat
rpm -ivh package.rpm
yum install vim
dnf install vim

ldd /bin/ls

🏋️ تمرین

نصب یک پکیج (vim) با apt و rpm

بررسی وابستگی‌های یک باینری با ldd

❓ تست

کدام ابزار برای مدیریت بسته‌ها در Debian استفاده می‌شود؟
✅ dpkg