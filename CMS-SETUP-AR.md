# لوحة تحكم موقع KMP – خطوات الإعداد

الموقع بيقرا كل النصوص والصور والفيديوهات من `data.json`.
لوحة التحكم موجودة على `/admin` ومبنية بـ Decap CMS، وتسجيل الدخول بإيميل وباسورد عن طريق DecapBridge.

## 1) حساب DecapBridge
افتح https://decapbridge.com/auth/signup واعمل حساب. ده حسابك انت كمالك للموقع.

## 2) توكن GitHub
1. افتح https://github.com/settings/personal-access-tokens/new
2. **Token name**: `kmp-cms`
3. **Expiration**: اختار أطول مدة متاحة، وسجّل تاريخ انتهائها عندك.
4. **Repository access**: اختار **Only select repositories**، وبعدها `kmp-site`.
5. **Permissions**، قسم Repository permissions: خلّي **Contents** على **Read and write**.
6. اضغط **Generate token** وانسخ التوكن. مش هيظهر تاني بعد ما تقفل الصفحة.

## 3) إضافة الموقع في DecapBridge
من الـ Dashboard اختار **Add site**، واملا البيانات دي:
- **Git provider**: GitHub
- **Git repository**: `digitaldatav060-debug/kmp-site`
- **Git access token**: التوكن اللي نسخته
- **Decap CMS login URL**: `https://digitaldatav060-debug.github.io/kmp-site/admin/index.html`
- **Auth type**: **Classic** (دخول بإيميل وباسورد)

اضغط **Create site**. هيطلعلك كود `config.yml` فيه سطر شكله كده:
`identity_url: https://auth.decapbridge.com/sites/xxxxxxxx-xxxx-...`
انسخ الجزء اللي بعد `/sites/`، وده الـ SITE-ID.

## 4) حط الـ SITE-ID في الموقع
1. افتح على GitHub: `admin/config.yml`، واضغط على أيقونة القلم.
2. غيّر `SITE-ID` بالرقم اللي نسخته.
3. اضغط **Commit changes**.
4. استنى دقيقتين لحد ما النشر يخلص.

## 5) جرّب الدخول
افتح https://digitaldatav060-debug.github.io/kmp-site/admin/ وادخل بإيميل وباسورد حساب DecapBridge.

## 6) دعوة العميل
1. في DecapBridge افتح صفحة الموقع، وبعدها **Manage collaborators**.
2. اكتب إيميل العميل واضغط إرسال.
3. هيوصل للعميل إيميل فيه لينك يعمل منه الباسورد بتاعه. لو مش لاقيه، يبص في الـ Spam.
4. بعد كده العميل بيدخل من: https://digitaldatav060-debug.github.io/kmp-site/admin/

## طريقة الاستخدام للعميل
1. ادخل، وبعدها **محتوى الموقع** ثم **الصفحة الرئيسية**.
2. افتح القسم اللي عايز تعدله، وعدّل النص أو اضغط على **Choose different image** عشان تغيّر صورة.
3. **فيديو جديد**: افتح **أعمالنا (الفيديوهات)**، وبعدها **أقسام الأعمال**، واضغط **Add فيديو** وارفع ملف MP4.
4. اضغط **Publish** وبعدها **Publish now**. التعديل بيظهر على الموقع خلال دقيقة لـ 3 دقايق.

## ملاحظات
- GitHub بيرفض أي ملف أكبر من 100 ميجا. ارفع الفيديو مضغوط للويب (MP4 H.264 ‏1080p)، وكل ما يكون أصغر يكون أحسن.
- لو التوكن انتهى، تسجيل الدخول هيفضل شغال لكن الحفظ هيفشل. وقتها اعمل توكن جديد وحطه في إعدادات الموقع في DecapBridge.
