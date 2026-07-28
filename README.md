# AGP Telegram Alerts

بوت مستقل يراقب جميع عقود Binance USDT Perpetual ويرسل إشارات:

- PRE BUY / PRE SELL: من 61% إلى 69%
- EARLY BUY / EARLY SELL: من 70% إلى 84%
- GOLD BUY / GOLD SELL: من 85% إلى 100%

الفريمات الافتراضية: 15m و1h و4h.

## التشغيل على Railway

1. أنشئ مستودع GitHub جديدًا.
2. ارفع جميع ملفات هذا المجلد إلى المستودع.
3. في Railway اختر New Project ثم Deploy from GitHub Repo.
4. أضف Variables:

```env
TELEGRAM_BOT_TOKEN=توكن_البوت_الجديد
TELEGRAM_CHAT_ID=-100xxxxxxxxxx
TIMEFRAMES=15m,1h,4h
SEND_STARTUP_TEST=true
```

5. اضغط Deploy.
6. ستصلك رسالة اختبار عند بدء التشغيل.

## مهم

لا تضع التوكن داخل الكود ولا ترفعه إلى GitHub. ضعه فقط في Variables داخل Railway.

## منع التكرار

يرسل كل نوع إشارة مرة واحدة فقط لكل عملة وفريم وشمعة. إذا انتقلت الشمعة من PRE إلى EARLY ثم GOLD، يمكن أن تصل رسالة لكل مرحلة لأنها إشارات مختلفة.

## فحص التشغيل

افتح رابط Railway العام ثم:

- `/`
- `/health`

سيظهر عدد العقود، وعدد مسارات WebSocket، وعدد الرسائل المرسلة.

## تحديث v2

- تخفيف ذكي لشروط PRE وEARLY.
- إرسال اختبار BTCUSDT كامل عند التشغيل.
- كتابة إحصائية في Logs كل 5 دقائق.
