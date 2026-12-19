# reshatube.github.io

ريبو موقع المستخدم على GitHub Pages. جذره هو `https://reshatube.github.io/`.

## الملف الوحيد المهم هنا

`.well-known/assetlinks.json` — ده اللي بيخلي تطبيق أندرويد «على ريشة» يفتح الموقع من غير شريط متصفح.
أندرويد بيدوّر على الملف في جذر الدومين بالظبط: `https://reshatube.github.io/.well-known/assetlinks.json`، مش في مجلد الموقع.

`.nojekyll` مطلوب، لأن GitHub Pages بيخفي أي مجلد بيبدأ بنقطة لو Jekyll شغال.

## البصمات (SHA-256)

دلوقتي في الملف بصمة واحدة: مفتاح الرفع (upload key) اللي الباكدج اتوقّع بيه
(البصمة تبدأ `CE:43:4A` وتنتهي `CB:9E`).

بعد أول رفع على Google Play، جوجل بتعيد توقيع التطبيق بمفتاحها (Play App Signing)،
فالتطبيق اللي على الأجهزة بيتوقّع ببصمة تانية. لازم تتضاف لنفس القائمة:

1. Play Console → Test and release → Setup → App integrity → App signing key certificate.
2. انسخ SHA-256 certificate fingerprint.
3. ضيفها عنصر تاني في `sha256_cert_fingerprints` (فاصلة بينهم)، من غير ما تشيل القديمة.
4. بعد الحفظ، اتأكد إن `https://reshatube.github.io/.well-known/assetlinks.json` بيرجع الملف الجديد.

مهم: متحطش بصمة وهمية أو ناقصة في الملف — أندرويد ممكن يرفض الملف كله.
