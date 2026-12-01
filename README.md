# متوسطة سعد قليل — الحضور والمتابعة

## الإعداد (مرة واحدة)
1. console.firebase.google.com ← Add project.
2. Authentication ← Email/Password ← فعّل.
3. Firestore Database ← Create database.
4. Project settings ← Web app ← انسخ firebaseConfig إلى أعلى public/index.html.
5. **حساب المديرة:** Authentication ← Users ← Add user (بريدها وكلمة سر) ← انسخ UID.
   ثم Firestore ← Start collection `users` ← Document ID = ذلك UID ← الحقول:
   role = principal ، name = المديرة ، classes = (array فارغ)
6. من حساب المديرة داخل التطبيق ← «الأساتذة» ← أضف الأساتذة وحدد أقسامهم.
7. firebase deploy  (بعد firebase init: Hosting + Firestore، وعند سؤال public directory اكتب نقطة . وارفض استبدال index.html)

كل الملفات في مستوى واحد بدون مجلدات: index.html ، manifest.json ، icon-192.png ، icon-512.png ، firebase.json ، firestore.rules ، README.md

## واتساب
يُفتح رابط wa.me برسالة جاهزة، والأستاذ يضغط «إرسال» بنفسه. رقم الولي يُكتب بالصيغة 0555123456 أو 213555123456.
