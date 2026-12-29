# They Social — مرجع نهایی معماری Authentication 1.5

نسخه 1.5 (اصلاح‌شده با تأیید L-1 و D-2)، تاریخ 29 دسامبر 2026. این سند قرارداد کامل Authentication و Session پروژه They Social است. برای پیاده‌سازی، سند دیگری لازم نیست.

## 1. وضعیت سند و دامنه

### 1.1 وضعیت

- این سند **نسخه اصلاح‌شده نامزد نهایی 1.5** پس از اعمال تصمیم‌های تأییدشده **L-1** و **D-2** است و تا مقایسه و تأیید نهایی مالک پروژه، پیاده‌سازی مراحل باقی‌مانده ادامه نمی‌یابد.
- بخش‌های 1 تا 28 قرارداد است. تست‌ها در بخش 29، شکاف‌های سورس در 30، برنامه اجرا در 31 و تصمیم‌ها و تاریخچه در 32 هستند. همه جزو سندند.
- هیچ خط کد، Schema یا Migration پروژه برای تهیه این سند تغییر نکرده است.
- هیچ تست پذیرشی اجرا نشده است. آزمایش‌هایی که انجام شد روی مدل مرجع و دیتابیس محلی جدا بود و در گزارش ممیزی جداگانه ثبت شده است.
- هر جا نوشته شده **«پیشنهاد»** همراه یک شناسه مثل P-1، آن رفتار هنوز تصمیم مالک را می‌خواهد. فهرست کامل در 32.1 است. هیچ مورد باز دیگری در متن پنهان نیست.

### 1.2 برچسب ادعاها

| برچسب | معنی |
| --- | --- |
| قرارداد | رفتاری که پیاده‌سازی باید داشته باشد |
| سورس | با خواندن کد `mini-twitter-session-core-v1.2.6` دیده شده است |
| آزمایش مدل | روی PostgreSQL 16.16 محلی، با DDL ساخته‌شده از `schema.prisma` پروژه و یک مدل مرجع دیده شده است. اثبات رفتار کد یا دیتابیس پروژه نیست |
| مستندات | از سند رسمی PostgreSQL، Next.js، Vercel، Supabase یا Upstash آمده است |
| اثبات‌نشده | شاهدی وجود ندارد و باید آزمایش شود |

### 1.3 دامنه

داخل دامنه: مدل داده، قفل و تراکنش، Token و چرخش، Signin، خروج، Switch، حذف حساب، تغییر و Reset رمز، تغییر ایمیل، مدیریت نشست، Cookie، CSRF، رفتار COMMIT نامعلوم، پاک‌سازی، Rate Limiting، قرارداد کلاینت، log و حریم خصوصی.

بیرون از دامنه در بخش 28.3 آمده است.

### 1.4 تصمیم‌های پایه

این تصمیم‌ها قبلاً با مالک بسته شده‌اند و 1.5 آن‌ها را نگه می‌دارد:

| کد | تصمیم | بخش |
| --- | --- | --- |
| N1 | LOGOUT_ALL همه Sessionهای User فعال را در همه Installationها لغو می‌کند، با رمز و tokenVersion+1 | 13 |
| N2 | (جایگزین‌شده با D-2) ISSUE هیچ نوشتن دیتابیسی و هیچ قفلی ندارد و فقط محاسبه امضای HMAC است. اعتبار Pending هنگام ارائه و زیر قفل PROMOTE سنجیده می‌شود | 10، 32.3 |
| N3 | بازیابی Proof دومرحله‌ای است | 8 |
| N4 | نام رویداد Credential Reuse است، نه سرقت. تشخیص برای همه Familyهای ارائه‌شده انجام می‌شود | 7.5 |
| N5 | «خروج همه حساب‌های این مرورگر» عمل محصول نیست | 12.4 |
| N6 | حساب فعال فقط در جدول InstallationActiveAccount است و در همان تراکنش عملیات نوشته می‌شود | 3.2 |
| N7 | در ورود تکراری معتبر، آخرین ورود برنده است. Operation ID وجود ندارد | 11.4 |
| N8 | قرارداد Session به Redis وابسته نیست | 23 |
| D-1 | (منسوخ با تأیید D-2) با حذف جدول PendingRotationToken در D-2، موضوع رشد ردیف‌های جدول Pending برطرف شده است | 22.2، 32.3 |
| L-1 | ترتیب قفل نهایی تأییدشده: Installation → User → Session → PasswordResetToken → PendingEmailChange. DeviceAccount سطح قفل مستقل ندارد و Installation تغییرات عضویت آن را پوشش می‌دهد؛ User دروازه همه نویسندگان Session است؛ Switch و مرحله 1 بازیابی فقط Installation را قفل می‌کنند | 5.1 تا 5.3، 13 |
| D-2 | Pending چرخش بدون جدول دیتابیس و به‌صورت HMAC-SHA256 بدون حالت (`P = r.exp.kid.mac` روی `pending-v1\|sessionId\|A\|r\|exp`) است؛ ISSUE به دیتابیس نمی‌نویسد و جدول PendingRotationToken حذف می‌شود | 6.2، 10، 32.3 |

تصمیم‌های **L-1** (ترتیب قفل نهایی، بخش 5.1 تا 5.3) و **D-2** (Pending امضاشده و بدون جدول، بخش 10 و 32.3) توسط مالک تأیید شده و در سراسر این سند اعمال شده‌اند. سایر تصمیم‌های باز هنوز در 32.1 منتظر تصمیم مالک هستند.

## 2. اصطلاحات و تعاریف

| اصطلاح | تعریف |
| --- | --- |
| User | صاحب حساب. `User.tokenVersion` با هر تغییر رمز، Reset و LOGOUT_ALL یکی زیاد می‌شود |
| Installation | یک مرورگر. ردیف `ClientInstallation`. ستون userId ندارد و می‌تواند تا 5 User داشته باشد |
| Proof | مقدار تصادفی 256 بیتی در Cookie که نشان می‌دهد مرورگر همان Installation است. فقط hash آن ذخیره می‌شود. احراز هویت User نیست |
| DeviceAccount | عضویت یک User در یک Installation، در یکی از 5 Slot |
| accountId | شناسه DeviceAccount، همان مقدار نشانی `/a/{accountId}`. شناسه User، Session یا Slot نیست |
| Session | نشست یک DeviceAccount |
| Family | همه Tokenهای یک Session در طول عمرش، با `familyId` یکتا. هر Session دقیقاً یک Family دارد |
| حساب فعال | DeviceAccountی که ردیف InstallationActiveAccount برای یک Installation نام می‌برد. مدرک نیست |
| ارائه‌شده | Token یا Proofی که در همین درخواست آمده است. مقدار خالی یعنی ارائه نشده |
| برنده | Family با حکم ACCEPT یا PROMOTE (6.3) که شماره Slot نام Cookie آن با Slot واقعی DeviceAccount برابر است |
| مدرک | Token فعال یا Pending زنده ارائه‌شده یک Family برنده |
| مدرک هدف | مدرک Family حسابی که عملیات روی آن است |
| درخواست‌کننده | یک Family برنده در Installation انتخاب‌شده. فعال بودن آن حساب شرط نیست |
| شاهد | فقط در بازیابی: مدرکی که Session آن معتبر است و userId آن همان User واردشونده است |
| RE-JUDGE | مدرکی که پیش از قفل معتبر بود زیر قفل معتبر نیست. تراکنش ROLLBACK می‌شود و درخواست یک بار از نو داوری می‌شود |
| PLAN_CHANGED | فقط در Signin: Installation یا Proof انتخاب‌شده زیر قفل عوض شده است. انتخاب از نو انجام می‌شود |
| primary | نمونه اصلی PostgreSQL. همه خواندن‌ها و نوشتن‌های این قرارداد روی آن است، نه replica |
| now_utc | زمان دیتابیس، بریده‌شده به میلی‌ثانیه (5.4) |

## 3. مدل داده

همه ستون‌های زمان `timestamp(3)` بدون ناحیه و همیشه UTC هستند.

### 3.1 جدول‌های موجود

| جدول | فیلدهای مهم | قیدها |
| --- | --- | --- |
| User | id، email، passwordHash، tokenVersion، deletedAt | یکتا: username، email |
| ClientInstallation | id، proofHash، createdAt، lastSeenAt، revokedAt، revokedReason | یکتا: proofHash |
| DeviceAccount | id، installationId، userId، slot (`SLOT_1` تا `SLOT_5`) | یکتا: (installationId, slot) و (installationId, userId) |
| Session | id، userId، deviceAccountId، tokenHash، familyId، tokenVersion، remember، rotatedAt، lastSeenAt، expiresAt، absoluteExpiresAt، revokedAt، revokedReason | یکتا: tokenHash. ایندکس یکتای جزئی `Session_one_unrevoked_per_device_account` روی deviceAccountId با شرط `revokedAt IS NULL` |
| ConsumedToken | tokenHash، sessionId، userId، familyId، consumedAt، expiresAt | یکتا: tokenHash |
| PasswordResetToken | userId، tokenHash، expiresAt، usedAt | یکتا: tokenHash |
| PendingEmailChange | userId، newEmail، tokenHash، expiresAt، usedAt | یکتا: userId، newEmail، tokenHash |
| AuthEvent، SessionHistory | رویدادهای امنیتی و تاریخچه ورود | قید امنیتی ندارند |

### 3.2 تغییرهای لازم در مدل

| تغییر | ریسکی که کم می‌کند |
| --- | --- |
| جدول تازه InstallationActiveAccount | حساب فعال فقط یک منبع دارد؛ Cookie نمی‌تواند با دیتابیس اختلاف داشته باشد |
| یکتای تازه DeviceAccount(installationId, id) | لازمه FK مرکب ردیف بعد |
| جدول تازه PendingInstallationProof | گم‌شدن پاسخ بازیابی، Proof جاری را از بین نمی‌برد |
| `Session.familyId` یکتا، به جای ایندکس ساده | یک Family هرگز به دو Session تعلق نمی‌گیرد |
| CHECK روی Session: `expiresAt <= absoluteExpiresAt` | تمدید نشست هرگز از سقف مطلق نمی‌گذرد |

**InstallationActiveAccount**

| فیلد | قید |
| --- | --- |
| installationId | کلید اصلی؛ هر Installation حداکثر یک ردیف |
| deviceAccountId | NOT NULL |
| updatedAt | NOT NULL |
| (installationId, deviceAccountId) | FK مرکب به DeviceAccount(installationId, id)، ON DELETE CASCADE، ON UPDATE RESTRICT |

نویسندگان آن فقط Signin، Switch، LOGOUT_CURRENT، LOGOUT_ALL و REMOVE_DEVICE_ACCOUNT هستند، در همان تراکنش عملیات و زیر قفل ردیف Installation. ردیفی که حسابش دیگر برنده ندارد می‌ماند و نادیده گرفته می‌شود.

**PendingInstallationProof**

| فیلد | قید |
| --- | --- |
| proofHash | کلید اصلی |
| installationId، userId | NOT NULL؛ FK با ON DELETE CASCADE، ON UPDATE RESTRICT |
| baseProofHash، createdAt، expiresAt | NOT NULL؛ CHECK: `expiresAt > createdAt` |

ایندکس‌ها: installationId، userId و expiresAt. روی installationId یا (installationId, userId) یکتا نیست، چون دو مرحله 1 هم‌زمان مجاز است.

### 3.3 رفتار حذف

| حذف | اثر در دیتابیس | آیا ناوردایی را می‌شکند؟ |
| --- | --- | --- |
| DeviceAccount | ردیف حساب فعال CASCADE حذف می‌شود؛ `Session.deviceAccountId` برابر NULL می‌شود | خیر، چون REMOVE پیش از حذف همه Sessionهای آن را لغو می‌کند. Session با deviceAccountId تهی هرگز معتبر نیست (6.1) |
| Session | ConsumedToken.sessionId برابر NULL می‌شود (جدول PendingRotationToken با D-2 حذف شده است) | خیر. فقط پاک‌سازی، و فقط پس از پایان نگه‌داری Consumed، Session را حذف می‌کند (22.3) |
| Installation | RESTRICT تا وقتی DeviceAccount دارد؛ Pendingهای Proof CASCADE حذف می‌شوند | خیر. فقط پاک‌سازی حذف می‌کند |
| User (فیزیکی) | DeviceAccount، Session، Tokenهای Reset و درخواست ایمیل CASCADE حذف می‌شوند | سورس User را فیزیکی حذف نمی‌کند و فقط `deletedAt` می‌نویسد |

### 3.4 چه چیزی را دیتابیس تضمین می‌کند و چه چیزی را برنامه

| ناوردا (4.1) | ضامن |
| --- | --- |
| حداکثر یک Session لغونشده برای هر DeviceAccount | دیتابیس: ایندکس جزئی |
| حداکثر یک حساب فعال، و فقط از همان Installation | دیتابیس: کلید اصلی و FK مرکب |
| یک Family برای یک Session | دیتابیس: یکتای familyId |
| مقدار Token تکراری نیست | دیتابیس در هر جدول؛ میان Session و ConsumedToken فقط برنامه (بازبینی PROMOTE) |
| Session لغوشده زنده نمی‌شود | **برنامه**: هیچ مسیر کدی `revokedAt` را به NULL برنمی‌گرداند |
| مقدار Consumed چیزی را مجاز نمی‌کند | **برنامه**: ترتیب تشخیص 6.2 |
| User یک Session همان User DeviceAccount آن است | **برنامه**: ساخت Session زیر قفل. پرس‌وجوی روزانه ممیزی آن را کنترل می‌کند (26.3) |
| tokenVersion هر Session زنده برابر User است | **برنامه**: هر عملیاتی که tokenVersion را زیاد می‌کند همه را در همان تراکنش لغو می‌کند |

طرح‌های ردشده: FK مرکب Session(deviceAccountId, userId) به DeviceAccount، چون Prisma 7.9 حذف جزئی `SET NULL (deviceAccountId)` را مدل نمی‌کند و ریسک باقی‌مانده کم است؛ Trigger برای جلوگیری از تهی شدن revokedAt، چون فقط خطای برنامه‌نویسی را می‌گیرد و تست T02-09 همان را پوشش می‌دهد.

### 3.5 Migration

- سورس ZIP پوشه migrations ندارد. مخزن GitHub شش Migration دارد که روی دیتابیس خالی فقط 11 جدول می‌سازند و هیچ جدول Authentication در آن‌ها نیست (آزمایش مدل). پس ساخت دوباره Schema از Migrationهای فعلی **ممکن نیست**.
- قدم اول، یک Migration پایه است که کل `schema.prisma` را روی دیتابیس خالی بسازد. قدم دوم، یک Migration جدا برای تغییرهای 3.2.
- CHECK در زبان Schema Prisma نوشته نمی‌شود و SQL دستی می‌خواهد. ایندکس جزئی را Prisma 7.9 خودش تولید می‌کند (آزمایش مدل).
- دیتابیس فعلی کاربر واقعی ندارد. ساخت دیتابیس تازه از Migration ساده‌تر و امن‌تر از وصله کردن دیتابیس موجود است.
- وجود فیزیکی ایندکس جزئی در دیتابیس فعلی **اثبات‌نشده** است؛ تست T01-04 آن را می‌سنجد.

## 4. ناورداهای امنیتی و ثابت‌ها

### 4.1 ناورداها

1. هر Session لغونشده دقیقاً یک Token فعال دارد: `Session.tokenHash`.
2. هر DeviceAccount حداکثر یک Session لغونشده دارد. ردیف منقضیِ لغونشده هم جا را می‌گیرد، پس ساخت Session ابتدا آن را لغو می‌کند.
3. مقدار Consumed، Pending نامعتبر (مرده/منقضی) یا متعلق به Session نامعتبر هیچ عملی را مجاز نمی‌کند.
4. `revokedAt` هرگز به NULL برنمی‌گردد و `revokedReason` پس از نوشتن عوض نمی‌شود.
5. در یک Session، tokenHash و rotatedAt فقط با هم و فقط با PROMOTE عوض می‌شوند. tokenHash هرگز به مقدار قبلی برنمی‌گردد.
6. خطای موقت، خطای غیرمنتظره یا COMMIT نامعلوم، Session را لغو و Cookie را پاک نمی‌کند. تنها استثنا شکست تحویل Cookie در Signin است (11.6).
7. فقط پاسخ موفق (2xx یا نتیجه موفق Server Action) Cookie می‌نویسد یا منقضی می‌کند. تنها استثنا 409 RECOVERY_REQUIRED_RETRY است که فقط Proof منتظر را می‌نویسد.
8. هیچ محدودیت منبعی Session را لغو نمی‌کند.
9. هر نویسنده‌ای که Session یک User را می‌سازد، لغو یا PROMOTE می‌کند، پیش از آن ردیف همان User را قفل کرده است.
10. هیچ عمل کاربرخواسته‌ای بدون عبور از بررسی Origin (بخش 20) اجرا نمی‌شود. تنها نوشتن‌های خودکار یک خواندن معمولی، یعنی تمدید نشست، PROMOTE و REUSE REVOKE، در صفحه‌ها و GETهای دیگر برنامه بدون این بررسی مجازند.

### 4.2 ثابت‌ها

| ثابت | مقدار | منبع |
| --- | --- | --- |
| G، پنجره Grace | 60 ثانیه؛ سن برابر یا کمتر از 60000 میلی‌ثانیه Grace است | تصمیم تأییدشده؛ بازبینی پس از اندازه‌گیری (OPEN-18) |
| فاصله چرخش | 6 ساعت از rotatedAt | سورس: `ROTATION_MIN_INTERVAL_MS` |
| expiresAt هنگام ساخت Session | 7 روز با remember، 1 روز بدون آن، حداکثر تا absoluteExpiresAt | سورس |
| absoluteExpiresAt | 30 روز با remember، 1 روز بدون آن | سورس |
| عمر Pending | کمینه 24 ساعت و absoluteExpiresAt | قرارداد |
| عمر Proof منتظر | 10 دقیقه | قرارداد |
| عمر Cookie Proof | 90 روز | سورس |
| عمر Reset Token و لینک تغییر ایمیل | 15 دقیقه | سورس |
| حساب در هر Installation | 5 | سورس |
| سقف Cookie نشست ارائه‌شده برای ISSUE | 20 | قرارداد |
| کمترین فاصله دو نوشتن lastSeenAt | 15 دقیقه | سورس |
| رمز تازه | 8 نویسه تا 72 **بایت** UTF-8 | قرارداد؛ سورس 72 نویسه را می‌سنجد (16.4) |
| ورودی رمز در Signin و عملیات رمزدار | بیش از 72 بایت همیشه رمز غلط است و bcrypt اجرا نمی‌شود | قرارداد؛ سورس سقف 1024 نویسه دارد (`MAX_PASSWORD_INPUT_LENGTH`) |

## 5. ترتیب قفل و قرارداد تراکنش

### 5.1 ترتیب و نوع قفل

ترتیب ثابت: **Installation، سپس User، سپس Session، سپس PasswordResetToken، سپس PendingEmailChange.** در هر سطح، ردیف‌ها با یک statement و به ترتیب id قفل می‌شوند. سطح تراکنش READ COMMITTED است.

| ردیف | نوع قفل | دلیل |
| --- | --- | --- |
| ClientInstallation | FOR UPDATE | proofHash یکتاست و UPDATE آن خودش همین قفل را می‌خواهد |
| User | FOR NO KEY UPDATE | درج‌های دارای FK به User پشت آن نمی‌مانند |
| User در تأیید ایمیل | FOR UPDATE از ابتدا | email یکتاست. ارتقای قفل وسط تراکنش deadlock می‌سازد: در آزمایش مدل 20 از 40 دور، و با قفل درست صفر از 40 |
| Session | FOR UPDATE | tokenHash یکتاست |
| PasswordResetToken، PendingEmailChange | FOR UPDATE | یک‌بارمصرف‌اند |

DeviceAccount قفل صریح ندارد. هر نویسنده DeviceAccount، InstallationActiveAccount یا PendingInstallationProof قفل ردیف Installation همان مرورگر را دارد، پس قفل جداگانه ریسکی را کم نمی‌کند.

### 5.2 قفل هر عملیات (L-1)

قاعده اصلی: **هر تراکنش حداکثر یک Installation و یک User را قفل می‌کند، و هر نویسنده Session ابتدا User صاحب آن را قفل می‌کند.** ردیف User دروازه همه Sessionهای اوست.

| عملیات | Installation | User | Session | بعد از Session |
| --- | --- | --- | --- | --- |
| Signin | انتخاب‌شده یا تازه‌ساخته | واردشونده | Session لغونشده همان DeviceAccount | — |
| بازیابی، مرحله 1 | بله | — | — | درج PendingInstallationProof |
| بازیابی، مرحله 2 | بله | واردشونده | Session لغونشده همان DeviceAccount | حذف PendingInstallationProofهای Installation |
| PROMOTE | — | صاحب Session | همان Session | — |
| REUSE REVOKE | — | صاحب Session | همان Session | — |
| LOGOUT_CURRENT | انتخاب‌شده | صاحب هدف | هدف | — |
| LOGOUT_ALL | فقط درخواست‌کننده | خواهنده | همه Sessionهای لغونشده User | PasswordResetToken (Q-2)، PendingEmailChange |
| REMOVE_DEVICE_ACCOUNT | انتخاب‌شده | صاحب هدف | Sessionهای لغونشده همان DeviceAccount | حذف DeviceAccount |
| Switch | انتخاب‌شده | — | — | — |
| CHANGE_PASSWORD، RESET_PASSWORD | — | صاحب حساب | همه Sessionهای لغونشده User | PasswordResetToken، PendingEmailChange |
| REVOKE_SESSION، REVOKE_OTHERS | — | صاحب حساب | هدف‌ها و Session جاری | — |
| صدور Reset Token | — | صاحب ایمیل | — | PasswordResetToken |
| درخواست تغییر ایمیل | — | صاحب حساب | — | PendingEmailChange: ردیف خود User و ردیف‌های هم‌ایمیل، با یک SELECT مرتب |
| تأیید ایمیل | — | FOR UPDATE | — | PasswordResetToken، PendingEmailChange |
| ISSUE | بدون تراکنش دیتابیس و بدون قفل (محاسبه HMAC در D-2) | — | — | — |
| خواندن و تمدید نشست | قفل صریح ندارد | — | — | — |
| پاک‌سازی | ردیف‌ها با FOR UPDATE SKIP LOCKED | — | — | — |

**بازبینی پس از قفل.** شناسه‌ها بدون قفل کشف می‌شوند. پس از گرفتن همه قفل‌ها، مدرک با یک statement تازه دوباره سنجیده می‌شود: Session معتبر (6.1)، Token فعال یا Pending زنده، و تعلق DeviceAccount به همان Installation. در عملیاتی که Session را قفل نمی‌کند (Switch، مرحله 1، درخواست‌کننده mode=add و حساب جایگزین) همین خواندن تازه کافی است، چون نتیجه با اجرای پشت‌سرهم دو عملیات برابر است.

### 5.3 چرا چرخه deadlock ساخته نمی‌شود

- هر تراکنش از هر سطح Installation و User فقط یک ردیف دارد، پس دو تراکنش نمی‌توانند در این سطح‌ها ضربدری منتظر هم بمانند.
- سطح Session فقط پس از قفل User همان Sessionها گرفته می‌شود، پس دو تراکنش هرگز هم‌زمان سر Sessionهای یک User رقابت ندارند.
- درج دارای FK روی والد FOR KEY SHARE می‌گیرد که فقط با FOR UPDATE تداخل دارد. تنها دارندگان FOR UPDATE روی User و Session، عملیات این جدول‌اند. تأیید ایمیل پس از User منتظر Installation یا Session نمی‌ماند.
- ISSUE هیچ نوشتن دیتابیسی و هیچ قفلی ندارد (محاسبه محض HMAC در D-2)، پس هرگز قفلی نمی‌گیرد و پشت قفل عملیات دیگر نمی‌ماند.
- یکتای PendingEmailChange.newEmail تنها جایی است که ردیف User دیگر لمس می‌شود. SELECT مرتب بر اساس id پیش از هر حذف و درج لازم است: بدون آن در آزمایش مدل 40 از 80 تراکنش deadlock داد و با آن صفر از 80.

شاهد: 34 سناریوی رقابت و دو بار تصادفی، جمعاً بیش از 75 هزار عملیات، بدون deadlock (آزمایش مدل). اثبات برای کد پروژه با T23-02 است.

**چرا این طرح از قفل همه Installationها بهتر است.** در طرح نسخه 1.4، LOGOUT_ALL همه Installationهای User را کشف و قفل می‌کرد و اگر Session تازه‌ای پیدا می‌شد از نو شروع می‌کرد. با ورودهای پیوسته همان User، هر 25 تلاش از 25 تلاش به 409 رسید؛ یعنی کسی که رمز را دارد می‌توانست جلوی «خروج از همه دستگاه‌ها» را بگیرد. با طرح بالا هر 25 تلاش موفق شد، با میانه 13 میلی‌ثانیه (آزمایش مدل).

### 5.4 زمان

- هر زمانی که در یک حکم به کار می‌رود از دیتابیس می‌آید: `date_trunc('milliseconds', clock_timestamp() AT TIME ZONE 'UTC')`. این مقدار now_utc نام دارد. ساعت برنامه، مقدار پیش‌فرض Prisma و `CURRENT_TIMESTAMP` به کار نمی‌روند.
- بریدن به میلی‌ثانیه لازم است، چون ستون‌ها `timestamp(3)` هستند و گرد شدن رو به بالا می‌تواند createdAt را به expiresAt برساند.
- در یک statement، now_utc یک بار محاسبه و همه‌جا همان به کار می‌رود.
- consumedAt دقیقاً برابر rotatedAt همان PROMOTE است.

**receivedAt و judgedAt.** receivedAt با ساعت یکنواخت (monotonic) برنامه، یک بار و پیش از هر await ثبت می‌شود. statement خواندن، زمان دیتابیس را هم برمی‌گرداند. پس از رسیدن جواب آن، زمان سپری‌شده از receivedAt اندازه گرفته می‌شود و:

`judgedAt = زمان دیتابیس منهای زمان سپری‌شده`

این محاسبه سن را هرگز بیشتر از واقعیت نشان نمی‌دهد؛ خطای آن حداکثر برابر زمان رفت‌وبرگشت دیتابیس و همیشه به نفع Grace است. judgedAt پس از انتظار قفل یا داوری دوباره عوض نمی‌شود. اختلاف ساعت برنامه با دیتابیس اثری ندارد، چون فقط اختلاف زمان برنامه به کار می‌رود.

### 5.5 مهلت‌ها

| مهلت | مقدار اولیه | کجا تنظیم می‌شود |
| --- | --- | --- |
| lock_timeout | 1 ثانیه برای هر انتظار قفل | اولین statement تراکنش، با `set_config(نام, مقدار, true)` |
| statement_timeout | 2 ثانیه برای هر statement | همان‌جا |
| timeout تراکنش Prisma | 5 ثانیه | گزینه `$transaction` |
| maxWait | 2 ثانیه | گزینه `$transaction` |
| connectionTimeoutMillis | 2 ثانیه | pool در `lib/prisma.ts` |
| مهلت کل درخواست | 10 ثانیه | پوشش مشترک تراکنش |

عددها مقدار شروع‌اند و پس از اندازه‌گیری تنظیم می‌شوند (OPEN-18). connectionTimeoutMillis لازم است: بدون آن، در آزمایش مدل، درخواست پشت pool پر بی‌سقف منتظر ماند و maxWait آن را محدود نکرد. مقدار true در set_config یعنی تنظیم با پایان تراکنش از بین می‌رود و به درخواست بعدی همان اتصال نمی‌رسد؛ این برای pooler هم لازم است.

bcrypt هرگز داخل تراکنش اجرا نمی‌شود. زیر قفل فقط برابری hash رمز، یا در Signin برابری tokenVersion، بازبینی می‌شود.

### 5.6 طبقه‌بندی خطا

کد خطا از **originalCode** داخل خطای Prisma خوانده می‌شود، نه از کد بیرونی P20xx. کد بیرونی به‌تنهایی کافی نیست، چون یک رخداد در SQL خام و ORM کد متفاوت دارد.

| رخداد | شکل در SQL خام | شکل در ORM | دسته |
| --- | --- | --- | --- |
| 40P01 deadlock | P2010، originalCode | **P2039**، originalCode | رقابتی |
| 55P03 مهلت قفل | P2010، originalCode | **P2039**، originalCode | رقابتی |
| 57014 مهلت statement | P2010، originalCode | P2039* | رقابتی |
| 40001 | P2010، originalCode | P2034 | غیرمنتظره؛ این قرارداد Serializable ندارد |
| 23505 یکتا | P2010 | P2002 **بدون** `meta.target`؛ نام قید در `meta.driverAdapterError.cause` | طبق نام قید (5.7) |
| 23503 کلید خارجی | P2010؛ نام قید در constraint.index | P2003* | طبق نام قید |
| 23514 CHECK | P2010 | ناشناخته* | غیرمنتظره |
| 25006 دیتابیس فقط‌خواندنی | P2010* | ناشناخته* | زیرساختی |
| خانواده 08، خانواده 53، 57P01، 57P02، 57P03 | P2010* | P2037* برای 53300 | زیرساختی |
| دسترس‌ناپذیری دیتابیس | P2010 با kind برابر DatabaseNotReachable | P1001* | زیرساختی |
| ECONNRESET، ETIMEDOUT | P2010\* با kind متناظر | P1017\*، P1008\* | زیرساختی |
| بسته شدن اتصال | Error بدون code: «Connection terminated unexpectedly» | همان | زیرساختی؛ هنگام COMMIT نامعلوم (بخش 21) |
| اتصال کشته‌شده وسط تراکنش | Error بدون code: «Client has encountered a connection error and is not queryable» | همان | زیرساختی |
| نرسیدن اتصال از pool | Error بدون code: «timeout exceeded when trying to connect» | همان، یا P2028 | زیرساختی، با Retry-After: 2 |
| مهلت تراکنش Prisma | — | P2028 | پیش از شروع callback: زیرساختی. پس از آن: نامعلوم |
| هر چیز دیگر | — | — | غیرمنتظره |

این شکل‌ها با Prisma 7.9.0 و adapter-pg روی دیتابیس محلی دیده شده‌اند، جز خانه‌های ستاره‌دار که اثبات‌نشده‌اند و از متن 1.4 یا مستندات آمده‌اند. دو نتیجه مهم:

- نمی‌شود فرض کرد P2010 همیشه کد SQL دارد. اگر originalCode نبود، فقط kind یا متن دقیق سه Error بالا معتبر است و بقیه غیرمنتظره‌اند.
- با هر تغییر نسخه Prisma، adapter-pg یا pg، تست‌های خطای زیرساختی دیتابیس (T05-05، T05-25 و T14-14) دوباره اجرا می‌شوند و شکل خطای همه سطرهای این جدول ثبت می‌شود.

`meta` و `detail` خطا هرگز ثبت نمی‌شوند. detail خطای 23514 کل ردیف، شامل hashها، را دارد (آزمایش مدل).

### 5.7 تلاش دوباره و پاسخ

| وضعیت (همه عملیات دیتابیسی) | تلاش دوباره | پاسخ پایانی |
| --- | --- | --- |
| 40P01 | کل تراکنش، تا 3 تلاش با تأخیر تصادفی 20 تا 100 میلی‌ثانیه | 503 TEMPORARILY_UNAVAILABLE |
| 55P03 یا 57014 | کل تراکنش، تا 2 تلاش، اگر مهلت کل مانده | 503 TEMPORARILY_UNAVAILABLE |
| RE-JUDGE | یک داوری دوباره با همان receivedAt و همان Cookieها | حکم تازه؛ اگر باز RE-JUDGE شد 409 STATE_CHANGED |
| PROMOTE با نتیجه STALE | یک داوری دوباره | حکم تازه؛ STALE دوم 409 TOKEN_ROTATED |
| PLAN_CHANGED در Signin | انتخاب Installation از نو، تا 2 تکرار | 409 STATE_CHANGED |
| نرسیدن اتصال از pool یا P2028 پیش از callback | هیچ | 503 TEMPORARILY_UNAVAILABLE، Retry-After: 2 |
| خطای زیرساختی پیش از فرستادن COMMIT | هیچ | 503 TEMPORARILY_UNAVAILABLE |
| خطای زیرساختی هنگام COMMIT یا P2028 پس از شروع | هیچ؛ بررسی اثر روی primary | بخش 21 |
| 23505 روی ایندکس `Session_one_unrevoked_per_device_account` | هیچ | 409 INSTALLATION_CONFLICT |
| 23505 روی `PendingEmailChange.newEmail` یا `User.email` | هیچ | 409 EMAIL_ALREADY_IN_USE (پیشنهاد P-5) |
| 23505 روی DeviceAccount (installationId, slot یا userId) | هیچ | 500؛ زیر قفل Installation نباید رخ دهد |
| غیرمنتظره | هیچ | 500 INTERNAL_ERROR |

همه پاسخ‌های این جدول بدون Set-Cookie هستند و Sessionای را لغو نمی‌کنند.

### 5.8 مرز تراکنش

- هر عملیات نویسنده دقیقاً یک تراکنش است. تراکنش تو در تو وجود ندارد.
- یک درخواست می‌تواند چند تراکنش مستقل داشته باشد، فقط به این ترتیب: REUSE REVOKE برای هر Family، سپس حداکثر یک PROMOTE، سپس خود عملیات نویسنده. هرکدام به‌تنهایی کامل است و شکست بعدی، قبلی را باطل نمی‌کند. (ISSUE با تأیید D-2 تراکنش دیتابیس ندارد و فقط محاسبه HMAC است.)
- بیرون از تراکنش: bcrypt، ارسال ایمیل، SessionHistory، پردازش امنیتی ورود و پرس‌وجوی موقعیت IP. خطای این‌ها پس از COMMIT نتیجه عملیات را عوض نمی‌کند.
- رویداد AuthEvent عملیات، داخل همان تراکنش نوشته می‌شود.

## 6. ماشین حالت Token و Session

### 6.1 Session

| از | رویداد | به |
| --- | --- | --- |
| (نیست) | Signin یا CHANGE_PASSWORD | LIVE |
| LIVE | PROMOTE | LIVE با tokenHash و rotatedAt تازه |
| LIVE | تمدید نشست | LIVE با expiresAt جلوتر |
| LIVE | گذشتن expiresAt یا absoluteExpiresAt | EXPIRED، پایانی برای احراز |
| LIVE یا EXPIRED | لغو | REVOKED، پایانی |

**Session معتبر** یعنی همه این‌ها: revokedAt تهی؛ expiresAt و absoluteExpiresAt بعد از now_utc؛ User با deletedAt تهی؛ tokenVersion برابر User؛ deviceAccountId پر و متعلق به همان User؛ Installation با revokedAt تهی.

| دلیل لغو | چه عملیاتی می‌نویسد |
| --- | --- |
| SESSION_REPLACED | Signin |
| USER_LOGOUT | LOGOUT_CURRENT |
| LOGOUT_ALL | LOGOUT_ALL |
| PASSWORD_CHANGED | CHANGE_PASSWORD و RESET_PASSWORD |
| TOKEN_REUSE_DETECTED | REUSE REVOKE |
| ADMIN_REVOCATION | REVOKE_SESSION و REVOKE_OTHERS |
| ACCOUNT_REMOVED | REMOVE_DEVICE_ACCOUNT |
| SESSION_COOKIE_DELIVERY_FAILURE | شکست تحویل Cookie در Signin |
| INSTALLATION_REVOKED | رزرو برای لغو کل یک Installation؛ در این قرارداد عملیاتی آن را نمی‌نویسد |

**تمدید نشست.** پس از خواندن موفق، یک UPDATE شرطی جدا می‌تواند lastSeenAt و، فقط با remember، expiresAt را جلو ببرد. شرط‌ها: همان id و tokenHash، لغونشده، منقضی‌نشده، گذشت دست‌کم 15 دقیقه از lastSeenAt. مقدار تازه expiresAt برابر کمینه now_utc+7 روز و absoluteExpiresAt است. شکست آن نادیده گرفته می‌شود و پاسخ خواندن را عوض نمی‌کند.

### 6.2 تشخیص نوع Token

مقدار خام Cookie هش می‌شود و به ترتیب زیر سنجیده می‌شود. اولین سطر منطبق برنده است:

| اولویت | نوع | شرط | اثر |
| --- | --- | --- | --- |
| 1 | Active | hash برابر `Session.tokenHash` | احراز می‌کند، اگر Session معتبر باشد |
| 2 | Consumed | ردیف ConsumedToken دارد (حتی اگر مقدار در قالب Pending امضاشده باشد) | فقط شاهد استفاده دوباره |
| 3 | Pending زنده | قالب `P = r.exp.kid.mac` (10.2 و 32.3): A (مقدار خام Token فعال) در همان درخواست ارائه شده، H(A) برابر `Session.tokenHash` است، mac با مقایسه زمان‌ثابت روی `pending-v1\|sessionId\|A\|r\|exp` با کلید `kid` درست است، exp نگذشته (`exp > now_utc`)، H(P) در ConsumedToken نیست و Session معتبر است | با PROMOTE احراز می‌کند. در عملیات بدون PROMOTE خودش مدرک است |
| 4 | Unknown | هر مقدار دیگر، از جمله P بدون A (مگر اینکه قبلاً فعال یا Consumed شده باشد که در اولویت 1 یا 2 تشخیص داده می‌شود)، P منقضی، P با A کهنه، mac نادرست، kid ناشناخته یا متعلق به Session نامعتبر | نادیده |

انتقال‌ها:

| از | رویداد | به | نوشتن در دیتابیس |
| --- | --- | --- | --- |
| (نیست) | ساخت Session | Active | tokenHash و rotatedAt |
| (نیست) | ISSUE | Pending زنده (یا بی‌اثر/Unknown اگر در رقابت Session تغییر کرده باشد) | هیچ (فقط محاسبه HMAC در D-2) |
| Pending زنده | PROMOTE خودش | Active | tokenHash و rotatedAt |
| Active | PROMOTE یک Pending | Consumed | یک ردیف ConsumedToken در همان تراکنش |
| Pending زنده | PROMOTE یک Pending دیگر | Unknown (نامعتبر/مرده) | هیچ؛ A دیگر Active نیست و mac با tokenHash تازه نمی‌خواند |
| Pending زنده | گذشتن exp آن | Unknown (نامعتبر/مرده) | هیچ |
| Active یا Pending زنده | لغو یا انقضای Session | غیرقابل استفاده | فقط ردیف Session |
| Consumed | پاک‌سازی پس از expiresAt خودش | Unknown | حذف ردیف |

Consumed، Pending نامعتبر (مرده) و Unknown هرگز دوباره Active یا Pending زنده نمی‌شوند. پاک‌سازی Cookie (19.4) به همین تکیه دارد. بررسی تطابق A با tokenHash (و درستی mac) و بررسی اعتبار Session هر دو لازم‌اند: پس از PROMOTE تغییر tokenHash جلوی Pending قدیمی را می‌گیرد، و پس از لغو فقط بررسی اعتبار Session، چون آنجا tokenHash هنوز برابر H(A) است.

### 6.3 داوری هر Family

هر Family مستقل و فقط با Tokenهای ارائه‌شده داوری می‌شود. اولین سطر منطبق برنده است:

| ترتیب | شرایط | حکم |
| --- | --- | --- |
| 1 | Session معتبر نیست | REJECT |
| 2 | دست‌کم یک Pending زنده ارائه شده | PROMOTE |
| 3 | Active ارائه شده | ACCEPT |
| 4 | Consumed ارائه شده و تازه‌ترین سن حداکثر G | ROTATION_GRACE |
| 5 | Consumed ارائه شده و تازه‌ترین سن بیش از G | REVOKE |

- چند Token یک Family در یک درخواست با هم داوری می‌شوند. وجود Active یا Pending زنده یعنی این مرورگر مدرک جاری را دارد، پس Consumed کنار آن شاهد Replay نیست.
- اگر چند Consumed ارائه شده باشد، فقط **تازه‌ترین** consumedAt ملاک است.
- سن برابر judgedAt منهای consumedAt است. سن منفی، یعنی چرخشی که پس از رسیدن این درخواست COMMIT شده، Grace است.
- مرز دقیق: 60000 میلی‌ثانیه Grace و 60001 میلی‌ثانیه REVOKE است.
- Token ناشناخته به Familyای نسبت داده نمی‌شود.

## 7. Resolver و Credential Reuse

Resolver تابع مشترک همه خواندن‌ها و همه عملیات دارای مدرک است.

### 7.1 گام‌ها

1. receivedAt ثبت می‌شود. همه مقدارهای خوش‌فرم Cookie هش می‌شوند.
2. **یک statement** همه Sessionها، ConsumedTokenها، Userها، DeviceAccountها، ClientInstallationها، PendingInstallationProofها و ردیف‌های InstallationActiveAccount مربوط به مقدارهای ارائه‌شده و زمان دیتابیس را می‌خواند. فراخوانی ORM کافی نیست، چون ممکن است چند query بفرستد. سپس Pendingهای چرخش ارائه‌شده در برنامه و بدون query اضافه طبق 6.2 و 32.3 با A خام همان درخواست و کلید امضا سنجیده می‌شوند.
3. هر Family داوری می‌شود (6.3).
4. برای هر حکم REVOKE یک تراکنش REUSE REVOKE (7.5) به ترتیب familyId اجرا می‌شود، در همه Installationها.
5. یک Installation انتخاب می‌شود (7.2).
6. حساب هدف و پاسخ تعیین می‌شود (7.3).
7. اگر عملیات درخواست PROMOTE می‌خواهد (10.4)، برای حساب فعال اجرا می‌شود. با نتیجه STALE گام‌های 2 تا 6 یک بار با همان receivedAt تکرار می‌شوند.

خواندن هرگز ردیف حساب فعال را نمی‌نویسد و حساب دیگری را خودکار انتخاب نمی‌کند، حتی اگر فقط یک برنده مانده باشد.

### 7.2 انتخاب Installation

- **برنده‌دار:** Installation لغونشده با دست‌کم یک Family برنده.
- **در Grace:** Installation لغونشده بدون برنده، با دست‌کم یک Family در ROTATION_GRACE.
- **اثبات‌شده:** Installation لغونشده‌ای که Proof جاری آن ارائه شده است. Proof منتظر کافی نیست.

ترتیب انتخاب:

1. اگر هیچ Installation برنده‌داری نیست، انتخابی انجام نمی‌شود (7.3، گام 1).
2. میان اثبات‌شده‌هایی که برنده‌دار یا در Grace هستند، جدیدترین createdAt و در تساوی بزرگ‌ترین id. اگر برنده‌دار باشد انتخاب می‌شود. اگر در Grace باشد نتیجه 409 TOKEN_ROTATED است و سراغ بعدی نمی‌رود.
3. اگر گام 2 نامزدی نداشت: اگر همه برنده‌ها در یک Installation باشند همان انتخاب می‌شود، وگرنه 409 INSTALLATION_CONFLICT.

Installation انتخاب‌نشده PROMOTE، ISSUE یا عمل کاربرخواسته ندارد. فقط Reuse آن بررسی می‌شود. انتخاب چیزی را لغو یا منقضی نمی‌کند.

پیامد پذیرفته: حساب‌های Installation قدیمی‌تر تا وقتی جدیدتر برنده دارد دیده نمی‌شوند ولی زنده می‌مانند. پس از خروج آخرین حساب جدیدتر، قدیمی‌تر انتخاب می‌شود.

### 7.3 ترتیب پاسخ

حساب هدف این است: برای خواندن‌ها و عملیات متکی به حساب فعال، حساب فعال؛ برای Switch، LOGOUT_CURRENT و حذف حساب دارای Session، حساب `accountId`؛ برای mode=add و حذف حساب خارج‌شده، درخواست‌کننده.

| گام | شرط | پاسخ |
| --- | --- | --- |
| 0 | تکرار خروج (12.3) | طبق 12.3 |
| 1 | هیچ برنده‌ای نیست | به ترتیب: Replay تسویه‌نشده 503 TEMPORARILY_UNAVAILABLE؛ لغو Reuse در همین درخواست 401 CREDENTIAL_REUSE؛ Grace با 409 TOKEN_ROTATED؛ Session لغوشده قبلی با دلیل Reuse 401 CREDENTIAL_REUSE؛ وگرنه 401 UNAUTHENTICATED |
| 2 | انتخاب Installation ناموفق | 409 TOKEN_ROTATED یا 409 INSTALLATION_CONFLICT |
| 3 | حساب هدف برنده دارد | عملیات ادامه می‌یابد. در عملیات متکی به حساب فعال، accountId ناهمخوان 404 ACCOUNT_MISMATCH است |
| 4 | حساب هدف برنده ندارد و Replay تسویه‌نشده‌ای هست | 503 TEMPORARILY_UNAVAILABLE؛ به حساب دیگری fallback نمی‌شود |
| 5 | حساب هدف در Grace است | 409 TOKEN_ROTATED |
| 6 | هیچ‌کدام | عملیات متکی به حساب فعال: 409 NO_ACTIVE_ACCOUNT. هدف صریح: 401 TARGET_NOT_AUTHENTICATED |

- فهرست حساب‌ها هدف ندارد و با هر برنده‌ای در Installation انتخاب‌شده 200 می‌دهد.
- «حساب هدف در Grace است» یعنی حکم Family همان حساب ROTATION_GRACE است و Session آن هنوز به همان DeviceAccount، User و Installation تعلق دارد.
- لغوی که در درخواست قبلی انجام شده مانع 409 Grace نیست.
- Signin با mode=new تابع این جدول نیست. پاسخ آن در بخش 11 است.

### 7.4 Replay تسویه‌نشده

وقتی تراکنش REUSE REVOKE یک Family شکست بخورد یا COMMIT آن تأیید نشود، آن Family «تسویه‌نشده» است.

- هیچ Cookie آن Family منقضی نمی‌شود، تا شاهد Replay در درخواست بعدی دوباره بیاید.
- درخواست جاری ISSUE انجام نمی‌دهد.
- اگر حساب هدف سالم باشد عملیات آن ادامه می‌یابد؛ وگرنه گام‌های 1 و 4 جدول 7.3.
- اگر زیر قفل معلوم شود Session از قبل لغو یا نامعتبر بوده، تسویه شده و حکم آن REJECT است.
- رخداد با sessionId و سطح خطا ثبت می‌شود.

### 7.5 Credential Reuse

| اصطلاح | تعریف | سرور می‌تواند تشخیص دهد؟ |
| --- | --- | --- |
| Credential Reuse | مقدار Consumed یک Family زنده، بدون Active یا Pending زنده همان Family | بله |
| Delayed Request | درخواستی که پیش از چرخش فرستاده و دیر پردازش شده | خیر؛ داخل G بی‌خطر فرض می‌شود |
| Stale Browser Cookie | مرورگر Token فعال را از دست داده است | خیر |
| Credential Theft | شخص دیگری مدرک را برداشته است | خیر؛ فقط با شاهد بیرونی |

**تراکنش REUSE REVOKE:** قفل User، قفل Session، سپس بازبینی: Session لغونشده و معتبر، ردیف Consumed با همان familyId موجود، سن با همان judgedAt بیش از G، و هیچ مقدار ارائه‌شده دیگری Active یا Pending زنده این Family نشده باشد. اگر برقرار باشد لغو با TOKEN_REUSE_DETECTED و یک AuthEvent. هر Family تراکنش جدا دارد، پس شکست یکی دیگری را متوقف نمی‌کند.

**دامنه.** همه Familyهای ارائه‌شده بررسی می‌شوند، حتی حساب غیرفعال یا Installation انتخاب‌نشده، چون مقدار کهنه در هر کدام همان معنی را دارد. لغو همیشه محدود به همان Family است.

**خطر لغو اشتباه.** این حالت‌ها برای سرور یکسان‌اند: درخواست سالمی که بیش از G در صف مرورگر، شبکه یا شروع سرد مانده؛ مرورگر بازیابی‌شده از Backup یا پروفایل کپی‌شده؛ مرورگری که Cookie تازه را از دست داده؛ و شخص دیگری که مقدار قدیمی را دارد. مرورگر زمان ارسال Cookie را اعلام نمی‌کند. بنابراین لغو یک Session سالم با احتمال کم ممکن است و بزرگ کردن G فقط آن را کمتر می‌کند. هیچ متن یا logی نباید Reuse را سرقت قطعی بنامد.

متن پیام کاربر: «برای امنیت، این نشست بسته شد چون یک اعتبارنامه قدیمی دوباره استفاده شد. دوباره وارد شوید. اگر کار شما نبوده، رمز را تغییر دهید.»

### 7.6 تفاوت Resolver و Signin

Signin با mode=new همان تابع انتخاب 7.2 را به کار می‌برد، با چهار تفاوت عمدی:

| تفاوت | دلیل | اثر امنیتی |
| --- | --- | --- |
| REUSE REVOKE اجرا نمی‌کند. Family بیرون از G نه برنده است و نه در Grace | هدف ورود، رسیدن به Session تازه با رمز است و نباید به تراکنش یک Family دیگر وابسته شود | از دست نمی‌رود: Cookie Consumed منقضی نمی‌شود (19.4) و اولین `/me` بعدی همان را داوری و لغو می‌کند. سن فقط بیشتر می‌شود |
| نتیجه گام 2 را در Grace هم می‌پذیرد | خود ورود در آن Installation برنده می‌سازد | هیچ؛ رمز درست داده شده است |
| اگر گام 2 نامزدی نداشت، جدیدترین Installation اثبات‌شده را می‌گیرد، حتی بدون برنده | مرورگر Proof را دارد ولی همه نشست‌ها تمام شده‌اند | هیچ؛ Proof جاری زیر قفل بازبینی می‌شود |
| CONFLICT نمی‌دهد | ورود راه خروج از CONFLICT است | هیچ |

**سازگاری.** پس از ورود موفق در Installation I، درخواست بعدی I را انتخاب می‌کند اگر: پاسخ ورود کامل اعمال شده باشد؛ Session تازه معتبر مانده باشد؛ Proof جاری I عوض نشده باشد؛ و پاسخ دیگری که Token فعال می‌آورد در راه نباشد. اگر چند ورود هم‌زمان باشند، پس از رسیدن همه پاسخ‌ها جدیدترین Installation انتخاب می‌شود و نتیجه به ترتیب رسیدن بستگی ندارد.

## 8. Installation Proof و بازیابی

### 8.1 چرا دو مرحله

اگر مرورگر Proof جاری را گم کرده ولی Token نشست دارد، ورود با رمز درست باید همان Installation را پس بگیرد. اگر Proof در یک مرحله عوض می‌شد و پاسخ گم می‌شد، مرورگر هیچ Proof معتبری نداشت. در طرح دومرحله‌ای، Proof جاری فقط وقتی عوض می‌شود که مرورگر Proof تازه را **نشان داده باشد**. پس گم‌شدن هیچ پاسخی به‌تنهایی دسترسی معتبر را از بین نمی‌برد.

### 8.2 حالت‌های Proof

| حالت | تعریف |
| --- | --- |
| CURRENT | hash آن برابر `ClientInstallation.proofHash` است |
| PENDING | ردیف PendingInstallationProof دارد، منقضی نشده، baseProofHash برابر proofHash جاری است و Installation لغو نشده است |
| DEAD | ردیف دارد ولی منقضی است، base آن قدیمی است یا Installation لغو شده است |
| SUPERSEDED یا ناشناخته | ردیفی ندارد؛ شامل Proof جاری قبلی |

| از | رویداد | شرط زیر قفل | اثر |
| --- | --- | --- | --- |
| (نیست) | مرحله 1 | رمز درست؛ tokenVersion بدون تغییر؛ Installation موجود و لغونشده؛ شاهد همان User در همان Installation | یک ردیف PENDING. proofHash، Sessionها و حساب فعال عوض نمی‌شوند |
| PENDING | مرحله 2 | جدول 8.4، سطر 4 | proofHash برابر H(P)؛ ساخت Session؛ حذف همه ردیف‌های Pending همان Installation |
| PENDING | ورود موفق با Proof جاری | — | همه Pendingهای همان Installation حذف می‌شوند |
| PENDING | مرحله 2 با User دیگر | — | ردیف دست نمی‌خورد و مثل نبود Proof است |
| PENDING | گذشتن 10 دقیقه | — | DEAD |

Proof جاری یک‌بارمصرف نیست و با هر ورود فقط Cookie آن تمدید می‌شود. تغییر رمز و LOGOUT_ALL ردیف Pending را حذف نمی‌کنند، ولی همه شاهدهای قبلی را باطل می‌کنند. پس از آن‌ها ارتقا فقط با رمز جاری و شاهدی ممکن است که **پس از** تغییر ساخته شده باشد. به همین دلیل Proof منتظر قدیمی پس از تغییر اعتبارنامه به‌تنهایی کاری نمی‌کند.

### 8.3 دو مرحله

**مرحله 1.** وقتی انتخاب 11.2 به بازیابی می‌رسد و Proof منتظر معتبری ارائه نشده است: تراکنش با قفل Installation، خواندن تازه tokenVersion و شاهد، حذف ردیف‌های منقضی همان Installation، و درج یک ردیف PENDING. پاسخ 409 RECOVERY_REQUIRED_RETRY است و فقط Cookie Proof منتظر را می‌نویسد.

**مرحله 2.** کلاینت همان Signin را یک بار خودکار تکرار می‌کند. این بار P ارائه شده است. تراکنش قفل Installation، User و Session را می‌گیرد و جدول 8.4 حکم می‌دهد. شاهد پیش از لغو Session قبلی سنجیده می‌شود و PROMOTE نمی‌شود.

Operation ID لازم نیست و Proof خام هیچ‌جا ذخیره نمی‌شود. اگر Cookie مرحله 1 ذخیره نشود، کلاینت پس از یک تکرار متوقف می‌شود و خطا نشان می‌دهد.

### 8.4 حکم مرحله 2 زیر قفل

| سطر | وضعیت | نتیجه |
| --- | --- | --- |
| 1 | User حذف شده یا tokenVersion عوض شده | 401 INVALID_CREDENTIALS |
| 2 | Installation حذف یا لغو شده | 409 RECOVERY_REJECTED |
| 3 | یکی از Proofهای ارائه‌شده همین حالا CURRENT است | PLAN_CHANGED: انتخاب از نو، که این بار ورود عادی با Proof جاری است |
| 4 | یک P ارائه‌شده PENDING است، userId آن همان User است و شاهد همان User در همان Installation معتبر است | ارتقای P و ساخت Session؛ 200 |
| 5 | هر حالت دیگر | 409 RECOVERY_REJECTED |

سطرهای 1، 2 و 5 چیزی نمی‌نویسند. اگر چند P زنده ارائه شوند، P با بزرگ‌ترین createdAt و در تساوی بزرگ‌ترین proofHash ارتقا می‌یابد و بقیه حذف می‌شوند.

### 8.5 سناریوها

| سناریو | نتیجه | تست |
| --- | --- | --- |
| دو مرحله 1 هم‌زمان | دو ردیف PENDING؛ هر کدام که به مرورگر برسد معتبر است | T07-01 |
| پاسخ مرحله 1 گم شود | یک ردیف بی‌دارنده که 10 دقیقه بعد می‌میرد؛ تلاش بعدی دوباره مرحله 1 است | T07-05 |
| تکرار مرحله 2 پس از گم‌شدن پاسخ آن | P اکنون CURRENT است؛ ورود عادی، 200 | T07-05 |
| دو مرحله 2 هم‌زمان با یک P | اولی ارتقا، دومی از سطر 3 ورود عادی؛ هر دو 200؛ یک Session لغونشده می‌ماند | T07-06 |
| دو مرحله 2 با P و P′ جدا | اولی 200؛ دومی 409 RECOVERY_REJECTED اگر P را ارائه نکرده باشد | T07-20 |
| تغییر رمز میان دو مرحله، با رمز قدیمی | 401 INVALID_CREDENTIALS | T07-09 |
| تغییر رمز، با رمز تازه و فقط Token قدیمی | شاهد نیست؛ 200 در Installation تازه | T07-10 |
| تغییر رمز، با رمز تازه و Token تازه همان Installation | ارتقا مجاز؛ Session ساخته‌شده با تغییر رمز SESSION_REPLACED | T07-11 |
| LOGOUT_ALL پیش از خواندن درخواست دوم | شاهد نیست؛ 200 در Installation تازه | T07-12 |
| LOGOUT_ALL پس از خواندن و پیش از قفل | 401 INVALID_CREDENTIALS | T07-13 |
| LOGOUT_CURRENT پیش از خواندن | شاهد نیست؛ 200 در Installation تازه | T07-07 |
| LOGOUT_CURRENT پس از خواندن و پیش از قفل | 409 RECOVERY_REJECTED | T07-08 |
| PROMOTE شاهد پس از خواندن و پیش از قفل | اگر Pending فعال‌شده هم ارائه شده باشد ارتقا؛ وگرنه 409 RECOVERY_REJECTED و تلاش بعدی موفق | T07-25 |
| حذف Installation میان دو مرحله | پیش از خواندن: 200 در Installation تازه. پس از آن: 409 RECOVERY_REJECTED | T06-17 |
| ورود عادی با Proof جاری | مرحله‌ای ندارد؛ 200 و تمدید Cookie Proof | T07-19 |
| ورود با Proof منقضی یا جایگزین‌شده | مثل نبود Proof؛ با شاهد بازیابی، بدون آن Installation تازه | T07-17 |
| Pending متعلق به User دیگر | نادیده؛ ردیف و Cookie آن می‌ماند | T07-14 |
| ورود هم‌زمان چند User به یک Installation | قفل Installation آن‌ها را پشت هم می‌گذارد؛ هر کدام Slot خودش | T06-08 |

**چرا یک statement.** در خواندن جدا، COMMIT یک مرحله 2 دیگر ممکن است میان دو query بیفتد؛ P نه جاری دیده می‌شود و نه منتظر، Installation تازه ساخته می‌شود و دو Session زنده می‌ماند. آزمایش مدل همین خطا را با دو query نشان داد و با یک statement در 900 دور ندید. تست الزامی: T07-23.

## 9. قرارداد مشترک پاسخ‌ها و خطاها

همه پاسخ‌های `/api/auth/*` هدر `Cache-Control: private, no-store` دارند. بدنه خطا همیشه `{ "error": متن, "code": کد }` است و کلاینت فقط از روی `code` تصمیم می‌گیرد.

### 9.1 جدول کدها

| HTTP | code | وضعیت | Retry-After |
| --- | --- | --- | --- |
| 200 | — | موفقیت؛ تکرار بی‌اثر خروج یا Switch | — |
| 400 | INVALID_INPUT | ورودی، Content-Type یا لینک نامعتبر؛ نبود accountId؛ `logoutAll: true` | — |
| 400 | INVALID_PASSWORD | رمز غلط در عملیات حساب | — |
| 401 | INVALID_CREDENTIALS | شناسه یا رمز غلط در Signin، یا تغییر tokenVersion پیش از COMMIT | — |
| 401 | UNAUTHENTICATED | هیچ مدرک معتبری نیست | — |
| 401 | CREDENTIAL_REUSE | مدرک معتبری نیست و یکی از Familyهای ارائه‌شده با TOKEN_REUSE_DETECTED لغو شده است | — |
| 401 | TARGET_NOT_AUTHENTICATED | هدف صریح در این درخواست مدرک معتبر ندارد | — |
| 403 | INVALID_REQUEST_ORIGIN | رد بررسی Origin (بخش 20) | — |
| 403 | EMAIL_NOT_VERIFIED | رمز درست است ولی ایمیل تأیید نشده | — |
| 404 | ACCOUNT_MISMATCH | accountId با حساب فعال نمی‌خواند | — |
| 404 | SESSION_NOT_FOUND | هدف REVOKE_SESSION ناموجود یا متعلق به User دیگر است (پیشنهاد P-4) | — |
| 409 | TOKEN_ROTATED | Grace، یا STALE پس از یک داوری دوباره | — |
| 409 | NO_ACTIVE_ACCOUNT | حساب فعال معتبر نیست ولی برنده دیگری هست. اگر علت Reuse حساب فعال باشد، فیلد `reason` برابر CREDENTIAL_REUSE است | — |
| 409 | INSTALLATION_CONFLICT | برنده‌ها در چند Installation اثبات‌نشده‌اند، یا نقض ایندکس جزئی ناوردای 2 | — |
| 409 | STATE_CHANGED | وضعیت پس از تکرارهای مجاز هنوز در حال تغییر بود | — |
| 409 | ACCOUNT_LIMIT_REACHED | هر 5 Slot پر است | — |
| 409 | SESSION_ENDED | تکرار خروج با Session لغوشده به دلیل PASSWORD_CHANGED یا SESSION_REPLACED | — |
| 409 | INSTALLATION_PROOF_REQUIRED | mode=add یا حذف حساب خارج‌شده بدون Proof جاری | — |
| 409 | RECOVERY_REQUIRED_RETRY | پایان مرحله 1 بازیابی | — |
| 409 | RECOVERY_REJECTED | سطرهای 2 و 5 جدول 8.4 | — |
| 409 | EMAIL_ALREADY_IN_USE | ایمیل تازه متعلق به User دیگر یا درخواست زنده او است (پیشنهاد P-5) | — |
| 429 | RATE_LIMITED | سقف درخواست (بخش 23)؛ فقط وقتی Rate Limiting روشن است | ثانیه تا باز شدن |
| 500 | INTERNAL_ERROR | خطای غیرمنتظره | — |
| 503 | OUTCOME_UNKNOWN | نتیجه COMMIT قابل اثبات نیست | — |
| 503 | TEMPORARILY_UNAVAILABLE | پایان تلاش‌های رقابتی؛ Replay تسویه‌نشده؛ خطای زیرساختی | — |
| 503 | TEMPORARILY_UNAVAILABLE | pool پر، P2028 پیش از callback، یا شکست تحویل Cookie در Signin | 2 |

کد `PASSWORD_CHANGED_SIGNIN_REQUIRED` فقط نتیجه Server Action تغییر رمز است (پیشنهاد P-2).

### 9.2 Server Action

Server Action وضعیت HTTP خودش را ندارد و در build تولید متن خطای پرتاب‌شده به مرورگر نمی‌رسد؛ کلاینت فقط متن عمومی و digest می‌گیرد (آزمایش Next.js 16.2.11).

- هر Server Action یک مقدار برمی‌گرداند: `{ ok: true, ... }` یا `{ ok: false, code }` با همان کدهای 9.1. خطای مورد انتظار پرتاب نمی‌شود.
- هر جا این سند «2xx» می‌گوید، برای Server Action یعنی `ok: true`. نتیجه ناموفق Cookie نمی‌نویسد.
- استثنای مدیریت‌نشده برای کلاینت مثل 500 است.

### 9.3 نقطه‌های ورود

| عملیات | نقطه ورود | ورودی قرارداد |
| --- | --- | --- |
| خواندن حساب فعال، PROMOTE، ISSUE | GET `/api/auth/me` | — |
| فهرست حساب‌ها | GET `/api/auth/sessions` | — |
| Signin | POST `/api/auth/signin` | identifier، password، remember، locale، mode |
| LOGOUT_CURRENT | POST `/api/auth/signout` | accountId |
| LOGOUT_ALL | POST `/api/auth/signout-all` (مسیر تازه) | accountId، password |
| Switch | POST `/api/auth/switch` | accountId |
| REMOVE، حساب دارای Session | DELETE `/api/auth/accounts/{accountId}` | accountId |
| REMOVE، حساب خارج‌شده | Server Action | accountId، password همان حساب |
| CHANGE_PASSWORD | Server Action | accountId، password، newPassword |
| REVOKE_SESSION، REVOKE_OTHERS | Server Action | accountId، password، برای اولی sessionId |
| درخواست تغییر ایمیل | Server Action | accountId، password، newEmail |
| تأیید ایمیل تازه | POST `/api/auth/verify-email-change` | token |
| درخواست Reset | POST `/api/auth/forgot-password` | email |
| مصرف Reset | POST `/api/auth/reset-password` | token، password |

نام مسیر تازه تصمیم پیاده‌سازی است. سورس امروز در DELETE accounts شناسه User می‌گیرد؛ قرارداد accountId است. هر درخواست نوشتن accountId می‌خواهد، جز Signin، Reset رمز و تأیید ایمیل.

## 10. ISSUE و PROMOTE

چرخش دو قدم دارد. ISSUE یک Token تازه (Pending) به مرورگر می‌دهد بدون اینکه Token فعال عوض شود. وقتی مرورگر Pending را در درخواست بعدی نشان داد، PROMOTE آن را فعال و Token قبلی را Consumed می‌کند. پس گم‌شدن پاسخ هیچ‌کدام کاربر را خارج نمی‌کند.

### 10.1 شرط‌های ISSUE

ISSUE فقط در GET `/api/auth/me`، فقط با نتیجه 200 و فقط وقتی همه این‌ها برقرار باشند انجام می‌شود:

1. Active حساب فعال ارائه شده و حکم آن ACCEPT است.
2. دست‌کم 6 ساعت از rotatedAt گذشته است، با now_utc.
3. Pending زنده‌ای از همان Family ارائه نشده است.
4. هیچ Family تسویه‌نشده‌ای در درخواست نیست.
5. تعداد Cookie نشست ارائه‌شده از 20 بیشتر نیست.

### 10.2 صدور و قالب Pending در ISSUE (D-2)

با تأیید **D-2** (بخش 32.3)، ISSUE هیچ تراکنش دیتابیس، هیچ نوشتن، هیچ قفل، هیچ خطای SQL و هیچ COMMIT نامعلومی ندارد و صرفاً محاسبه امضای HMAC است.

**قالب مقدار:** `P = r.exp.kid.mac`

- `r`: مقدار تصادفی 128 بیتی.
- `exp`: کمینه `now_utc + 24 ساعت` و `absoluteExpiresAt` به میلی‌ثانیه.
- `kid`: شماره کلید امضا. راز سرور (`AUTH_PENDING_KEY_1`) در متغیر محیطی نگه داشته می‌شود؛ چرخش کلید با `kid` است و حذف کلید قدیمی فقط Pendingهای صادرشده با آن را بی‌اثر می‌کند و `/me` بعدی دوباره صادر می‌کند.
- `mac`: برابر `HMAC-SHA256` با کلید متناظر `kid` روی رشته `pending-v1|sessionId|A|r|exp` که در آن `A` **مقدار خام** Token فعال است.

**توضیح امنیت و N2:** هر پاسخ `r` جدا دارد، پس دو دارنده یک Token هرگز `P` یکسان نمی‌گیرند و چرخش یکی، دیگری را Consumed می‌کند. لو رفتن راز سرور به‌تنهایی کافی نیست، چون ساخت `P` به `A` خام نیاز دارد و دارنده `A` از قبل وارد است. اعتبار Pending هنگام ارائه و زیر قفل PROMOTE (بخش 10.4) سنجیده می‌شود.

### 10.3 نتیجه ISSUE

چون ISSUE هیچ نوشتن، قفل یا تراکنش دیتابیسی ندارد، خطای SQL، تلاش دوباره یا COMMIT نامعلوم هم ندارد. وقتی پاسخ `/api/auth/me` برابر 200 است و همه شرط‌های 10.1 برقرارند، پاسخ یک Cookie Pending امضاشده در کنار پاک‌سازی عادی Cookieها (19.4 و 19.6) می‌نویسد. اگر نقصی باعث شود رغم وجود Session موعدرسیده هیچ Pendingی صادر نشود، پرس‌وجوی روزانه بخش 26.3 (`Session موعدرسیده بدون هیچ TOKEN_ROTATED در 24 ساعت`) آن را نشان می‌دهد.

### 10.4 PROMOTE

PROMOTE فقط در `/me`، Server Component و درخواست‌های برنامه‌ای که حساب فعال را احراز می‌کنند انجام می‌شود: حداکثر یک PROMOTE موفق در هر درخواست، فقط برای حساب فعال، در تراکنش مستقل و پیش از کار اصلی. Signin، هر دو خروج، Switch، REMOVE، تغییر رمز، تغییر ایمیل، REVOKEها و فهرست حساب‌ها PROMOTE نمی‌کنند و Pending زنده را مستقیم به‌عنوان مدرک می‌پذیرند.

**انتخاب Pending:** فقط از میان Pendingهای زنده ارائه‌شده؛ بزرگ‌ترین exp و در تساوی بزرگ‌ترین H(P) (tokenHash).

**تراکنش:**

1. قفل User، سپس Session.
2. Session معتبر نیست: STALE.
3. tokenHash از قبل برابر H(P) است: موفق، بدون نوشتن.
4. اعتبار Pending امضاشده زیر قفل برقرار نباشد — یعنی A خام در همین درخواست ارائه نشده، H(A) برابر tokenHash فعلی نیست، mac روی رشته `pending-v1|sessionId|A|r|exp` با مقایسه زمان‌ثابت و کلید kid درست نیست، exp گذشته (`exp <= now_utc`)، یا H(P) در ConsumedToken وجود دارد: STALE.
5. وگرنه درج ConsumedToken برای tokenHash قبلی (consumedAt برابر now_utc، expiresAt برابر absoluteExpiresAt به‌علاوه 1 روز)، نوشتن tokenHash و rotatedAt، و AuthEvent از نوع TOKEN_ROTATED.

STALE چیزی نمی‌نویسد. درخواست یک بار دیگر با همان receivedAt داوری می‌شود؛ STALE دوم 409 TOKEN_ROTATED است. شکست زیرساختی PROMOTE پاسخ کل درخواست را 503 می‌کند و کار اصلی اجرا نمی‌شود. PROMOTE خودش Cookie نمی‌نویسد؛ نام‌های مرده را 200 بعدی `/me` پاک می‌کند.

### 10.5 چه چیزی rotatedAt را عوض می‌کند

فقط ساخت Session و PROMOTEی که tokenHash را عوض می‌کند. ISSUE، PROMOTE بدون نوشتن و تمدید نشست آن را عوض نمی‌کنند. پس اگر پاسخ ISSUE گم شود، `/me` بعدی بی‌درنگ دوباره صادر می‌کند.

### 10.6 رقابت‌ها

در همه سطرها وضعیت اولیه یک Session معتبر است که موعد چرخش آن رسیده، مگر خلافش گفته شود. «دیگری» یعنی عملیات رقیب.

| رقابت | ترتیب | رفتار PostgreSQL | وضعیت نهایی مجاز | HTTP و Cookie | تست |
| --- | --- | --- | --- | --- | --- |
| ISSUE با PROMOTE | PROMOTE پیش از خواندن داوری `/me` کامل شود، یا پس از خواندن و پیش از پاسخ کامل شود | ISSUE هیچ نوشتن یا قفلی در دیتابیس ندارد. در حالت اول `/me` وضعیت چرخیده را می‌بیند؛ در حالت دوم مقدار امضاشده `P` به `A` قدیمی بسته است و زیر قفل PROMOTE رد می‌شود | صفر ردیف تازه | 200 (یا وضعیت پس از چرخش)؛ `P` قدیمی با 2xx بعدی پاک می‌شود | T04-03 |
| چند ISSUE | هر ترتیب | هیچ نوشتن یا قفلی در دیتابیس نیست؛ هر `/me` مقدار تصادفی `r` جدا می‌سازد | صفر ردیف تازه | همه 200، هر کدام یک Pending متفاوت | T04-01 |
| ISSUE با LOGOUT_CURRENT، LOGOUT_ALL، تغییر رمز یا حذف Session | رقیب پیش از خواندن داوری `/me` یا پس از آن کامل شود | ISSUE هیچ نوشتن یا قفلی در دیتابیس ندارد. در حالت اول `/me` نتیجه 401 می‌گیرد؛ در حالت دوم `P` امضاشده بلافاصله به دلیل لغو یا حذف Session بی‌اثر است | صفر ردیف تازه؛ Session لغو یا حذف‌شده | 401 یا 200؛ Pending بی‌اثر | T04-03 |
| ISSUE با انقضای Session | لحظه انقضا | یک `now_utc` از خواندن؛ `exp` برابر کمینه `now_utc+24 ساعت` و `absoluteExpiresAt` | صفر ردیف تازه | 200 یا 401 | T04-09 |
| دو PROMOTE یک مقدار | هم‌زمان | دومی پشت قفل User می‌ماند و tokenHash را برابر H(P) می‌بیند | یک چرخش، یک Consumed | هر دو 200 | T03-01 |
| دو PROMOTE دو مقدار | هم‌زمان | دومی می‌بیند H(A) دیگر برابر tokenHash نیست | یک چرخش؛ Session لغو نمی‌شود | برنده 200؛ دیگری 409 TOKEN_ROTATED، یا 200 اگر مقدار برنده را هم دارد | T03-02 |
| PROMOTE با Pending منقضی یا A کهنه | ترتیبی | بازبینی زیر قفل می‌بیند شرط‌های mac، exp یا A برقرار نیست | بدون نوشتن | حکم تازه Family | T03-15 |
| PROMOTE با LOGOUT_ALL، خروج یا تغییر رمز | PROMOTE اول | دیگری پشت قفل User می‌ماند، سپس مدرک را دوباره می‌سنجد | Session لغو، اگر درخواست P را هم داشته باشد | دیگری 200 با P؛ فقط با A: 409 TOKEN_ROTATED | T03-03، T03-04، T03-05 |
| همان | دیگری اول | PROMOTE، revokedAt را پر می‌بیند | tokenHash بدون تغییر | STALE، سپس 401 | T03-03، T03-04، T03-05 |
| پاسخ گم‌شده ISSUE | پاسخ به مرورگر نرسد | هیچ نوشتنی در دیتابیس نبوده است | صفر ردیف تازه؛ `tokenHash` و `rotatedAt` بدون تغییر | درخواست بعدی با A: 200 و صدور دوباره | T04-06 |
| پاسخ گم‌شده PROMOTE | پس از COMMIT | — | P فعال است و مرورگر آن را از زمان ISSUE دارد | درخواست بعدی 200 | T04-06 |
| COMMIT نامعلوم PROMOTE | اتصال هنگام COMMIT قطع شود | انجام‌شده یا نشده | چرخیده یا بدون تغییر | اگر H(P) برابر tokenHash یا در ConsumedToken باشد ادامه؛ وگرنه 503 OUTCOME_UNKNOWN | T14-01 |

## 11. Signin

### 11.1 مراحل

1. بررسی Origin و Content-Type (بخش 20)، اعتبارسنجی بدنه، و در Production Rate Limiting (بخش 23).
2. خواندن User با ایمیل یا نام کاربری و اجرای bcrypt. برای User ناموجود، bcrypt با یک hash ساختگی اجرا می‌شود تا زمان پاسخ وجود حساب را لو ندهد. نتیجه غلط: 401 INVALID_CREDENTIALS و رویداد LOGIN_FAILED بدون متن شناسه.
3. ایمیل تأییدنشده، فقط پس از رمز درست: 403 EMAIL_NOT_VERIFIED.
4. خواندن یک‌statementی (7.1) و انتخاب مسیر (11.2 یا 11.5).
5. تراکنش ساخت Session (11.3).
6. پس از COMMIT تأییدشده، آماده کردن Cookieها و پاسخ 200.
7. بیرون از مسیر پاسخ: SessionHistory و پردازش دستگاه تازه.

### 11.2 انتخاب مسیر در mode=new

| ترتیب | شرط | مسیر |
| --- | --- | --- |
| 1 | دست‌کم یک Proof CURRENT ارائه شده | ورود عادی در Installation انتخاب‌شده طبق 7.6 |
| 2 | یک P ارائه‌شده PENDING همان User است و شاهد همان User در همان Installation هست | مرحله 2 بازیابی |
| 3 | شاهد همان User دقیقاً در یک Installation هست | مرحله 1 بازیابی |
| 4 | وگرنه | Installation تازه، ساخته‌شده داخل همان تراکنش Session |

شاهد User دیگر نادیده گرفته می‌شود. این تشخیص بدون قفل موقت است و زیر قفل تکرار می‌شود.

### 11.3 تراکنش ساخت Session

1. قفل Installation انتخاب‌شده یا درج Installation تازه. Installation حذف‌شده، لغوشده یا Proof غیرجاری: PLAN_CHANGED. در مرحله 2 بازیابی، جدول 8.4 حکم می‌دهد.
2. قفل User. User حذف‌شده یا tokenVersion متفاوت با لحظه bcrypt: 401 INVALID_CREDENTIALS.
3. یافتن DeviceAccount همان User در Installation، یا ساخت آن در کوچک‌ترین Slot خالی. نبود Slot: 409 ACCOUNT_LIMIT_REACHED.
4. قفل و لغو Session لغونشده همان DeviceAccount با SESSION_REPLACED، حتی اگر منقضی باشد.
5. درج Session با id، tokenHash و familyId که برنامه از پیش ساخته است؛ زمان‌ها از now_utc.
6. نوشتن InstallationActiveAccount روی همان DeviceAccount.
7. حذف ردیف‌های PendingInstallationProof همان Installation، به‌روزرسانی lastSeenAt آن، و AuthEvent از نوع LOGIN_SUCCESS.

هیچ نوشتن دیگری در تراکنش دوم نیست. در خطای هر گام، همه چیز، از جمله Installation تازه، ROLLBACK می‌شود.

### 11.4 چه زمانی Session قبلی لغو می‌شود

فقط Session همان User در همان DeviceAccount، فقط پس از رمز درست در همین درخواست، فقط وقتی Proof جاری یا حکم سطر 4 جدول 8.4 زیر قفل برقرار است، و فقط در همان تراکنشی که Session تازه را می‌سازد. درخواستی که یکی از این‌ها را ندارد هیچ Session موجودی را لغو نمی‌کند.

اگر دو ورود معتبر تکراری برسند، آخرین COMMIT برنده است و اولی SESSION_REPLACED می‌شود. سرور آن را از ورود دوباره عمدی تشخیص نمی‌دهد. کاهش ارسال تکراری با کلاینت است (24.3).

### 11.5 mode=add

درخواست‌کننده لازم است: Family برنده با کوچک‌ترین Slot در Installation انتخاب‌شده طبق 7.2. Proof جاری همان Installation هم باید ارائه شده باشد؛ Proof منتظر پذیرفته نیست.

- زیر قفل Installation، ابتدا Proof و سپس مدرک همان درخواست‌کننده با خواندن تازه بازبینی می‌شوند، پیش از هر نوشتن.
- نبود Proof جاری: 409 INSTALLATION_PROOF_REQUIRED، بدون بازیابی و بدون Installation تازه.
- درخواست‌کننده دیگر معتبر نیست: RE-JUDGE. تکرار درخواست‌کننده دیگری را جای آن نمی‌گذارد؛ نتیجه 409 STATE_CHANGED یا حکم تازه همان Family است.
- هیچ برنده‌ای نیست: پاسخ گام 1 جدول 7.3.
- از گام 2 تراکنش 11.3 به بعد یکسان است.

### 11.6 نتیجه، Cookie و شکست

| وضعیت | پاسخ | دیتابیس | Cookie |
| --- | --- | --- | --- |
| موفق | 200 | Session تازه، حساب فعال تازه | Set: Token و Proof جاری (یا P ارتقایافته). Expire: نام‌های Session جایگزین‌شده و پاک‌سازی 19.4 و 19.5، شامل Cookieهای قدیمی |
| رد یا تغییر وضعیت | 401، 403 یا 409 | بدون تغییر، جز ردیف Pending در مرحله 1 | هیچ، جز Proof منتظر در RECOVERY_REQUIRED_RETRY |
| COMMIT نامعلوم، ولی ردیف Session با همان id و tokenHash روی primary دیده شد | 200 | انجام‌شده | مثل موفق |
| COMMIT نامعلوم و دیده نشد | 503 OUTCOME_UNKNOWN | نامعلوم | هیچ |
| نوشتن Cookie روی پاسخ خطا داد | 503 TEMPORARILY_UNAVAILABLE، Retry-After: 2 | Session تازه با SESSION_COOKIE_DELIVERY_FAILURE لغو می‌شود؛ حساب فعال قبلی برنمی‌گردد | هیچ، حتی Cookieهای آماده‌شده |
| پاسخ در شبکه گم شد | به مرورگر نرسیده | Session تازه بی‌دارنده تا ورود بعدی یا انقضا | طبق آنچه رسیده |

- پس از COMMIT، Session دوباره بررسی نمی‌شود. اگر ورود دیگری در همین فاصله آن را جایگزین کرده باشد، پاسخ باز هم 200 است و Token آن مرده است؛ مرورگر با Cookie ورود برنده وارد می‌ماند و `/me` بعدی Token مرده را پاک می‌کند. بررسی اضافه هیچ ریسکی را کم نمی‌کرد، چون جایگزینی یک لحظه پس از آن هم ممکن است.
- خطای موقت پس از تحویل Cookie، Session را لغو نمی‌کند.
- لغو با SESSION_COOKIE_DELIVERY_FAILURE تراکنش جدا با قفل User و Session است. اگر خودش شکست بخورد، پاسخ همان 503 می‌ماند.

## 12. LOGOUT_CURRENT

### 12.1 قرارداد

ورودی accountId است. هدف باید در Installation انتخاب‌شده مدرک داشته باشد. رمز و فعال بودن حساب لازم نیست.

**تراکنش:** قفل Installation، User هدف و Session هدف؛ بازبینی مدرک؛ لغو با USER_LOGOUT؛ انتقال حساب فعال طبق 12.2؛ AuthEvent از نوع LOGOUT.

| موضوع | قرارداد |
| --- | --- |
| دامنه | فقط Session هدف. Session همان User در Installation دیگر، حتی اگر مدرکش ارائه شده باشد، لغو نمی‌شود |
| بدون تغییر | tokenVersion، DeviceAccount، PendingEmailChange، PasswordResetToken |
| موفق | 200. Expire: همه نام‌های ارائه‌شده Session هدف، و پاک‌سازی |
| ناموفق | طبق 7.3، بدون Cookie و بدون تغییر |
| COMMIT نامعلوم | اگر Session هدف با دلیل USER_LOGOUT، LOGOUT_ALL یا INSTALLATION_REVOKED دیده شد: 200. وگرنه 503 OUTCOME_UNKNOWN. هرگز 200 بدون اثبات |

### 12.2 انتخاب حساب جایگزین

این قاعده برای LOGOUT_CURRENT، LOGOUT_ALL (فقط Installation درخواست‌کننده) و REMOVE_DEVICE_ACCOUNT یکی است و در همان تراکنش و زیر قفل Installation اجرا می‌شود:

1. ردیف InstallationActiveAccount خوانده می‌شود. اگر نیست یا حساب دیگری را نام می‌برد، دست نمی‌خورد.
2. کاندیدها Familyهای برنده همین درخواست در همان Installation هستند، جز حساب هدف. در LOGOUT_ALL حساب‌های همان User هم حذف می‌شوند.
3. اعتبار کاندیدها با یک خواندن تازه سنجیده می‌شود: Session معتبر، در همان Installation و همان Slot. کاندید نامعتبر کنار می‌رود. قفل جدا روی کاندید لازم نیست، چون اگر بلافاصله بعد لغو شود، ردیف مثل هر حساب بی‌برنده نادیده گرفته می‌شود.
4. کوچک‌ترین Slot انتخاب می‌شود. بدون کاندید، ردیف حذف می‌شود.

حساب جایگزین Session، Token یا Cookie تازه نمی‌گیرد و PROMOTE نمی‌شود.

### 12.3 تکرار خروج

وقتی `accountId` در این درخواست برنده ندارد ولی Token فعال یک Session **لغوشده** همان DeviceAccount ارائه شده است:

| دلیل لغو آن Session | LOGOUT_CURRENT | LOGOUT_ALL |
| --- | --- | --- |
| LOGOUT_ALL | 200 بی‌اثر | 200 بی‌اثر |
| USER_LOGOUT یا INSTALLATION_REVOKED | 200 بی‌اثر | ترتیب عادی 7.3 |
| PASSWORD_CHANGED یا SESSION_REPLACED | 409 SESSION_ENDED | 409 SESSION_ENDED |
| دلیل‌های دیگر | ترتیب عادی 7.3 | ترتیب عادی 7.3 |

این قاعده پیش از ACCOUNT_MISMATCH سنجیده می‌شود، پس تکرار LOGOUT_ALL هرگز روی حساب جایگزین اجرا نمی‌شود. پس از پاک شدن Cookie قدیمی، تکرار 401 TARGET_NOT_AUTHENTICATED یا 404 ACCOUNT_MISMATCH می‌گیرد و باز هم روی حساب دیگری اثر ندارد.

### 12.4 خروج همه حساب‌های مرورگر

عمل محصول نیست. بدنه با `logoutAll: true` پاسخ 400 INVALID_INPUT می‌گیرد و چیزی را عوض نمی‌کند.

## 13. LOGOUT_ALL

### 13.1 قرارداد

ورودی accountId حساب فعال و رمز آن است. رمز پیش از تراکنش با bcrypt سنجیده می‌شود؛ رمز غلط 400 INVALID_PASSWORD است.

**تراکنش:**

1. قفل Installation درخواست‌کننده.
2. قفل User. passwordHash باید همان مقدار زمان bcrypt باشد، وگرنه RE-JUDGE.
3. قفل همه Sessionهای لغونشده User به ترتیب id، در هر Installation.
4. بازبینی مدرک حساب فعال.
5. tokenVersion+1.
6. لغو همه آن Sessionها با LOGOUT_ALL، شامل Session جاری.
7. باطل کردن PasswordResetTokenهای زنده (پیشنهاد Q-2) و سپس حذف PendingEmailChange.
8. انتقال حساب فعال طبق 12.2 و AuthEvent از نوع SESSIONS_REVOKED_ALL.

| موضوع | قرارداد |
| --- | --- |
| دامنه | همه Sessionهای User در همه دستگاه‌ها. Sessionهای User دیگر، حتی در همان Installation، دست نمی‌خورند |
| ردیف حساب فعال در Installationهای دیگر | می‌ماند و چون برنده ندارد نادیده است |
| موفق | 200. Expire: نام‌های ارائه‌شده همان User در هر Installation، و پاک‌سازی |
| ناموفق | طبق 7.3، بدون Cookie و بدون تغییر |
| COMMIT نامعلوم | اگر Session درخواست‌کننده با دلیل LOGOUT_ALL دیده شد: 200. وگرنه 503 OUTCOME_UNKNOWN |

**تضمین:** پس از COMMIT هیچ درخواست تازه‌ای با Sessionهای قبلی User احراز نمی‌شود، و هیچ Signinای که رمزش پیش از COMMIT بررسی شده Session نمی‌سازد. درخواست‌هایی که پیش از COMMIT از احراز گذشته‌اند تمام می‌شوند. Token Realtime و امضای آپلود بیرون از این تضمین‌اند (بخش 25).

### 13.2 سناریوهای هم‌زمان

I1 و I2 دو Installation و U همان User است. در همه سطرها چرخه deadlock ممکن نیست، چون هر تراکنش یک Installation دارد و همه پشت قفل U ردیف می‌شوند.

| سناریو | ترتیب قفل | نتیجه مجاز | وضعیت نهایی دیتابیس | تست |
| --- | --- | --- | --- | --- |
| دو LOGOUT_ALL از I1 و I2 | اولی I1، U، Sessionها. دومی I2، سپس انتظار U | اولی 200. دومی مدرکش را لغوشده می‌بیند، RE-JUDGE می‌شود و طبق 12.3 نتیجه 200 بی‌اثر می‌گیرد | همه Sessionها LOGOUT_ALL؛ tokenVersion فقط یک بار زیاد شده | T09-10 |
| LOGOUT_ALL، سپس Signin باز | Signin: I2، سپس انتظار U | LOGOUT_ALL با 200؛ Signin با 401 INVALID_CREDENTIALS، چون tokenVersion عوض شده | هیچ Session زنده‌ای | T09-01 |
| Signin اول قفل U را گرفته | LOGOUT_ALL: I1، انتظار U، سپس خواندن Sessionها **پس از** قفل | هر دو 200 | Session تازه هم لغو شده است | T09-01 |
| با PROMOTE | PROMOTE: U، Session | PROMOTE اول: LOGOUT_ALL با P 200، فقط با A 409 TOKEN_ROTATED. LOGOUT_ALL اول: PROMOTE نتیجه STALE و سپس 401 | همه Sessionها لغو، یا در حالت 409 یک چرخش | T03-04 |
| با CHANGE_PASSWORD | CHANGE_PASSWORD: U، Sessionها | تغییر رمز اول: LOGOUT_ALL با رمز قدیمی 409 SESSION_ENDED. LOGOUT_ALL اول: تغییر رمز 401 | یا یک Session تازه با رمز تازه، یا هیچ | T09-11 |
| با REMOVE در I2 | REMOVE: I2، انتظار U | REMOVE اول: هر دو 200. LOGOUT_ALL اول: REMOVE مدرک ندارد، 401 TARGET_NOT_AUTHENTICATED | DeviceAccount حذف شده یا مانده؛ هیچ Session زنده‌ای | T09-12 |
| ورود تازه بلافاصله پس از COMMIT | I، U با tokenVersion تازه | 200 | یک Session تازه؛ مجاز، چون رمز پس از خروج داده شده | T09-01 |
| ورودهای پیوسته همان User | هر Signin پشت U می‌ماند | LOGOUT_ALL همیشه موفق؛ هرگز 409 به خاطر Session تازه | Sessionهای پیش از COMMIT لغو | T09-13 |
| Switch هم‌زمان در I2 | Switch فقط I2 | Switch 200 یا 401 | ردیف I2 ممکن است حساب لغوشده را نام ببرد؛ نادیده است | T09-14 |

## 14. Switch

ورودی accountId هدف است. هدف باید در Installation انتخاب‌شده مدرک داشته باشد. فعال بودن هیچ حسابی شرط نیست.

**تراکنش:** قفل Installation؛ خواندن تازه مدرک هدف **و اینکه DeviceAccount هدف به همین Installation تعلق دارد**؛ نوشتن InstallationActiveAccount. User و Session قفل نمی‌شوند، چون Switch آن‌ها را نمی‌نویسد.

| موضوع | قرارداد |
| --- | --- |
| موفق | 200؛ تکرار بی‌اثر و 200. فقط پاک‌سازی Cookie |
| هدف بی‌مدرک یا در Installation دیگر | 401 TARGET_NOT_AUTHENTICATED، یا 409 TOKEN_ROTATED در Grace |
| بدون | PROMOTE، ISSUE و تغییر Session |
| COMMIT نامعلوم | ردیف حساب فعال هدف را نام می‌برد: 200. وگرنه 503 OUTCOME_UNKNOWN |

بررسی تعلق به Installation حذف‌شدنی نیست. در آزمایش مدل، نسخه بدون آن 77 بار به نقض FK مرکب رسید: دیتابیس جلوی داده غلط را گرفت، ولی پاسخ 500 می‌شد. تست T10-07.

## 15. REMOVE_DEVICE_ACCOUNT

| موضوع | حساب دارای Session در این مرورگر | حساب خارج‌شده |
| --- | --- | --- |
| تعریف | هدف در همین درخواست برنده دارد | هدف در همین درخواست برنده ندارد (پیشنهاد P-3) |
| مدرک لازم | مدرک هدف | رمز همان حساب، Proof جاری همان Installation و یک درخواست‌کننده |
| رمز | لازم نیست | bcrypt پیش از تراکنش؛ برابری hash زیر قفل |
| خطا | طبق 7.3 با هدف صریح | بدون Proof: 409 INSTALLATION_PROOF_REQUIRED. رمز غلط: 400 INVALID_PASSWORD. بدون درخواست‌کننده: 401 یا 409 طبق 7.3 |

**تراکنش:** قفل Installation، User هدف و Sessionهای لغونشده همان DeviceAccount؛ بازبینی؛ لغو آن Sessionها با ACCOUNT_REMOVED؛ انتقال حساب فعال طبق 12.2؛ حذف DeviceAccount؛ AuthEvent از نوع ACCOUNT_REMOVED.

- DeviceAccount هدف باید به Installation انتخاب‌شده تعلق داشته باشد. ناموجود یا متعلق به Installation دیگر: 401 TARGET_NOT_AUTHENTICATED، بدون تفاوت میان این دو.
- موفق: 200 و Expire نام‌های ارائه‌شده هدف. tokenVersion و Sessionهای همان User در مرورگرهای دیگر عوض نمی‌شوند.
- حذف حساب فعال مجاز است. ممنوعیت امروز سورس (`CANNOT_REMOVE_ACTIVE_ACCOUNT`) با انتقال حساب فعال لازم نیست.
- COMMIT نامعلوم: فقط اگر ردیف DeviceAccount با همان id دیگر وجود نداشته باشد 200، وگرنه 503 OUTCOME_UNKNOWN. لغو بودن Session کافی نیست، چون خروج هم همان را می‌سازد.

## 16. تغییر رمز و Reset رمز

### 16.1 CHANGE_PASSWORD

مدرک حساب فعال و رمز فعلی لازم است. bcrypt رمز فعلی و ساخت hash رمز تازه پیش از تراکنش انجام می‌شود.

**تراکنش:** قفل User؛ برابری passwordHash؛ قفل همه Sessionهای لغونشده User؛ بازبینی مدرک؛ نوشتن رمز تازه و tokenVersion+1؛ لغو همه با PASSWORD_CHANGED، شامل Session جاری؛ باطل کردن همه PasswordResetTokenها و حذف PendingEmailChange؛ ساخت Session تازه؛ AuthEvent از نوع PASSWORD_CHANGED.

Session تازه: id، Token و familyId از پیش ساخته؛ همان DeviceAccount؛ tokenVersion تازه؛ کپی remember و absoluteExpiresAt از Session جاری؛ expiresAt طبق پیشنهاد P-1. مقدار Consumed ثبت نمی‌شود، هشدار ورود فرستاده نمی‌شود و حساب فعال تغییر نمی‌کند.

| وضعیت | نتیجه | Cookie |
| --- | --- | --- |
| موفق | `ok: true` | Set: Token تازه با همان Slot. Expire: نام‌های قبلی ارائه‌شده همان User |
| رمز فعلی غلط | INVALID_PASSWORD | هیچ |
| رمز تازه نامعتبر (16.4) | INVALID_INPUT | هیچ |
| COMMIT نامعلوم و ردیف Session با id تازه دیده شد | مثل موفق | مثل موفق |
| COMMIT نامعلوم و دیده نشد | OUTCOME_UNKNOWN | هیچ |
| COMMIT موفق و نوشتن Cookie خطا داد | PASSWORD_CHANGED_SIGNIN_REQUIRED؛ Session تازه لغو نمی‌شود (پیشنهاد P-2) | هیچ |
| پاسخ در شبکه گم شد | رمز عوض شده؛ ورود با رمز تازه | — |

### 16.2 صدور Reset Token

پاسخ `/api/auth/forgot-password` برای ایمیل موجود و ناموجود یکسان و 200 است.

**تراکنش:** قفل User؛ خواندن دوباره ایمیل و deletedAt؛ باطل کردن Tokenهای زنده قبلی؛ درج یک Token تازه با عمر 15 دقیقه. نتیجه: حداکثر یک Token زنده برای هر User. ایمیل فقط پس از COMMIT تأییدشده فرستاده می‌شود. COMMIT نامعلوم: اگر ردیف با hash تازه دیده شد ایمیل فرستاده می‌شود؛ وگرنه 503 OUTCOME_UNKNOWN و ایمیلی فرستاده نمی‌شود.

قفل User لازم است: در آزمایش مدل، دو درخواست هم‌زمان بدون آن در هر 20 دور دو Token زنده ساختند و با آن در هیچ دوری.

### 16.3 RESET_PASSWORD

مدرک آن خود Reset Token است و به Cookie یا حساب فعال وابسته نیست. hash رمز تازه پیش از تراکنش ساخته می‌شود.

**تراکنش:** یافتن userId از Token بدون قفل؛ قفل User؛ قفل همه Sessionهای لغونشده User؛ قفل ردیف Token و بازبینی مصرف‌نشدن و منقضی‌نشدن؛ رمز تازه و tokenVersion+1؛ لغو همه با PASSWORD_CHANGED؛ مصرف Token و باطل کردن بقیه؛ حذف PendingEmailChange.

| وضعیت | پاسخ |
| --- | --- |
| موفق | 200، بدون Set-Cookie. Cookieهای مرده را 2xx بعدی پاک می‌کند |
| Token ناموجود، مصرف‌شده یا منقضی | 400 INVALID_INPUT |
| COMMIT نامعلوم و passwordHash برابر hash همین درخواست | 200 |
| COMMIT نامعلوم و دیده نشد | 503 OUTCOME_UNKNOWN |

### 16.4 قاعده رمز

رمز تازه در ثبت‌نام، تغییر رمز و Reset: دست‌کم 8 نویسه و حداکثر 72 **بایت** UTF-8. bcrypt فقط 72 بایت اول را می‌بیند. سورس 72 نویسه را می‌سنجد؛ برای رمز فارسی 40 نویسه‌ای، دو رمز متفاوت با 36 نویسه اول یکسان هر دو پذیرفته می‌شوند (آزمایش با bcryptjs پروژه). رمز تازه بلندتر رد می‌شود و بریده نمی‌شود. در Signin و عملیات رمزدار، ورودی بیش از 72 بایت بدون bcrypt رمز غلط حساب می‌شود (401 INVALID_CREDENTIALS یا 400 INVALID_PASSWORD). این پاسخ به وجود حساب وابسته نیست، پس چیزی را لو نمی‌دهد. کاربر واقعی وجود ندارد، پس مهاجرت لازم نیست.

## 17. تغییر ایمیل و تأیید آن

### 17.1 درخواست تغییر

مدرک حساب فعال، رمز و ایمیل تازه لازم است. ایمیل پیش از هر مقایسه از فاصله دو سر پاک و کوچک‌سازی می‌شود، مثل ثبت‌نام. شکل نامعتبر: INVALID_INPUT. برابر ایمیل فعلی خود User: EMAIL_ALREADY_IN_USE، بدون تغییر.

**تراکنش:** قفل User؛ برابری passwordHash و بازبینی مدرک؛ یک `SELECT … ORDER BY id FOR UPDATE` روی ردیف PendingEmailChange خود User و هر ردیف با همان newEmail؛ سپس:

- ردیف User دیگر زنده است، یا User دیگری همین ایمیل را دارد: 409 EMAIL_ALREADY_IN_USE، بدون تغییر (پیشنهاد P-5).
- ردیف User دیگر منقضی یا مصرف‌شده است: حذف می‌شود.
- ردیف قبلی خود User حذف و ردیف تازه با عمر 15 دقیقه درج می‌شود.

ایمیل فقط پس از COMMIT تأییدشده به نشانی **تازه** فرستاده می‌شود. Session، tokenVersion و Cookie تغییر نمی‌کنند. COMMIT نامعلوم: دیدن ردیف با hash تازه یعنی موفق؛ وگرنه OUTCOME_UNKNOWN و ایمیلی فرستاده نمی‌شود.

### 17.2 تأیید

- GET لینک فقط صفحه تأیید را نشان می‌دهد و چیزی را مصرف نمی‌کند، چون اسکنر ایمیل و prefetch هم لینک را باز می‌کنند.
- POST `/api/auth/verify-email-change` با Token، پس از بررسی Origin.

**تراکنش:** یافتن userId از Token؛ قفل User با FOR UPDATE از ابتدا؛ قفل و باطل کردن همه PasswordResetTokenهای User؛ قفل ردیف PendingEmailChange و بازبینی مصرف‌نشدن و منقضی‌نشدن؛ نوشتن `User.email` و `emailVerifiedAt`؛ مصرف ردیف؛ AuthEvent از نوع EMAIL_CHANGED بدون متن ایمیل (27.2).

| وضعیت | پاسخ |
| --- | --- |
| موفق | 200، بدون Set-Cookie. Session و tokenVersion تغییر نمی‌کنند |
| لینک باطل، مصرف‌شده یا منقضی | 400 INVALID_INPUT |
| ایمیل در این فاصله به User دیگری رسیده | 409 EMAIL_ALREADY_IN_USE؛ همه چیز ROLLBACK و لینک مصرف نمی‌شود (پیشنهاد P-5) |
| COMMIT نامعلوم و Token مصرف‌شده با ایمیل تازه دیده شد | 200 |
| COMMIT نامعلوم و دیده نشد | 503 OUTCOME_UNKNOWN |

سطح تراکنش در هر دو عملیات READ COMMITTED است. سورس Serializable دارد و فقط P2034 را تکرار می‌کند، ولی در SQL خام خطای 40001 با P2010 می‌آید و تکرار نمی‌شود (آزمایش مدل)؛ با قفل‌های بالا Serializable لازم نیست.

## 18. مدیریت نشست

| عملیات | هدف | مدرک |
| --- | --- | --- |
| فهرست نشست‌ها | Sessionهای معتبر همان User، با علامت نشست جاری | مدرک حساب فعال |
| REVOKE_SESSION | یک Session همان User، جز نشست جاری | مدرک حساب فعال و رمز |
| REVOKE_OTHERS | همه Sessionهای لغونشده User، جز نشست جاری | مدرک حساب فعال و رمز |

**تراکنش:** قفل User؛ برابری passwordHash؛ قفل Session جاری و هدف‌ها به ترتیب id، که پس از قفل User خوانده می‌شوند؛ بازبینی مدرک؛ لغو با ADMIN_REVOCATION؛ AuthEvent.

- موفق: `ok: true` و بدون Cookie. tokenVersion، نشست جاری و حساب فعال تغییر نمی‌کنند.
- هدف REVOKE_SESSION نشست جاری است: INVALID_INPUT. برای آن LOGOUT_CURRENT هست.
- هدف از قبل لغوشده همان User: موفق و بی‌اثر. ناموجود یا متعلق به User دیگر: SESSION_NOT_FOUND، بدون تفاوت میان این دو (پیشنهاد P-4).
- REVOKE_OTHERS بدون هدف: موفق و بی‌اثر.
- چون tokenVersion عوض نمی‌شود، Signinای که رمزش پیش از این عملیات بررسی شده می‌تواند پس از آن Session بسازد. برای بستن همه دستگاه‌ها LOGOUT_ALL لازم است.
- COMMIT نامعلوم: اگر revokedAt همه هدف‌های قفل‌شده پر باشد موفق؛ وگرنه OUTCOME_UNKNOWN.

تنظیم هشدار ورود (`setLoginAlerts`) هم accountId، مدرک حساب فعال و بررسی Origin می‌خواهد و فقط ردیف UserSecuritySettings را می‌نویسد.

## 19. قرارداد Cookie

### 19.1 نام و ویژگی

| Cookie | نام در HTTPS | مقدار | عمر |
| --- | --- | --- | --- |
| نشست | `__Host-s{n}.{tokenHash}`؛ n شماره Slot از 1 تا 5 و tokenHash کامل، 64 نویسه hex کوچک | Token خام اولیه (64 نویسه hex) یا Pending/چرخیده در قالب r.exp.kid.mac (حدود 113 نویسه؛ 10.2 و 32.3) | با remember: `Max-Age` برابر باقی‌مانده تا absoluteExpiresAt. بدون آن: Cookie نشست مرورگر، بدون Max-Age |
| Proof جاری و منتظر | `__Host-install-proof.{installationId}.{proofHash}` | Proof خام، 64 نویسه hex | `Max-Age` 90 روز |

ویژگی‌های همه: `HttpOnly; Secure; SameSite=Lax; Path=/` و **بدون Domain**. پیشوند `__Host-` خودش Secure، Path=/ و نبود Domain را اجباری می‌کند و جلوی نوشتن Cookie هم‌نام از زیردامنه دیگر را می‌گیرد. SameSite=Strict انتخاب نشد، چون باز کردن لینک سایت از بیرون، کاربر را خارج‌شده نشان می‌داد.

**محیط توسعه** روی `http://localhost`: نام‌ها `dev-s{n}.{tokenHash}` و `dev-install-proof.{installationId}.{proofHash}`، بدون Secure و فقط وقتی `NODE_ENV` برابر production نیست. کد production نام‌های `dev-` را نمی‌خواند.

### 19.2 خواندن

- n و hash از نام جدا می‌شوند. سرور hash مقدار را حساب و با نام مقایسه می‌کند. ناهمخوان نادیده است.
- مدرک همیشه مقدار خام است. نام هرگز مدرک یا کلید جست‌وجو نیست.
- **مقدار خالی یعنی Cookie نیست.** در Next.js پس از منقضی کردن Cookie در Server Action، همان نام در بازرندر با مقدار خالی دیده می‌شود (آزمایش Next.js 16.2.11).
- اگر n با Slot واقعی DeviceAccount نخواند، برنده نیست و به این دلیل منقضی هم نمی‌شود.
- ترتیب Cookieها در هدر معنایی ندارد.

### 19.3 چرا hash کامل در نام

با نام ثابت، پاسخ دیررس یک درخواست قدیمی می‌تواند Token تازه را بازنویسی کند. با نام یکتا برای هر مقدار، هیچ پاسخی مقدار دیگری را بازنویسی یا پاک نمی‌کند. کوتاه کردن hash برخورد نام را دوباره ممکن می‌کند و سودی ندارد.

عملی بودن:

| موضوع | عدد | شاهد |
| --- | --- | --- |
| طول نام نشست | 74 نویسه | آزمایش Chromium 159: ذخیره و ارسال شد |
| هر Cookie نشست در هدر | حدود 142 بایت (اولیه) و حدود 190 بایت (Pending/چرخیده در D-2) | محاسبه (32.3) |
| هر Cookie Proof در هدر | حدود 178 تا 190 بایت | محاسبه، بسته به طول installationId |
| 5 حساب با 2 Cookie و 2 Proof | حدود 1.8 تا 2.3 کیلوبایت | محاسبه |
| 20 Cookie نشست و 5 Proof | حدود 3.8 تا 4.8 کیلوبایت | محاسبه |
| سقف Vercel | 32 کیلوبایت برای کل هدر Cookie | [مستندات Vercel](https://vercel.com/docs/errors/request_header_too_large) |
| سقف پیش‌فرض Node.js | 16 کیلوبایت برای کل هدرها | مستندات Node.js |

Safari، Firefox و iOS آزمایش نشده‌اند (تست T19-09 و T19-18).

نام Cookie به‌تنهایی مدرک نیست، ولی یک Session را قابل ردیابی می‌کند. پس نام کامل یا بخشی از hash آن در log ثبت نمی‌شود (26.1).

### 19.4 کدام Cookie نشست منقضی می‌شود

پاک‌سازی فقط روی پاسخ‌های موفق جدول 19.6 انجام می‌شود. سطرها به ترتیب سنجیده می‌شوند:

| مقدار ارائه‌شده | منقضی شود؟ |
| --- | --- |
| نام‌های ثابت نسخه‌های قبلی (19.7) | فقط با Signin موفق |
| هر مقدار، وقتی lookup شکست خورده | خیر |
| هر مقدار Family تسویه‌نشده | خیر |
| مقدار Sessionای که revokedAt دارد یا زمانش گذشته | بله |
| Active یا Pending زنده، در هر Installation | خیر |
| Consumed، وقتی Token فعال همان Family در همین درخواست ارائه یا PROMOTE شده | بله |
| Consumed در حالت‌های دیگر | خیر؛ شاهد Replay است |
| مقدار بدشکل یا ناهمخوان زیر نامی با ساختار درست | خیر؛ آن نام ممکن است متعلق به مقداری باشد که پاسخش در راه است |
| Unknown (از جمله Pending نامعتبر یا منقضی)، یا نامی با ساختار نادرست و پیشوند این سند | بله |

Session نامعتبر به دلیل دیگر، مثل User حذف‌شده، منقضی نمی‌شود. همه سطرهای «بله» حالت پایانی‌اند، پس پاک کردن دیررس آن‌ها هم بی‌خطر است.

### 19.5 کدام Cookie Proof منقضی می‌شود

| Proof ارائه‌شده | منقضی شود؟ |
| --- | --- |
| هر مقدار، وقتی lookup شکست خورده | خیر |
| CURRENT، در هر Installation لغونشده | خیر |
| PENDING زنده، حتی متعلق به User دیگر | خیر |
| متعلق به Installation لغوشده، DEAD، SUPERSEDED یا ناشناخته | بله |
| بدشکل یا ناهمخوان با نام | خیر |

پس از هر Signin موفق، Proof جاری همان Installation با همان نام و مقدار و عمر 90 روز دوباره نوشته می‌شود. Cookie مرحله 1 هم از ابتدا 90 روز عمر دارد، چون اگر پاسخ مرحله 2 گم شود همان باید Proof جاری بماند.

### 19.6 کدام پاسخ Cookie می‌نویسد

| پاسخ | Set | Expire |
| --- | --- | --- |
| `/me` با 200 | حداکثر یک Pending | پاک‌سازی نشست |
| فهرست حساب‌ها با 200 | — | پاک‌سازی نشست |
| Signin با 200 | Token، Proof | نام‌های Session جایگزین‌شده؛ پاک‌سازی نشست و Proof؛ نام‌های قدیمی 19.7 |
| مرحله 1 بازیابی، 409 RECOVERY_REQUIRED_RETRY | Proof منتظر | — |
| Switch با 200 | — | پاک‌سازی نشست |
| LOGOUT_CURRENT با 200 | — | نام‌های Session هدف؛ پاک‌سازی نشست |
| LOGOUT_ALL با 200 | — | نام‌های همان User در هر Installation؛ پاک‌سازی نشست |
| REMOVE موفق | — | نام‌های حساب هدف؛ پاک‌سازی نشست |
| CHANGE_PASSWORD موفق | Token تازه | نام‌های قبلی همان User؛ پاک‌سازی نشست |
| Reset رمز، درخواست و تأیید ایمیل، REVOKE_SESSION، REVOKE_OTHERS | — | — |
| Server Component و Routeهای دیگر برنامه | — | — |
| هر 400، 401، 403، 404، 409، 429، 500 و 503 دیگر، و هر Server Action ناموفق | — | — |

**شکست نوشتن Cookie روی پاسخ.** در Signin طبق 11.6 و در CHANGE_PASSWORD طبق 16.1. در همه عملیات دیگر اثر دیتابیس می‌ماند و همان نتیجه عملیات بدون هیچ Set-Cookie فرستاده می‌شود، چون Cookieهای جامانده یا مرده‌اند یا هنوز درست کار می‌کنند. مجموعه Cookie یک پاسخ یا کامل نوشته می‌شود یا هیچ‌کدام.

هر نام در یک پاسخ حداکثر یک بار Set یا Expire می‌شود. Expire با همان ویژگی‌ها و `Max-Age=0` است.

**بازرندر Server Action.** Next.js پس از نوشتن Cookie در Action، همان صفحه را در همان درخواست رندر می‌کند و رندر Cookie تازه را می‌بیند. این رندر یک داوری تازه است و نتیجه داوری پیش از Action نباید از cache درخواست خوانده شود.

### 19.7 Cookieهای نسخه‌های قبلی

`__Host-s1` تا `__Host-s5`، `__Host-active-slot`، `__Host-install-proof`، و معادل‌های `dev-session-s1` تا `dev-session-s5`، `dev-active-slot`، `dev-install-proof`. این نام‌ها خوانده نمی‌شوند و فقط Signin موفق آن‌ها را منقضی می‌کند. مهاجرت نشست لازم نیست، چون کاربر واقعی وجود ندارد. تغییر آینده نام Cookie همین الگو را دارد: نام تازه، نخواندن نام قبلی، پاک کردن با Signin.

### 19.8 تعداد Cookie

- اگر پس از رسیدن همه پاسخ‌ها یک `/me` با 200 کامل اعمال شود، حساب فعال حداکثر دو Cookie نشست دارد: Active و یک Pending.
- Pendingهای زنده حساب غیرفعال تا 24 ساعت یا فعال‌شدن دوباره می‌مانند.
- با بیش از 20 Cookie نشست، `/me` صدور را متوقف و فقط پاک‌سازی می‌کند. کاربر خارج نمی‌شود.

### 19.9 چه چیزی تضمین می‌شود

هیچ پاسخی، هر زمان که برسد، دستوری ندارد که Active، Pending زنده یا شاهد Replay را بازنویسی یا منقضی کند، جز Cookie Sessionای که خود همان عملیات لغو کرده است. ترتیب رسیدن پاسخ‌ها، اعمال کامل همه Cookieهای یک پاسخ و حذف نشدن Cookie توسط مرورگر تضمین نمی‌شود و قرارداد آن‌ها را تحمل می‌کند.

## 20. قرارداد CSRF و Origin

سورس امروز فقط در verify-email-change بررسی Origin دارد. این بخش پیشنهاد Q-1 را کامل می‌کند و همه عملیات تغییردهنده وضعیت را می‌پوشاند، نه فقط POSTهایی که Cookie می‌نویسند.

### 20.1 چرا SameSite=Lax کافی نیست

| حمله | چرا Lax جلوی آن را نمی‌گیرد | شاهد |
| --- | --- | --- |
| ورود اجباری به حساب مهاجم (Login CSRF) | به Cookie قربانی نیازی ندارد. فرم سایت دیگر با `text/plain` به Signin می‌رسد و Set-Cookie ذخیره می‌شود | آزمایش Next.js و Chromium: موفق شد |
| درخواست از زیردامنه دیگر همان دامنه | same-site است و Cookie فرستاده می‌شود | آزمایش Chromium |
| باز کردن مستقیم `/api/auth/me` از سایت دیگر | ناوبری سطح بالا با GET، Cookie Lax را می‌فرستد | آزمایش Chromium |
| Server Action بدون Origin | Next.js فقط هشدار می‌دهد و Action را اجرا می‌کند؛ scheme را هم مقایسه نمی‌کند | آزمایش و کد Next.js 16.2.11 |

### 20.2 قاعده واحد

تابع مشترک `assertSameOrigin` در **ابتدای** هر عملیات جدول 20.3 و پیش از خواندن بدنه، دیتابیس یا Cookie اجرا می‌شود:

1. اگر هدر Origin هست: باید **دقیقاً** (scheme، host و port) برابر یکی از مقدارهای `APP_ORIGINS` باشد. مقدار `null` یا هر چیز دیگر رد می‌شود.
2. اگر Origin نیست و `Sec-Fetch-Site` هست: فقط `same-origin` پذیرفته می‌شود.
3. اگر هیچ‌کدام نیست: برای POST، PUT، PATCH، DELETE و Server Action رد می‌شود. برای GETهای `/api/auth/*` پذیرفته می‌شود، چون مرورگر قدیمی در GET هیچ‌کدام را نمی‌فرستد.
4. رد: 403 INVALID_REQUEST_ORIGIN، بدون Cookie، بدون نوشتن و بدون bcrypt. در Server Action: `ok: false` با همین کد.

قاعده‌های همراه:

- Routeهایی که بدنه JSON می‌خوانند `Content-Type: application/json` می‌خواهند، وگرنه 400 INVALID_INPUT. این لایه دوم است و جای بررسی Origin را نمی‌گیرد.
- `APP_ORIGINS` متغیر محیطی اجباری هر محیط است. در production فقط HTTPS می‌پذیرد. localhost و آدرس‌های شبکه محلی فقط در محیط توسعه مجازند. نبود یا مقدار نامعتبر آن باید هنگام build یا شروع برنامه خطا بدهد، نه هنگام درخواست.
- `serverActions.allowedOrigins` در production خالی است. مقدار امروز سورس (`localhost:3000` و سه آدرس دیگر) به هر صفحه‌ای که روی همان پورت‌های دستگاه کاربر اجرا شود اجازه اجرای Action می‌دهد (آزمایش: اجرا شد).
- Referer لازم نیست و سنجیده نمی‌شود، چون ممکن است حذف شود و چیزی به Origin اضافه نمی‌کند.
- Token جدای CSRF لازم نیست: همه کلاینت‌ها مرورگر و same-origin هستند و بررسی بالا همان حمله‌ها را با کد کمتر می‌بندد.
- صفحه‌های دارای فرم بومی و Token در نشانی، `Referrer-Policy: same-origin` دارند. با `no-referrer` مرورگر `Origin: null` می‌فرستد و فرم خودی رد می‌شود (آزمایش Chromium).

### 20.3 جدول مسیرها

ستون‌ها: **Cookie** یعنی با Cookie احراز می‌شود. **اثر cross-site** یعنی بدون دفاع این بخش چه ممکن است. Referer برای هیچ مسیری لازم نیست.

| مسیر | Cookie | تغییر وضعیت | Origin در سورس | SameSite کافی است؟ | اثر cross-site بدون دفاع | prefetch یا cache | دفاع |
| --- | --- | --- | --- | --- | --- | --- | --- |
| POST signin | خیر | بله، Set-Cookie | ندارد | خیر | ورود به حساب مهاجم | خیر، POST | 20.2 و JSON |
| POST signout، signout-all، switch | بله | بله | ندارد | از سایت دیگر بله؛ از زیردامنه خیر | خروج یا تعویض حساب از زیردامنه | خیر | 20.2 و JSON |
| DELETE accounts/{accountId} | بله | بله | ندارد | مثل بالا؛ fetch بین‌سایتی preflight هم دارد | حذف حساب از زیردامنه | خیر | 20.2 |
| GET me | بله | بله: PROMOTE، ISSUE، REVOKE، Set-Cookie | ندارد | خیر، ناوبری سطح بالا | چرخش ناخواسته نشست خود کاربر؛ مهاجم پاسخ را نمی‌خواند | ناوبری بله؛ prefetch بین‌سایتی بدون Cookie بود | 20.2 برای GET و no-store |
| GET sessions | بله | بله: REVOKE و پاک‌سازی | ندارد | خیر | فقط پاک‌سازی | مثل بالا | 20.2 برای GET و no-store |
| POST forgot-password | خیر | بله: ایمیل | ندارد | بی‌ارتباط | فرستادن ایمیل با مرورگر قربانی | خیر | 20.2، JSON و Rate Limiting |
| POST reset-password | خیر، Token | بله | ندارد | بی‌ارتباط | Token لازم است؛ اثر ندارد | خیر | 20.2 و JSON |
| GET verify-email-change | خیر | باید خیر باشد | دارد | — | هیچ، اگر GET مصرف نکند | اسکنر لینک را باز می‌کند | GET بدون اثر |
| POST verify-email-change | خیر، Token | بله | دارد | بی‌ارتباط | Token لازم است | خیر | 20.2 |
| POST signup، resend-verification | خیر | بله: ایمیل | ندارد | بی‌ارتباط | ساخت حساب یا فرستادن ایمیل | خیر | 20.2، JSON و Rate Limiting |
| POST verify-email | خیر، Token | بله: ساخت User | ندارد | بی‌ارتباط | Token لازم است | خیر؛ GET فقط صفحه است | 20.2 |
| Server Actionهای رمز، ایمیل، نشست و حذف حساب | بله | بله | Next.js، ناقص | خیر | از زیردامنه یا بدون Origin اجرا می‌شود | خیر | 20.2 داخل guard مشترک |
| Server Actionهای پیام، اعلان و درخواست دنبال‌کردن | بله | بله | Next.js، ناقص | خیر | مثل بالا | خیر | همان guard |
| POST، PATCH و DELETE برنامه: posts، like، bookmark، repost، pin، follow، block، mute، follow/requests، user/profile، user/privacy، user/messages، user/notifications | بله | بله | ندارد | از زیردامنه خیر | عمل ناخواسته از زیردامنه | خیر | 20.2 |
| POST upload، upload/sign، realtime/token | بله | بله یا صدور مجوز | ندارد | مثل بالا | مصرف سهمیه؛ پاسخ خوانده نمی‌شود | خیر | 20.2 |
| GETهای دیگر برنامه | بله | PROMOTE ممکن است | ندارد | پاسخ خوانده نمی‌شود | چرخش نشست خود کاربر، بی‌ضرر | no-store لازم است | بدون بررسی Origin |
| صفحه‌ها (Server Component) | بله | PROMOTE و REVOKE | ندارد | باز شدن از سایت دیگر باید کار کند | بی‌ضرر؛ Cookie نوشته نمی‌شود | prefetch خود Next.js ممکن است PROMOTE کند، بی‌ضرر | هیچ؛ صفحه نباید عمل کاربرخواسته انجام دهد |

قاعده عمومی: **هیچ GET جز `/api/auth/me` و `/api/auth/sessions` چیزی جز تمدید، PROMOTE یا REVOKE داوری نمی‌نویسد، و هیچ لینک یا صفحه‌ای عمل کاربرخواسته را با GET انجام نمی‌دهد.**

### 20.4 چارچوب نمایش

همه صفحه‌ها `Content-Security-Policy: frame-ancestors 'self'` دارند تا دکمه‌های خروج، حذف حساب و تغییر رمز در قاب سایت دیگر نمایش داده نشوند. این هدر در سورس وجود ندارد.

## 21. COMMIT نامعلوم و پاسخ گم‌شده

### 21.1 سه حالت

| حالت | کی برقرار است | پاسخ | تلاش دوباره | Cookie |
| --- | --- | --- | --- | --- |
| 1. COMMIT اثبات شد | معیار 21.2 روی primary دیده شد | پاسخ موفق همان عملیات | لازم نیست | مثل پاسخ موفق |
| 2. COMMIT نشدن اثبات شد | دیتابیس برای یک statement یا خود COMMIT خطای SQL برگرداند، یا اتصال پیش از فرستادن COMMIT قطع شد | طبق 5.7 | طبق 5.7 | هیچ |
| 3. قابل اثبات نیست | هر حالت دیگر | 503 OUTCOME_UNKNOWN | **هرگز** خودکار، نه در سرور و نه در کلاینت | هیچ |

- بررسی primary فقط وقتی لازم است که خطا هنگام COMMIT یا پس از آن رخ داده باشد، یعنی خطای زیرساختی بدون کد SQL یا P2028 پس از شروع callback. برای خطای SQL لازم نیست.
- **ندیدن اثر، حالت 2 نیست.** دیتابیس ممکن است COMMIT را چند لحظه بعد کامل کند.
- متن خطا کمکی نمی‌کند. در آزمایش مدل، گم‌شدن فرمان COMMIT و گم‌شدن جواب آن دقیقاً یک خطا دادند: «Connection terminated unexpectedly»، در حالی که یکی انجام نشده و دیگری انجام شده بود.
- بررسی یک بار و با اتصال تازه انجام می‌شود. شکست خود بررسی یعنی حالت 3.
- متن پیام کاربر در حالت 3 باید بگوید «نتیجه معلوم نیست»، نه «انجام نشد».

### 21.2 معیار هر عملیات

ستون «همین درخواست» یعنی معیار ثابت می‌کند خود این درخواست آن را نوشته است. «خیر» خطر ندارد وقتی اثر خواسته‌شده برقرار است.

| عملیات | معیار روی primary | همین درخواست؟ | اگر دیده نشد |
| --- | --- | --- | --- |
| PROMOTE | در همان Family، H(P) برابر tokenHash یا در ConsumedToken | خیر | 503 OUTCOME_UNKNOWN؛ کار اصلی اجرا نمی‌شود |
| REUSE REVOKE | revokedAt همان Session پر | خیر | Replay تسویه‌نشده (7.4) |
| Signin و مرحله 2 بازیابی | ردیف Session با id تازه و tokenHash برابر | بله | 503 OUTCOME_UNKNOWN |
| مرحله 1 بازیابی | ردیف PendingInstallationProof با همان proofHash | بله | 503 OUTCOME_UNKNOWN، بدون Proof منتظر |
| Switch | حساب فعال برابر هدف | خیر | 503 OUTCOME_UNKNOWN |
| LOGOUT_CURRENT | Session هدف با USER_LOGOUT، LOGOUT_ALL یا INSTALLATION_REVOKED | خیر | 503 OUTCOME_UNKNOWN |
| LOGOUT_ALL | Session درخواست‌کننده با LOGOUT_ALL | خیر؛ یک خروج سراسری کامل شده | 503 OUTCOME_UNKNOWN |
| REMOVE_DEVICE_ACCOUNT | ردیف DeviceAccount با همان id وجود ندارد | خیر | 503 OUTCOME_UNKNOWN |
| CHANGE_PASSWORD | ردیف Session با id تازه | بله | OUTCOME_UNKNOWN |
| RESET_PASSWORD | passwordHash برابر hash همین درخواست | بله | 503 OUTCOME_UNKNOWN |
| REVOKE_SESSION، REVOKE_OTHERS | revokedAt همه هدف‌های قفل‌شده پر | خیر | OUTCOME_UNKNOWN |
| صدور Reset Token، درخواست تغییر ایمیل | ردیف با tokenHash تازه | بله | OUTCOME_UNKNOWN؛ ایمیلی فرستاده نمی‌شود |
| تأیید ایمیل | ردیف مصرف‌شده و User.email برابر ایمیل تازه | خیر؛ همان لینک مصرف شده | 503 OUTCOME_UNKNOWN |

برای PROMOTE: اگر اثبات شد ولی Session دیگر معتبر نیست، درخواست یک بار دیگر داوری می‌شود، بدون PROMOTE دوباره.

### 21.3 آیا pg_xact_status لازم است؟

خیر، فعلاً (پیشنهاد Q-3). این تابع تنها راهی است که حالت 2 را پس از قطع اتصال ثابت می‌کند و در آزمایش مدل هر دو حالت را درست تشخیص داد. ولی:

- هر تراکنش نویسنده یک خواندن اضافه برای گرفتن شناسه تراکنش می‌خواهد.
- جواب «in progress» هنوز حالت 3 است.
- سود آن فقط این است که کاربر در یک قطعی نادر به جای «نامعلوم»، «انجام نشد» می‌بیند. هیچ تضمین امنیتی به آن وابسته نیست.

اگر شمارنده OUTCOME_UNKNOWN در Production از یک در ده هزار عملیات نویسنده بیشتر شد، دوباره بررسی می‌شود.

### 21.4 پاسخ پس از COMMIT گم شود

| عملیات | وضعیت دیتابیس و مرورگر | درخواست بعدی کاربر |
| --- | --- | --- |
| ISSUE (بدون COMMIT دیتابیس) | بدون تغییر در دیتابیس؛ Pending به مرورگر نرسیده | با A پذیرفته می‌شود و دوباره صادر می‌شود |
| PROMOTE | P فعال و مرورگر آن را دارد | با P پذیرفته می‌شود |
| Signin | Session تازه بی‌دارنده؛ Session قبلی SESSION_REPLACED؛ حساب فعال روی حساب تازه | ورود دوباره. اگر حساب دیگری برنده دارد، تا آن زمان 409 NO_ACTIVE_ACCOUNT و Switch ممکن است |
| Signin با Installation تازه | Installation و Session بی‌دارنده | ورود دوباره، Installation دیگری می‌سازد |
| مرحله 1 بازیابی | یک ردیف PENDING بی‌دارنده | دوباره مرحله 1 |
| مرحله 2 بازیابی | proofHash برابر H(P)؛ مرورگر P را دارد | ورود عادی، 200 |
| هر دو خروج | Session لغو؛ Cookie قدیمی مانده | تکرار 200 بی‌اثر (12.3) |
| Switch | حساب فعال عوض شده | تکرار 200 |
| REMOVE | DeviceAccount حذف شده | تکرار 401 TARGET_NOT_AUTHENTICATED؛ فهرست حساب‌ها درست است |
| CHANGE_PASSWORD | رمز تازه؛ Session تازه بی‌دارنده | ورود با رمز تازه |
| RESET_PASSWORD | رمز تازه؛ لینک مصرف شده | ورود با رمز تازه؛ تکرار لینک 400 |
| REVOKE_SESSION، REVOKE_OTHERS | هدف‌ها لغو شده | تکرار موفق و بی‌اثر |
| درخواست تغییر ایمیل، صدور Reset Token | ردیف ساخته و ایمیل فرستاده شده | لینک کار می‌کند؛ درخواست دوباره لینک قبلی را باطل می‌کند |
| تأیید ایمیل | ایمیل عوض شده | تکرار لینک 400؛ به معنی انجام‌نشدن نیست |

### 21.5 هم‌زمانی هر عملیات با تغییر دیگر

هر خانه پاسخ عملیات سطر است وقتی تغییر ستون زودتر COMMIT شده باشد. «401» یعنی حکم 7.3؛ اگر برنده دیگری باشد 409 NO_ACTIVE_ACCOUNT یا 401 TARGET_NOT_AUTHENTICATED است.

| عملیات | همان عملیات | خروج آن حساب | تغییر یا Reset رمز | لغو Reuse | PROMOTE همان Session |
| --- | --- | --- | --- | --- | --- |
| ISSUE | یک Pending امضاشده دیگر (بدون نوشتن دیتابیس)؛ 200 | Pending بی‌اثر (اگر خواندن قبل از COMMIT رقیب بود) یا 401؛ بدون نوشتن دیتابیس | مثل خروج | مثل خروج | Pending بی‌اثر یا 409/200؛ بدون نوشتن دیتابیس |
| PROMOTE | همان مقدار 200 بدون نوشتن | STALE، سپس 401 | STALE، سپس 401 | STALE، سپس 401 | مقدار دیگر: 200 اگر برنده را هم دارد، وگرنه 409 TOKEN_ROTATED |
| Signin | 200؛ قبلی SESSION_REPLACED | LOGOUT_CURRENT: 200. LOGOUT_ALL: 401 INVALID_CREDENTIALS | 401 INVALID_CREDENTIALS | 200 | 200 |
| Switch به آن حساب | 200 | 401 | 401 | 401 | 409 TOKEN_ROTATED، یا 200 با P |
| LOGOUT_CURRENT | 200 بی‌اثر | LOGOUT_ALL: 200 بی‌اثر | 409 SESSION_ENDED | 401 | 409 TOKEN_ROTATED، یا 200 با P |
| LOGOUT_ALL | 200 بی‌اثر | LOGOUT_CURRENT: خطا طبق 7.3، نه 200 | 409 SESSION_ENDED | 401 | 409 TOKEN_ROTATED، یا 200 با P |
| CHANGE_PASSWORD | 401 | 401 | 401 | 401 | 409 TOKEN_ROTATED، یا موفق با P |
| RESET_PASSWORD | همان لینک 400 | LOGOUT_CURRENT: 200. LOGOUT_ALL: 400 (پیشنهاد Q-2) | تغییر رمز: 400، چون لینک باطل شده | 200 | 200 |
| REMOVE با Session | 401 | 401 | 401 | 401 | 409 TOKEN_ROTATED، یا 200 با P |
| REVOKE_SESSION، REVOKE_OTHERS، درخواست تغییر ایمیل | موفق | 401 | 401 | 401 | 409 TOKEN_ROTATED، یا موفق با P |
| تأیید ایمیل | همان لینک 400 | LOGOUT_ALL: 400. LOGOUT_CURRENT: 200 | 400 | 200 | 200 |

## 22. پاک‌سازی و چرخه عمر داده

### 22.1 قاعده اجرا

- زمان مرز (cutoff) یک بار در شروع هر اجرا از now_utc گرفته می‌شود و تا پایان همان اجرا ثابت می‌ماند. وگرنه با منقضی شدن پیوسته ردیف‌ها اجرا تمام نمی‌شود.
- حذف دسته‌ای است، هر دسته 5000 ردیف و یک تراکنش جدا، با `FOR UPDATE SKIP LOCKED`. قفل User، Session یا Installation نمی‌گیرد. دو اجرای هم‌زمان بی‌خطر است.
- با تأیید **D-2**، Pending چرخش جدول دیتابیس و نیاز به پاک‌سازی ندارد؛ این پاک‌سازی دسته‌ای برای ردیف‌های منقضی جدول‌های بخش 22.3 (`PendingInstallationProof`، `ConsumedToken`، `Session`، `PasswordResetToken`، `PendingEmailChange`، `PendingSignup` و `ClientInstallation` کهنه) اجرا می‌شود.
- هم‌زمانی پاک‌سازی با درخواست‌های عادی امن است: پاک‌سازی فقط ردیف‌های گذشته از مرز نگه‌داری بخش 22.3 را حذف می‌کند.

```sql
DELETE FROM "PendingInstallationProof" WHERE "proofHash" IN (
  SELECT "proofHash" FROM "PendingInstallationProof"
  WHERE "expiresAt" <= $1 ORDER BY "expiresAt" LIMIT 5000
  FOR UPDATE SKIP LOCKED);
```

آزمایش مدل (الگوی حذف دسته‌ای با `FOR UPDATE SKIP LOCKED`): حذف 300 هزار ردیف در 60 دسته، 1.97 ثانیه، بلندترین دسته 44 میلی‌ثانیه.

### 22.2 حذف رشد Pending با تأیید D-2

با تأیید تصمیم **D-2** (بخش‌های 10.2 و 32.3)، جدول `PendingRotationToken` حذف شده و صدور Pending چرخش هیچ ردیفی در دیتابیس نمی‌نویسد. در نتیجه تصمیم موقت **D-1** و مورد باز **OPEN-17** بسته شده‌اند، و دیگر نیازی به آستانه 100 هزار ردیف Pending، شمارش روزانه جدول Pending، یا محدودیت نرخ ISSUE برای هر جفت Session و IP در Prototype یا Production نیست.

### 22.3 نگه‌داری داده

| جدول | حذف وقتی | دلیل |
| --- | --- | --- |
| PendingInstallationProof | expiresAt گذشته | پس از آن همیشه مرده‌اند |
| ConsumedToken | expiresAt گذشته، یعنی absoluteExpiresAt به‌علاوه 1 روز | تا وقتی Session می‌تواند زنده باشد شاهد Replay لازم است. زودتر حذف نمی‌شود |
| Session | 30 روز پس از absoluteExpiresAt | دیرتر از ConsumedToken، تا sessionId شاهد تهی نشود |
| PasswordResetToken، PendingEmailChange، PendingSignup | 1 روز پس از expiresAt | یک‌بارمصرف و کوتاه‌عمر |
| SessionHistory | 90 روز پس از createdAt (پیشنهاد PR-1) | مقدار ثابت در سورس هست ولی هیچ کدی آن را اجرا نمی‌کند |
| AuthEvent | 180 روز پس از createdAt (پیشنهاد PR-1) | همان |
| ClientInstallation بدون Session لغونشده | 90 روز پس از lastSeenAt، همراه DeviceAccountهایش، در تراکنش با قفل Installation | Cookie Proof همان 90 روز عمر دارد. فقط Production |

### 22.4 زمان‌بندی

| سکو | امکان | شاهد |
| --- | --- | --- |
| اجرای دستی روزانه | برای Prototype کافی است | — |
| Vercel Cron در طرح Hobby | حداکثر روزی یک بار، با دقت حدود یک ساعت | [مستندات Vercel](https://vercel.com/docs/cron-jobs/usage-and-pricing) |
| pg_cron در Supabase | افزونه وجود دارد؛ محدودیت آن در طرح رایگان **اثبات‌نشده** است | [مستندات Supabase](https://supabase.com/docs/guides/cron/install) |

پیشنهاد OPEN-11: یک Vercel Cron روزانه که مسیر داخلی پاک‌سازی را با هدر `Authorization: Bearer` و یک راز جدا صدا می‌زند. این مسیر Cookie نمی‌خواند.

## 23. Rate Limiting

### 23.1 اصل‌ها

1. Rate Limiting هرگز Session را لغو یا Cookie را پاک نمی‌کند و جای هیچ قفل یا قید دیتابیس را نمی‌گیرد.
2. درستی Session بدون Redis برقرار است. قفل‌های Redis ورود در سورس حذف می‌شوند.
3. سقفی که ورود یا خروج را می‌بندد هرگز فقط با «شناسه حساب» شمرده نمی‌شود؛ وگرنه هر کسی می‌تواند با چند تلاش غلط، ورود یا LOGOUT_ALL کاربر دیگری را ببندد. شمارش سراسری یک شناسه فقط هشدار می‌سازد.
4. پاسخ 429 RATE_LIMITED با Retry-After است، جز forgot-password که سقف «هر ایمیل» همان پاسخ 200 یکسان را می‌دهد و ایمیلی نمی‌فرستد.
5. بررسی پیش از bcrypt انجام می‌شود، چون bcrypt پرهزینه‌ترین کار مسیر است.

### 23.2 سقف‌های پیشنهادی Production

عددها نقطه شروع‌اند و با اندازه‌گیری تنظیم می‌شوند (OPEN-19).

| مسیر | کلید و سقف | سقف امروز سورس |
| --- | --- | --- |
| همه `/api/auth/*` | IP: 100 در دقیقه، با یک قاعده Vercel WAF، پیش از رسیدن به برنامه | ندارد |
| signin | IP: 30 در 15 دقیقه. شناسه+IP: 10 در 15 دقیقه. شناسه در همه IPها: 100 در روز، **فقط هشدار و بدون بستن** | IP: 150 و حساب: 50 در 15 دقیقه |
| عملیات رمزدار در تنظیمات و LOGOUT_ALL | User+IP: 10 در 15 دقیقه. Session: 30 در ساعت. درخواست تغییر ایمیل برای هر User: 5 در ساعت | لغو نشست: IP 100 و حساب 50 در 15 دقیقه. تغییر رمز: IP 10 و حساب 5 در 15 دقیقه. تغییر ایمیل: IP 5 در 15 دقیقه و حساب 5 در ساعت |
| forgot-password، resend-verification | IP: 5 در 15 دقیقه. ایمیل: 2 در ساعت | forgot: همین عددها. resend: IP 50 در 15 دقیقه و ایمیل 30 در ساعت |
| signup | IP: 10 در ساعت. ایمیل: 3 در ساعت | IP: 50 و ایمیل: 50 در 15 دقیقه |
| reset-password، verify | IP: 10 در 15 دقیقه | reset: همین عدد. verify: ندارد |

### 23.3 منابع رایگان

- [Vercel WAF](https://vercel.com/docs/vercel-firewall/vercel-waf/rate-limiting.md) در Hobby یک قاعده محدودیت نرخ با کلید IP و پنجره 10 ثانیه تا 10 دقیقه دارد. شمارش آن منطقه‌ای است.
- [Upstash رایگان](https://upstash.com/pricing/redis.md) 500 هزار فرمان در ماه دارد. sliding window برای هر بررسی [4 تا 5 فرمان](https://upstash.com/docs/redis/sdks/ratelimit-ts/costs.md) مصرف می‌کند، یعنی حدود 100 تا 125 هزار بررسی در ماه. پس محدودیت روی هر `/me` ممکن نیست و فقط روی مسیرهای جدول بالا گذاشته می‌شود.
- bcryptjs با cost 12 در محیط آزمایش 306 میلی‌ثانیه CPU برای هر بررسی گرفت؛ عدد Vercel اثبات‌نشده است. با همین عدد، 4 ساعت CPU ماهانه [Hobby](https://vercel.com/docs/plans/hobby) با حدود 47 هزار بررسی رمز تمام می‌شود. سقف امروز سورس (150 تلاش در 15 دقیقه برای هر IP) این را برای یک نفر در حدود سه روز ممکن می‌کند.

### 23.4 وقتی Redis در دسترس نیست (پیشنهاد RL-1)

- Signin و عملیات رمزدار: عبور می‌کنند، با هشدار، چون قاعده WAF و bcrypt هنوز هستند. اگر بسته شوند، هر کسی با مصرف سهمیه ماهانه Upstash می‌تواند ورود همه را تا پایان ماه ببندد.
- مسیرهای فرستادن ایمیل و ثبت‌نام: بسته می‌شوند با 503 TEMPORARILY_UNAVAILABLE.
- مهلت فراخوانی Redis یک ثانیه است. `Redis.fromEnv()` هنگام import اجرا نمی‌شود، تا Prototype بدون Redis هم build و اجرا شود.

### 23.5 IP کاربر

IP فقط از هدری خوانده می‌شود که سکو می‌نویسد (`TRUSTED_CLIENT_IP_HEADER`، در Vercel برابر `x-vercel-forwarded-for`). اگر تنظیم نباشد، IP نامعلوم است و همه درخواست‌های بی‌IP یک کلید مشترک نمی‌گیرند؛ در Production نبود آن خطای پیکربندی است.

## 24. قرارداد کلاینت

### 24.1 پاسخ به هر نتیجه

| پاسخ | کلاینت | AuthState در Server Component |
| --- | --- | --- |
| 401 UNAUTHENTICATED یا CREDENTIAL_REUSE | یک بار `/me`. اگر باز 401 بود صفحه ورود؛ با CREDENTIAL_REUSE پیام 7.5 هم نمایش داده می‌شود | unauthenticated |
| 409 TOKEN_ROTATED؛ 503، 502، 504 یا خطای شبکه در `/me` و خواندن‌ها | یک بار `/me`. اگر باز موقتی بود پیام و دکمه تلاش دوباره | retry، بدون رفتن به صفحه ورود |
| 409 NO_ACTIVE_ACCOUNT | نمایش فهرست حساب‌ها، بدون انتخاب خودکار | no_active_account |
| 409 INSTALLATION_CONFLICT | پیشنهاد ورود با mode=new | conflict |
| 404 ACCOUNT_MISMATCH | تازه کردن حساب فعال؛ خروج نیست | account_mismatch |
| 403 INVALID_REQUEST_ORIGIN | پیام خطا؛ بدون تکرار | — |
| 429 RATE_LIMITED | نمایش زمان انتظار؛ بدون تکرار خودکار | — |
| 409 RECOVERY_REQUIRED_RETRY | یک تکرار خودکار Signin | — |
| 409 INSTALLATION_PROOF_REQUIRED | هدایت به ورود mode=new | — |
| 409 RECOVERY_REJECTED یا STATE_CHANGED | پیام و امکان تلاش دستی | — |
| 401 TARGET_NOT_AUTHENTICATED یا 409 SESSION_ENDED | یک بار `/me` و تازه کردن فهرست حساب‌ها | — |
| 503 OUTCOME_UNKNOWN، 502، 504 یا خطای شبکه در هر نوشتن | «نتیجه معلوم نیست»؛ یک بار `/me` و تازه کردن داده؛ **هیچ** تکرار خودکار نوشتن | — |
| 503 TEMPORARILY_UNAVAILABLE در نوشتن | پیام و دکمه تلاش دوباره، با رعایت Retry-After | — |
| 500 | پیام و دکمه؛ بدون تکرار خودکار و بدون خروج | retry |
| PASSWORD_CHANGED_SIGNIN_REQUIRED | پیام «رمز عوض شد؛ با رمز تازه وارد شوید» و صفحه ورود | — |
| هر کد دیگر | پیام همان کد؛ بدون تکرار و بدون خروج | — |

### 24.2 تکرار

- پس از `/me` موفق، خواندن شکست‌خورده یک بار تکرار می‌شود.
- نوشتن فقط پس از 409 TOKEN_ROTATED خودکار تکرار می‌شود، آن هم یک بار و پس از `/me` موفق. امن است، چون TOKEN_ROTATED یعنی چیزی نوشته نشده است.
- خطای شبکه، 5xx و 409 هرگز به معنی خروج نیستند.

### 24.3 فرم Signin

- دکمه از شروع ارسال تا پاسخ نهایی غیرفعال است، شامل تکرار خودکار و `/me` پس از آن. Enter هم در این مدت نادیده است.
- هر ارسال حداکثر یک تکرار خودکار دارد: پس از RECOVERY_REQUIRED_RETRY، یا در mode=add پس از TOKEN_ROTATED.
- نتیجه نامعلوم: یک بار `/me`؛ اگر حساب خواسته‌شده وارد بود موفق حساب می‌شود، وگرنه پیام.

### 24.4 چند تب

- پس از Signin، Switch، خروج، حذف حساب یا تغییر رمز، تب انجام‌دهنده با `BroadcastChannel` به بقیه خبر می‌دهد و آن‌ها `/me` را تازه می‌کنند. نبود این پیام درستی را عوض نمی‌کند، چون 404 ACCOUNT_MISMATCH همان کار را دیرتر انجام می‌دهد.
- هر درخواست نوشتن accountId صفحه خودش را می‌فرستد، پس تب قدیمی هرگز روی حساب تازه‌فعال‌شده نمی‌نویسد.
- پس از خروج، کلاینت cache مسیریاب Next.js را با `router.refresh()` تازه می‌کند (S8).

## 25. امنیت Realtime و آپلود

| موضوع | قرارداد | وضعیت سورس |
| --- | --- | --- |
| کانال پیام | فقط `private: true` با Token کوتاه‌عمر و سیاست دسترسی دیتابیس که عضویت User در گفتگو را می‌سنجد | فایل زنده `components/messages/ChatWindow/useChatRealtime.ts` خط 644 کانال را با `private: false` می‌سازد. نسخه خصوصی در پوشه هم‌نام است ولی import به فایل می‌رسد، نه پوشه |
| Token Realtime | عمر حداکثر 5 دقیقه؛ شامل شناسه User و Session؛ صدور فقط با حساب فعال و بررسی Origin | 300 ثانیه؛ بدون بررسی Origin |
| پس از خروج | Token صادرشده تا انقضا معتبر می‌ماند، یعنی حداکثر 5 دقیقه شنیدن پس از LOGOUT_ALL. کلاینت پس از خروج کانال‌ها را می‌بندد | سیاست‌های `realtime.messages` در ZIP نیست؛ اثبات‌نشده |
| امضای آپلود | امضا باید folder، timestamp، نوع فایل و سقف حجم را بپوشاند و فقط در پوشه همان User باشد | امضا فقط folder و timestamp دارد؛ تا یک ساعت معتبر است |
| خطای آپلود | کد ثابت؛ متن خطای داخلی برگردانده نمی‌شود | `app/api/upload/route.ts` خط‌های 212 تا 219 `error.message` را برمی‌گرداند |
| حساب عامل | همه مسیرهای برنامه accountId می‌گیرند و با حساب فعال می‌سنجند | follow/requests، posts، upload، upload/sign و پیام‌ها بدون accountId هستند (S7) |

کانال عمومی پیام **مانع Production** است و پیش از اینکه حتی کاربر آزمایشی پیام خصوصی واقعی بفرستد باید بسته شود.

## 26. log و پایش

### 26.1 چه چیزی ثبت نمی‌شود

- رمز؛ نشانی ایمیل؛ مقدار خام Token، Proof، Reset Token و لینک‌ها؛ هدرهای Cookie و Set-Cookie؛ hash آن‌ها یا بخشی از hash؛ نام کامل Cookie؛ متن ایمیل؛ متن شناسه واردشده در ورود ناموفق، چون کاربر گاهی رمز را در آن می‌نویسد.
- شیء خطای Prisma، `meta`، `detail` و `error.message` دیتابیس.
- فایل HAR و هر ضبط ترافیک مثل خود مدرک محرمانه است.

### 26.2 چه چیزی ثبت می‌شود

یک تابع مشترک: نام عملیات، کد نتیجه، کد PostgreSQL، نام قید، sessionId یا userId داخلی، و مدت. برای Cookie فقط نوع و شماره Slot.

رویدادهای AuthEvent: LOGIN_SUCCESS، LOGIN_FAILED (با userId اگر حساب وجود دارد، وگرنه بدون شناسه)، LOGOUT، SESSION_REPLACED، SESSION_REVOKED، SESSIONS_REVOKED_ALL، TOKEN_ROTATED، TOKEN_REUSE_DETECTED، PASSWORD_CHANGED، EMAIL_CHANGED، ACCOUNT_ADDED، ACCOUNT_REMOVED، INSTALLATION_CREATED، NEW_DEVICE و NEW_COUNTRY.

### 26.3 پایش روزانه

log زمان اجرا در Vercel Hobby فقط [یک ساعت](https://vercel.com/docs/plans/hobby) می‌ماند. پس پایش به پرس‌وجوی دیتابیس تکیه دارد، نه log:

| عدد | منبع | هشدار |
| --- | --- | --- |
| حجم دیتابیس | `pg_database_size` | بیش از 350 مگابایت در طرح رایگان |
| Session موعدرسیده بدون هیچ TOKEN_ROTATED در 24 ساعت | Session و AuthEvent | هر مورد؛ نقص خاموش ISSUE |
| TOKEN_REUSE_DETECTED در روز | AuthEvent | جهش ناگهانی |
| LOGIN_FAILED در روز | AuthEvent | جهش ناگهانی |
| Session لغونشده با tokenVersion متفاوت، یا userId متفاوت با DeviceAccount | Session، User، DeviceAccount | هر مورد؛ نقض ناوردا |
| DeviceAccount با بیش از یک Session لغونشده | Session | هر مورد؛ نبود ایندکس |

شمارنده‌های 503 و 409 و OUTCOME_UNKNOWN در Production به ابزار پایش ماندگار نیاز دارند، چون log یک‌ساعته برای آن کافی نیست.

## 27. حریم خصوصی و نگه‌داری داده

| داده | وضعیت سورس | قرارداد |
| --- | --- | --- |
| 27.1 موقعیت از روی IP | `lib/geoip.ts` خط 49 IP کاربر را با HTTP رمزنشده به ip-api.com می‌فرستد | خاموش در Prototype. در Production فقط با HTTPS و قرارداد مشخص، یا هدر موقعیت سکو (پیشنهاد PR-2) |
| 27.2 ایمیل در AuthEvent | `verify-email-change/route.ts` خط‌های 257 تا 264 ایمیل قدیم و تازه را خام در meta می‌نویسد | meta ایمیل ندارد |
| 27.3 IP خام | در Session، SessionHistory و AuthEvent | نگه‌داری طبق 22.3؛ نمایش به خود کاربر مجاز است |
| 27.4 SessionHistory | FK به User ندارد | حذف کامل حساب باید ردیف‌های آن را هم پاک کند |
| 27.5 حذف کامل User | وجود ندارد؛ فقط deletedAt | بیرون از این قرارداد؛ پیش از Production لازم است |
| 27.6 Token در نشانی | لینک‌های ایمیل Token را در query دارند | صفحه مقصد پس از خواندن، Token را با `history.replaceState` از نشانی حذف می‌کند و `Referrer-Policy: same-origin` دارد |

## 28. دو سطح: Prototype خصوصی و Production

### 28.1 Prototype خصوصی

**از ابتدا اجباری، بدون استثنا:**

- مدل داده کامل بخش 3 با ایندکس جزئی، FK مرکب و CHECKها، از Migration قابل تکرار.
- طرح قفل، زمان دیتابیس، مهلت‌ها و طبقه‌بندی خطا (بخش 5).
- Resolver یک‌statementی، ISSUE و PROMOTE، Reuse برای همه Familyها، بازیابی دومرحله‌ای.
- Cookieهای `__Host-` با hash کامل؛ نوشتن فقط روی پاسخ موفق.
- بررسی Origin (بخش 20)، چون یک تابع مشترک است و ارزان.
- سه حالت COMMIT و نبود تکرار خودکار نوشتن.
- ثبت نشدن مدرک در log.
- پاک‌سازی و پایش روزانه (بخش‌های 22 و 26.3).

**می‌تواند ساده‌تر باشد:** پاک‌سازی دستی؛ Rate Limiting خاموش؛ بدون داشبورد؛ بدون ایمیل اطلاع خروج سراسری؛ فقط یک صفحه Server Component آزمایشی با AuthState کامل؛ UI ساده فهرست حساب‌ها؛ G و مهلت‌ها با مقدار اولیه.

**محدودیت‌های لازم برای استفاده خصوصی:**

1. استقرار پشت Deployment Protection سکو، برای همه نشانی‌ها از جمله production domain. در [Vercel Hobby](https://vercel.com/docs/plans/hobby) گزینه Vercel Authentication وجود دارد.
2. فقط کاربران شناخته‌شده؛ بدون داده واقعی.
3. پروژه Supabase جدا از هر داده واقعی.
4. پاک‌سازی روزانه جدول‌های بخش 22.3 و بررسی پرس‌وجوهای پایش 26.3 (آستانه 100 هزار ردیف PendingRotationToken با تأیید D-2 حذف شده است).

**خاموش تا تکمیل Rate Limiting:** ثبت‌نام عمومی، forgot-password و resend-verification برای نشانی‌های ناشناس، و هر دسترسی بدون Deployment Protection.

**هرگز در اینترنت عمومی نباشد:** نشانی دیتابیس و کلید service_role؛ مسیر داخلی پاک‌سازی بدون راز؛ محیط Preview بدون محافظت؛ کانال عمومی Realtime برای پیام واقعی.

### 28.2 Production

| حوزه | پیش از عمومی شدن لازم است |
| --- | --- |
| تصمیم‌ها | RL-1؛ همه موارد باز 32.1 با برچسب «پیش از Production» (L-1 و D-2 تأیید شده‌اند) |
| امنیت | Rate Limiting کامل؛ بستن کانال عمومی پیام (S1)؛ accountId در همه مسیرها (S7)؛ AuthState در همه صفحه‌ها (G-42)؛ خالی شدن allowedOrigins؛ هدر frame-ancestors (20.4) |
| تست | همه تست‌های بخش 29 PASS، بدون NOT RUN یا BLOCKED؛ به‌ویژه الزامی‌ها: T07-23، T07-24، T23-02، T14-01 و کل دسته‌های 16 و 18؛ اجرای T05-25 و T23-07 روی pooler واقعی |
| Migration | Migration پایه و Migration 1.5 روی دیتابیس خالی و روی یک کپی از دیتابیس هدف؛ `migrate diff` بدون اختلاف؛ T01-04 |
| پایش | عددهای 26.3 با ارسال خودکار؛ شمارنده 5xx و OUTCOME_UNKNOWN در ابزار ماندگار؛ هشدار سهمیه Upstash، Vercel و Supabase |
| داده | پاک‌سازی خودکار همه جدول‌های 22.3؛ نسخه پشتیبان. طرح رایگان Supabase نسخه پشتیبان ندارد |
| حریم خصوصی | PR-1، PR-2 و حذف کامل حساب |

**محدودیت‌های رایگان که باید بازنگری شوند:**

| سرویس | محدودیت | اثر |
| --- | --- | --- |
| Supabase Free | 500 مگابایت، بدون پشتیبان، [توقف پروژه پس از یک هفته بی‌فعالیتی](https://supabase.com/pricing.md) | برای Production مناسب نیست |
| Vercel Hobby | 4 ساعت CPU، log یک‌ساعته، Cron روزی یک بار | bcrypt و پایش اولین گلوگاه‌اند |
| Upstash Free | 500 هزار فرمان در ماه | فقط مسیرهای 23.2 |

### 28.3 بیرون از دامنه

طراحی کامل ثبت‌نام؛ ورود با سرویس بیرونی، Passkey و احراز دومرحله‌ای؛ مدیریت و پنل ادمین؛ طراحی UI؛ متن ایمیل‌ها و outbox؛ سیاست‌های دسترسی Supabase برای داده‌های غیر Authentication؛ ناوبری و cache صفحه‌ها جز آنچه در 24.4 آمده؛ چند Region و replica.

## 29. مجموعه تست‌های پذیرش

این بخش 274 تست دارد: 250 تست **NOT RUN** و 24 تست **BLOCKED**. **هیچ تستی اجرا نشده است، پس تعداد PASS و FAIL صفر است.** کدی که باید سنجیده شود هنوز ساخته نشده است. از 284 تست اولیه نسخه 1.5، با تأیید D-2 ده تست اختصاصی جدول PendingRotationToken حذف شدند و با تأیید L-1 و D-2 چهار تست (T03-19، T03-20، T03-21 و T09-13) از BLOCKED به NOT RUN منتقل شدند.

### 29.1 وضعیت‌ها و قاعده عمومی

| وضعیت | معنی |
| --- | --- |
| NOT RUN | کامل تعریف شده و اجرا نشده |
| BLOCKED | انتظار آن با تصمیم باز مالک عوض می‌شود. متن حاضر، انتظار طبق پیشنهاد من است |
| PASS | روی کد پیاده‌شده پروژه، با قاعده زیر اجرا و پاس شده |
| FAIL | دست‌کم یک انحراف دیده شده |

- **Pass:** همه انتظارهای دیتابیس، HTTP و Cookie یک سطر در همه دورها برقرار باشد، روی کد پیاده‌شده و PostgreSQL، Prisma و Schema همین پروژه. دیتابیس پیش و پس از هر دور خوانده و مقایسه می‌شود. هیچ ناوردای 4.1 نقض نشود و هیچ 500 یا deadlock مهارنشده‌ای رخ ندهد، جز آنچه خود تست خواسته است. هر جا ستون «معیار Pass» نوشته «قاعده عمومی»، همین کافی است؛ نوشته‌های دیگر به آن **اضافه** می‌شوند.
- **Fail:** یک انحراف در یک دور کافی است. تستی که فقط با اجرای دوباره پاس شود FAIL است.
- تعداد دور پیش‌فرض برای هر ترتیب هم‌زمان 200 است، مگر تست عدد دیگری بگوید.
- ثبت لازم برای هر اجرا: commit کد، نسخه PostgreSQL و تنظیمات غیرپیش‌فرض، نسخه Prisma و Node، سکوی اجرا، seed، تعداد دور هر ترتیب، و خروجی خام.
- آزمایش مدل روی جدول ساختگی وضعیت هیچ تستی را عوض نمی‌کند.
- اگر تصمیم مالک با پیشنهاد فرق کند، ستون انتظار همان تست پیش از اجرا اصلاح می‌شود.

| منتظر | تست‌ها |
| --- | --- |
| OPEN-19 | T18-02، T18-03، T18-06، T18-07، T18-08 |
| P-1 | T11-02 |
| P-2 | T15-03 |
| P-3 | T10-06 |
| P-4 | T22-03 |
| P-5 | T13-04، T13-06 |
| PR-1 | T17-04 |
| PR-2 | T23-06 |
| Q-1 | T16-01، T16-02، T16-03، T16-04، T16-05، T16-06، T16-07، T16-08، T16-09 |
| Q-2 | T09-08 |
| RL-1 | T18-05 |


### 29.2 لایه‌ها

| لایه | چه چیزی اجرا می‌شود | چه چیزی را ثابت نمی‌کند |
| --- | --- | --- |
| Unit | تابع خالص بدون دیتابیس | هیچ رفتار هم‌زمانی یا دیتابیسی |
| PG | Route و کد Authentication پروژه، با درخواست HTTP به پردازه برنامه و PostgreSQL واقعی ساخته‌شده از Migration پروژه، با مانع کنترل‌شده | رفتار مرورگر |
| HTTP | build تولید با `next start`، PostgreSQL واقعی، یک cookie jar و proxy برای نگه‌داشتن یا حذف پاسخ | رفتار مرورگر واقعی |
| Browser | مرورگر واقعی روی HTTPS؛ نام و نسخه ثبت می‌شود | مرورگرهای دیگر |
| Build | بررسی فایل‌های سورس، build و پیکربندی | رفتار زمان اجرا |

Unit و PG دو مجموعه جدا با فرمان جدا هستند. تست PG هرگز با دیتابیس ساختگی یا mock جایگزین نمی‌شود. همه تست‌ها روی دیتابیس یک‌بارمصرف اجرا می‌شوند، نه دیتابیس پروژه.

### 29.3 مانع‌ها (Barrier)

| کد | نقطه توقف | روش ساخت |
| --- | --- | --- |
| B1 | پس از کشف بدون قفل و پیش از اولین قفل | قلاب آزمایشی در پوشش مشترک تراکنش |
| B2 | پس از قفل Installation | قلاب، یا اتصال کمکی که ردیف User را قفل نگه می‌دارد |
| B3 | پس از قفل User | قلاب، یا اتصال کمکی که ردیف Session را قفل نگه می‌دارد |
| B4 | پس از همه نوشتن‌ها و پیش از COMMIT | قلاب |
| B5a | فرمان COMMIT به دیتابیس نمی‌رسد | proxy میان برنامه و PostgreSQL اتصال را پیش از فرستادن می‌بندد |
| B5b | COMMIT انجام می‌شود و جوابش نمی‌رسد | proxy جواب را دور می‌ریزد و اتصال را می‌بندد |
| B6 | پس از COMMIT و پیش از ساخت پاسخ | قلاب |
| B7 | پاسخ HTTP نگه داشته یا حذف می‌شود | proxy میان کلاینت و برنامه |

- «منتظر قفل دیده شود» یعنی کنترل‌کننده تست، ردیف منتظر را در `pg_locks` یا `pg_stat_activity` ببیند و بعد ادامه دهد. مکث زمانی جای آن را نمی‌گیرد.
- قلاب فقط در build تست وجود دارد و build تولید نباید آن را داشته باشد.
- هر تست هم‌زمان می‌شمارد هر ترتیب چند بار واقعاً رخ داده است. ترتیبی که رخ نداده PASS نیست.
- «ترتیبی» یعنی هم‌زمانی ندارد و مانع لازم نیست.

### 29.4 وضعیت‌های اولیه

A یعنی Token فعال، P و Q یعنی Pending و C یعنی مقدار Consumed. در دسته 7، P یعنی Proof منتظر. «انتظار 401» وقتی برنده دیگری هست 409 NO_ACTIVE_ACCOUNT است.

| کد | وضعیت |
| --- | --- |
| F1 | User با نام U و یک Session در Installation با نام I. مرورگر A و Proof جاری را دارد. حساب فعال U است. rotatedAt تازه است |
| F2 | F1 با موعد چرخش رسیده: rotatedAt بیش از 6 ساعت پیش |
| F3 | F2 با یک Pending زنده امضاشده P در مرورگر (بدون ردیف در دیتابیس) |
| F4 | F3 پس از PROMOTE مقدار P. مقدار A حالا C است |
| F5 | F1 با User دوم V و Session در همان I |
| F6 | U در دو Installation همین مرورگر: I1 قدیمی‌تر و I2 جدیدتر، هر دو با Session و Proof جاری |
| F7 | F1 بدون Proof جاری. Token نشست مانده است |
| F8 | F7 پس از مرحله 1 بازیابی. مرورگر Proof منتظر P را دارد |

### 29.5 شمارش

| دسته | تعداد | PG | HTTP | Browser | Unit | Build | BLOCKED |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1. مدل داده و Constraintها | 9 | 8 | 0 | 0 | 0 | 1 | 0 |
| 2. ماشین حالت Token | 16 | 16 | 0 | 0 | 0 | 0 | 0 |
| 3. Rotation و PROMOTE | 20 | 17 | 1 | 0 | 2 | 0 | 0 |
| 4. ISSUE و رقابت | 6 | 5 | 1 | 0 | 0 | 0 | 0 |
| 5. Resolver | 26 | 26 | 0 | 0 | 0 | 0 | 0 |
| 6. Signin | 20 | 18 | 1 | 0 | 1 | 0 | 0 |
| 7. Installation Proof و بازیابی | 25 | 19 | 5 | 1 | 0 | 0 | 0 |
| 8. LOGOUT_CURRENT | 12 | 10 | 2 | 0 | 0 | 0 | 0 |
| 9. LOGOUT_ALL | 15 | 14 | 1 | 0 | 0 | 0 | 1 |
| 10. Switch و Remove | 8 | 8 | 0 | 0 | 0 | 0 | 1 |
| 11. تغییر رمز | 5 | 5 | 0 | 0 | 0 | 0 | 1 |
| 12. Reset رمز | 4 | 4 | 0 | 0 | 0 | 0 | 0 |
| 13. تغییر ایمیل | 8 | 6 | 1 | 1 | 0 | 0 | 2 |
| 14. COMMIT نامعلوم | 18 | 17 | 1 | 0 | 0 | 0 | 0 |
| 15. شکست تحویل Cookie | 6 | 4 | 2 | 0 | 0 | 0 | 1 |
| 16. CSRF و Origin | 9 | 0 | 5 | 3 | 0 | 1 | 9 |
| 17. پاک‌سازی | 4 | 3 | 1 | 0 | 0 | 0 | 1 |
| 18. Rate Limiting | 7 | 0 | 7 | 0 | 0 | 0 | 6 |
| 19. چند تب، چند Installation و Cookie | 21 | 2 | 10 | 3 | 6 | 0 | 0 |
| 20. کلاینت و Server Action | 12 | 0 | 1 | 11 | 0 | 0 | 0 |
| 21. Regression نسخه قبلی | 11 | 1 | 7 | 1 | 0 | 2 | 0 |
| 22. مدیریت نشست | 4 | 4 | 0 | 0 | 0 | 0 | 1 |
| 23. بار، log و عملیات | 8 | 6 | 0 | 0 | 0 | 2 | 1 |
| **جمع** | **274** | 193 | 46 | 20 | 9 | 6 | 24 |


با تأیید D-2، 10 تست اختصاصی جدول PendingRotationToken (`T03-13`، `T04-02`، `T04-04`، `T04-05`، `T04-07`، `T04-08`، `T17-01`، `T17-02`، `T17-03`، `T18-04`) بدون شماره‌گذاری مجدد شناسه‌های باقی‌مانده حذف شدند؛ و با تأیید L-1 و D-2، تست‌های `T03-19`، `T03-20`، `T03-21` و `T09-13` به وضعیت **NOT RUN** منتقل شدند.

### 29.6 دسته 1: مدل داده و Constraintها

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T01-01** PG · قبلی: IAA-1 | یک ردیف برای هر Installation | F1 | درج مستقیم ردیف دوم در دیتابیس | ترتیبی | رد با نقض کلید | — | — | قاعده عمومی | NOT RUN |
| **T01-02** PG · قبلی: IAA-2 | ردیف به DeviceAccount همان Installation | F6 | درج مستقیم ردیف I1 با DeviceAccount I2 | ترتیبی | رد با نقض FK | — | — | قاعده عمومی | NOT RUN |
| **T01-03** PG · قبلی: IAA-24 | حذف User | F5؛ الف) deletedAt پر. ب) حذف فیزیکی در دیتابیس تست | /me | ترتیبی | الف) ردیف می‌ماند و معتبر نیست. ب) DeviceAccount و ردیف با cascade حذف می‌شوند | 409 NO_ACTIVE_ACCOUNT یا 401 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T01-04** PG · قبلی: RX-9 | قیدهای واقعی دیتابیس | دیتابیس خالی؛ Migration پایه و Migration 1.5؛ دو بار ساخت | خواندن pg_indexes و pg_constraint | ترتیبی | همه قیدها، CHECKها، FK مرکب، یکتای familyId و ایندکس جزئی موجود؛ دو ساخت یکسان؛ migrate diff بدون اختلاف | — | — | Fail با نبود یک مورد | NOT RUN |
| **T01-05** PG · تازه | هر Family فقط یک Session دارد | F1 | درج مستقیم Session دوم با همان familyId | ترتیبی | رد با 23505 روی Session_familyId | — | — | Fail اگر ردیف دوم بماند | NOT RUN |
| **T01-06** PG · تازه | CHECKهای انقضا ردیف نامعتبر را رد می‌کنند | F1 | درج مستقیم: در جدول PendingInstallationProof مقدار expiresAt برابر createdAt و یک میلی‌ثانیه پیش از آن؛ در Session مقدار expiresAt یک میلی‌ثانیه پس از absoluteExpiresAt | ترتیبی | همه رد با 23514. یک میلی‌ثانیه پس از createdAt، و در Session مقدار برابر سقف، پذیرفته می‌شود | — | — | قاعده عمومی | NOT RUN |
| **T01-07** PG · تازه | رفتار حذف والدها مطابق بخش 3.3 است | F5 با ConsumedToken، PendingInstallationProof، تاریخچه و رویداد | حذف مستقیم، جدا: Session، DeviceAccount، ClientInstallation دارای DeviceAccount، User | ترتیبی | هر سطر جدول 3.3؛ حذف Installation دارای DeviceAccount رد می‌شود | — | — | Fail با ردیف یتیم یا cascade اضافه | NOT RUN |
| **T01-08** Build · تازه | Migration از دیتابیس خالی دقیقاً Schema را می‌سازد | دیتابیس خالی جدا | migrate deploy؛ سپس migrate diff با schema.prisma؛ سپس همه قیدهای SQL خام خوانده شوند | ترتیبی | diff خالی، جز ایندکس جزئی و CHECKهایی که فقط در SQL هستند و فهرست آن‌ها برابر 3.2 است | — | — | Fail با هر جدول یا ستون گم‌شده | NOT RUN |
| **T01-09** PG · تازه | Migration روی داده ناسازگار بی‌صدا رد نمی‌شود | کپی جدا با دو Session لغونشده برای یک DeviceAccount و دو Session با یک familyId | پرس‌وجوهای ممیزی 3.5؛ سپس Migration | ترتیبی | ممیزی هر دو مورد را گزارش می‌کند؛ Migration با خطا متوقف و کامل rollback می‌شود | — | — | Fail اگر Migration ردیفی را خودسرانه حذف کند | NOT RUN |

### 29.7 دسته 2: ماشین حالت Token

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T02-01** PG · قبلی: C9 | Reuse در برابر خروج | F4؛ C کهنه‌تر از G | یک درخواست فقط با C و یک خروج با Token فعال، هر دو ترتیب | درخواست دوم در B1 تا COMMIT اولی؛ هر دو ترتیب | یک لغو با دلیل عملیات اول؛ دلیل بعداً عوض نمی‌شود | Reuse اول: 401 و 401. خروج اول: 200 و 401 | 401: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T02-02** PG · قبلی: C11 | زمان انتظار سرور Grace را مصرف نمی‌کند | F4؛ C با سن 50 ثانیه | درخواست با C؛ پردازش پس از receivedAt 20 ثانیه متوقف شود | توقف 20 ثانیه‌ای پس از receivedAt و پیش از خواندن | بدون تغییر | 409 TOKEN_ROTATED | بدون Set-Cookie | Fail اگر Session لغو شود | NOT RUN |
| **T02-03** PG · قبلی: C14 | دارنده دوم زودتر می‌چرخد | F3؛ P فقط نزد دارنده دوم | PROMOTE دارنده دوم؛ کاربر با A در 30 و 70 ثانیه | ترتیبی | در 30 ثانیه بدون تغییر؛ در 70 ثانیه TOKEN_REUSE_DETECTED | 409، سپس 401 CREDENTIAL_REUSE | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T02-04** PG · قبلی: C19 | LOGOUT_ALL با مقدار Consumed | F4 | LOGOUT_ALL فقط با C؛ یک بار درون G و یک بار بیرون آن | ترتیبی | درون: بدون تغییر. بیرون: فقط همان Family لغو؛ tokenVersion بدون تغییر | 409؛ 401 | بدون Set-Cookie | Fail اگر Session دیگری لغو شود | NOT RUN |
| **T02-05** PG · قبلی: C31 | ناحیه زمانی دیتابیس بی‌اثر است | F4؛ TimeZone دیتابیس Asia/Tehran و America/New_York | تکرار T02-02، T02-03 و T04-09 | ترتیبی | همان نتیجه‌ها با UTC | همان کدها | همان | قاعده عمومی | NOT RUN |
| **T02-06** PG · قبلی: RT-1 | Consumed بر Pending مقدم است | مقدار Pending امضاشده‌ای که H(P) آن در ConsumedToken ثبت شده است؛ سن بیش از G | درخواست فقط با همان مقدار | ترتیبی | Family لغو | 401 CREDENTIAL_REUSE | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T02-07** PG · قبلی: RT-8 | تمدید نشست مرز و لغو را رعایت می‌کند | F1 با remember، نزدیک absoluteExpiresAt | خواندن‌های پشت هم؛ و خواندن هم‌زمان با لغو | حالت دوم: تمدید در B1 تا COMMIT لغو | expiresAt از absoluteExpiresAt نمی‌گذرد؛ revokedAt تهی نمی‌شود | 200، سپس 401 | خواندن: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T02-08** PG · قبلی: RT-14 | Pending مرده هیچ عملی را مجاز نمی‌کند | تنها مقدار ارائه‌شده: Pending نامعتبر (بدون A فعال، با A کهنه، exp منقضی، mac نادرست یا از Session لغوشده) | Switch، هر دو خروج، mode=add، تغییر رمز و بازیابی | ترتیبی | بدون تغییر | 401 (بازیابی: 200 در Installation تازه) | 401: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T02-09** PG · قبلی: RT-20 | Pending مرده هرگز زنده نمی‌شود | F2 | 1000 دور ISSUE، PROMOTE و لغو تصادفی؛ سپس ارائه همه مقدارهای مرده | ترتیب تصادفی با seed ثبت‌شده؛ هر گام پس از COMMIT گام قبل | tokenHash هیچ Sessionای عوض نمی‌شود | 401 یا 409 | بدون Set-Cookie | Fail با یک مقدار قابل استفاده | NOT RUN |
| **T02-10** PG · قبلی: RT-21 | بررسی mac و A جای اعتبار Session را نمی‌گیرد | F3؛ Session لغوشده؛ A و P هر دو ارائه شده‌اند و mac و exp هنوز درست‌اند | P در PROMOTE و همه عملیات بدون PROMOTE | ترتیبی | بدون تغییر | 401 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T02-11** PG · قبلی: RT-30 | ساعت برنامه در هیچ حکمی اثر ندارد | دو نمونه برنامه با ساعت 5+ و 5− دقیقه | PROMOTE روی یکی و ارائه C روی دیگری در 30 و 70 ثانیه؛ ساخت دو Installation پشت هم | ترتیبی | consumedAt برابر rotatedAt با زمان دیتابیس؛ ترتیب createdAt درست | 409، سپس 401 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T02-12** PG · قبلی: P6 | لغو قدیمی مانع 409 Grace نیست | F5؛ V در درخواست قبلی به خاطر Reuse لغو شده و Cookieاش مانده؛ U در Grace | /me | ترتیبی | بدون تغییر | 409 TOKEN_ROTATED | بدون Set-Cookie | Fail با 401 | NOT RUN |
| **T02-13** PG · تازه | مرز دقیق Grace | F4 با consumedAt دقیق | C با judgedAt برابر consumedAt+59,999، 60,000 و 60,001 میلی‌ثانیه | ترتیبی | دو مورد اول بدون لغو؛ سومی Family لغو با TOKEN_REUSE_DETECTED | 409 TOKEN_ROTATED، 409 TOKEN_ROTATED، 401 CREDENTIAL_REUSE | بدون Set-Cookie | طبق مرز 6.3 | NOT RUN |
| **T02-14** PG · تازه | judgedAt سن را زیاد نشان نمی‌دهد | F4؛ سن C برابر 59 ثانیه هنگام دریافت | statement خواندن با proxy تا 3 ثانیه کند شود؛ جدا، ساعت برنامه یک ساعت جلو و یک ساعت عقب | proxy جواب دیتابیس را نگه می‌دارد | صفر لغو | 409 TOKEN_ROTATED | بدون Set-Cookie | Fail با یک لغو | NOT RUN |
| **T02-15** PG · تازه | چند Consumed از یک Family | F1 پس از سه PROMOTE؛ سن Consumedها 10 ثانیه، 7 ساعت و 13 ساعت | الف) هر سه بدون Active. ب) هر سه با Active. پ) فقط دو تای کهنه | ترتیبی | الف) و ب) بدون لغو. پ) Family لغو | الف) 409. ب) 200. پ) 401 CREDENTIAL_REUSE | ب) انقضای Consumedهای کهنه‌تر از Grace طبق 19.4 | ملاک جوان‌ترین Consumed است؛ Fail اگر الف لغو کند | NOT RUN |
| **T02-16** PG · تازه | /me فقط یک بار داوری می‌کند | F2 و F5 با V کهنه | یک GET /me با شمارنده statement | ترتیبی | یک خواندن داوری؛ یک REVOKE برای V؛ یک ISSUE | 200 | یک Pending؛ انقضای نام‌های V | Fail با داوری دوم در همان درخواست، جز RE-JUDGE | NOT RUN |

### 29.8 دسته 3: Rotation و PROMOTE

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T03-01** PG · قبلی: C2 | PROMOTE تکراری یک مقدار بی‌خطر است | F3 | دو درخواست هم‌زمان با A و P | هر دو در B1؛ اولی در B3 نگه داشته تا دومی منتظر قفل User دیده شود؛ سپس رها | tokenHash برابر H(P)؛ دقیقاً یک Consumed؛ یک audit | هر دو 200 | بدون Set تازه؛ A فقط با 200 از /me پاک می‌شود | قاعده عمومی | NOT RUN |
| **T03-02** PG · قبلی: C3 | دو Pending متفاوت فقط یک برنده دارند | F3 با Pending دوم Q | یک درخواست با A و P، دیگری با A و Q، هم‌زمان. تکرار با هر دو مقدار در هر درخواست | هر دو در B1؛ اولی در B3 تا دومی منتظر قفل User دیده شود؛ هر دو ترتیب | یک چرخش؛ یک Consumed؛ Session لغو نشده | یکی 200؛ دیگری 409 TOKEN_ROTATED، یا 200 اگر مقدار برنده را هم دارد | 409: بدون Set-Cookie | Fail اگر Session لغو شود | NOT RUN |
| **T03-03** PG · قبلی: C4 | PROMOTE در برابر LOGOUT_CURRENT | F3 | الف) PROMOTE COMMIT، سپس خروج فقط با A، سپس تکرار با P. ب) خروج COMMIT، سپس PROMOTE | الف) خروج در B1 تا COMMIT چرخش. ب) PROMOTE در B1 تا COMMIT خروج | الف) پس از تکرار، USER_LOGOUT. ب) Session لغو؛ tokenHash بدون تغییر | الف) 409، سپس 200. ب) 200، سپس 401 | الف) 409: بدون Set-Cookie؛ 200: انقضای نام‌های Session. ب) 401: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T03-04** PG · قبلی: C5 | PROMOTE در برابر LOGOUT_ALL | F3 و Session دیگری از U در دستگاه دیگر | همان دو ترتیب T03-03 با LOGOUT_ALL | همان دو نقطه T03-03 با LOGOUT_ALL | الف) پس از تکرار، همه Sessionهای U با LOGOUT_ALL. ب) همان؛ tokenHash بدون تغییر | الف) 409، سپس 200. ب) 200، سپس 401 | مثل T03-03، برای همه نام‌های U | قاعده عمومی | NOT RUN |
| **T03-05** PG · قبلی: C6 | PROMOTE در برابر تغییر رمز | F3 | همان دو ترتیب با تغییر رمز | همان دو نقطه T03-03 با تغییر رمز | الف) پس از تکرار، رمز تازه و Session تازه. ب) Session قبلی PASSWORD_CHANGED؛ PROMOTE چیزی نمی‌نویسد | الف) code برابر TOKEN_ROTATED، سپس موفق. ب) موفق؛ PROMOTE 401 | PROMOTE ناموفق: بدون Set-Cookie | Fail اگر Session تازه لغو شود | NOT RUN |
| **T03-06** PG · قبلی: C7 | PROMOTE در برابر Reset رمز | F3 و Reset Token زنده | هر دو ترتیب COMMIT | PROMOTE و Reset هر کدام یک بار در B3 نگه داشته می‌شود | همه Sessionهای U با PASSWORD_CHANGED؛ tokenVersion+1 | Reset 200؛ درخواست بعدی 401 | Reset: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T03-07** PG · قبلی: C8 | PROMOTE در برابر حذف حساب | F3 | الف) PROMOTE، سپس حذف با A، سپس تکرار با P. ب) حذف، سپس PROMOTE | الف) حذف در B1 تا COMMIT چرخش. ب) PROMOTE در B1 تا COMMIT حذف | DeviceAccount حذف؛ Session با ACCOUNT_REMOVED | الف) 409، سپس 200. ب) 200، سپس 401 | 409 و 401: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T03-08** PG · قبلی: C10 | انتظار قفل مهار می‌شود | F3؛ اتصال دیگری ردیف Session را 10 ثانیه قفل کرده | یک درخواست PROMOTE | اتصال کمکی ردیف Session را 10 ثانیه قفل می‌کند | بدون تغییر | 503 TEMPORARILY_UNAVAILABLE پس از دو تلاش | بدون Set-Cookie | Fail اگر بیش از 10 ثانیه طول بکشد | NOT RUN |
| **T03-09** PG · قبلی: C18 | دو STALE پشت هم | F3 با سه Pending | پیش از هر قفل PROMOTE، یک Pending دیگر فعال شود | در B1 هر دو تلاش، درخواست دیگری یک Pending را PROMOTE و COMMIT می‌کند | فقط چرخش‌های بیرونی | 409 TOKEN_ROTATED | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T03-10** PG · قبلی: C26 | سیل صدور، PROMOTE را از مهلت بیرون نمی‌برد | F3 | 32 /me پیوسته با A هم‌زمان با یک PROMOTE | PROMOTE وقتی شروع می‌شود که هر 32 درخواست در جریان باشند | یک چرخش | 200 در مهلت کل | طبق 19.6 | Fail با 503 | NOT RUN |
| **T03-11** Unit · قبلی: RT-2 | قاعده انتخاب Pending | F2 با 2 تا 20 Pending زنده در مرورگر، شامل exp برابر | یک درخواست با همه | ترتیبی | بزرگ‌ترین exp، سپس بزرگ‌ترین H(P) (tokenHash) فعال؛ یک Consumed | 200 | 200 از /me: Pendingهای مرده منقضی | قاعده عمومی | NOT RUN |
| **T03-12** PG · قبلی: RT-3 | رقابت PROMOTE، لغو نابجا نمی‌سازد | F2 با 4 Pending | دو PROMOTE هم‌زمان، 1000 دور برای هر ترکیب مقدارها | هر دو PROMOTE در B1؛ اولی در B3 تا دومی منتظر قفل دیده شود | یک چرخش در هر دور؛ صفر لغو | 200 یا 409 طبق 21.5 | 409: بدون Set-Cookie | Fail با یک لغو | NOT RUN |
| **T03-14** HTTP · قبلی: RT-11 | Cookie دیررس Pending بازنده | F2؛ P1 فعال شده؛ Set-Cookie P2 دیر می‌رسد | /me با P1 و P2 | B7: پاسخ P2 تا پس از فعال شدن P1 نگه داشته می‌شود | بدون تغییر | 200 | P2 منقضی | Fail اگر P2 مدرک شود | NOT RUN |
| **T03-15** PG · قبلی: RT-12 | تغییر وضعیت میان داوری و قفل | F3 | پیش از قفل، P منقضی شود یا tokenHash (A فعال) عوض شود؛ یک و دو بار | درخواست در B1؛ تغییر وضعیت COMMIT؛ سپس رها. حالت دوم همان در تلاش دوم | بدون نوشتن PROMOTE | یک بار: حکم تازه. دو بار: 409 | 409: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T03-16** PG · قبلی: RT-13 | لغو میان داوری و قفل PROMOTE | F3 | پیش از قفل، Session لغو شود | درخواست در B1 تا COMMIT لغو | tokenHash بدون تغییر؛ Consumed تازه نیست | 401 یا 409 NO_ACTIVE_ACCOUNT | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T03-17** PG · قبلی: RT-15 | مدرک Pending که پیش از قفل فعال می‌شود | F3 | LOGOUT_CURRENT با P؛ پیش از قفل، درخواست دیگری P را PROMOTE کند | خروج در B1 تا COMMIT چرخش P | Session با USER_LOGOUT | 200 | انقضای نام‌های Session | قاعده عمومی | NOT RUN |
| **T03-18** PG · قبلی: RT-17 | چه چیزی rotatedAt را عوض می‌کند | F2 و F3 | هر سطر جدول rotatedAt در 10.5 | ترتیبی | فقط ساخت Session و PROMOTE نویسنده آن را همراه tokenHash عوض می‌کنند | 200 | طبق عملیات | قاعده عمومی | NOT RUN |
| **T03-19** Unit · تازه | mac فقط با همان A، Session و انقضا معتبر است | کلید امضای Pending تنظیم‌شده | P با A دیگر، Session دیگر، exp دستکاری‌شده، mac کوتاه، kid ناشناخته و H(A) به‌جای A | ترتیبی | — | همه ناشناخته | — | مقایسه زمان‌ثابت؛ بدون استثنا | NOT RUN |
| **T03-20** PG · تازه | رقابت PROMOTE با Pending امضاشده | D-2؛ F3 بدون جدول | T03-01، T03-02، T03-03، T03-04 و T03-05 با مقدار امضاشده، 200 دور | همان مانع‌های آن تست‌ها | نتیجه‌های همان تست‌ها؛ صفر ردیف Pending | همان | همان | Fail اگر P استفاده‌شده دوباره فعال شود | NOT RUN |
| **T03-21** PG · تازه | چرخش و گم شدن کلید | D-2؛ دو kid | صدور با kid 1؛ افزودن kid 2؛ حذف kid 1؛ سپس /me با A و P قدیمی | ترتیبی | صفر لغو؛ Pending تازه با kid 2 | 200 | یک Pending تازه؛ انقضای P قدیمی طبق 19.4 | Fail با خروج کاربر | NOT RUN |

### 29.9 دسته 4: ISSUE و رقابت

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T04-01** PG · قبلی: C1 | صدور هم‌زمان، هیچ Pending را باطل نمی‌کند | F2 | دو GET /me هم‌زمان با A | هر دو در B1؛ آزادسازی هم‌زمان | صفر ردیف Pending در دیتابیس؛ tokenHash و rotatedAt بدون تغییر | هر دو 200 | در هر پاسخ یک Pending متفاوت | قاعده عمومی | NOT RUN |
| **T04-03** PG · قبلی: C25 | ISSUE در برابر PROMOTE، لغو و حذف Session | F2 | رقیب‌ها: PROMOTE، LOGOUT_CURRENT، LOGOUT_ALL، تغییر رمز، حذف Session. هر رقیب در هر سه حالت، 200 دور | سه حالت: رقیب پیش از خواندن داوری /me کامل شود؛ رقیب پس از خواندن داوری و پیش از پاسخ /me کامل شود؛ /me پیش از شروع رقیب کامل شود | صفر ردیف Pending؛ هیچ Pending قابل استفاده‌ای پس از لغو یا چرخش نمی‌ماند | 200 یا طبق وضعیت پس از رقیب (401/409) | حداکثر یک Pending (در پاسخ 200) | Fail اگر Pending مرده فعال شود | NOT RUN |
| **T04-06** HTTP · قبلی: RT-16، RT-18 | پاسخ گم‌شده ISSUE و PROMOTE نشست را نمی‌بندد و صدور دوباره ممکن است | F2 و F3 | حذف پاسخ؛ سپس درخواست بعدی با همان ظرف Cookie | B7: حذف پاسخ در proxy | صفر لغو؛ صفر ردیف Pending در دیتابیس؛ پس از دو صدور، دومی فعال و اولی پس از چرخش بی‌اثر | 200 | ISSUE بعدی یک Pending | قاعده عمومی | NOT RUN |
| **T04-09** PG · قبلی: RT-24 | مرز absoluteExpiresAt در ISSUE | Session چند میلی‌ثانیه مانده به absoluteExpiresAt | 10,000 ISSUE | ISSUEهای پیوسته از 50 میلی‌ثانیه پیش تا پس از لحظه انقضا | صفر ردیف Pending؛ هر P صادرشده دارای now_utc < exp <= absoluteExpiresAt | 200 یا 401 | طبق پاسخ | Fail با exp نامعتبر یا 500 | NOT RUN |
| **T04-10** PG · قبلی: RT-28 | مهلت قفل به اتصال نشت نمی‌کند | F3؛ Session 10 ثانیه قفل | PROMOTE؛ سپس خواندن lock_timeout روی همان اتصال | اتصال کمکی ردیف Session را 10 ثانیه قفل می‌کند؛ pool با یک اتصال | بدون تغییر | 503 TEMPORARILY_UNAVAILABLE | بدون Set-Cookie | Fail اگر مقدار lock_timeout در query بعدی عوض شده باشد | NOT RUN |
| **T04-11** PG · قبلی: RT-29 | نقص خاموش ISSUE دیده می‌شود | F2؛ نقص ساختگی که صدور Pending را انجام نمی‌دهد | /me؛ سپس گزارش روزانه | ترتیبی | بدون تغییر | 200 | بدون Pending | Pass: پرس‌وجوی 26.3 نبود TOKEN_ROTATED برای Session موعدرسیده را نشان می‌دهد | NOT RUN |

### 29.10 دسته 5: Resolver

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T05-01** PG · قبلی: C12 | Reuse حساب دیگر، حساب فعال را متوقف نمی‌کند | F5؛ V فقط Consumed کهنه دارد | GET /me | ترتیبی | Session V با TOKEN_REUSE_DETECTED؛ Session U بدون تغییر | 200 | پاک‌سازی نام‌های V که لغو شده | قاعده عمومی | NOT RUN |
| **T05-02** PG · قبلی: C17 | شکست REVOKE یک Family، عملیات دیگر را نمی‌شکند | F5؛ V Consumed کهنه؛ ردیف User حساب V قفل | LOGOUT_CURRENT با U | اتصال کمکی ردیف User حساب V را قفل نگه می‌دارد | Session U لغو؛ V بدون تغییر | 200 | نام‌های V می‌مانند | Fail اگر Cookieای از V منقضی شود | NOT RUN |
| **T05-03** PG · قبلی: C21 | CONFLICT مانع لغو Reuse نیست | F6 بدون Proof؛ یک Family دیگر Consumed کهنه | /me؛ سپس همان با رسیدن Proof یک Installation | ترتیبی | Family کهنه لغو؛ بقیه بدون تغییر | 409 INSTALLATION_CONFLICT، سپس 200 | 409: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-04** PG · قبلی: C22 | pool پر بی‌سقف منتظر نمی‌ماند | همه اتصال‌های pool گرفته | جدا: یک خواندن و یک تراکنش تعاملی | اتصال‌های کمکی همه pool را تا پایان تست نگه می‌دارند | بدون تغییر | 503 با Retry-After: 2 در حدود connectionTimeoutMillis | بدون Set-Cookie | Fail اگر بیش از مهلت کل طول بکشد | NOT RUN |
| **T05-05** PG · قبلی: RT-31 | خطای زیرساختی در عملیات دیگر | F1 | جدا برای خواندن، Signin، هر دو خروج و Switch: قطع دیتابیس پیش از شروع و میان تراکنش | قطع با proxy پیش از شروع، و در B2 یا B3 | بدون تغییر | 503 TEMPORARILY_UNAVAILABLE | بدون Set-Cookie | Fail با 500، 401 یا انقضای Cookie | NOT RUN |
| **T05-06** PG · قبلی: CK-11 | Replay تسویه‌نشده و Cookie | Family با C کهنه و یک Pending نامعتبر (امضاشده با همان C)؛ REVOKE شکست می‌خورد | /me با یک برنده دیگر | اتصال کمکی ردیف User آن Family را قفل نگه می‌دارد تا REVOKE شکست بخورد | Family لغو نشده | 200 | هیچ Cookie آن Family | قاعده عمومی | NOT RUN |
| **T05-07** PG · قبلی: NA-1 | ترتیب پاسخ | برای هر گام 7.3 یک وضعیت، و ترکیب آن‌ها | یک درخواست متکی به حساب فعال و یک Switch برای هر وضعیت | ترتیبی | فقط REVOKEهای لازم | کد همان گام اول منطبق | خطا: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-08** PG · قبلی: NA-2، IAA-14 | خواندن حساب فعال را نمی‌نویسد | F5 بدون ردیف حساب فعال | 100 خواندن | ترتیبی | ردیف ساخته نمی‌شود | 409 NO_ACTIVE_ACCOUNT | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-09** PG · قبلی: NA-8 | پیام Reuse با و بدون حساب دیگر | Consumed کهنه برای حساب فعال؛ با و بدون V | /me | ترتیبی | Family لغو | با V: 409 NO_ACTIVE_ACCOUNT با reason. بدون V: 401 CREDENTIAL_REUSE | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-10** PG · قبلی: NA-10 | جای ACCOUNT_MISMATCH در ترتیب | F5؛ accountId برابر V و حساب فعال U | الف) U برنده. ب) U در Grace. پ) U بدون برنده | ترتیبی | بدون تغییر | الف) 404. ب) 409 TOKEN_ROTATED. پ) 409 NO_ACTIVE_ACCOUNT | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-11** PG · قبلی: IN-1، C24 | جدیدترین اثبات‌شده برنده است | F6، شامل createdAt برابر | /me | ترتیبی | بدون تغییر | 200 با I2؛ در تساوی بزرگ‌ترین id | پاک‌سازی عادی؛ هیچ نام زنده‌ای از I1 منقضی نمی‌شود | قاعده عمومی | NOT RUN |
| **T05-12** PG · قبلی: IN-2 | Installation بی‌برنده کنار می‌رود | F6؛ I2 بدون برنده و Grace | /me | ترتیبی | بدون تغییر | 200 با I1 | پاک‌سازی عادی | قاعده عمومی | NOT RUN |
| **T05-13** PG · قبلی: IN-3 | Grace در جدیدترین | F6؛ I2 فقط در Grace | /me درون و بیرون G | ترتیبی | درون: بدون تغییر. بیرون: Family I2 لغو | 409، سپس 200 با I1 | 409: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-14** PG · قبلی: IN-4 | بدون Proof، یک Installation | F7 | /me | ترتیبی | بدون تغییر | 200 | پاک‌سازی عادی | قاعده عمومی | NOT RUN |
| **T05-15** PG · قبلی: IN-6، P5 | Reuse در Installation انتخاب‌نشده | F6؛ I1 Consumed کهنه | /me | ترتیبی | فقط همان Family لغو | 200 با I2 | نام‌های لغوشده | قاعده عمومی | NOT RUN |
| **T05-16** PG · قبلی: IN-8 | لغو در همین درخواست بر Grace مقدم است | بدون برنده؛ یک Family کهنه و یکی در Grace | /me | ترتیبی | Family کهنه لغو | 401 CREDENTIAL_REUSE | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-17** PG · قبلی: IN-9 | انتخاب چیزی را خراب نمی‌کند | F6 | 100 درخواست با هر انتخاب | ترتیبی | صفر لغو | 200 | صفر انقضای مقدار زنده در Installation دیگر | قاعده عمومی | NOT RUN |
| **T05-18** PG · قبلی: P1 | شکست REVOKE با حساب هدف سالم | F5؛ V کهنه؛ REVOKE شکست می‌خورد؛ موعد U رسیده | /me | اتصال کمکی ردیف User حساب V را قفل نگه می‌دارد | V لغو نشده؛ Pending تازه نیست | 200 | Cookieهای V می‌مانند؛ بدون Pending | قاعده عمومی | NOT RUN |
| **T05-19** PG · قبلی: P2 | هدف، همان Family ناموفق است | F5؛ حساب فعال کهنه؛ REVOKE شکست می‌خورد | /me | اتصال کمکی ردیف User حساب فعال را قفل نگه می‌دارد | بدون تغییر | 503 TEMPORARILY_UNAVAILABLE | بدون Set-Cookie | Fail با fallback به V | NOT RUN |
| **T05-20** PG · قبلی: P3 | فقط Family ناموفق ارائه شده | یک Family کهنه؛ REVOKE شکست می‌خورد | /me | همان | بدون تغییر | 503، نه 401 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-21** PG · قبلی: P4 | شکست REVOKE با Grace یا CONFLICT | برنده در I1 و یک Family دیگر کهنه؛ الف) I2 با Proof جاری در Grace. ب) برنده در I1 و I2 بدون هیچ Proof | /me | همان، برای Family کهنه | بدون تغییر | الف) 409 TOKEN_ROTATED. ب) 409 INSTALLATION_CONFLICT | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-22** PG · قبلی: IAA-15 | ردیف روی حساب بدون برنده | F5؛ ردیف روی V؛ Cookie V نیست | /me | ترتیبی | بدون تغییر | 409 NO_ACTIVE_ACCOUNT | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T05-23** PG · قبلی: IAA-16 | فهرست حساب‌ها هدف ندارد | F1 بدون ردیف حساب فعال | GET فهرست | ترتیبی | بدون تغییر | 200 | پاک‌سازی عادی | قاعده عمومی | NOT RUN |
| **T05-24** PG · تازه | کشف و خواندن در یک statement است | F3 | 1000 /me هم‌زمان با PROMOTE پیوسته همان Family | بدون مانع؛ 1000 دور | صفر لغو | 200 یا 409 TOKEN_ROTATED؛ صفر 401 | طبق پاسخ | Fail با یک Token فعال که ناشناخته دیده شود | NOT RUN |
| **T05-25** PG · تازه | خطای زیرساختی به خروج تبدیل نمی‌شود | F1 | جدا: دیتابیس قطع، pool پر، statement_timeout در GET /me؛ دیتابیس فقط‌خواندنی (25006) در Signin و LOGOUT_CURRENT | قطع با proxy پیش از خواندن | بدون تغییر | 503 TEMPORARILY_UNAVAILABLE | بدون Set-Cookie | Fail با 401، 500 یا یک Set-Cookie | NOT RUN |
| **T05-26** PG · تازه | تمدید نشست در دیتابیس فقط‌خواندنی | F1 با موعد تمدید؛ دیتابیس فقط‌خواندنی | GET /me | ترتیبی | بدون تغییر | 200؛ شکست تمدید نادیده است | بدون Set-Cookie | Fail با 401، 500 یا 503 | NOT RUN |

### 29.11 دسته 6: Signin

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T06-01** PG · قبلی: NA-4 | mode=add بدون حساب فعال | F1 بدون ردیف | Signin با V و mode=add | ترتیبی | V در Slot تازه؛ ردیف روی V | 200 | Token V و Proof | قاعده عمومی | NOT RUN |
| **T06-02** PG · قبلی: NA-5 | درخواست‌کننده در mode=add عوض نمی‌شود | F5؛ جدا F1 | پیش از قفل، Session درخواست‌کننده لغو شود | Signin در B1 تا COMMIT لغو درخواست‌کننده | Session تازه نیست | 401 UNAUTHENTICATED، یا 409 STATE_CHANGED اگر حساب دیگری برنده باشد | بدون Set-Cookie | Fail اگر درخواست‌کننده دیگری جایش بیاید | NOT RUN |
| **T06-03** HTTP · قبلی: NA-6 | بازگشت پس از پاسخ گم‌شده ورود | F1؛ پاسخ ورود V گم شده | فهرست حساب‌ها؛ سپس Switch به U | B7: حذف پاسخ ورود | ردیف روی U | 200 و 200 | پاک‌سازی | قاعده عمومی | NOT RUN |
| **T06-04** PG · قبلی: IN-7 | ورود وقتی جدیدترین در Grace است | F6؛ I2 فقط در Grace، I1 برنده‌دار | Signin با mode=new؛ سپس /me | ترتیبی | Session تازه در I2 | 200 و 200 | Token و Proof I2 | Fail با 409 | NOT RUN |
| **T06-05** PG · قبلی: IN-14 | تغییر Proof میان انتخاب و قفل | F1 | پیش از قفل Signin، Proof عوض یا Installation لغو شود | Signin در B1 تا COMMIT تغییر Proof یا لغو Installation | هیچ Session در Installation نامعتبر | 200 پس از انتخاب دوباره، یا 409 STATE_CHANGED | 409: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T06-06** PG · قبلی: R11 | mode=add بدون Proof | F7 | Signin با V و mode=add | ترتیبی | بدون تغییر | 409 INSTALLATION_PROOF_REQUIRED | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T06-07** PG · قبلی: IAA-3 | Signin ردیف را می‌نویسد | F1 | mode=new، mode=add و ورود دوباره | ترتیبی | یک ردیف روی حساب واردشده | 200 | Token و Proof | قاعده عمومی | NOT RUN |
| **T06-08** PG · قبلی: IAA-4، RX-6 | دو Signin با دو User | F1 | دو Signin هم‌زمان با دو User در یک Installation، هر دو ترتیب؛ سپس 500 دور بدون مانع | هر دو در B1؛ اولی در B4 تا دومی منتظر قفل Installation دیده شود | هر دو Session معتبر؛ دو Slot جدا؛ حساب فعال برابر آخرین COMMIT | 200 و 200 | هر کدام Token خودش | Fail با deadlock مهارنشده | NOT RUN |
| **T06-09** PG · قبلی: IAA-5 | دو mode=add برای یک User | F1 | هم‌زمان، 200 دور | همان | یک Session لغونشده آن User؛ ردیف معتبر | 200 و 200 | هر کدام Token خودش | قاعده عمومی | NOT RUN |
| **T06-10** PG · قبلی: IAA-6 | Signin با LOGOUT_ALL یا Reset | F1 | هم‌زمان، 200 دور | Signin در B1 و جدا در B3، تا رقیب COMMIT کند یا منتظر دیده شود | ردیف معتبر یا بدون برنده | 200، 401 یا 409 طبق 21.5 | خطا: بدون Set-Cookie | Fail با deadlock مهارنشده | NOT RUN |
| **T06-11** PG · قبلی: IAA-7 | Signin با PROMOTE | F3 و V | هم‌زمان در یک Installation، 200 دور | PROMOTE در B3؛ Signin منتظر قفل User دیده شود؛ و برعکس | یک چرخش؛ یک Session تازه | 200 و 200 | طبق عملیات | Fail با deadlock مهارنشده | NOT RUN |
| **T06-12** PG · قبلی: IAA-8 | اتمیک بودن Signin | F1 | خطای ساختگی پس از ساخت Session و پیش از COMMIT | خطای تزریق‌شده در B4 | Session و ردیف بدون تغییر | 500 یا 503 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T06-13** PG · قبلی: IAA-9 | رد Signin ردیف را عوض نمی‌کند | Installation با 5 حساب؛ جدا، تغییر tokenVersion | Signin | ترتیبی | بدون تغییر | 409 ACCOUNT_LIMIT_REACHED؛ 401 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T06-14** PG · قبلی: IAA-12، IAA-13 | جایگزینی ورود پیش از رسیدن پاسخ اول | F1 | پس از COMMIT اولی و پیش از پاسخش، ورود دوم همان حساب COMMIT شود؛ سپس /me با هر دو Cookie، و جدا فقط با Cookie اولی | اولی در B6 تا COMMIT ورود دوم | فقط Session دوم معتبر | هر دو ورود 200؛ /me با هر دو 200؛ فقط با اولی 401 | 200 از /me: نام مرده اولی منقضی. 401: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T06-15** PG · قبلی: RX-3 | ورودهای هم‌زمان یک حساب | F1 | 20 Signin هم‌زمان، 200 دور | همه در B1؛ آزادسازی هم‌زمان | همیشه یک Session لغونشده در آن Installation | 200، 409 STATE_CHANGED یا 503 | خطا: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T06-16** PG · قبلی: RX-4 | سقف حساب زیر رقابت | Installation خالی با Proof | 7 User هم‌زمان، 200 دور | همه در B1؛ آزادسازی هم‌زمان | دقیقاً 5 DeviceAccount | 5 بار 200؛ 2 بار 409 ACCOUNT_LIMIT_REACHED | 409: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T06-17** PG · تازه | Installation میان دو مرحله حذف می‌شود | F8 | حذف Installation؛ الف) پیش از خواندن درخواست دوم. ب) پس از خواندن و پیش از قفل | ب) مرحله 2 در B1 تا COMMIT حذف | الف) Installation و Session تازه. ب) بدون نوشتن؛ هیچ ردیف یتیم | الف) 200. ب) 409 RECOVERY_REJECTED؛ تلاش بعدی 200 | 200: Proof و Token تازه، انقضای نام منتظر. 409: بدون Set-Cookie | Fail با 500، 23503 یا حلقه بازیابی | NOT RUN |
| **T06-18** PG · تازه | ورود ناموفق وجود حساب را لو نمی‌دهد و ثبت می‌شود | User موجود و شناسه ناموجود | 200 ورود با رمز غلط برای هر کدام، یک‌درمیان | ترتیبی | بدون Session؛ یک رویداد LOGIN_FAILED برای هر تلاش، بدون متن شناسه | 401 INVALID_CREDENTIALS، بدنه یکسان | بدون Set-Cookie | هر دو مسیر دقیقاً یک bcrypt اجرا می‌کنند؛ اختلاف میانه زمان کمتر از 10 درصد | NOT RUN |
| **T06-19** Unit · تازه | سقف رمز 72 بایت است | — | 72 نویسه لاتین؛ 73 نویسه لاتین؛ 36 حرف فارسی؛ 37 حرف فارسی، در ثبت‌نام، تغییر رمز، Reset و Signin | ترتیبی | — | مورد 2 و 4: 400 INVALID_INPUT. در Signin: 401 INVALID_CREDENTIALS بدون بریدن | — | Fail اگر دو رمز متفاوت با 72 بایت اول یکسان پذیرفته شوند | NOT RUN |
| **T06-20** PG · تازه | ایمیل تأییدنشده | User بدون تأیید ایمیل | ورود با رمز درست؛ جدا رمز غلط | ترتیبی | بدون Session | 403 EMAIL_NOT_VERIFIED؛ رمز غلط 401 INVALID_CREDENTIALS | بدون Set-Cookie | رمز غلط هرگز وضعیت ایمیل را لو نمی‌دهد | NOT RUN |

### 29.12 دسته 7: Installation Proof و بازیابی

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T07-01** PG · قبلی: C28 | دو مرحله 1 هم‌زمان | F7 | دو Signin هم‌زمان؛ سپس مرحله 2 با هر کدام از دو Cookie، جدا | هر دو در B1؛ آزادسازی هم‌زمان | دو ردیف PENDING؛ پس از ارتقا هر دو حذف | 409 و 409؛ سپس 200 | هر 409 یک Proof منتظر | قاعده عمومی | NOT RUN |
| **T07-02** HTTP · قبلی: CK-17 | جدول انقضای Proof | Proof جاری، منتظر زنده خودی و User دیگر، منقضی، جایگزین‌شده، بدون ردیف، Installation لغوشده، بدشکل | یک 2xx و یک 401 با همه این مقدارها | ترتیبی | بدون تغییر | 200؛ 401 | 200: فقط سطرهای «بله» 19.5. 401: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T07-03** PG · قبلی: R1 | شاهد User دیگر بازیابی نمی‌سازد | F7 با U | Signin با V | ترتیبی | Installation تازه؛ proofHash قبلی بدون تغییر | 200 | Token و Proof تازه؛ Cookie U می‌ماند | قاعده عمومی | NOT RUN |
| **T07-04** PG · قبلی: R2 | دو شاهد در یک Installation | F7 با U و V | Signin با V؛ سپس تکرار | ترتیبی | یک ارتقا روی همان Installation | 409 RECOVERY_REQUIRED_RETRY، 200 | Proof منتظر؛ سپس Token و Proof | قاعده عمومی | NOT RUN |
| **T07-05** HTTP · قبلی: R3، C27 | پاسخ گم‌شده هر مرحله | F7 | گم‌شدن پاسخ مرحله 1؛ جدا، مرحله 2 | B7: حذف پاسخ هر مرحله | طبق جدول پاسخ گم‌شده در 21.4 | ورود بعدی 200 | طبق پاسخ | قاعده عمومی | NOT RUN |
| **T07-06** PG · قبلی: R4 | دو مرحله 2 با یک P | F8 | الف) دومی پیش از COMMIT اولی P را منتظر دیده. ب) دومی پس از COMMIT شروع شده. پ) اولی ROLLBACK شده | الف) دومی در B1 تا COMMIT اولی. پ) اولی در B4 و سپس ROLLBACK | الف و ب) proofHash برابر H(P)؛ Session اولی SESSION_REPLACED؛ یک Session لغونشده. پ) دومی ارتقا می‌دهد | الف و ب) هر دو 200. پ) دومی 200 | هر کدام Token خودش و Proof | Fail با RECOVERY_REJECTED | NOT RUN |
| **T07-07** PG · قبلی: R5.1 | خروج پیش از خواندن درخواست دوم | F8؛ شاهد لغوشده؛ همان رمز | مرحله 2 | ترتیبی | Installation تازه؛ proofHash قبلی بدون تغییر | 200 | Token و Proof تازه | Fail اگر Session لغوشده زنده شود | NOT RUN |
| **T07-08** PG · قبلی: R5.2 | خروج پس از خواندن و پیش از قفل | F8 | توقف درخواست پیش از قفل؛ خروج؛ ادامه | مرحله 2 در B1 تا COMMIT خروج | بدون تغییر | 409 RECOVERY_REJECTED | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T07-09** PG · قبلی: R5.3 | رمز قدیمی پس از تغییر رمز | F8؛ تغییر رمز پیش از خواندن، و جدا پیش از قفل | مرحله 2 با رمز قدیمی | حالت دوم: مرحله 2 در B1 تا COMMIT تغییر رمز | بدون تغییر؛ Session تغییر رمز معتبر | 401 INVALID_CREDENTIALS | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T07-10** PG · قبلی: R5.4 | رمز تازه با فقط Token قدیمی | F8؛ رمز عوض شده | مرحله 2 با رمز تازه | ترتیبی | Installation تازه؛ proofHash قبلی بدون تغییر؛ Session تغییر رمز معتبر | 200 | Token و Proof تازه | قاعده عمومی | NOT RUN |
| **T07-11** PG · قبلی: R5.5 | رمز تازه با Token تازه | F8؛ رمز عوض شده و Token تازه رسیده | مرحله 2 با رمز تازه | ترتیبی | proofHash برابر H(P)؛ Session تغییر رمز SESSION_REPLACED؛ یک Session لغونشده | 200 | Token تازه و Proof P | قاعده عمومی | NOT RUN |
| **T07-12** PG · قبلی: R5.6 | LOGOUT_ALL پیش از خواندن | F8؛ همان رمز | LOGOUT_ALL؛ مرحله 2 | ترتیبی | Installation تازه؛ Sessionهای قبلی لغوشده می‌مانند | 200 | Token و Proof تازه | قاعده عمومی | NOT RUN |
| **T07-13** PG · قبلی: R5.7 | LOGOUT_ALL پس از خواندن و پیش از قفل | F8 | توقف پیش از قفل؛ LOGOUT_ALL؛ ادامه | مرحله 2 در B1 تا COMMIT خروج سراسری | بدون تغییر | 401 INVALID_CREDENTIALS | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T07-14** PG · قبلی: R6 | ادامه با User دیگر | F8 برای U | مرحله 2 با V | ترتیبی | ردیف U استفاده نمی‌شود و می‌ماند | 200 در Installation تازه، یا مرحله 1 خود V | Proof منتظر U می‌ماند | قاعده عمومی | NOT RUN |
| **T07-15** Browser · قبلی: R7 | Set-Cookie روی 409 در Next.js | F7 | مرحله 1 با build تولید | ترتیبی | یک PENDING | 409 | Proof منتظر در مرورگر ذخیره می‌شود | قاعده عمومی | NOT RUN |
| **T07-16** HTTP · قبلی: R8 | کلاینت بدون تکرار خودکار | F7 | Signin؛ نمایش خطا؛ Signin دستی | ترتیبی | یک ارتقا | 409، 200 | طبق مرحله‌ها | قاعده عمومی | NOT RUN |
| **T07-17** PG · قبلی: R12 | رد مرحله 2 یا Proof منقضی، شاهد را پاک نمی‌کند | F8؛ Installation در حالت رد سطر 5 | مرحله 2 در حالت سطر 5؛ جدا، ورود با Proof منقضی و شاهد معتبر | ترتیبی | بدون تغییر؛ جدا یک ردیف PENDING تازه | 409 RECOVERY_REJECTED؛ جدا 409 RECOVERY_REQUIRED_RETRY | بدون Set-Cookie؛ جدا فقط Proof منتظر. Token شاهد می‌ماند | قاعده عمومی | NOT RUN |
| **T07-18** HTTP · قبلی: R14 | تمدید دیررس Proof جایگزین‌شده | Proof قدیمی پس از ارتقا دوباره Set می‌شود | /me و Signin | B7: پاسخ تمدید قدیمی پس از ارتقا می‌رسد | proofHash بدون تغییر | 200 و 200 | Proof تازه می‌ماند؛ قدیمی با 2xx منقضی | قاعده عمومی | NOT RUN |
| **T07-19** HTTP · قبلی: R15 | تمدید عمر Proof | F1 | Signin | ترتیبی | proofHash بدون تغییر | 200 | همان نام و مقدار Proof با عمر 90 روز | قاعده عمومی | NOT RUN |
| **T07-20** PG · قبلی: R17 | P و P′ از یک Installation | F8 با دو Proof منتظر | دو مرحله 2 هم‌زمان؛ یک بار هر کدام یک Proof، یک بار هر دو در هر درخواست | هر دو در B1؛ اولی در B4 تا دومی منتظر قفل Installation دیده شود | یک proofHash؛ یک Session لغونشده | جدا: 200 و 409 RECOVERY_REJECTED. با هم: هر دو 200 | 409: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T07-21** PG · قبلی: R18 | نقض هر شرط زیر قفل | F8 | جدا: انقضای P، تغییر base، خروج شاهد، لغو Installation، تغییر tokenVersion، پس از خواندن | مرحله 2 در B1 تا COMMIT هر تغییر | بدون تغییر | سطر متناظر جدول 8.4 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T07-22** PG · قبلی: R19 | چند مرحله 2 هم‌زمان | F8 | 3 تا 6 درخواست با یک P، 200 دور | همه در B1؛ آزادسازی هم‌زمان | یک Session لغونشده | فقط 200 یا 409 STATE_CHANGED؛ دست‌کم یک 200 | 409: بدون Set-Cookie | Fail با RECOVERY_REJECTED | NOT RUN |
| **T07-23** PG · قبلی: R20 | الزامی. خواندن یک‌statementی، دو Session زنده نمی‌سازد | F8 | الف) با مانع آزمایشی، اولی در هر نقطه میان شروع خواندن دومی و قفل آن COMMIT شود. ب) 3,000 دور هم‌زمان با تأخیر تصادفی. پ) شمارش queryهای خواندن. ت) گونه آزمایشی با خواندن جدا | الف) اولی در هر نقطه میان شروع خواندن دومی و قفل آن COMMIT شود. ت) با مانع میان دو query | الف و ب) صفر Installation تازه؛ یک Session لغونشده | هر دو 200 | طبق Signin | پ) دقیقاً یک statement در هر تلاش. ت) باید دست‌کم یک دور دو Session زنده بدهد؛ وگرنه آزمون نقص را نمی‌بیند و Fail است | NOT RUN |
| **T07-24** PG · قبلی: R21 | الزامی. درخواست نامعتبر، ورود موفق را لغو نمی‌کند | پس از ورود موفق | شش نوع، هر کدام 200 دور: رمز غلط، فقط P جایگزین‌شده، Proof قبلی، Proof تصادفی، بدون Proof با شاهد لغوشده، User دیگر | هر درخواست نامعتبر در B1 تا COMMIT ورود موفق | Session موفق معتبر | طبق 11.2 و 8.4 | خطا: بدون Set-Cookie | Fail با یک لغو | NOT RUN |
| **T07-25** PG · قبلی: R22 | مرحله 2 با PROMOTE و ISSUE شاهد | F8؛ شاهد یک Pending زنده دارد | هر دو ترتیب، با و بدون ارائه Pending فعال‌شده | مرحله 2 در B1 تا COMMIT چرخش؛ و برعکس | یک Session لغونشده U در I | طبق 8.4 و 21.5 | طبق پاسخ | Fail با deadlock مهارنشده | NOT RUN |

### 29.13 دسته 8: LOGOUT_CURRENT

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T08-01** HTTP · قبلی: C23 | خروج پس از تغییر رمز | F1؛ رمز عوض شده و پاسخش گم شده | LOGOUT_CURRENT و LOGOUT_ALL با A | ترتیبی | بدون تغییر | 409 SESSION_ENDED | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T08-02** PG · قبلی: NA-9 | حساب جایگزین | سه User در I، هر سه برنده | هر دو خروج با حساب فعال | ترتیبی | ردیف روی کوچک‌ترین Slot معتبر؛ Session جایگزین بدون تغییر | 200 | جایگزین Cookie تازه ندارد | قاعده عمومی | NOT RUN |
| **T08-03** PG · قبلی: LO-1، CK-8 | دامنه LOGOUT_CURRENT | F6، User دیگر V در I2، و دستگاه دیگر | LOGOUT_CURRENT با U | ترتیبی | فقط Session هدف با USER_LOGOUT | 200 | فقط نام‌های Session هدف؛ نام‌های زنده U در I1 و V می‌مانند | قاعده عمومی | NOT RUN |
| **T08-04** PG · قبلی: LO-2 | LOGOUT_CURRENT چیز دیگری را عوض نمی‌کند | F1 و PendingEmailChange | LOGOUT_CURRENT | ترتیبی | tokenVersion، PendingEmailChange و DeviceAccount بدون تغییر | 200 | نام‌های هدف | قاعده عمومی | NOT RUN |
| **T08-05** PG · قبلی: LO-5 | هدف در Installation انتخاب‌نشده | U فقط در I1؛ V در I2 جدیدتر | LOGOUT_CURRENT با U | ترتیبی | بدون تغییر | 401 TARGET_NOT_AUTHENTICATED | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T08-06** PG · قبلی: LO-9 | تکرار پس از ورود دوباره | F1؛ خروج و سپس ورود دوباره؛ هر دو Cookie ارائه می‌شوند | LOGOUT_CURRENT با U | ترتیبی | Session تازه لغو | 200 | نام‌های U | قاعده عمومی | NOT RUN |
| **T08-07** HTTP · قبلی: LO-10 | تکرار خروج پس از پاک‌شدن Cookie | F5؛ خروج U با پاسخ گم‌شده؛ سپس /me موفق با V | تکرار LOGOUT_CURRENT و LOGOUT_ALL با U | B7: حذف پاسخ اول | بدون تغییر | 401 TARGET_NOT_AUTHENTICATED و 404 ACCOUNT_MISMATCH | بدون Set-Cookie | Fail اگر V تغییر کند | NOT RUN |
| **T08-08** PG · قبلی: IN-10 | خروج آخرین حساب Installation جدیدتر | F6 | LOGOUT_CURRENT در I2؛ سپس /me | ترتیبی | Session I2 لغو؛ I1 بدون تغییر | 200 و 200 با I1، یا 409 NO_ACTIVE_ACCOUNT اگر ردیف I1 معتبر نباشد | نام‌های Session I2 | قاعده عمومی | NOT RUN |
| **T08-09** PG · قبلی: IAA-18 | خروج حساب فعال | F5؛ و F1 | LOGOUT_CURRENT | ترتیبی | F5: ردیف روی V. F1: ردیف حذف؛ هر دو در همان تراکنش | 200 | نام‌های هدف | قاعده عمومی | NOT RUN |
| **T08-10** PG · قبلی: IAA-19 | خروج یا حذف حساب غیرفعال | F5؛ V فعال | LOGOUT_CURRENT و REMOVE با U، جدا | ترتیبی | ردیف بدون تغییر | 200 | نام‌های U | قاعده عمومی | NOT RUN |
| **T08-11** PG · قبلی: IAA-22 | شکست تراکنش خروج یا حذف | F5 | خطای ساختگی پیش از COMMIT | خطای تزریق‌شده در B4 | نه لغو، نه تغییر ردیف | 503 یا 500 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T08-12** PG · تازه | تکرار خروج برای هر دلیل لغو | F5؛ Session حساب U جدا با هر دلیل جدول 6.1 لغو شده و Cookie آن مانده | LOGOUT_CURRENT و LOGOUT_ALL با U | ترتیبی | بدون تغییر؛ Session V زنده | هر خانه جدول 12.3؛ دلیل‌های دیگر طبق 7.3 | 200: انقضای نام‌های U. خطا: بدون Set-Cookie | Fail اگر V تغییر کند | NOT RUN |

### 29.14 دسته 9: LOGOUT_ALL

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T09-01** PG · قبلی: C29 | LOGOUT_ALL در برابر Signin | F1 | هر دو ترتیب و هم‌زمان، 200 دور | الف) Signin در B1 تا COMMIT خروج. ب) Signin در B3 تا خروج منتظر قفل User دیده شود. پ) Signin پس از COMMIT | یا Session تازه هم لغو شده، یا Signin چیزی نساخته، یا Signin پس از COMMIT شروع شده | Signin: 200 یا 401 INVALID_CREDENTIALS | 401: بدون Set-Cookie | ب) Session تازه هم باید لغو شده باشد. Fail اگر Session با tokenVersion قدیمی زنده بماند | NOT RUN |
| **T09-02** PG · قبلی: NA-7 | LOGOUT_ALL بدون حساب فعال | F5 بدون ردیف | LOGOUT_ALL با U | ترتیبی | بدون تغییر | 409 NO_ACTIVE_ACCOUNT | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T09-03** PG · قبلی: LO-3، CK-9 | دامنه LOGOUT_ALL | F6، User دیگر V در I2، دستگاه دیگر و PendingEmailChange | LOGOUT_ALL | ترتیبی | همه با LOGOUT_ALL؛ tokenVersion+1؛ PendingEmailChange حذف | 200 | نام‌های U در هر دو Installation؛ V نه | قاعده عمومی | NOT RUN |
| **T09-04** PG · قبلی: LO-4، C30 | User دیگر در همان Installation | F5 | LOGOUT_ALL با U؛ سپس Switch و /me با V | ترتیبی | Session V معتبر | 200 و 200 | V می‌ماند | قاعده عمومی | NOT RUN |
| **T09-05** PG · قبلی: LO-6 | هر دو خروج هم‌زمان | F6 | 1000 دور | هر دو در B1؛ یکی در B3 تا دیگری منتظر قفل User دیده شود؛ هر دو ترتیب | Session هدف لغو؛ دلیل یکی از دو | طبق 21.5 | طبق پاسخ | Fail با deadlock مهارنشده | NOT RUN |
| **T09-06** PG · قبلی: LO-7 | LOGOUT_ALL پس از خروج همان Session | Session درخواست‌کننده USER_LOGOUT؛ دستگاه دیگر زنده | LOGOUT_ALL با A | ترتیبی | بدون تغییر | 401 UNAUTHENTICATED | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T09-07** HTTP · قبلی: LO-8 | تکرار LOGOUT_ALL حساب جایگزین را لغو نمی‌کند | F5؛ LOGOUT_ALL با U و پاسخ گم‌شده | بلافاصله همان درخواست با A | B7: حذف پاسخ اول | V بدون تغییر؛ ردیف روی V | 200 بی‌اثر | پاک‌سازی نام‌های U | Fail اگر Session V لغو شود | NOT RUN |
| **T09-08** PG · قبلی: LO-11 | Reset Token پس از LOGOUT_ALL | Reset Token زنده | LOGOUT_ALL؛ سپس مصرف لینک | ترتیبی | طبق پیشنهاد Q-2: ردیف Token باطل؛ رمز بدون تغییر | 200؛ لینک 400 INVALID_INPUT | بدون Set-Cookie | قاعده عمومی | BLOCKED (Q-2) |
| **T09-09** PG · قبلی: A1 | LOGOUT_ALL لینک ایمیل را باطل می‌کند | PendingEmailChange زنده | LOGOUT_ALL؛ سپس لینک | ترتیبی | ردیف حذف؛ ایمیل بدون تغییر | 200؛ 400 | لینک: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T09-10** PG · تازه | دو LOGOUT_ALL هم‌زمان | F6 و دستگاه دیگر | دو درخواست از دو Installation | هر دو در B1؛ اولی در B3 تا دومی منتظر قفل User دیده شود | tokenVersion فقط یک بار بالا می‌رود؛ همه Sessionها LOGOUT_ALL | هر دو 200؛ دومی بی‌اثر | 200: نام‌های U | Fail با 500 یا دو افزایش | NOT RUN |
| **T09-11** PG · تازه | LOGOUT_ALL با تغییر رمز | F6 | هر دو ترتیب | یکی در B3 تا دیگری منتظر قفل User دیده شود | تغییر رمز اول: رمز تازه و فقط یک Session زنده. خروج اول: رمز قبلی و هیچ Session زنده | تغییر رمز موفق و خروج 409 SESSION_ENDED؛ یا خروج 200 و تغییر رمز UNAUTHENTICATED | ناموفق: بدون Set-Cookie | Fail اگر Sessionای با tokenVersion قدیمی زنده بماند | NOT RUN |
| **T09-12** PG · تازه | LOGOUT_ALL از I1 با حذف حساب در I2 | F6 | هر دو ترتیب | همان | همه Sessionهای U لغو؛ DeviceAccount در I2 فقط اگر حذف اول باشد حذف شده | حذف اول: هر دو 200. خروج اول: خروج 200 و حذف 401 TARGET_NOT_AUTHENTICATED | طبق پاسخ | Fail با deadlock یا ردیف حساب فعال یتیم | NOT RUN |
| **T09-13** PG · تازه | ورود پیوسته جلوی LOGOUT_ALL را نمی‌گیرد | F1؛ 8 اجرای پیوسته Signin همان User از Installationهای جدا | 25 LOGOUT_ALL از Installationای که پیش از هر بار تازه وارد شده | بدون مانع؛ بار پیوسته | پس از هر 200، هیچ Session با tokenVersion قبلی زنده نیست | 25 از 25 برابر 200 | نام‌های U | Fail با یک 409 STATE_CHANGED | NOT RUN |
| **T09-14** PG · تازه | LOGOUT_ALL از I1 با Switch در I2 | F6؛ در I2 حساب V فعال است | Switch به U در I2 هم‌زمان با خروج | هر کدام یک بار پیش از COMMIT نگه داشته می‌شود | U لغو؛ ردیف حساب فعال I2 روی U مجاز است ولی معتبر نیست | خروج 200؛ Switch 200 یا 401 | طبق پاسخ | پس از هر دو: /me در I2 برابر 409 NO_ACTIVE_ACCOUNT، نه حساب V | NOT RUN |
| **T09-15** PG · تازه | accountId اشتباه یا نبود آن | F5 با U فعال | LOGOUT_ALL با accountId برابر V یا بدون accountId | ترتیبی | بدون تغییر | 404 ACCOUNT_MISMATCH؛ بدون accountId برابر 400 INVALID_INPUT | بدون Set-Cookie | قاعده عمومی | NOT RUN |

### 29.15 دسته 10: Switch و Remove

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T10-01** PG · قبلی: NA-3 | Switch بدون حساب فعال | F5 بدون ردیف؛ مدرک Active و سپس Pending | Switch به U | ترتیبی | ردیف روی U؛ tokenHash بدون تغییر | 200 | فقط پاک‌سازی | قاعده عمومی | NOT RUN |
| **T10-02** PG · قبلی: IAA-20 | حذف DeviceAccount فعال | F5؛ حساب دارای Session و جدا خارج‌شده | REMOVE | ترتیبی | هیچ ردیفی به آن اشاره نمی‌کند | 200 | نام‌های هدف | قاعده عمومی | NOT RUN |
| **T10-03** PG · قبلی: IAA-21 | حذف هم‌زمان با Signin همان حساب | F5 | 200 دور | هر کدام یک بار در B2 تا دیگری منتظر قفل Installation دیده شود | بدون ردیف یتیم؛ یا DeviceAccount تازه با Session معتبر، یا حذف‌شده | 200، 401 یا 409 | خطا: بدون Set-Cookie | Fail با ردیف یتیم | NOT RUN |
| **T10-04** PG · قبلی: IAA-23 | Switch در یک تراکنش | F5 | Switch به V؛ جدا با خطا پیش از COMMIT | حالت خطا: تزریق در B4 | ردیف روی V؛ جدا بدون تغییر | 200؛ 503 | فقط پاک‌سازی؛ هیچ Cookie حساب فعال نوشته نمی‌شود | قاعده عمومی | NOT RUN |
| **T10-05** PG · قبلی: RM-1 | حذف حساب خارج‌شده | F5؛ V خارج شده | REMOVE با رمز V؛ جدا رمز غلط، بدون Proof، بدون درخواست‌کننده | ترتیبی | DeviceAccount V حذف؛ خطاها بدون تغییر | 200؛ 400، 409، 401 | نام‌های V؛ خطا: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T10-06** PG · قبلی: RM-2 | حذف حساب با Session بدون دارنده | F5؛ پاسخ ورود دوباره V گم شده | REMOVE V با رمز V | B7: حذف پاسخ ورود V | طبق پیشنهاد P-3: Session مانده با ACCOUNT_REMOVED لغو و DeviceAccount حذف | 200 | نام‌های ارائه‌شده V، اگر باشد | قاعده عمومی | BLOCKED (P-3) |
| **T10-07** PG · تازه | هدف Switch در Installation دیگر | F6 | Switch در I1 با accountId متعلق به DeviceAccount فقط موجود در I2 | ترتیبی | بدون تغییر | 401 TARGET_NOT_AUTHENTICATED | بدون Set-Cookie | Fail با 500 یا 23503 | NOT RUN |
| **T10-08** PG · تازه | Switch میان کشف و قفل با حذف هدف | F5 | حذف V در B1 درخواست Switch کامل شود | Switch در B1 تا COMMIT حذف | ردیف حساب فعال بدون تغییر | 401 TARGET_NOT_AUTHENTICATED | بدون Set-Cookie | Fail با 23503 | NOT RUN |

### 29.16 دسته 11: تغییر رمز

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T11-01** PG · قبلی: PC-1 | تغییر رمز موفق | F6، دستگاه دیگر، PendingEmailChange و Reset Token | تغییر رمز با رمز درست؛ جدا با رمز غلط | ترتیبی | tokenVersion+1؛ همه Sessionها PASSWORD_CHANGED؛ یک Session تازه با Family تازه؛ دو جدول Credential باطل؛ ردیف حساب فعال بدون تغییر | موفق؛ رمز غلط INVALID_PASSWORD بدون تغییر | Token تازه؛ انقضای نام‌های قبلی U | قاعده عمومی | NOT RUN |
| **T11-02** PG · قبلی: PC-2 | expiresAt پس از تغییر رمز | F1 با و بدون remember | تغییر رمز | ترتیبی | طبق پیشنهاد P-1: expiresAt برابر کمینه 7 روز یا 1 روز و absoluteExpiresAt قبلی؛ absoluteExpiresAt بدون تغییر | موفق | طبق remember | قاعده عمومی | BLOCKED (P-1) |
| **T11-03** PG · تازه | هر عملیات رمزدار زیر قفل، hash رمز را دوباره می‌سنجد | F1 | تغییر رمز از دستگاه دیگر پس از bcrypt و پیش از قفل این درخواست COMMIT شود | درخواست در B1 تا COMMIT رقیب | فقط تغییر اول | `ok: false` با INVALID_PASSWORD یا UNAUTHENTICATED | بدون Set-Cookie | Fail اگر رمز دوم ثبت شود | NOT RUN |
| **T11-04** PG · تازه | رمز قبلی و همه شاهدهای قبلی پس از تغییر رمز بی‌اثرند | F6، دستگاه دیگر، و یک Proof منتظر زنده همان User | تغییر رمز؛ سپس: /me از دستگاه دیگر، ورود با رمز قبلی، مرحله 2 بازیابی با Token قدیمی و رمز تازه | ترتیبی | فقط یک Session زنده U | موفق؛ 401؛ 401 INVALID_CREDENTIALS؛ مرحله 2: 200 در Installation تازه | طبق پاسخ | Fail اگر شاهد قدیمی Proof را ارتقا دهد | NOT RUN |
| **T11-05** PG · تازه | تغییر رمز با Pending زنده | F3 | تغییر رمز با A و P؛ جدا فقط با A پس از PROMOTE در تب دیگر | ترتیبی | الف) یک PROMOTE، سپس Session تازه. ب) بدون نوشتن | موفق؛ 409 TOKEN_ROTATED | ب) بدون Set-Cookie | هیچ مقدار Consumed برای Family تازه ثبت نمی‌شود | NOT RUN |

### 29.17 دسته 12: Reset رمز

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T12-01** PG · قبلی: RP-1 | Reset رمز موفق و یک‌بارمصرف | F1، PendingEmailChange و دو Reset Token زنده که دومی مستقیم در دیتابیس درج شده | مصرف یکی؛ تکرار همان؛ مصرف دیگری؛ دو مصرف هم‌زمان | بخش آخر: دو مصرف در B1، آزادسازی هم‌زمان | tokenVersion+1 فقط یک بار؛ همه Sessionها لغو؛ بقیه Tokenها باطل | 200، سپس 400 و 400 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T12-02** PG · قبلی: EM-2 | تغییر رمز یا تأیید ایمیل، Reset Token را باطل می‌کند | Reset Token زنده | تغییر رمز؛ جدا تأیید ایمیل؛ سپس لینک Reset | ترتیبی | رمز بدون تغییر | 400 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T12-03** PG · تازه | فقط یک Reset Token زنده می‌ماند | F1 | دو forgot-password هم‌زمان، 200 دور | هر دو در B1؛ اولی در B3 تا دومی منتظر قفل User دیده شود | دقیقاً یک Token زنده | هر دو 200 با بدنه یکسان | بدون Set-Cookie | Fail با دو Token زنده | NOT RUN |
| **T12-04** PG · تازه | Reset مرورگر را وارد نمی‌کند و همه Sessionها را می‌بندد | F6 و دستگاه دیگر؛ لینک معتبر | reset-password | ترتیبی | tokenVersion+1؛ همه Sessionها PASSWORD_CHANGED؛ دو جدول Credential خالی | 200 | بدون Set-Cookie | Fail اگر Session تازه ساخته شود | NOT RUN |

### 29.18 دسته 13: تغییر ایمیل

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T13-01** PG · قبلی: EM-1 | تغییر یا Reset رمز، لینک ایمیل را باطل می‌کند | PendingEmailChange زنده | تغییر رمز؛ جدا Reset؛ سپس لینک | ترتیبی | ایمیل بدون تغییر | 400 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T13-02** PG · قبلی: EM-3 | تأیید ایمیل در رقابت | PendingEmailChange و Reset Token | هم‌زمان با تغییر رمز و جدا با صدور Reset Token، 200 دور | تأیید در B3 تا رقیب منتظر قفل User دیده شود؛ و برعکس | هیچ Token باطل‌شده‌ای کار نمی‌کند | 200 یا 400 | بدون Set-Cookie | Fail با deadlock مهارنشده | NOT RUN |
| **T13-03** PG · قبلی: EM-4 | قفل User در تأیید ایمیل ارتقا نمی‌یابد | یک تراکنش دیگر که با FK به User ردیف درج می‌کند و سپس همان User را UPDATE می‌کند | هم‌زمان با تأیید ایمیل، 500 دور؛ بررسی نوع قفل با pg_locks | تراکنش رقیب پس از درج FK نگه داشته می‌شود تا تأیید منتظر قفل User دیده شود | ایمیل تازه؛ درج‌ها کامل | 200 | بدون Set-Cookie | Fail با یک 40P01 | NOT RUN |
| **T13-04** PG · قبلی: EM-5 | ایمیل متعلق به User دیگر | V ایمیل هدف را دارد؛ جدا، بین درخواست و تأیید می‌گیرد؛ جدا، دو User هم‌زمان همان ایمیل را می‌خواهند | درخواست و تأیید | حالت سوم: هر دو درخواست در B3 | ایمیل U بدون تغییر؛ لینک مصرف نمی‌شود | طبق پیشنهاد P-5: 409 EMAIL_ALREADY_IN_USE؛ در حالت سوم یکی موفق و دیگری 409 | بدون Set-Cookie | قاعده عمومی؛ Fail با 500 یا 40P01 | BLOCKED (P-5) |
| **T13-05** PG · قبلی: EM-6 | لغو مدرک پیش از قفل User | F1 | توقف درخواست تغییر ایمیل پیش از قفل؛ LOGOUT_CURRENT؛ ادامه | درخواست در B1 تا COMMIT خروج | ردیف PendingEmailChange تازه نیست | UNAUTHENTICATED | بدون Set-Cookie؛ ایمیلی فرستاده نمی‌شود | قاعده عمومی | NOT RUN |
| **T13-06** PG · تازه | تعویض ضربدری ایمیل deadlock نمی‌سازد | U و V هر کدام درخواست زنده | U ایمیل درخواست V و V ایمیل درخواست U را هم‌زمان بخواهند، 200 دور | هر دو در B3 | هر User حداکثر یک درخواست زنده | طبق پیشنهاد P-5: موفق یا 409 EMAIL_ALREADY_IN_USE | بدون Set-Cookie | Fail با یک 40P01 | BLOCKED (P-5) |
| **T13-07** Browser · تازه | فرم تأیید از مرورگر واقعی پذیرفته می‌شود | لینک تأیید زنده | باز کردن لینک؛ ارسال فرم بومی؛ جدا ارسال با fetch | ترتیبی | ایمیل عوض؛ لینک مصرف | 200 | بدون Set-Cookie | Fail با Origin برابر null یا 403 | NOT RUN |
| **T13-08** HTTP · تازه | GET لینک تأیید چیزی را مصرف نمی‌کند | لینک زنده | 10 بار GET و HEAD بدون Cookie، مثل اسکنر ایمیل؛ سپس POST | ترتیبی | GET: بدون تغییر؛ POST: ایمیل عوض | GET 200؛ POST 200 | بدون Set-Cookie | قاعده عمومی | NOT RUN |

### 29.19 دسته 14: COMMIT نامعلوم

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T14-01** PG · قبلی: C15، RT-4 | قطع هنگام COMMIT اثر جزئی یا لغو تازه نمی‌سازد | F3 | قطع پیش و پس از پردازش COMMIT برای PROMOTE، تغییر رمز و LOGOUT_ALL، هر کدام جدا؛ سپس همان درخواست دوباره | B5a و B5b، هر کدام جدا | یا اثر کامل عملیات یا هیچ؛ هیچ لغو اضافه‌ای نیست | طبق جدول معیار 21.2 | حالت نامعلوم: بدون Set-Cookie | اثر کامل یا هیچ؛ PROMOTE اثبات‌نشده 503 OUTCOME_UNKNOWN و تلاش بعدی 200 | NOT RUN |
| **T14-02** PG · قبلی: RT-5 | PROMOTE اثبات‌شده حتی پس از چرخش بعدی | F3؛ COMMIT PROMOTE نامعلوم | پیش از بررسی، P هم Consumed شود | B5b؛ بررسی primary تا COMMIT چرخش بعدی نگه داشته می‌شود | بدون نوشتن تازه | اثبات‌شده؛ سپس حکم تازه Family | طبق پاسخ | Fail با OUTCOME_UNKNOWN | NOT RUN |
| **T14-03** PG · قبلی: RT-6 | لغو میان COMMIT و بررسی | F3؛ COMMIT PROMOTE نامعلوم | پیش از بررسی، Session لغو شود | B5b؛ بررسی primary تا COMMIT لغو نگه داشته می‌شود | Session لغو می‌ماند | 401 یا 409 NO_ACTIVE_ACCOUNT | بدون Set-Cookie | Fail با 503 | NOT RUN |
| **T14-04** PG · قبلی: IAA-10 | COMMIT نامعلوم Signin | F1 | قطع هنگام COMMIT؛ یک بار انجام‌شده، یک بار نشده | B5a و B5b | انجام‌شده: Session با id تازه. نشده: بدون تغییر | 200؛ 503 OUTCOME_UNKNOWN | 200: Token و Proof. 503: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T14-05** PG · قبلی: CU-1 | LOGOUT_CURRENT هرگز success دروغ نمی‌دهد | F1 | قطع هنگام COMMIT، انجام‌شده و نشده | B5a و B5b | لغو یا بدون تغییر | 200 فقط اگر لغو دیده شد؛ وگرنه 503 OUTCOME_UNKNOWN | 200: انقضا. 503: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T14-06** PG · قبلی: CU-2 | لغو Session به معنی حذف حساب نیست | F5؛ COMMIT حذف انجام نشده | پیش از بررسی، تب دیگری همان حساب را خارج کند | B5a؛ بررسی primary تا COMMIT خروج در تب دیگر نگه داشته می‌شود | DeviceAccount می‌ماند | 503 OUTCOME_UNKNOWN | بدون Set-Cookie | Fail با 200 | NOT RUN |
| **T14-07** PG · قبلی: CU-3 | RESET_PASSWORD | Reset Token زنده | قطع هنگام COMMIT، انجام‌شده و نشده؛ سپس همان لینک | B5a و B5b | رمز تازه یا بدون تغییر | 200 یا 503؛ تکرار: 400 اگر انجام شده، وگرنه 200 | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T14-08** PG · قبلی: CU-4 | Switch | F5 | قطع هنگام COMMIT؛ جدا، Switch دیگری پیش از بررسی | B5a و B5b؛ جدا، بررسی تا COMMIT Switch دیگر نگه داشته می‌شود | ردیف یکی از دو حساب | 200 اگر هدف دیده شد، وگرنه 503 | 503: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T14-09** PG · قبلی: CU-5 | هر دو مرحله بازیابی | F7 و F8 | قطع هنگام COMMIT هر مرحله، انجام‌شده و نشده | B5a و B5b | مرحله 1: یک ردیف یا بدون تغییر. مرحله 2: ارتقا یا بدون تغییر | مرحله 1: 409 یا 503. مرحله 2: 200 یا 503 | 503: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T14-10** PG · قبلی: CU-6 | REVOKE_SESSION و REVOKE_OTHERS | F6 و دستگاه دیگر | قطع هنگام COMMIT؛ جدا، فقط بخشی از هدف‌ها از قبل لغو | B5a و B5b | همه هدف‌ها لغو یا بدون تغییر | موفق فقط اگر همه هدف‌ها لغو دیده شدند | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T14-11** PG · قبلی: CU-7 | عملیات ایمیل و Reset Token | درخواست تغییر ایمیل، تأیید ایمیل، صدور Reset Token | قطع هنگام COMMIT هر کدام، انجام‌شده و نشده | B5a و B5b | یک ردیف یا بدون تغییر؛ ایمیل تازه یا بدون تغییر | موفق یا 503 | بدون Set-Cookie | Fail اگر بدون اثبات ایمیل فرستاده شود | NOT RUN |
| **T14-12** PG · قبلی: CU-8 | REUSE REVOKE تأییدنشده | F5؛ V کهنه | قطع هنگام COMMIT لغو V؛ با U برنده و جدا بدون برنده | B5a و B5b | لغو یا بدون تغییر | 200؛ جدا 503 TEMPORARILY_UNAVAILABLE | Cookie V می‌ماند | Fail با OUTCOME_UNKNOWN یا انقضای Cookie V | NOT RUN |
| **T14-13** PG · قبلی: CU-9 | COMMIT دیررس | F1؛ COMMIT LOGOUT_CURRENT پس از قطع با تأخیر 2 ثانیه کامل می‌شود | بررسی پیش از کامل شدن COMMIT | proxy فرمان COMMIT را 2 ثانیه نگه می‌دارد و اتصال برنامه را همان لحظه می‌بندد | در پایان لغو | 503 OUTCOME_UNKNOWN؛ درخواست بعدی 401 | بدون Set-Cookie | Fail اگر پاسخ بگوید انجام نشده یا نوشتن خودکار تکرار شود | NOT RUN |
| **T14-14** PG · قبلی: CU-10 | شکست پیش از فرستادن COMMIT | F1 | قطع اتصال میان callback، و جدا P2028 در حین callback، برای Signin و LOGOUT_ALL | قطع در B2 و B3؛ جدا، callback طولانی‌تر از timeout تراکنش | بدون تغییر | قطع: 503 TEMPORARILY_UNAVAILABLE. P2028: 503 OUTCOME_UNKNOWN | بدون Set-Cookie | Fail با اثر جزئی | NOT RUN |
| **T14-15** HTTP · قبلی: SA-3 | Action ناموفق پس از COMMIT نامعلوم | F1 | قطع هنگام COMMIT تغییر رمز، انجام‌شده و نشده | B5a و B5b | رمز تازه یا بدون تغییر | OUTCOME_UNKNOWN؛ یک /me؛ صفر تکرار خودکار | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T14-16** PG · تازه | بررسی اثر پس از COMMIT نامعلوم هم شکست بخورد | F3؛ pool پر یا primary قطع هنگام بررسی | قطع هنگام COMMIT برای PROMOTE، LOGOUT_ALL و تغییر رمز | B5a و B5b؛ اتصال بررسی هم بسته می‌شود | کامل یا بدون تغییر | 503 OUTCOME_UNKNOWN | بدون Set-Cookie | Fail با 200، 401 یا 500 | NOT RUN |
| **T14-17** PG · تازه | COMMIT نامعلوم Reset رمز | لینک زنده | قطع هنگام COMMIT؛ سپس همان لینک دوباره؛ سپس ورود با رمز تازه | B5a و B5b | کامل یا بدون تغییر | 200 یا 503 OUTCOME_UNKNOWN؛ همان لینک 400 اگر COMMIT شده؛ ورود با رمز تازه 200 فقط اگر COMMIT شده | بدون Set-Cookie | Fail اگر 200 بدون اثر داده شود | NOT RUN |
| **T14-18** PG · تازه | COMMIT نامعلوم خطای SQL را پنهان نمی‌کند | F1 | خطای 23514 تزریق‌شده در statement آخر، نه COMMIT | خطای تزریق‌شده در B4 | rollback کامل | 500 INTERNAL_ERROR | بدون Set-Cookie | Fail با OUTCOME_UNKNOWN | NOT RUN |

### 29.20 دسته 15: شکست تحویل Cookie

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T15-01** PG · قبلی: R13 | شکست تحویل پس از ارتقا | F8؛ نوشتن Cookie خطا می‌دهد | مرحله 2 | خطای تزریق‌شده هنگام نوشتن Cookie | proofHash برابر H(P)؛ Session تازه با SESSION_COOKIE_DELIVERY_FAILURE | 503 با Retry-After: 2 | بدون Set-Cookie؛ P در مرورگر می‌ماند | قاعده عمومی | NOT RUN |
| **T15-02** PG · قبلی: IAA-11 | شکست تحویل Cookie در Signin | نوشتن Cookie خطا می‌دهد؛ جدا، پس از آماده‌شدن اولی | Signin | خطای تزریق‌شده هنگام نوشتن Cookie | Session تازه با SESSION_COOKIE_DELIVERY_FAILURE؛ ردیف قبلی برنمی‌گردد | 503 با Retry-After: 2 | بدون Set-Cookie، حتی Cookie آماده‌شده | قاعده عمومی | NOT RUN |
| **T15-03** PG · قبلی: PC-3 | شکست Cookie پس از تغییر رمز | F1؛ نوشتن Cookie خطا می‌دهد | تغییر رمز؛ سپس ورود با رمز تازه | خطای تزریق‌شده هنگام نوشتن Cookie | طبق پیشنهاد P-2: رمز تازه؛ Session تازه لغو نمی‌شود و با ورود بعدی SESSION_REPLACED می‌شود | PASSWORD_CHANGED_SIGNIN_REQUIRED؛ ورود 200 | بدون Set-Cookie | قاعده عمومی | BLOCKED (P-2) |
| **T15-04** PG · تازه | شکست Cookie در هر عملیات | F5 | خطای تزریق‌شده هنگام نوشتن Cookie برای /me، signout، signout-all، switch، حذف حساب | خطای تزریق‌شده پس از COMMIT | اثر عملیات کامل می‌ماند | همان نتیجه عملیات، طبق 19.6 | بدون Set-Cookie | Fail با Set-Cookie جزئی یا 500 | NOT RUN |
| **T15-05** HTTP · تازه | مجموعه Cookie یا کامل می‌رسد یا اصلاً | F2 | Signin با ساخت Installation؛ خطای تزریق‌شده پس از اولین cookies.set | خطای تزریق‌شده بین دو نوشتن | Session تازه با SESSION_COOKIE_DELIVERY_FAILURE لغو | 503 TEMPORARILY_UNAVAILABLE، Retry-After: 2 | بدون Set-Cookie | Fail اگر فقط Proof یا فقط Token برسد | NOT RUN |
| **T15-06** HTTP · تازه | بلوکه شدن Cookie در مرورگر | مرورگری که Set-Cookie را نگه نمی‌دارد | Signin 200؛ سپس /me | ترتیبی | یک Session بی‌دارنده | 401 UNAUTHENTICATED | بدون Set-Cookie | کلاینت حلقه تکرار نمی‌سازد | NOT RUN |

### 29.21 دسته 16: CSRF و Origin

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T16-01** Browser · قبلی: SEC-1 | ورود اجباری از سایت دیگر | کاربر وارد حساب خود است | فرم سایت دیگر با اعتبارنامه مهاجم به /api/auth/signin | ترتیبی | طبق پیشنهاد Q-1: بدون تغییر؛ بدون bcrypt | 403 INVALID_REQUEST_ORIGIN | بدون Set-Cookie | Fail اگر Cookieای در مرورگر ذخیره شود | BLOCKED (Q-1) |
| **T16-02** HTTP · تازه | جدول کامل Origin برای POST، PATCH و DELETE | F5 | هر مسیر نویسنده 20.3 با: Origin درست؛ بدون Origin و SFS برابر same-origin؛ بدون هر دو؛ null؛ سایت دیگر؛ زیردامنه خواهر؛ http همان host؛ پورت دیگر؛ پسوند شبیه مثل app.example.evil.test | ترتیبی | فقط مورد 1 و 2 اثر دارند | مورد 1 و 2: پاسخ عادی. بقیه: 403 INVALID_REQUEST_ORIGIN | 403: بدون Set-Cookie | فهرست مسیرها از فایل‌های build خوانده می‌شود، نه دستی. Fail با یک مسیر جاافتاده | BLOCKED (Q-1) |
| **T16-03** HTTP · تازه | جدول Origin برای GET /me و /sessions | F2 | SFS برابر same-origin، none، same-site، cross-site؛ بدون SFS و Origin | ترتیبی | none، same-site و cross-site: بدون ISSUE و PROMOTE | same-origin و بدون هر دو هدر: 200. بقیه: 403 INVALID_REQUEST_ORIGIN | 403: بدون Set-Cookie | قاعده عمومی | BLOCKED (Q-1) |
| **T16-04** HTTP · تازه | Server Action با همان قاعده | F5؛ build تولید | هر Server Action نویسنده با همان مقدارهای T16-02 | ترتیبی | فقط Origin درست اثر دارد | `ok: false` با INVALID_REQUEST_ORIGIN، یا رد خود Next.js | بدون Set-Cookie | Fail اگر نبود Origin اجرا شود | BLOCKED (Q-1) |
| **T16-05** HTTP · تازه | Content-Type غیر JSON | F1 | signin، signout، switch و reset با text/plain، form-urlencoded و multipart، با Origin درست | ترتیبی | بدون تغییر | 400 INVALID_INPUT | بدون Set-Cookie | رد پیش از bcrypt | BLOCKED (Q-1) |
| **T16-06** Build · تازه | پیکربندی production | build با APP_ORIGINS خالی، http، localhost و مقدار بدشکل | build و شروع برنامه | ترتیبی | — | برنامه شروع نمی‌شود | — | serverActions.allowedOrigins در build تولید خالی است | BLOCKED (Q-1) |
| **T16-07** Browser · تازه | حمله واقعی از زیردامنه خواهر | مرورگر واقعی؛ دو زیردامنه یک دامنه با HTTPS؛ F5 | فرم خودکار و fetch با credentials به signout، switch و حذف حساب | ترتیبی | بدون تغییر | 403 | بدون Set-Cookie | نسخه مرورگر ثبت شود | BLOCKED (Q-1) |
| **T16-08** Browser · تازه | ناوبری سطح بالا از سایت دیگر به /me | F2 | لینک سایت دیگر به /api/auth/me | ترتیبی | بدون ISSUE و PROMOTE | 403 | بدون Set-Cookie | صفحه‌های عادی از سایت دیگر باز می‌شوند و کاربر وارد می‌ماند | BLOCKED (Q-1) |
| **T16-09** HTTP · تازه | قاب نمایش | F1 | هدرهای همه صفحه‌ها؛ باز کردن در iframe سایت دیگر | ترتیبی | بدون تغییر | 200 با `frame-ancestors 'self'` | — | Fail با یک صفحه بدون هدر | BLOCKED (Q-1) |

### 29.22 دسته 17: پاک‌سازی

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T17-04** PG · تازه | ترتیب و مرز نگه‌داری داده | برای هر جدول 22.3 یک ردیف یک میلی‌ثانیه پیش و یکی پس از مرز | پاک‌سازی کامل | ترتیبی | فقط ردیف‌های گذشته از مرز حذف؛ ConsumedToken هر Session زنده می‌ماند | — | — | Fail اگر شاهد Replay یک Session زنده حذف شود | BLOCKED (PR-1) |
| **T17-05** PG · تازه | پاک‌سازی Installation کهنه با Signin هم‌زمان | Installation با lastSeenAt بیش از 90 روز و Proof ارائه‌شده | پاک‌سازی و Signin | هر کدام یک بار در B2 تا دیگری منتظر دیده شود | یا Installation می‌ماند و Session دارد، یا حذف و Installation تازه | 200 | قاعده عمومی | Fail با 23503 یا 500 | NOT RUN |
| **T17-06** HTTP · تازه | مسیر داخلی پاک‌سازی بدون راز بسته است | راز تنظیم‌شده | بدون هدر، با راز غلط، با راز درست، و با Cookie کاربر بدون راز | ترتیبی | فقط راز درست حذف می‌کند | 401 برای بقیه | بدون Set-Cookie | مقایسه زمان‌ثابت؛ راز در log نیست | NOT RUN |
| **T17-07** PG · تازه | اجرای نیمه‌کاره پاک‌سازی | 300,000 ردیف منقضی | کشتن پردازه پس از دسته سوم؛ اجرای دوباره | کشتن پردازه میان دو دسته | دسته‌های COMMITشده حذف؛ اجرای دوم بقیه را تمام می‌کند | — | — | Fail با قفل مانده یا حذف ردیف زنده | NOT RUN |

### 29.23 دسته 18: Rate Limiting

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T18-01** HTTP · قبلی: RX-1، C20 | Session به Redis وابسته نیست، حتی وقتی Redis قطع است | الف) Redis با شمارنده فراخوانی. ب) Redis قطع و متغیرهای آن تنظیم نشده | همه عملیات بخش‌های 8 تا 18 | ترتیبی | طبق عملیات | طبق عملیات | طبق عملیات | الف) صفر فراخوانی برای درستی Session. ب) build و همه عملیات بدون 500 | NOT RUN |
| **T18-02** HTTP · تازه | سقف IP و شناسه در signin | Redis تست؛ سقف‌های 23.2 | تا یک درخواست پس از هر سقف، جدا برای IP و شناسه+IP | ترتیبی | بدون تغییر | 429 RATE_LIMITED با Retry-After عددی | بدون Set-Cookie | رد پیش از bcrypt | BLOCKED (OPEN-19) |
| **T18-03** HTTP · تازه | مهاجم کاربر دیگر را قفل نمی‌کند | مهاجم از 20 IP با رمز غلط، بیش از 100 تلاش روی شناسه کاربر؛ جدا، سقف LOGOUT_ALL یک Session دزدیده‌شده پر | کاربر واقعی از IP دیگر وارد شود و LOGOUT_ALL بزند | ترتیبی | Session تازه؛ سپس همه لغو | هر دو 200 | طبق عملیات | هشدار سقف سراسری شناسه ثبت می‌شود | BLOCKED (OPEN-19) |
| **T18-05** HTTP · تازه | قطع Redis | Redis قطع؛ جدا، سهمیه تمام و پاسخ کند | signin، تغییر رمز، forgot-password، signup | ترتیبی | طبق عملیات | signin و تغییر رمز عادی؛ بقیه 503 | طبق پاسخ | هر فراخوانی حداکثر یک ثانیه معطل می‌شود؛ هشدار ثبت می‌شود | BLOCKED (RL-1) |
| **T18-06** HTTP · تازه | پاسخ یکسان forgot-password | ایمیل موجود، ناموجود و سقف‌خورده | forgot-password | ترتیبی | فقط اولی Token می‌سازد | هر سه 200 با بدنه یکسان | بدون Set-Cookie | اختلاف میانه زمان کمتر از 10 درصد | BLOCKED (OPEN-19) |
| **T18-07** HTTP · تازه | 429 نشست را عوض نمی‌کند | F3؛ قاعده WAF یا برنامه فعال | /me و signout تا 429؛ سپس صبر و تکرار | ترتیبی | صفر لغو؛ صفر Consumed در پاسخ 429 | 429؛ سپس 200 | 429: بدون Set-Cookie | قاعده عمومی | BLOCKED (OPEN-19) |
| **T18-08** HTTP · تازه | شمارش فرمان Redis | 10 کاربر فرضی، یک روز استفاده عادی | اجرای سناریو و خواندن شمارنده Redis | ترتیبی | — | 200 | — | مصرف برآوردی ماهانه زیر 500,000 فرمان؛ /me صفر فرمان | BLOCKED (OPEN-19) |

### 29.24 دسته 19: چند تب، چند Installation و Cookie

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T19-01** HTTP · قبلی: CK-1 | سقف Cookie حساب فعال | F1 | 30 چرخش که PROMOTE همه در Server Component است؛ پس از هر کدام یک /me | ترتیبی | 30 Consumed | 200 | پس از هر /me حداکثر دو Cookie برای آن حساب | قاعده عمومی | NOT RUN |
| **T19-02** HTTP · قبلی: CK-2 | پاسخ‌های نامرتب /me هم‌زمان | F2 | 20 /me هم‌زمان با تأخیر و حذف تصادفی؛ سپس یک /me کامل | B7: ترتیب تحویل پاسخ‌ها با seed ثبت‌شده | بدون تغییر (صفر ردیف Pending) | 200 | حداکثر دو Cookie؛ Token فعال یا یک Pending زنده میان آن‌هاست | قاعده عمومی | NOT RUN |
| **T19-03** Unit · قبلی: CK-3 | پاک‌سازی مقدار زنده را حذف نمی‌کند | 10,000 وضعیت تصادفی Session و Token | /me برای هر وضعیت | ترتیبی | بدون تغییر | 200 | صفر Active، Pending زنده یا شاهد Replay در فهرست انقضا | قاعده عمومی | NOT RUN |
| **T19-04** Unit · قبلی: CK-4 | حجم هدر | الف) پنج حساب با دو Cookie و دو Proof. ب) 20 Cookie نشست و 5 Proof | اندازه‌گیری هدر Cookie | ترتیبی | بدون تغییر | 200 | الف) حداکثر 2.5 کیلوبایت. ب) حداکثر 5 کیلوبایت | قاعده عمومی | NOT RUN |
| **T19-05** HTTP · قبلی: CK-5 | پاسخ ناموفق Cookie نمی‌نویسد | F1 تا F8 | هر 400، 401، 403، 404، 409، 500 و 503، و هر Server Action ناموفق | ترتیبی | طبق عملیات | همان کد | بدون Set-Cookie، جز Proof منتظر در RECOVERY_REQUIRED_RETRY | قاعده عمومی | NOT RUN |
| **T19-06** Unit · قبلی: CK-6 | همه ترتیب‌های رسیدن پاسخ | پاسخ‌های واقعی یک اجرای هم‌زمان روی مدل ظرف Cookie | همه ترتیب‌ها تا 7 پاسخ؛ 10,000 ترتیب تصادفی برای بیشتر | همه ترتیب‌ها به‌صورت کامل شمرده می‌شوند | بدون تغییر | — | هر Active، Pending زنده و شاهد Replay رسیده می‌ماند | Fail اگر Token مرده جای زنده بنشیند | NOT RUN |
| **T19-07** HTTP · قبلی: CK-7 | بیش از 20 Cookie نشست | 21 Cookie نشست زنده، بدون Pending حساب فعال | /me | ترتیبی | بدون تغییر؛ بدون صدور Pending تازه | 200 | فقط پاک‌سازی؛ هیچ مقدار زنده‌ای منقضی نمی‌شود | قاعده عمومی | NOT RUN |
| **T19-08** HTTP · قبلی: CK-10 | Pending زنده حساب غیرفعال | F5؛ U چند Pending زنده دارد و سپس V فعال می‌شود | /me؛ سپس پس از 24 ساعت یا فعال‌شدن دوباره | ترتیبی | بدون تغییر | 200 | ابتدا می‌مانند؛ بعد پاک می‌شوند | قاعده عمومی | NOT RUN |
| **T19-09** Browser · قبلی: CK-12 | رفتار مرورگر با پاسخ‌های نامرتب | Chrome، Safari، Firefox و iOS واقعی | T19-02 با تأخیر عمدی پاسخ‌ها | B7 با تأخیر عمدی | صفر لغو | پس از آرام‌شدن 200 | حداکثر دو Cookie | مشاهده مرورگری؛ نام و نسخه ثبت شود | NOT RUN |
| **T19-10** Unit · قبلی: CK-13 | نام کامل، برخورد نمی‌سازد | دو hash آزمایشی با 63 نویسه اول یکسان، یکی زنده و یکی مرده؛ برای Token و Proof | پاسخ مقدار مرده دیرتر برسد | ترتیبی | بدون تغییر | 200 | فقط مقدار مرده منقضی؛ دو نام جدا | قاعده عمومی | NOT RUN |
| **T19-11** HTTP · قبلی: CK-14 | مقدار ناهمخوان زیر نام زنده | مقدار بدشکل زیر نام Pending زنده‌ای که پاسخش نرسیده | /me؛ سپس رسیدن پاسخ؛ سپس PROMOTE | B7: پاسخ دارای Pending تا پس از /me اول نگه داشته می‌شود | یک چرخش | 200 و 200 | نام منقضی نمی‌شود | قاعده عمومی | NOT RUN |
| **T19-12** HTTP · قبلی: CK-16 | نام Cookie مدرک نیست | فقط نام یا hash معلوم است | hash به‌جای Token و Proof؛ نام درست با مقدار دیگر؛ روی همه مسیرها | ترتیبی | بدون تغییر | مثل نبود مدرک | هیچ نامی به این دلیل منقضی نمی‌شود | Fail با هر تغییر دیتابیس | NOT RUN |
| **T19-13** HTTP · قبلی: IN-5 | بدون Proof، دو Installation | F6 بدون Proof | /me؛ سپس Signin با mode=new؛ سپس /me | ترتیبی | یک Session تازه؛ صفر لغو دیگر | 409 INSTALLATION_CONFLICT، 200، 200 | 409: بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T19-14** Unit · قبلی: IN-11 | سازگاری Signin و Resolver | 10,000 وضعیت تصادفی: 1 تا 4 Installation، اثبات‌شده یا نه، برنده، Grace، بیرون G یا خالی | Signin؛ سپس /me با چهار شرط 7.6 | ترتیبی | یک Session تازه | /me همان Installation ورود | طبق Signin | قاعده عمومی | NOT RUN |
| **T19-15** Unit · قبلی: IN-12 | دو ورود هم‌زمان، همه ترتیب‌ها | بدون Proof، و با دو Proof | دو Signin؛ همه ترتیب‌های رسیدن پاسخ؛ سپس /me | همه ترتیب‌های رسیدن پاسخ شمرده می‌شوند | صفر لغو | انتخاب یکسان؛ صفحه حساب دیگر 404 | هر دو مجموعه می‌ماند | Fail با CONFLICT | NOT RUN |
| **T19-16** PG · قبلی: IN-13 | اثبات‌شده خالی و اثبات‌نشده برنده‌دار | I2 اثبات‌شده و خالی؛ I1 اثبات‌نشده و برنده‌دار | /me؛ Signin؛ /me | ترتیبی | Session تازه در I2؛ I1 بدون تغییر | 200 با I1، 200، 200 با I2 | Token و Proof I2 | قاعده عمومی | NOT RUN |
| **T19-17** HTTP · قبلی: IN-15 | پاسخ دیررس تغییر رمز | F6؛ تغییر رمز در I2، ورود در I1، پاسخ I2 دیرتر | /me پس از رسیدن هر دو | B7: پاسخ تغییر رمز نگه داشته می‌شود | Session I1 معتبر می‌ماند | 200 با I2 | هر دو مجموعه می‌ماند | قاعده عمومی | NOT RUN |
| **T19-18** Browser · قبلی: R9 | ترتیب پاسخ‌های Proof در مرورگر | Safari، Firefox و iOS واقعی | پاسخ‌های نامرتب مرحله 1، 2 و ورود عادی | B7 با تأخیر عمدی | proofHash آخرین ارتقا | ورود بعدی 200 | Proof جاری می‌ماند | مشاهده مرورگری؛ نسخه ثبت شود | NOT RUN |
| **T19-19** Browser · قبلی: R10 | سقف هدر با Cookieهای مرده | بیشترین Cookie مرده ممکن پس از 30 روز مدل‌شده | درخواست روی سکوی واقعی | ترتیبی | بدون تغییر | بدون 431 | پس از 2xx پاک می‌شوند | مشاهده مرورگری؛ سکو و نسخه ثبت شود | NOT RUN |
| **T19-20** PG · قبلی: RX-5 | دو ورود اول هم‌زمان | بدون Cookie | دو Signin، 500 دور؛ سپس /me | هر دو در B1؛ آزادسازی هم‌زمان | دو Installation؛ صفر لغو | انتخاب یکسان؛ صفر CONFLICT | هر دو مجموعه | قاعده عمومی | NOT RUN |
| **T19-21** HTTP · تازه | Cookie خالی یعنی نبود Cookie | F1؛ Cookie نشست با مقدار خالی | GET /me و یک صفحه Server Component | ترتیبی | بدون تغییر | 401 UNAUTHENTICATED | مقدار خالی طبق 19.2 | Fail با 500 یا REVOKE | NOT RUN |

### 29.25 دسته 20: کلاینت و Server Action

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T20-01** Browser · قبلی: SA-1 | code در build تولید به کلاینت می‌رسد | build تولید، نه dev | تغییر رمز با رمز غلط؛ REVOKE_SESSION با مدرک چرخیده | ترتیبی | بدون تغییر | مقدار برگشتی INVALID_PASSWORD و TOKEN_ROTATED | بدون Set-Cookie | Fail اگر کلاینت فقط متن عمومی خطا بگیرد | NOT RUN |
| **T20-02** Browser · قبلی: SA-2 | بازرندر پس از Action داوری تازه است | F3؛ build تولید | تغییر رمز از صفحه‌ای که Server Component احراز می‌کند | ترتیبی | یک Session تازه؛ صفر REVOKE؛ صفر PROMOTE اضافه | موفق؛ همان پاسخ صفحه واردشده را دارد | Token تازه | Fail اگر بازرندر حالت خروج یا نتیجه قدیمی نشان دهد | NOT RUN |
| **T20-03** Browser · قبلی: CL-1 | خطای موقت /me | جدا: 503، 502، 504 و خطای شبکه | بارگذاری صفحه | ترتیبی | بدون تغییر | یک تلاش دوباره، سپس پیام و دکمه | بدون Set-Cookie | Fail با رفتن به صفحه ورود | NOT RUN |
| **T20-04** Browser · قبلی: CL-2 | 500 از /me | 500 ساختگی | بارگذاری صفحه | ترتیبی | بدون تغییر | پیام و دکمه؛ صفر تلاش خودکار | بدون Set-Cookie | Fail با رفتن به صفحه ورود | NOT RUN |
| **T20-05** Browser · قبلی: CL-3 | نتیجه نامعلوم Signin | جدا: OUTCOME_UNKNOWN، 502، 504 و خطای شبکه | ارسال فرم | ترتیبی | حداکثر یک Session تازه | یک /me؛ صفر تکرار Signin | طبق پاسخ | قاعده عمومی | NOT RUN |
| **T20-06** Browser · قبلی: CL-4 | ارسال تکراری فرم | فرم Signin | کلیک دوباره و Enter هنگام ارسال، تکرار خودکار و /me پس از آن | ترتیبی | یک Session تازه | صفر درخواست اضافه؛ دکمه غیرفعال | طبق پاسخ | قاعده عمومی | NOT RUN |
| **T20-07** Browser · قبلی: CL-5 | سقف تکرار خودکار | دو پاسخ پشت هم RECOVERY_REQUIRED_RETRY | ارسال فرم | ترتیبی | بدون تغییر | دقیقاً یک تکرار، سپس خطا | Proof منتظر | قاعده عمومی | NOT RUN |
| **T20-08** Browser · قبلی: CL-6 | نتیجه نامعلوم نوشتن دیگر | جدا: OUTCOME_UNKNOWN، 502، 504 و خطای شبکه، روی خروج و تغییر رمز | ارسال عملیات | ترتیبی | حداکثر یک بار انجام‌شده | یک /me؛ صفر تکرار نوشتن | طبق پاسخ | قاعده عمومی | NOT RUN |
| **T20-09** Browser · تازه | خبر دادن به تب‌های دیگر | دو تب با U؛ V هم وارد | Switch به V در تب 1؛ سپس نوشتن پست در تب 2 بدون تازه کردن | ترتیبی | هیچ پستی با V ساخته نمی‌شود | 404 ACCOUNT_MISMATCH، یا تب 2 پیش از آن تازه شده | بدون Set-Cookie | با و بدون BroadcastChannel | NOT RUN |
| **T20-10** Browser · تازه | خطای موقت به صفحه ورود نمی‌برد | F1؛ دیتابیس قطع | باز کردن هر صفحه محافظت‌شده | ترتیبی | بدون تغییر | صفحه تلاش دوباره | بدون Set-Cookie | فهرست صفحه‌ها از build. Fail با یک redirect به ورود | NOT RUN |
| **T20-11** Browser · تازه | پس از خروج، صفحه قبلی از cache نمایش داده نمی‌شود | F1؛ چند صفحه دیده‌شده | خروج؛ دکمه Back؛ کلیک روی لینک prefetchشده؛ جدا همان در تب دوم | ترتیبی | USER_LOGOUT | صفحه‌ها ورود می‌خواهند | — | داده خصوصی در DOM نیست | NOT RUN |
| **T20-12** HTTP · تازه | Server Action با حالت NO_ACTIVE_ACCOUNT و Grace | F5 با فعال نامعتبر؛ جدا F4 | هر Server Action تغییردهنده | ترتیبی | بدون تغییر | `ok: false` با همان کد 9.1 | بدون Set-Cookie | Fail با استثنای مدیریت‌نشده | NOT RUN |

### 29.26 دسته 21: Regression نسخه قبلی

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T21-01** HTTP · قبلی: A2 | logoutAll:true بسته است | F5 | POST signout با logoutAll:true | ترتیبی | بدون تغییر | 400 INVALID_INPUT | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T21-02** PG · قبلی: R16 | نقض ایندکس جزئی از نام قید شناخته می‌شود | دو Session هم‌زمان برای یک DeviceAccount با دور زدن قفل در تست | createSession | دو درج هم‌زمان بدون قفل Installation و User در کد تست | فقط یک Session لغونشده | 409 INSTALLATION_CONFLICT | بدون Set-Cookie | نام قید از `meta.driverAdapterError.cause` خوانده می‌شود؛ سورس meta.target را می‌خواند که در Prisma 7.9 نیست. Fail با 500 | NOT RUN |
| **T21-03** HTTP · قبلی: IAA-17 | Cookieهای نام ثابت قدیمی | F1 و Cookieهای نام ثابت، مخالف ردیف | /me؛ سپس Signin | ترتیبی | بدون تغییر | 200 با حساب ردیف | Signin آن‌ها را منقضی می‌کند | قاعده عمومی | NOT RUN |
| **T21-04** HTTP · تازه | mode=add بدون نشست درخواست‌کننده | بدون Cookie | signin با mode=add | ترتیبی | بدون Session | 401 UNAUTHENTICATED | بدون Set-Cookie | سورس 1.2.6 برابر 400 می‌داد | NOT RUN |
| **T21-05** HTTP · تازه | خطای موقت Cookieها را پاک نمی‌کند | F5؛ دیتابیس قطع | GET /me و GET sessions | ترتیبی | بدون تغییر | 503 | بدون Set-Cookie | سورس در برخی مسیرها Cookie پاک می‌کرد | NOT RUN |
| **T21-06** Build · تازه | نشانی ثابت در کد نیست | سورس نهایی | جست‌وجوی localhost، 127.0.0.1، آدرس شبکه محلی و دامنه ثابت در مسیر زنده | ترتیبی | — | — | — | Fail با یک مورد خارج از پیکربندی توسعه | NOT RUN |
| **T21-07** Build · تازه | فایل‌های مرده حذف شده‌اند | سورس نهایی | وجود فایل‌های فهرست 30.3؛ Server Actionهای build | ترتیبی | — | — | — | Fail اگر Action لغو نشست بدون رمز در build باشد | NOT RUN |
| **T21-08** HTTP · تازه | خطای آپلود جزئیات داخلی را برنمی‌گرداند | سرویس ذخیره‌سازی با خطا | POST upload | ترتیبی | بدون تغییر | 500 INTERNAL_ERROR بدون error.message | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T21-09** Browser · تازه | کانال عمومی پیام بسته است | دو User وارد؛ User سوم مشترک کانال با کلید عمومی | فرستادن پیام | ترتیبی | — | — | — | User سوم چیزی نمی‌گیرد؛ همه کانال‌ها private هستند | NOT RUN |
| **T21-10** HTTP · تازه | همه مسیرهای نویسنده accountId می‌خواهند | F5 | هر مسیر و Action نویسنده 9.3 و 25 بدون accountId و با accountId حساب غیرفعال | ترتیبی | بدون تغییر | 400 INVALID_INPUT؛ 404 ACCOUNT_MISMATCH | بدون Set-Cookie | فهرست از build خوانده می‌شود | NOT RUN |
| **T21-11** HTTP · تازه | ثبت‌نام و لینک‌های ایمیل به نشست موجود دست نمی‌زنند | F5 با V کهنه (Consumed بیش از G) | signup، verify-email، forgot-password، reset-password متعلق به User سوم | ترتیبی | Sessionهای U و V بدون تغییر | طبق عملیات | بدون Set-Cookie | سورس در signup نشست را داوری و Cookie را پاک می‌کند | NOT RUN |

### 29.27 دسته 22: مدیریت نشست

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T22-01** PG · قبلی: RV-1 | دامنه REVOKE_SESSION و REVOKE_OTHERS | F6، دستگاه دیگر و V | REVOKE_SESSION روی دستگاه دیگر؛ REVOKE_OTHERS؛ جدا با رمز غلط | ترتیبی | هدف‌ها با ADMIN_REVOCATION؛ Session جاری، tokenVersion و V بدون تغییر | موفق؛ رمز غلط INVALID_PASSWORD بدون تغییر | بدون Set-Cookie | قاعده عمومی | NOT RUN |
| **T22-02** PG · قبلی: RV-2 | REVOKE_OTHERS با Signin هم‌زمان | F1 | Signin پیش از کشف، پیش از قفل و پس از COMMIT کامل شود | الف) Signin پیش از قفل User در REVOKE_OTHERS کامل شود. ب) REVOKE_OTHERS در B3 و Signin منتظر قفل User | الف) Session تازه هم لغو می‌شود. ب) Session تازه پس از COMMIT ساخته می‌شود و زنده است | هر دو موفق | بدون Set-Cookie | Fail با STATE_CHANGED، یا اگر در حالت الف Session تازه بی‌صدا زنده بماند | NOT RUN |
| **T22-03** PG · قبلی: RV-3 | هدف لغوشده یا ناموجود | F1 | REVOKE_SESSION روی هدف لغوشده، ناموجود و متعلق به V | ترتیبی | بدون تغییر | طبق پیشنهاد P-4: لغوشده U موفق؛ ناموجود و متعلق به V هر دو SESSION_NOT_FOUND با بدنه یکسان | بدون Set-Cookie | قاعده عمومی | BLOCKED (P-4) |
| **T22-04** PG · تازه | رمز و هدف نامعتبر در لغو نشست | F1 و دستگاه دیگر | رمز غلط؛ هدف برابر نشست جاری؛ accountId ناهمخوان | ترتیبی | بدون تغییر | INVALID_PASSWORD؛ INVALID_INPUT؛ ACCOUNT_MISMATCH | بدون Set-Cookie | قاعده عمومی | NOT RUN |

### 29.28 دسته 23: بار، log و عملیات

| شناسه | هدف | پیش‌شرط و داده اولیه | ترتیب درخواست‌ها | Barrier | نتیجه دیتابیس | HTTP | Cookie | معیار Pass | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **T23-01** Build · قبلی: CK-15 | log مقدار و نام ندارد | همه logها، گزارش‌های خطا، traceها و log سکو پس از اجرای همه تست‌ها | جست‌وجوی مقدار خام، hash یا بخشی از آن، نام کامل Cookie، هدرها، ایمیل و شناسه ورود ناموفق | ترتیبی | بدون تغییر | — | — | Fail با یک مورد | NOT RUN |
| **T23-02** PG · قبلی: RX-2، C16 | ناورداها زیر بار آمیخته برقرارند | دست‌کم 2 پردازه برنامه | 3 seed، هر کدام 10,000 عملیات از همه بخش‌های 8 تا 18، شامل تأیید ایمیل و پاک‌سازی، 32 اجرای هم‌زمان | بار تصادفی با seed ثبت‌شده؛ علاوه بر تست‌های مانع‌دار، نه جای آن‌ها | صفر نقض ناوردا | صفر 500 | طبق 19.6 | Fail با یک 40P01 مهارنشده | NOT RUN |
| **T23-03** PG · قبلی: RX-7 | نرخ 503 | T23-02 | شمارش پاسخ‌ها | همان بار تست آمیخته | بدون تغییر | کمتر از 0.1 درصد 503 | — | آستانه اولیه؛ پس از نخستین اندازه‌گیری تنظیم شود | NOT RUN |
| **T23-04** PG · قبلی: RX-8 | انتظار قفل ورود | T23-02 | اندازه‌گیری صدک 95 | همان بار تست آمیخته | بدون تغییر | 200 | — | کمتر از 200 میلی‌ثانیه؛ آستانه اولیه | NOT RUN |
| **T23-05** PG · تازه | ایمیل و رمز در log و AuthEvent نیست | AuthEvent و log پس از تغییر ایمیل، ورود ناموفق و Reset | جست‌وجوی ایمیل کامل و رمز | ترتیبی | هیچ ایمیل یا شناسه ورودی در meta | — | — | Fail با یک مورد | NOT RUN |
| **T23-06** Build · تازه | IP به سرویس بیرونی رمزنشده فرستاده نمی‌شود | build نهایی؛ proxy خروجی | ورود از دستگاه تازه؛ ثبت همه درخواست‌های خروجی | ترتیبی | — | 200 | طبق ورود | Fail با هر درخواست http یا ارسال IP وقتی PR-2 خاموش است | BLOCKED (PR-2) |
| **T23-07** PG · تازه | سنجش زمان چرخش و ورود روی pooler واقعی | محیط آزمایشی جدا روی Supabase با pooler | 200 ورود، چرخش و LOGOUT_ALL | ترتیبی | ناورداها برقرار | 200 | طبق عملیات | صدک 95 هر تراکنش زیر 1 ثانیه؛ عددها برای OPEN-18 ثبت شود | NOT RUN |
| **T23-08** PG · تازه | set_config به درخواست بعدی نمی‌رسد | pool با یک اتصال؛ جدا transaction pooler | یک تراکنش با مهلت 1 ثانیه؛ سپس خواندن lock_timeout در درخواست بعدی | ترتیبی | بدون تغییر | 200 | — | Fail اگر مقدار پیش‌فرض عوض شده باشد | NOT RUN |

### 29.29 تست‌های ادغام‌شده

هر سطر یک تست تکراری نسخه 1.4 است که انتظارش کامل در تست مقصد پوشش داده می‌شود.

| تست 1.4 | در 1.5 |
| --- | --- |
| C16 | T23-02 |
| C20 | T18-01 |
| C24 | T05-11 |
| C27 | T07-05 |
| C30 | T09-04 |
| RT-4 | T14-01 |
| RT-18 | T04-06 |
| RT-19 | حذف‌شده با D-2 (قبلاً T04-02) |
| CK-8 | T08-03 |
| CK-9 | T09-03 |
| P5 | T05-15 |
| IAA-13 | T06-14 |
| IAA-14 | T05-08 |
| RX-6 | T06-08 |

## 30. جدول شکاف‌های سورس

سورس `mini-twitter-session-core-v1.2.6.zip` معماری قدیمی را اجرا می‌کند: Cookie حساب فعال، چرخش یک‌مرحله‌ای و قفل Redis در ورود. همه سطرها با خواندن مستقیم فایل‌ها دوباره بررسی شده‌اند. **هیچ کدی تغییر نکرده است.** مسیرها نسبت به ریشه پروژه‌اند و `lifecycle.ts`، `create.ts`، `accounts.ts`، `installation.ts`، `cookie.ts` و `constants.ts` در `lib/session/` هستند.

اولویت: **1** پایه؛ **2** عملیات؛ **3** کلاینت و پاک‌سازی کد؛ **P** پیش از Production، ولی نه مانع Prototype خصوصی. ستون «مرحله» به بخش 31 اشاره دارد.

### 30.1 شکاف‌های G-1 تا G-43

| کد | وضعیت فعلی در سورس | فایل و محل | رفتار مورد انتظار | تغییر لازم | وابستگی | اولویت | مرحله | تست پذیرش |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G-1 | دو جدول تازه (InstallationActiveAccount و PendingInstallationProof؛ بدون PendingRotationToken با تأیید D-2)، یکتای (installationId, id)، یکتای familyId و CHECKها نیستند؛ پوشه migrations نیست | `prisma/schema.prisma` 614–787 | مدل بخش 3 | Migration پایه و Migration 1.5 با SQL دستی برای CHECK | — | 1 | 1 | T01-04، T01-05، T01-08 |
| G-2 | connectionTimeoutMillis ندارد | `lib/prisma.ts` 6 | 2 ثانیه | تنظیم pool | — | 1 | 2 | T04-10، T05-25 |
| G-3 | حساب فعال از Cookie، چند query، قفل FOR SHARE روی Installation در هر خواندن | `lifecycle.ts` 688–961 | Resolver یک‌statementی و بدون قفل برای همه Familyها | Resolver تازه، 7.1 تا 7.3 | G-1، G-6، G-7 | 1 | 3 | T05-24، T05-12، T05-22 |
| G-4 | چرخش یک‌مرحله‌ای؛ اگر Cookie نوشته نشود Session لغو می‌شود | `lifecycle.ts` 1027–1345، لغو در 1309–1314 | ISSUE و PROMOTE؛ هیچ لغوی به خاطر Cookie | جایگزینی کامل، بخش 10 | G-1، G-3 | 1 | 4 | T03-01، T03-02، T04-03، T04-06 |
| G-5 | پنجره 10 ثانیه؛ Reuse فقط برای Slot فعال | `constants.ts` 34؛ `lifecycle.ts` 565–628 | G برابر 60 ثانیه؛ همه Familyهای ارائه‌شده | ثابت و منطق تازه، 7.5 | G-3 | 1 | 3 | T05-01، T02-13، T02-15 |
| G-6 | زمان از ساعت برنامه | `create.ts` 75–104 و همه `new Date()` در `lib/session` | زمان از دیتابیس | now_utc در SQL خام | — | 1 | 2 | T02-11، T04-09، T02-14 |
| G-7 | یک نام ثابت برای هر Slot و Proof؛ پاک کردن Cookie روی 401 | `cookie.ts`؛ `constants.ts` 52–80؛ `lifecycle.ts` 963–972 | نام با hash کامل؛ انقضا فقط روی 2xx | ماژول Cookie تازه، بخش 19 | — | 1 | 3 | T19-01، T19-03، T19-06، T19-21 |
| G-8 | maxWait 10 ثانیه، timeout تا 20 ثانیه، بدون lock_timeout | مثل `create.ts` 506–509 | مهلت‌های 5.5 و طبقه‌بندی 5.6 | یک پوشش مشترک تراکنش | G-2 | 1 | 2 | T03-08، T05-25، T14-14، T23-08 |
| G-9 | COMMIT نامعلوم با خطای عادی یکی است | همه عملیات نویسنده | سه حالت بخش 21 | بررسی اثر در همان پوشش | G-8 | 1 | 2 | T14-01، T14-05، T14-16 |
| G-10 | قفل Redis؛ شکست بررسی مالکیت پس از تحویل Cookie ورود موفق را لغو می‌کند | `app/api/auth/signin/route.ts` 313–333، 423–461، 477–494 | بدون Redis | حذف قفل‌ها و browserId | G-8 | 2 | 5 | T18-01، T06-15 |
| G-11 | Cookieها پیش از ساخت Session و روی 503 پاک می‌شوند | `signin/route.ts` 453–457، 499–518 | نوشتن فقط پس از COMMIT و روی 2xx | حذف | G-7 | 2 | 5 | T15-02، T15-05 |
| G-12 | Installation تازه در تراکنش جدا ساخته می‌شود | `signin/route.ts` 415؛ `installation.ts` 296–328 | همان تراکنش Session | ادغام، 11.3 | G-1 | 2 | 5 | T06-12 |
| G-13 | Token هر User بازیابی را مجاز می‌کند و proofHash همان لحظه عوض می‌شود | `installation.ts` 129–288 | دو مرحله، فقط شاهد همان User | بازنویسی، بخش 8 | G-1، G-3 | 2 | 6 | T07-05، T07-06، T07-23، T07-24 |
| G-14 | mode=add هیچ Proof جاری را بررسی نمی‌کند | `signin/route.ts` 339–366 | Proof جاری همان Installation لازم است | بازبینی زیر قفل، 11.5 | G-3 | 2 | 5 | T06-06، T06-02 |
| G-15 | فرم در mode=add مقدار browserId برابر null می‌فرستد و schema آن را نمی‌پذیرد؛ هر ورود add پاسخ 400 می‌گیرد | `components/auth/SignInForm.tsx` 78–91؛ `signin/route.ts` 56 | mode=add کار می‌کند | حذف browserId | G-10 | 2 | 5 | T21-04، T06-01 |
| G-16 | حساب فعال نوشته نمی‌شود؛ id از پیش ساخته نیست | `create.ts` 313–510 | 11.3 | بازنویسی تراکنش ساخت | G-1، G-8 | 2 | 5 | T06-07، T14-04 |
| G-17 | نقض ایندکس جزئی با `error.meta.target` تشخیص داده می‌شود، ولی Prisma 7.9 با adapter-pg آن را نمی‌دهد؛ پاسخ 500 می‌شود (آزمایش مدل) | `create.ts` 40–59 | نام قید از `meta.driverAdapterError.cause` و کد 409 INSTALLATION_CONFLICT | تابع مشترک طبقه‌بندی | G-8 | 2 | 2 | T21-02 |
| G-18 | sessionId یا userId می‌گیرد؛ خروج حساب غیرفعال سه تراکنش جداست؛ هدف ناموجود 200 است | `app/api/auth/signout/route.ts` 19–52، 177–303 | accountId؛ یک تراکنش؛ 401 TARGET_NOT_AUTHENTICATED | بازنویسی، بخش 12 | G-3 | 2 | 7 | T08-03، T08-05، T08-09 |
| G-19 | logoutAll همه حساب‌های مرورگر را می‌بندد و نتیجه را نادیده می‌گیرد | `signout/route.ts` 55–71؛ `accounts.ts` 829–1115 | 400 INVALID_INPUT | حذف مسیر و تابع | — | 2 | 7 | T21-01 |
| G-20 | LOGOUT_ALL یک User در همه دستگاه‌ها وجود ندارد | — | بخش 13 | عملیات و Route تازه `/api/auth/signout-all` | G-3، G-8 | 2 | 7 | T09-03، T09-10، T09-13 |
| G-21 | Slot می‌گیرد و Cookie می‌نویسد | `app/api/auth/switch/route.ts` 13–31؛ `accounts.ts` 268–308 | accountId؛ نوشتن ردیف در تراکنش | بازنویسی، بخش 14 | G-1، G-3 | 2 | 7 | T10-01، T10-07 |
| G-22 | حساب جایگزین پس از COMMIT انتخاب می‌شود؛ هدف ناموجود 200 است؛ حذف حساب فعال از تنظیمات ممنوع است | `accounts.ts` 399–500؛ `app/api/auth/accounts/[userId]/route.ts` 49–63؛ `components/settings/SessionsClient/actions/deviceAccounts.ts` 35–37 | 12.2 و بخش 15 | بازنویسی | G-1، G-3 | 2 | 7 | T10-02، T10-03 |
| G-23 | bcrypt زیر قفل اجرا می‌شود (718)؛ فقط یک Proof؛ با Session زنده رد می‌شود (713) | `accounts.ts` 600–796 | رمز بیرون قفل؛ همه Proofها؛ P-3 | بازنویسی | P-3 | 2 | 7 | T10-05، T10-06 |
| G-24 | Session فعلی با tokenVersion تازه می‌ماند؛ لینک‌های ایمیل و Reset باطل نمی‌شوند | `components/settings/SessionsClient/actions/changePassword.ts` 198–238 | Session و Family تازه؛ باطل شدن هر دو جدول | بازنویسی، 16.1 | G-7، P-1، P-2 | 2 | 8 | T11-01، T11-04 |
| G-25 | PendingEmailChange و Reset Tokenهای دیگر باطل نمی‌شوند | `app/api/auth/reset-password/route.ts` 473–516 | باطل شوند | افزودن به همان تراکنش | G-9 | 2 | 8 | T12-01، T12-04 |
| G-26 | بدون قفل User؛ دو درخواست هم‌زمان دو Token زنده می‌سازند (آزمایش مدل: 20 از 20) | `app/api/auth/forgot-password/route.ts` 117–132 | یک Token زنده | قفل User، 16.2 | G-8 | 2 | 8 | T12-03 |
| G-27 | Serializable و تکرار با P2034 | `actions/changeEmail.ts` 246–248؛ `app/api/auth/verify-email-change/route.ts` 272–275 | READ COMMITTED با قفل‌های 5.1 | تغییر سطح و قفل | G-8 | 2 | 8 | T13-02، T13-06 |
| G-28 | Reset Tokenها پس از تأیید ایمیل زنده می‌مانند | `verify-email-change/route.ts` 247–254 | باطل شوند | افزودن به همان تراکنش | — | 2 | 8 | T12-02 |
| G-29 | فرم به نشانی ثابت `https://www.they.social` می‌فرستد | `verify-email-change/route.ts` 82 | همان محیط | نشانی نسبی | — | 2، پیش از تست ایمیل | 8 | T13-07، T21-06 |
| G-30 | خطا پرتاب و از روی `err.message` شناخته می‌شود؛ در build تولید این متن نمی‌رسد | همه Actionهای `components/settings/SessionsClient/actions`؛ `ChangePasswordForm.tsx` 118–135؛ `ChangeEmailForm.tsx` 55–76 | `{ ok, code }` | تغییر امضا و فرم‌ها، 9.2 | — | 2 | 8 | T20-01، T20-12 |
| G-31 | accountId گرفته نمی‌شود | `actions/_shared/guards.ts` 24–41 | accountId اجباری؛ 404 برای ناهمخوانی | پارامتر تازه در هر Action | G-3 | 2 | 8 | T21-10 |
| G-32 | هدف لغوشده و ناموجود هر دو SESSION_NOT_FOUND | `actions/revokeSessions.ts` 59–74، 172–174 | P-4 | طبق تصمیم | P-4 | 2 | 8 | T22-03 |
| G-33 | دو بار داوری؛ چرخش در جریان 503 است؛ Cookie روی 401 پاک می‌شود | `app/api/auth/me/route.ts` 28–97 | یک داوری؛ 409 TOKEN_ROTATED؛ ISSUE و پاک‌سازی روی 200 | بازنویسی | G-3، G-4 | 2 | 4 | T02-16، T19-05 |
| G-34 | بدون حساب فعال 401 می‌دهد | `app/api/auth/sessions/route.ts` 31–53 | با هر برنده پاسخ می‌دهد | بازنویسی | G-3 | 2 | 4 | T05-23، T05-07 |
| G-35 | قطع Redis همه ورودها را 503 می‌کند | `signin/route.ts` 145–161، 214–225 و دیگر Routeهای auth | Prototype بدون Redis؛ Production طبق RL-1 | یک لایه Rate Limiting با حالت خاموش | — | 2 | 5 | T18-01، T18-05 |
| G-36 | 401 فوراً خروج است؛ 503 و خطای شبکه تکرار نمی‌شود | `lib/hooks/useCurrentUser.tsx` 79–92 | 24.1 | تغییر hook | G-33 | 3 | 9 | T20-03، T20-04 |
| G-37 | تکرار RECOVERY_REQUIRED_RETRY نیست؛ نتیجه نامعلوم فقط «خطای شبکه» است | `SignInForm.tsx` 94–134 | 24.3 | تغییر فرم | G-13 | 3 | 9 | T20-05، T20-07، T07-15 |
| G-38 | sessionId و Slot می‌فرستند | `useSignout.ts` 43؛ `useAccountSessions.ts` 92 | accountId | تغییر بدنه | G-18، G-21 | 3 | 9 | T20-09 |
| G-39 | دستور پاک‌سازی و پایش روزانه وجود ندارد | — | بخش 22 و 26.3 | دستور و Cron | G-1 | 1، پیش از اولین استفاده | 4 | T17-04، T17-06، T17-07 |
| G-40 | `console.error` با شیء کامل خطا، 62 مورد | مثل `signin/route.ts` 134 و `me/route.ts` 121 | فقط کد، نام قید و sessionId | تابع مشترک ثبت خطا | G-8 | 2 | 2 | T23-01 |
| G-41 | نسخه قدیمی لغو نشست بدون رمز؛ هیچ فایلی آن را import نمی‌کند | `app/[locale]/(main)/a/[accountId]/settings/sessions/actions.ts` | وجود نداشته باشد | حذف فایل | — | 3 | 9 | T21-07 |
| G-42 | 37 redirect به login؛ هر حالت جز احرازشده به صفحه ورود می‌رود | صفحه‌ها، مثل `a/[accountId]/page.tsx` 22 | AuthState در 24.1 | یک تابع مشترک صفحه | G-3 | P، جز صفحه آزمایشی | 11 | T20-10 |
| G-43 | کانال عمومی پیام (S1) | `components/messages/ChatWindow/useChatRealtime.ts` 644 | کانال خصوصی | حذف فایل قدیمی و بررسی سیاست‌ها | — | P؛ پیش از هر پیام واقعی | 11 | T21-09 |

### 30.2 شکاف‌هایی که در 1.4 نبودند

| کد | وضعیت فعلی در سورس | فایل و محل | رفتار مورد انتظار | تغییر لازم | وابستگی | اولویت | مرحله | تست پذیرش |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| G-44 | هیچ Routeی جز verify-email-change بررسی Origin ندارد؛ ورود اجباری با `text/plain` ممکن است (آزمایش مرورگر روی برنامه مدل) | همه مسیرهای 20.3 | بخش 20 | تابع `assertSameOrigin` و بررسی Content-Type | Q-1 | 1 | 3 | T16-02، T16-05، T16-01 |
| G-45 | چهار نشانی توسعه در allowedOrigins، در production هم | `next.config.ts` 19–24 | خالی در production | شرط محیط | — | 1 | 3 | T16-06 |
| G-46 | Server Action بدون Origin اجرا می‌شود؛ Next.js فقط host را مقایسه می‌کند | همه Actionها | همان قاعده 20.2 | بررسی داخل guard مشترک | G-44 | 1 | 8 | T16-04 |
| G-47 | 40001 در SQL خام با P2010 می‌آید و تکرار نمی‌شود؛ پاسخ 500 است (آزمایش مدل) | `actions/changeEmail.ts` 263؛ `verify-email-change/route.ts` 301 | READ COMMITTED، بدون 40001 | با G-27 بسته می‌شود | G-27 | 2 | 8 | T13-02 |
| G-48 | فرم تأیید ایمیل در صفحه `no-referrer` مقدار `Origin: null` می‌فرستد و رد می‌شود. مسیر جانبی است؛ مسیر اصلی fetch کلاینت است | `verify-email-change/route.ts` 82 | `Referrer-Policy: same-origin` | تغییر هدر، یا حذف این مسیر | G-29 | 2 | 8 | T13-07 |
| G-49 | `APP_URL!` هنگام load ماژول خوانده می‌شود؛ نبود آن خطای نامفهوم زمان اجراست | `verify-email-change/route.ts` 9–11 | بررسی `APP_ORIGINS` هنگام build یا شروع | ماژول پیکربندی | — | 1 | 3 | T16-06 |
| G-50 | رمز 72 **نویسه** سنجیده می‌شود، نه بایت؛ در Signin سقف ندارد | `reset-password/route.ts` 29؛ `signup/route.ts` 43؛ `actions/changePassword.ts` 54–55؛ `signin/route.ts` 52 | 16.4 | یک قاعده مشترک | — | 2 | 5 | T06-19 |
| G-51 | ورود ناموفق در AuthEvent ثبت نمی‌شود؛ LOGIN_FAILED فقط در حذف حساب است | `accounts.ts` 771؛ نبود در `signin/route.ts` | 26.2 | افزودن، بدون متن شناسه | — | 2 | 5 | T06-18 |
| G-52 | بسیاری از خطاها فقط `{ error }` دارند، بدون code | `signin/route.ts` و دیگر Routeها | 9.1 | تابع مشترک پاسخ | — | 1 | 2 | T19-05 |
| G-53 | ثابت‌های نگه‌داری داده هست ولی هیچ کدی اجرایشان نمی‌کند | `constants.ts` | 22.3 | کار پاک‌سازی | PR-1 | P | 11 | T17-04، T17-05 |
| G-54 | `Redis.fromEnv()` هنگام import اجرا می‌شود | `lib/rateLimit.ts` 6 | بدون Redis هم build و اجرا شود | ساخت هنگام استفاده | — | 1 | 5 | T18-01 |
| G-55 | IP کاربر با HTTP رمزنشده به ip-api.com می‌رود | `lib/geoip.ts` 49 | خاموش، سپس PR-2 | کلید خاموشی | PR-2 | 2، پیش از اولین کاربر واقعی | 5 | T23-06 |
| G-56 | ایمیل قدیم و تازه خام در AuthEvent نوشته می‌شود | `verify-email-change/route.ts` 257–264 | meta بدون ایمیل | حذف دو فیلد | — | 2 | 8 | T23-05 |
| G-57 | familyId یکتا نیست | `prisma/schema.prisma` 623، 653 | یکتا | با G-1 | G-1 | 1 | 1 | T01-05 |
| G-58 | خطای آپلود `error.message` را برمی‌گرداند | `app/api/upload/route.ts` 212–219 | کد ثابت | تغییر پاسخ | — | 2 | 9 | T21-08 |
| G-59 | امضای آپلود فقط folder و timestamp را می‌پوشاند | `app/api/upload/sign/route.ts` 91–102 | 25 | افزودن محدودیت‌ها | — | P | 11 | دستی؛ وابسته به سرویس آپلود |
| G-60 | هیچ صفحه‌ای `frame-ancestors` ندارد | `next.config.ts` | 20.4 | هدر | — | P | 11 | T16-09 |
| G-61 | سقف‌های Rate Limiting برای طرح رایگان بسیار باز است؛ verify سقف ندارد | `lib/rateLimit.ts` | 23.2 | عددها و قاعده WAF | OPEN-19، RL-1 | P | 10 | T18-02، T18-03، T18-08 |
| G-62 | مسیرهای برنامه بدون accountId: posts (87، 214)، follow/requests (6، 37، 73)، upload (129)، upload/sign (71)، `lib/dm/queries.ts` (10) | همان فایل‌ها | 25 | پارامتر accountId | G-3 | P | 11 | T21-10 |
| G-63 | شش Migration مخزن GitHub روی دیتابیس خالی هیچ جدول Authentication نمی‌سازند (آزمایش مدل) | `prisma/migrations` در GitHub | 3.5 | Migration پایه | — | 1 | 1 | T01-08 |
| G-64 | P2039، 25006 و «not queryable» جایی مدیریت نشده‌اند | نبود در کل سورس | 5.6 | تابع طبقه‌بندی | G-8 | 1 | 2 | T05-05، T05-25 |
| G-65 | صفحه تأیید ثبت‌نام Token مصرف‌شده را در نشانی نگه می‌دارد | صفحه‌های لینک ایمیل | 27، ردیف 27.6 | `history.replaceState` | — | 3 | 9 | دستی |
| G-66 | ثبت‌نام نشست جاری را داوری می‌کند، پس می‌تواند Reuse را لغو و Cookie را پاک کند. installationId را هم در PendingSignup می‌نویسد که هیچ کدی آن را نمی‌خواند | `app/api/auth/signup/route.ts` 131–151، 304 | ثبت‌نام به نشست و Cookie دست نمی‌زند (19.6) | حذف فراخوانی و ستون | G-3 | 3 | 9 | T21-11 |

### 30.3 فایل‌های مرده یا قدیمی، جدا از مسیر زنده

| فایل | وضعیت | خطر |
| --- | --- | --- |
| `app/[locale]/(main)/a/[accountId]/settings/sessions/actions.ts` | مرده: هیچ import ندارد | لغو نشست بدون رمز. اگر روزی import شود، Next.js آن را به نقطه ورود عمومی تبدیل می‌کند |
| `components/messages/ChatWindow/useChatRealtime.ts` | **زنده و قدیمی** | کانال عمومی؛ پوشه هم‌نام را پنهان می‌کند |
| پوشه `components/messages/ChatWindow/useChatRealtime/` | مرده، ولی نسخه درست‌تر (کانال خصوصی، `useRealtimeChannel.ts` 169) | با حذف فایل بالا زنده می‌شود |
| `lib/session/signin-lock.ts` | زنده در سورس؛ در 1.5 لازم نیست | با G-10 حذف می‌شود |
| `logoutAllAccounts` در `accounts.ts` 829–1115 | زنده در سورس؛ در 1.5 لازم نیست | با G-19 حذف می‌شود |
| `recoverInstallationFromSessions` در `installation.ts` | زنده در سورس؛ خلاف بخش 8 | با G-13 جایگزین می‌شود |
| وابستگی `bcrypt` در `package.json` 24 | هیچ import ندارد؛ همه از `bcryptjs` استفاده می‌کنند | فقط حجم نصب |

### 30.4 مسیرهای واقعی سورس

| موضوع | محل |
| --- | --- |
| ساخت Session | فقط POST `/api/auth/signin`، از `createSession` |
| چرخش Token | فقط GET `/api/auth/me`، خط 60، از `rotateActiveSessionIfDue` |
| داوری با پاک کردن Cookie و لغو Reuse | `resolveActiveSession` در `/me`، sessions، signout، signin، signup، accounts و Server Actionها |
| لغو Session | signout، حذف حساب، لغو نشست، تغییر رمز، reset-password، Reuse در خواندن، شکست Cookie در ورود و چرخش |
| خواندن حساب فعال | `getActiveSlot` در `lifecycle.ts` و `accounts.ts` |

## 31. برنامه پیاده‌سازی مرحله‌ای

هیچ مرحله‌ای بدون تأیید این سند و اجازه شما شروع نمی‌شود. هر مرحله وقتی تمام است که تست‌های همان مرحله PASS باشند؛ تست BLOCKED یا NOT RUN به‌جای PASS پذیرفته نیست. تستی که عملیاتی از مرحله بعد را هم به کار می‌برد، مثل رقابت PROMOTE با LOGOUT_ALL، به همان مرحله بعد تعلق دارد. چون کاربر واقعی وجود ندارد، دو معماری هم‌زمان اجرا نمی‌شوند و لایه سازگاری لازم نیست.

### 31.1 ترتیب

| مرحله | کار | شکاف‌ها | پیش‌نیاز | تست‌های خروج |
| --- | --- | --- | --- | --- |
| 0 | تأیید نهایی سند اصلاح‌شده و تصمیم Q-1 (تصمیم‌های L-1 و D-2 تأیید شده‌اند)؛ ساخت شاخه جدا؛ دیتابیس آزمایشی تازه | — | شما | — |
| 1 | Migration پایه و Migration 1.5 روی دیتابیس خالی | G-1، G-57، G-63 | 0 | دسته 1 |
| 2 | پوشش مشترک تراکنش: مهلت‌ها، now_utc، طبقه‌بندی خطا، سه حالت COMMIT، ثبت امن خطا، قالب پاسخ؛ ابزار تست با مانع و proxy | G-2، G-6، G-8، G-9، G-17، G-40، G-52، G-64 | 1 | T05-25، T14-14، T03-08، T21-02، T23-08، T14-18 |
| 3 | ماژول Cookie، Origin و پیکربندی؛ Resolver و Reuse | G-3، G-5، G-7، G-44، G-45، G-49 | 2 | دسته 5؛ دسته 2 جز موارد PROMOTE؛ بخش Unit دسته 19؛ T16-02، T16-03، T16-05، T16-06 |
| 4 | ISSUE، PROMOTE، `/me`، فهرست حساب‌ها، پاک‌سازی و پایش | G-4، G-33، G-34، G-39 | 3 | دسته‌های 2، 3، 4 و T17-07 |
| 5 | Signin با mode=new و mode=add، بدون Redis | G-10، G-11، G-12، G-14، G-15، G-16، G-35، G-50، G-51، G-54، G-55 | 4 | دسته 6؛ T18-01؛ T15-05 |
| 6 | بازیابی دومرحله‌ای Proof | G-13 | 5 | دسته 7. T07-23 و T07-24 الزامی |
| 7 | LOGOUT_CURRENT، LOGOUT_ALL، Switch و REMOVE | G-18 تا G-23 | 5 | دسته‌های 8، 9 و 10 |
| 8 | رمز، ایمیل و مدیریت نشست با Server Action | G-24 تا G-32، G-46، G-47، G-48، G-56 | 7 | دسته‌های 11، 12، 13 و 22؛ T16-04 |
| 9 | کلاینت و پاک کردن کد قدیمی | G-36 تا G-38، G-41، G-58، G-65، G-66 | 8 | دسته‌های 14، 15، 16، 19، 20 و 21، جز موارد مرحله 11؛ T23-02 |
| — | **استقرار Prototype خصوصی** | — | 1 تا 9 و 31.3 | همه تست‌های بالا |
| 10 | Rate Limiting و قاعده WAF | G-61 | تصمیم RL-1 | دسته 18 |
| 11 | صفحه‌ها، accountId همه مسیرها، Realtime، آپلود، هدرها، نگه‌داری داده، پایش | G-42، G-43، G-53، G-59، G-60، G-62 | 9 | T20-10، T21-09، T21-10، T16-09، T17-04، T17-05، T17-06، دسته 23 |
| — | **Production** | — | 10، 11 و 28.2 | همه تست‌ها PASS، بدون BLOCKED |

دلیل ترتیب: مرحله 2 پیش از هر عملیات است، چون همه عملیات همان پوشش را به کار می‌برند و خطای آن در همه تکرار می‌شود. Resolver پیش از Signin است، چون Signin با همان داوری، شاهد بازیابی را می‌شناسد. بررسی Origin در مرحله 3 است تا هیچ Route تازه‌ای بدون آن ساخته نشود.

### 31.2 Migration

1. یک دیتابیس تازه ساخته شود. دیتابیس آزمایشی فعلی وصله نمی‌شود؛ داده واقعی ندارد.
2. Migration پایه برابر `schema.prisma` فعلی سورس. شش Migration قدیمی مخزن بایگانی می‌شوند، چون Schema را نمی‌سازند.
3. Migration 1.5: تغییرهای 3.2 و CHECKها با SQL دستی (بدون PendingRotationToken، طبق D-2 تأییدشده).
4. بررسی: `migrate deploy` روی دیتابیس خالی، دو بار؛ `migrate diff` بدون اختلاف؛ خواندن `pg_constraint` و `pg_indexes`.
5. Migration فقط با اتصال مستقیم یا session pooler اجرا می‌شود، نه transaction pooler، و پیش از انتشار کد.
6. اگر روزی دیتابیس داده داشت: اول پرس‌وجوهای ممیزی 3.5، بعد Migration. Migration هیچ ردیفی را خودسرانه حذف نمی‌کند.

بازگشت: تا پیش از Production، بازگشت یعنی ساخت دوباره دیتابیس خالی. در Production، Migration این بخش فقط افزودنی است و نسخه قبلی کد روی آن کار نمی‌کند، پس پیش از آن نسخه پشتیبان لازم است.

### 31.3 استقرار Prototype خصوصی

پیش از فرستادن نشانی به اولین کاربر، همه این‌ها بررسی می‌شوند:

- نشانی production و همه Previewها بدون ورود به Vercel باز نمی‌شوند. از یک مرورگر خارج از حساب آزمایش شود.
- `APP_ORIGINS` درست است، allowedOrigins خالی است و Cookieها در مرورگر پیشوند `__Host-` دارند.
- پروژه Supabase جداست و کلید service_role در build کلاینت نیست.
- پاک‌سازی و پرس‌وجوهای پایش روزانه (بخش‌های 22 و 26.3) یک بار دستی اجرا و نتیجه آن‌ها دیده شده است.
- ثبت‌نام عمومی، موقعیت IP و ارسال ایمیل به نشانی ناشناس خاموش است.
- صفحه پیام خصوصی تا بسته شدن G-43 غیرفعال است.
- T23-02 و T23-07 روی همان pooler و همان Region اجرا شده‌اند.

پس از دو هفته: G، مهلت‌ها و سقف‌ها با داده واقعی بازبینی می‌شوند (OPEN-18، OPEN-19).

### 31.4 آمادگی Production

جدول 28.2 فهرست کامل است. سه مانع سخت: Rate Limiting کامل، بسته بودن کانال عمومی پیام، و PASS همه تست‌ها. طرح رایگان Supabase نسخه پشتیبان ندارد و پس از یک هفته بی‌فعالیتی متوقف می‌شود؛ پس Production روی طرح رایگان توصیه نمی‌شود.

## 32. تصمیم‌های مالک و تاریخچه تغییرات

تصمیم‌های **L-1** و **D-2** توسط مالک تأیید شده و در سراسر متن قرارداد اعمال شده‌اند (جدول PendingRotationToken با طرح HMAC بدون حالت بخش 32.3 جایگزین شده است). بقیه موارد باز جدول 32.1 با ستون «پیشنهاد» نوشته شده‌اند و تا پاسخ مالک تصمیم نهایی نیستند؛ هر مورد دقیقاً یکی از این وضعیت‌ها را دارد: **تأیید فنی پیشنهادی** (از نظر فنی روشن است و فقط تأیید شما را می‌خواهد)، **رد فنی با دلیل**، **نیازمند تصمیم مالک** (انتخابی که قرارداد تأییدشده، هزینه یا سیاست محصول را عوض می‌کند) و **نیازمند آزمایش قبل از تصمیم**. اگر گزینه دیگری برای هر مورد باز انتخاب شود، فقط بخش‌های نام‌برده عوض می‌شوند.

### 32.1 تصمیم‌های منتظر شما

| کد | سؤال | پیشنهاد من | اثر پیشنهاد | گزینه دیگر و اثر آن | وضعیت | زمان | بخش |
| --- | --- | --- | --- | --- | --- | --- | --- |
| L-1 | LOGOUT_ALL همه Installationهای User را قفل کند یا فقط Installation درخواست‌کننده را؟ | فقط درخواست‌کننده، با User به‌عنوان دروازه | خروج سراسری همیشه کامل می‌شود؛ قفل کمتر؛ اثر دیگری روی کاربر ندارد | طرح 1.4: همان تضمین، ولی کسی که رمز را دارد با ورودهای پیوسته می‌تواند خروج سراسری را به 409 برساند (25 از 25 در آزمایش مدل) | تأییدشده توسط مالک | بسته‌شده (اعمال‌شده در سند) | 5.2، 13 |
| D-2 | Pending چرخش در جدول بماند یا یک مقدار امضاشده بدون ردیف باشد؟ | امضاشده و بدون ردیف | بدون رشد جدول و بدون پاک‌سازی چرخش؛ یک راز سرور لازم است | جدول: همان امنیت، ولی پاک‌سازی، شمارش، محدودیت نرخ Session+IP و خطر پر شدن دیسک می‌ماند | تأییدشده توسط مالک | بسته‌شده (اعمال‌شده در سند) | 6.2، 10، 32.3 |
| P-1 | عمر Session تازه پس از تغییر رمز؟ | 7 روز با remember یا 1 روز بدون آن، حداکثر تا absoluteExpiresAt قبلی | کاربر پس از تغییر رمز وارد می‌ماند؛ عمر کل از 30 روز نمی‌گذرد | کپی expiresAt قبلی: کاربری که همین حالا رمز داده ممکن است چند دقیقه بعد خارج شود. سقف مطلق تازه: تغییر رمز پیاپی نشست را بی‌پایان می‌کند | تأیید فنی پیشنهادی | پیش از ساخت تغییر رمز | 16.1 |
| P-2 | رمز عوض شد ولی نوشتن Cookie شکست خورد؟ | Session تازه لغو نشود؛ کد PASSWORD_CHANGED_SIGNIN_REQUIRED | کاربر پیام درست می‌گیرد؛ یک نشست بی‌دارنده تا ورود بعدی در فهرست می‌ماند | لغو مثل Signin: فهرست نشست‌ها تمیزتر، ولی یک تراکنش دیگر با شکست‌های خودش | تأیید فنی پیشنهادی | پیش از ساخت تغییر رمز | 16.1 |
| P-3 | «حساب خارج‌شده» یعنی چه؟ | حسابی که در همین درخواست برنده ندارد | حذف حساب همیشه با رمز همان حساب ممکن است | فقط حساب بدون Session زنده، مثل سورس: پس از گم‌شدن پاسخ ورود، تا 7 روز نمی‌شود حساب را حذف کرد | تأیید فنی پیشنهادی | پیش از ساخت حذف حساب | 15 |
| P-4 | REVOKE_SESSION روی هدف لغوشده یا ناموجود؟ | لغوشده همان User: موفق و بی‌اثر. بقیه: SESSION_NOT_FOUND | تکرار امن است؛ وجود نشست دیگران لو نمی‌رود | خطا برای همه، مثل سورس: تکرار پس از پاسخ گم‌شده شبیه شکست است | تأیید فنی پیشنهادی | پیش از ساخت REVOKE | 18 |
| P-5 | ایمیل تازه متعلق به User دیگری است؟ | 409 EMAIL_ALREADY_IN_USE | کاربر علت را می‌فهمد؛ وجود یک ایمیل برای کاربر واردشده معلوم می‌شود | پیام یکسان با موفقیت: وجود حساب لو نمی‌رود، ولی کاربر نمی‌فهمد چرا ایمیل نرسید | تأیید فنی پیشنهادی | پیش از ساخت تغییر ایمیل | 17 |
| Q-1 | بررسی Origin چه زمانی و کجا؟ | از ابتدا و برای همه عملیات تغییردهنده، با یک تابع مشترک | ورود اجباری و حمله از زیردامنه از روز اول بسته است؛ یک تابع مشترک | فقط پیش از عمومی شدن: حمله ورود اجباری تا آن زمان باز است. در آزمایش مرورگر واقعاً کار کرد | تأیید فنی پیشنهادی | پیش از ساخت اولین Route | 20 |
| Q-2 | LOGOUT_ALL لینک‌های Reset را باطل کند؟ | بله | پس از خروج سراسری، هیچ لینک قبلی راه برگشت نیست | خیر: کسی که به ایمیل دسترسی داشته، تا 15 دقیقه پس از «خروج از همه» با لینک قبلی برمی‌گردد. هزینه بله: کاربری که همزمان Reset خواسته باید لینک تازه بگیرد | تأیید فنی پیشنهادی | پیش از ساخت LOGOUT_ALL | 13 |
| Q-3 | برای COMMIT نامعلوم از pg_xact_status استفاده شود؟ | نه، فعلاً | در قطعی نادر، پیام «نتیجه معلوم نیست» می‌ماند | بله: کاربر در قطعی نادر جواب دقیق‌تری می‌گیرد، با یک خواندن اضافه در هر تراکنش نویسنده | رد فنی با دلیل | پس از اندازه‌گیری | 21.3 |
| RL-1 | اگر Redis قطع یا سهمیه‌اش تمام شد؟ | ورود باز بماند با قاعده WAF و هشدار؛ مسیرهای ایمیل بسته شوند | ورود با قطع Redis از کار نمی‌افتد؛ در آن مدت سقف ورود فقط قاعده WAF است | بستن ورود: مهاجم با مصرف سهمیه ماهانه، ورود همه را می‌بندد. باز گذاشتن همه: ارسال ایمیل بی‌سقف | نیازمند تصمیم مالک | پیش از Production | 23.4 |
| PR-1 | مدت نگه‌داری تاریخچه ورود و رویدادها؟ | 90 روز و 180 روز، همان ثابت‌های سورس | بررسی رخداد تا سه و شش ماه قبل ممکن است | کوتاه‌تر: حریم خصوصی بیشتر، بررسی رخداد سخت‌تر | نیازمند تصمیم مالک | پیش از Production | 22.3 |
| PR-2 | موقعیت از روی IP؟ | تا انتخاب سرویس مناسب خاموش باشد | نام شهر در هشدار ورود نیست | ادامه با ip-api.com: IP کاربر رمزنشده به شخص سوم می‌رود | نیازمند تصمیم مالک | پیش از اولین کاربر واقعی | 27 |

### 32.2 دلیل و متن دقیق هر پیشنهاد

**L-1. طرح قفل (تأییدشده توسط مالک).** ترتیب قفل نهایی: **Installation → User → Session → PasswordResetToken → PendingEmailChange** (DeviceAccount سطح قفل مستقل ندارد و قفل Installation تغییرات عضویت آن را پوشش می‌دهد؛ User دروازه همه نویسندگانی است که Sessionهای یک User را تغییر می‌دهند؛ Switch و مرحله 1 بازیابی فقط Installation را قفل می‌کنند). دلیل امنیتی: ضامن خروج سراسری نباید با ترافیک عادی همان حساب شکست بخورد. دلیل درستی: هر نویسنده Session یک User ابتدا ردیف User را قفل می‌کند، پس قفل والدهای دیگر چیزی اضافه نمی‌کند. متن قرارداد: 5.1 تا 5.3. متن جایگزین ردشده نسخه 1.4 (فقط برای سابقه تاریخی): «LOGOUT_ALL، CHANGE_PASSWORD، RESET_PASSWORD و REVOKE_OTHERS همه Sessionهای لغونشده User را بدون قفل کشف می‌کنند، سپس Installationها، DeviceAccountها، User و Sessionها را به همین ترتیب و در هر سطح بر اساس id قفل می‌کنند. Session تازه‌ای که در طرح نبوده PLAN_CHANGED است؛ پس از دو تکرار 409 STATE_CHANGED.»

**P-1.** دلیل محصول: کاربر همین حالا هویت خود را ثابت کرده است. دلیل امنیتی: سقف مطلق 30 روز با تغییر رمز دور زده نمی‌شود. متن: «expiresAt برابر کمینه now_utc+7 روز (با remember) یا now_utc+1 روز (بدون آن) و absoluteExpiresAt کپی‌شده از Session جاری است.»

**P-2.** دلیل: رمز واقعاً عوض شده و پیام خطای عادی کاربر را گمراه می‌کند. Session بی‌دارنده خطری ندارد، چون Token خام آن به کسی نرسیده است و ورود بعدی آن را جایگزین می‌کند. متن: «پس از COMMIT موفق و شکست نوشتن Cookie، هیچ Sessionای لغو نمی‌شود، هیچ Cookieای نوشته یا منقضی نمی‌شود و نتیجه `{ ok: false, code: PASSWORD_CHANGED_SIGNIN_REQUIRED }` است.»

**P-3.** دلیل امنیتی: حذف حساب خارج‌شده رمز همان حساب، Proof جاری و یک درخواست‌کننده را می‌خواهد، پس باز بودن یک Session بی‌دارنده مجوز اضافه‌ای نمی‌دهد. متن: «حساب خارج‌شده حسابی است که در همین درخواست برنده ندارد. Session لغونشده احتمالی آن در همان تراکنش با ACCOUNT_REMOVED لغو می‌شود.»

**P-4.** دلیل: تکرار یک عمل انجام‌شده نباید خطا باشد، و تفاوت «ناموجود» و «متعلق به دیگری» نباید لو برود. متن: «REVOKE_SESSION روی Session لغوشده همان User موفق و بی‌اثر است. شناسه ناموجود یا متعلق به User دیگر SESSION_NOT_FOUND می‌گیرد، بدون تفاوت. REVOKE_OTHERS بدون هدف موفق است.»

**P-5.** دلیل محصول: کاربر علت را می‌فهمد. دلیل امنیتی: این مسیر ورود معتبر و رمز می‌خواهد و با سقف 23.2 محدود است. ثبت‌نام هم امروز همین اطلاعات را می‌دهد («Username or email is already taken.»)، پس نشت تازه‌ای ساخته نمی‌شود. اگر روزی ثبت‌نام بی‌نشت شد، این‌جا هم باید عوض شود. متن: «اگر newEmail متعلق به User دیگر یا درخواست زنده او باشد، 409 EMAIL_ALREADY_IN_USE و هیچ تغییر. در تأیید هم همین کد، و لینک مصرف نمی‌شود.»

**Q-1.** متن: کل بخش 20. **Q-2.** متن: گام 7 تراکنش 13.1. اگر رد شود، همان گام فقط PendingEmailChange را حذف می‌کند و خانه RESET_PASSWORD در 21.5 همیشه 200 می‌شود. **Q-3.** متن: 21.3.

### 32.3 D-2: Pending امضاشده و بدون ردیف (تأییدشده)

این تصمیم توسط مالک پروژه تأیید شده و جایگزین جدول PendingRotationToken در سراسر این سند شده است، بدون اینکه تشخیص Reuse ضعیف شود. فقط یک رفتار عوض می‌شود: Pending بدون Token فعال، به‌تنهایی مدرک نیست. مرورگر در کار عادی همیشه هر دو را دارد؛ اگر Token فعال جداگانه پاک شود، کاربر باید دوباره وارد شود.

**مقدار:** `P = r.exp.kid.mac` که در آن r مقدار تصادفی 128 بیتی، exp کمینه 24 ساعت و absoluteExpiresAt به میلی‌ثانیه، kid شماره کلید، و mac برابر HMAC-SHA256 با راز سرور روی رشته `pending-v1|sessionId|A|r|exp` است. A **مقدار خام** Token فعال است.

**قواعد:**

- «Pending زنده» یعنی: A در همان درخواست ارائه شده، H(A) برابر `Session.tokenHash` است، mac با مقایسه زمان‌ثابت درست است، exp نگذشته، H(P) در ConsumedToken نیست و Session معتبر است.
- P بدون A ناشناخته است، مگر اینکه از قبل فعال شده باشد؛ در آن حالت H(P) همان tokenHash است و Active شناخته می‌شود.
- میان چند P زنده، بزرگ‌ترین exp و در تساوی بزرگ‌ترین H(P) انتخاب می‌شود.
- ISSUE فقط محاسبه است: هیچ نوشتن، قفل، خطای SQL یا COMMIT نامعلومی ندارد. PROMOTE همان تراکنش 10.4 است و گام 4 آن به‌جای خواندن ردیف، mac را بررسی می‌کند.

**چرا امنیت کم نمی‌شود:** هر پاسخ r جدا دارد، پس دو دارنده یک Token هرگز P یکسان نمی‌گیرند و چرخش یکی دیگری را Consumed می‌کند. لو رفتن راز سرور به‌تنهایی کافی نیست، چون ساخت P به A خام نیاز دارد و دارنده A از قبل وارد است.

**هزینه:** یک راز سرور (`AUTH_PENDING_KEY_1`) در متغیر محیطی. چرخش کلید با kid است؛ حذف کلید قدیمی فقط Pendingهای صادرشده با آن را بی‌اثر می‌کند و `/me` بعدی دوباره صادر می‌کند.

**شاهد (آزمایش مدل):** 800 رقابت روی PostgreSQL محلی: 200 جفت PROMOTE یک مقدار، هر دو 200؛ 200 جفت با دو مقدار، دقیقاً یک برنده؛ رقابت با LOGOUT_ALL و تغییر رمز بدون نقض ناوردا؛ هیچ Pending مرده‌ای فعال نشد؛ صفر ردیف نوشته شد. مقدار 113 نویسه است و هر Cookie Pending حدود 190 بایت می‌شود.

**اعمال‌شده در این سند (پس از تأیید D-2):** جدول PendingRotationToken از 3.2، بخش‌های 10.2، 10.3 و 22.2، سطر ISSUE در 21.2 و 23.2، و ردیف اول 26.3 حذف/جایگزین شده‌اند؛ OPEN-17 و D-1 بسته شده‌اند؛ و 10 تست برچسب «جدول Pending» / وابسته به جدول (`T03-13`، `T04-02`، `T04-04`، `T04-05`، `T04-07`، `T04-08`، `T17-01`، `T17-02`، `T17-03`، `T18-04`) حذف و `T03-19` تا `T03-21` فعال (`NOT RUN`) شده‌اند.

### 32.4 موردهای باز فنی

| کد | موضوع | مانع Prototype؟ | مانع Production؟ | فقط بهبود؟ | تصمیم مالک؟ | حکم 1.5 | وضعیت |
| --- | --- | --- | --- | --- | --- | --- | --- |
| OPEN-8 | وابستگی سورس به ثابت ماندن Session.id | خیر | خیر | — | خیر | بسته. محل‌ها: UserMenu، `useSignout.ts` خط 43، `signout/route.ts` خط 158، فهرست نشست‌ها و `lib/supabase/realtime-jwt.ts` خط 122. همه با accountId و تازه شدن `/me` درست می‌شوند | تأیید فنی پیشنهادی |
| OPEN-11 | سکوی زمان‌بندی پاک‌سازی | خیر، دستی کافی است | بله | — | تأیید ساده | Vercel Cron روزانه (22.4)؛ pg_cron نیازمند آزمایش | تأیید فنی پیشنهادی |
| OPEN-12 | ایمیل اطلاع خروج سراسری و تغییر ایمیل به نشانی قبلی | خیر | خیر، ولی توصیه می‌شود | بله | بله | بهبود پس از Production؛ outbox می‌خواهد | نیازمند تصمیم مالک |
| OPEN-17 | رشد Pending | خیر | خیر | — | بسته‌شده با D-2 | با تأیید D-2 و حذف جدول PendingRotationToken بسته شد (32.3) | بسته‌شده (تأیید D-2) |
| OPEN-18 | مقدار G، مهلت‌ها، سقف هدر | خیر | نیازمند آزمایش | — | خیر | سقف هدر بسته شد (19.3). G و مهلت‌ها پس از دو هفته داده Prototype | نیازمند آزمایش قبل از تصمیم |
| OPEN-19 | Rate Limiting | خیر، فقط پشت Deployment Protection | **بله** | — | RL-1 | طرح در بخش 23 | نیازمند آزمایش قبل از تصمیم |
| S1 | کانال عمومی پیام | پیش از هر پیام واقعی | **بله** | — | خیر | حذف فایل قدیمی و بررسی سیاست‌ها (25) | تأیید فنی پیشنهادی |
| S3 | Reset Token پس از LOGOUT_ALL | — | — | — | Q-2 | با Q-2 بسته می‌شود | نیازمند تصمیم مالک |
| S4 | عمر Token Realtime پس از خروج | خیر | نیازمند آزمایش سیاست‌ها | — | خیر | پذیرش 5 دقیقه، پس از دیدن سیاست‌ها | نیازمند آزمایش قبل از تصمیم |
| S5 | امضای آپلود یک‌ساعته | خیر | خیر | بله | خیر | محدود کردن پارامترها (25) | تأیید فنی پیشنهادی |
| S6 | تمام شدن درخواست‌های در حال اجرا پس از لغو | خیر | خیر | — | خیر | پذیرفته و مستند (13.1) | تأیید فنی پیشنهادی |
| S7 | مسیرهای بدون accountId | خیر | **بله** | — | خیر | G-31 و G-62 | تأیید فنی پیشنهادی |
| S8 | نمایش صفحه cacheشده پس از خروج | خیر | خیر | بله | خیر | `router.refresh()` و تست T20-11 | تأیید فنی پیشنهادی |
| S9 | ورود اجباری | با Q-1 بسته می‌شود | **بله** | — | Q-1 | آزمایش مرورگر آن را تأیید کرد | تأیید فنی پیشنهادی |
| S10 | نشانی ثابت فرم تأیید ایمیل | پیش از تست ایمیل | بله | — | خیر | G-29 | تأیید فنی پیشنهادی |
| S11 | فایل قدیمی لغو نشست بدون رمز | خیر | خیر | بله | خیر | حذف فایل، G-41 | تأیید فنی پیشنهادی |


### 32.5 تغییرهای 1.5 نسبت به 1.4

| موضوع | 1.4 | 1.5 | دلیل |
| --- | --- | --- | --- |
| قفل LOGOUT_ALL و تغییر رمز | همه Installationها و DeviceAccountها | User به‌عنوان دروازه (L-1) | گرسنگی 25 از 25 در آزمایش |
| قفل DeviceAccount | سطح جدا | حذف | قفل Installation همان را می‌پوشاند |
| Switch | تعلق به Installation صریح نبود | بازبینی صریح | خطای 23503 در آزمایش |
| CSRF | فقط سؤال Q-1 برای POSTهای نویسنده Cookie | قرارداد کامل برای همه مسیرها، شامل GET `/me` و Server Action | آزمایش مرورگر |
| شکل خطاها | جدول 1.4 | افزودن P2039، «not queryable»، 25006 و خانواده 53؛ P2002 بدون meta.target | آزمایش Prisma 7.9 |
| judgedAt | «منهای زمان سپری‌شده» | روش دقیق اندازه‌گیری که سن را هرگز زیاد نشان نمی‌دهد | لغو اشتباه نزدیک مرز G |
| PLAN_CHANGED | برای همه عملیات | فقط Signin؛ بقیه RE-JUDGE | طرح کشف دیگر لازم نیست |
| کد 409 SESSION_REPLACED | بررسی اختیاری Session پس از COMMIT ورود | حذف | یک query اضافه بدون سود امنیتی؛ تست‌های 1.4 هم درباره آن یک‌دست نبودند |
| ایمیل تکراری | قفل بدون ترتیب مشخص | یک SELECT مرتب | 40 از 80 deadlock بدون آن |
| آستانه Pending | یک میلیون ردیف، در log | حذف جدول PendingRotationToken با تأیید D-2 (32.3) | سهمیه 500 مگابایتی و log یک‌ساعته |
| Schema | — | یکتای familyId و CHECK انقضا | تضمین دیتابیس به‌جای برنامه |
| رمز | 72 نویسه | 72 بایت | bcrypt |
| مقدار خالی Cookie | ساکت | یعنی نبود Cookie | رفتار Next.js پس از expire |
| بخش‌های تازه | — | نگه‌داری داده، Rate Limiting، حریم خصوصی، پایش، دو سطح Prototype و Production | درخواست مالک |

### 32.6 تاریخچه

| نسخه | وضعیت |
| --- | --- |
| 1.2، rev32 | آخرین نسخه رسمی تأییدشده |
| 1.3 | نامزد؛ تأیید نشد |
| 1.4 | نامزد؛ تأیید نشد؛ 219 تست تعریف‌شده |
| 1.5 | نامزد نهایی اولیه (26 دسامبر 2026)؛ پایه این اصلاحیه |
| 1.5 (اصلاح‌شده: اعمال L-1 و D-2) | همین سند (29 دسامبر 2026)؛ اصلاح‌شده بر اساس تصمیم‌های تأییدشده L-1 و D-2، منتظر مقایسه و تأیید نهایی مالک پیش از ادامه پیاده‌سازی |
