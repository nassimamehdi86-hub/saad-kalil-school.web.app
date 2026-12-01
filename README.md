# متوسطة سعد قليل — الحضور والمتابعة

## الإعداد (مرة واحدة)
1. console.firebase.google.com ← Add project.
2. Authentication ← Sign-in method ← Email/Password ← فعّل.
3. Firestore Database ← Create database.
4. Project settings ← Web app ← انسخ firebaseConfig إلى أعلى index.html.
5. **حساب المديرة (مرة واحدة):**
   - Authentication ← Users ← Add user
     البريد: principal@saadkalil.app
     كلمة السر: sk#2580   (أي كود تريده بعد sk#)
   - انسخ UID ثم Firestore ← Start collection `users` ← Document ID = ذلك UID ← الحقول:
     role = principal ، name = المديرة ، classes = (array فارغ)
6. **حساب المراقبين (كود مشترك):**
   - Authentication ← Add user ← البريد: supervisor@saadkalil.app ← كلمة السر: sk#2586
   - انسخ UID ← Firestore ← users ← Document ID = UID ← الحقول: role = supervisor ، name = المراقبون ، classes = (array فارغ)
7. انشر قواعد Firestore (firestore.rules) ثم firebase deploy.

## الدخول بالأكواد
- المديرة: باب «الإدارة»، تترك الاسم فارغاً وتكتب كودها (2580).
- المراقبون: باب «المراقبون»، كود فقط (2586) ويرون كل الأقسام.
- الأساتذة وأعضاء الإدارة: الاسم واللقب + كودهم الخاص. تنشئ المديرة حساباتهم من تبويب «الحسابات».
- لتغيير الكود: زر «تغيير كودي» أسفل الصفحة.

## الأكواد والـ QR للتلاميذ
كل تلميذ يحصل على كود من 5 أرقام وQR. اطبع بطاقات القسم من تبويب «التلاميذ». من تبويب «الكود» اكتب الكود أو امسح QR بالكاميرا.
