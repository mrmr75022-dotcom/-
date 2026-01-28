# على جهازك، افتح Terminal أو Command Prompt

# 1. انسخ الملفات من المجلد الذي أعطيتك إياه
cd /path/to/souqna

# 2. تهيئة Git
git init
git add .
git commit -m "Initial commit"

# 3. ربط بالمستودع البعيد (استبدل YOUR_USERNAME باسم المستخدم)
git remote add origin https://github.com/YOUR_USERNAME/souqna.git
git push -u origin main
# -
