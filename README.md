# Mohamed Bot v2

مشروع ويب وبوت تليجرام خفيف لمساعد ذكي باسم **Mohamed Bot**.

## التشغيل

يتطلب المشروع Node.js 18 أو أحدث وتوكن بوت من BotFather.

```bash
cp .env.example .env
npm start
```

ضع التوكن في ملف `.env` دون رفعه إلى Git:

```text
TELEGRAM_BOT_TOKEN=توكن_البوت
```

بعد التشغيل يدعم البوت الأوامر `/start` و`/help` ويعيد نص الرسائل النصية.

يمكن معاينة واجهة المشروع محليًا عبر:

```bash
python3 -m http.server 8080
```
