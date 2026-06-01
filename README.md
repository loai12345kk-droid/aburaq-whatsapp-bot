# Alburaq WhatsApp Bot

بوت واتساب لمنصة البراق للقبولات والمنح الدولية.

## النشر على Render

1. ارفع ملفات المشروع على GitHub.
2. افتح Render واختر New ثم Web Service.
3. اربط مستودع GitHub.
4. الإعدادات:
   - Environment: Node
   - Build Command: npm install
   - Start Command: npm start
5. أضف Environment Variables:
   - VERIFY_TOKEN = alburaq_verify_2026
   - ACCESS_TOKEN = رمز الوصول من Meta
   - PHONE_NUMBER_ID = Phone Number ID من Meta
6. بعد النشر سيعطيك Render رابط مثل:
   https://your-service-name.onrender.com
7. في Meta Webhooks ضع:
   - Callback URL: https://your-service-name.onrender.com/webhook
   - Verify Token: alburaq_verify_2026

## مهم

لا تشارك Access Token مع أي شخص.
الرقم التجريبي من Meta يعمل للتجربة فقط.
