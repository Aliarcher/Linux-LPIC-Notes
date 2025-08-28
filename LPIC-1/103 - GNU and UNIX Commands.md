📖 103 - GNU and UNIX Commands

🎯 اهداف

تسلط بر دستورات روزمره

کار با redirection و pipe

پردازش متن (grep, sed, awk)

💻 دستورات کلیدی
ls -l
cp file1 file2
mv file1 file2
rm -rf dir/
find / -name "*.conf"
grep "pattern" file.txt
sed 's/foo/bar/g' file.txt
awk '{print $1}' file.txt
tar -czvf backup.tar.gz /etc
vi file.txt

🏋️ تمرین

پیدا کردن همه فایل‌های .log در /var/log

جایگزینی کلمه‌ای در یک فایل با sed

استخراج ستون اول یک فایل CSV با awk

❓ تست

خروجی دستور tar -czvf backup.tar.gz /etc چیست؟

✅ یک آرشیو فشرده از /etc
