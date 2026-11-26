# پروپوزال مهندسی AI Hub Gateway

**نسخه 4.0 | 26 نوامبر 2026 | وضعیت: پیشنهادی برای اجرا / آماده تحویل به StagePlanner**

نام فنی: `ai-hub-gateway`؛ مخزن نرم‌افزار پیشنهادی: `ostaddehdari/ai-hub-gateway`؛ کنترل توسعه: `ostaddehdari/deployment-center/projects/ai-hub-gateway/`. این سند به معنی ایجاد مخزن، استقرار یا اجرای تست زنده نیست.



## تصمیم راهبردی V4 (حاکم بر سند)

این نسخه بازنگری کامل V3 با حفظ IDها است. فقط G4F در runtime ممنوع است. LiteLLM SDK درون Backend به عنوان transport رسمی انتخاب شده؛ همه اجزای دیگر با مجوز و بررسی فنی قابل استفاده‌اند. هویت، Vault، API keys، سیاست routing، quota و ledger فقط در Hub تعریف می‌شوند. هدف «یک نصب و یک محصول» است، نه الزام به قراردادن PostgreSQL و Redis در یک کانتینر فیزیکی. کاربر تنها Docker و Compose را نیاز دارد. نصب اولیه بدون GPU، Langfuse کامل، Dify و Gateway دوم انجام می‌شود.

## ۱. خلاصه مدیریتی و مبنای تصمیم

کاربر برای هر مدل ناچار به کار با سرویس و اعتبارنامه مستقل است؛ سامانه باید اتصال مجاز حساب، UI یکپارچه و API توسعه‌دهندگان را با ایزوله‌سازی و هزینه شفاف فراهم کند.

محصول، یک SaaS چندکاربره و API Gateway است. دو رابط اصلی دارد: محیط چت/استودیو برای کاربر و API توسعه‌دهنده برای نرم‌افزار ثالث. حساب‌های هر شخص، اتصال‌های هر Provider، کلیدهای واسط، تاریخچه و مصرف با مالکیت مجزا اداره می‌شوند. هدف این است که افزودن Provider به صورت افزایشی و بدون تغییر هسته انجام شود.


### تصمیم‌های قطعی و وضعیت مبنا

- اولویت تحقیق Web Account، سپس Official API با اولویت OpenRouter و سپس OpenAI/Gemini، سپس Local GPU است.
- MVP با Gemini و DeepSeek؛ Providerهای بعدی مستقل اضافه شوند.
- رابط React و GSAP و داشبورد مدیریتی مدرن؛ مدیریت حرفه‌ای کاربران و API Token.
- سیستم RTX 4090 با VRAM 24GB برای فاز محلی مدنظر است.
- Stage1: FastAPI + SQLite، رمز Argon2، Fernet، توکن هش‌شده، ۶ endpoint ثابت Provider، رابط HTML ساده؛ بدون SSE، OAuth، نقش، سهمیه، تأیید اتصال و تاریخچه.



### فرض‌های قابل اصلاح

- نام ai-hub-gateway و مسیر مخزن ostaddehdari/ai-hub-gateway پیشنهادی؛ وجود/مالکیت مخزن تأیید نشده.
- معماری modular monolith با worker مجزا؛ PostgreSQL، Redis و React/Vite پیشنهادی هستند.
- ثبت‌نام ایمیل و رمز، تأیید ایمیل، MFA مدیر؛ ارائه‌دهنده ایمیل و سیاست ثبت‌نام هنوز قطعی نیست.
- اهداف بار و هزینه و retention در این سند معیارهای پیشنهادی برای staging هستند؛ نه SLA قرارداد.
- محصول فارسی RTL و انگلیسی LTR؛ تم تیره و روشن، پیش‌فرض تیره حرفه‌ای.



### پرسش‌های باز و گیت تصمیم

- مجوز کتبی یا مستند اتصال وب و ارائه API واسط به کاربران برای هر Provider چیست؟
- دامنه و سرور نهایی، نوع میزبانی GPU، سیاست تجاری/حریم خصوصی و منطقه ارائه خدمت؟
- مدل هزینه: BYOK صرف، تعرفه Gateway، اشتراک یا هر سه؟ واحد پول و درگاه پرداخت؟
- نحوه انتقال کاربران و داده‌های نمونه Stage1؛ آیا داده واقعی وجود دارد؟
- سقف هزینه و ظرفیت واقعی و ارائه‌دهنده SMTP؟



### اهداف و KPI

| شناسه | هدف | معیار |
| --- | --- | --- |
| OBJ-001 | دو Provider اولیه با قرارداد مشترک | تست زنده یک چت و SSE برای هر مسیر مجاز؛ مسیرهای غیرمجاز غیرفعال |
| OBJ-002 | مالکیت مستقل اتصال و کلید هر کاربر | تمام تست‌های cross-tenant منفی و لغو کلید موفق |
| OBJ-003 | تجربه کاربری ممتاز و داشبورد مدیریت | پذیرش UI در 390/768/1440 پیکسل و آزمون دسترس‌پذیری مسیرهای اصلی |
| OBJ-004 | API قابل مصرف توسط برنامه‌های ثالث | تست SDK سازگار با OpenAI برای متن و SSE، با ثبت مصرف |
| OBJ-005 | افزودن Provider بدون تغییر هسته | افزودن mock adapter فقط با ثبت manifest و تست contract |



## ۲. دامنه MVP و سناریوها

### نسخه اولیه تولیدی (مراحل ۱ تا ۴)

- Gemini و DeepSeek؛ مسیرهای رسمی عملیاتی پس از smoke test و بررسی وب در اولویت تحقیق
- مدیریت حساب‌ها، vault، API key حرفه‌ای، چت/SSE، history، usage، داشبورد مدیر، امنیت و پایلوت



### بعد از MVP

- تصویر، OCR، صوت و ویدئو، OpenRouter سپس OpenAI و سایر ارائه‌دهندگان، Ollama/ComfyUI، agent و workflow، تجاری‌سازی



### خارج از دامنه

- ذخیره رمز/کوکی حساب ثالث، عبور از کنترل دسترسی/MFA/CAPTCHA یا محدودیت سهمیه، بازعرضه بدون مجوز
- اشتراک حساب بین کاربران، تضمین انتقال سهمیه وب یا هزینه کمتر، پرداخت واقعی بدون تصمیم
- اجرای arbitrary code/custom node عمومی روی GPU



### نقش‌ها

| شناسه | نقش | مجوز |
| --- | --- | --- |
| ACT-001 | کاربر عادی | مدیریت پروفایل، اتصال حساب شخصی، گفتگو/فایل، ساخت کلید، مصرف و حذف داده خود |
| ACT-002 | توسعه‌دهنده | همان کاربر؛ استفاده از کلید محدود به scope و مدل مجاز؛ بدون دسترسی مدیریت |
| ACT-003 | مالک Workspace | مدیریت اعضا و سهمیه Workspace؛ بدون مشاهده اسرار اعضا |
| ACT-004 | اپراتور پشتیبانی | مشاهده متادیتای سلامت و رخدادهای مجاز، بدون متن گفتگو یا کلید |
| ACT-005 | مدیر سامانه | مدیریت کاربران، Provider registry، پلن و سیاست‌ها، گزارش؛ بدون دسترسی نمایش plaintext اسرار |
| ACT-006 | حساب سرویس Worker | اجرای job محدود به شناسه tenant/job و دسترسی کوتاه‌عمر به secret لازم |



### مسیرهای کاربر

1. ثبت‌نام → تأیید ایمیل → ورود → Workspace شخصی → افزودن اتصال Gemini یا DeepSeek → بررسی اتصال → انتخاب مدل → چت Streaming → مشاهده مصرف.
2. توسعه‌دهنده → ساخت کلید با نام، scope، مدل و اتصال مشخص، انقضا و سقف → کپی یک‌باره → استفاده از SDK → مشاهده usage → rotate/revoke.
3. مدیر → MFA → داشبورد → بررسی سلامت route و نمودار خطا → تغییر policy با علت → audit.
4. خطای Provider → نمایش حالت قابل فهم → انتخاب صریح مسیر مجاز جایگزین یا رفع اتصال؛ هیچ تغییر هزینه یا ارسال به سرویس جدید بدون رضایت.
5. کاربر حذف حساب → احراز مجدد → ابطال نشست/کلید و توقف دسترسی → job حذف داده و تأیید پایان.


## ۳. استراتژی Provider و اولویت اقتصادی

| گروه | اولویت | روش | شرط انتشار |
|---|---|---|---|
| Web account | اول تحقیق | Gemini-API و aiodeepseek فقط برای ارزیابی فنی و مجوز | اتصال مجاز به برنامه، مجوز بازعرضه، license، تست امنیت/قرارداد؛ غیرفعال پیش‌فرض |
| Official API | مسیر پایدار MVP | Gemini API و DeepSeek API، سپس OpenRouter، OpenAI و دیگران | کلید/مجوز رسمی، تست زنده، سیاست هزینه |
| Local GPU | پس از هسته | Ollama، ComfyUI و سپس ASR/TTS/OCR | node خصوصی، allowlist، تست VRAM/صف و مجوز مدل |

**اصل اقتصادی:** ارزان‌تر بودن حساب وب فرض کاربر است نه واقعیت تضمین‌شده. سهمیه وب، اشتراک، Free Tier API و قیمت API با یکدیگر یکسان نیستند. هزینه مؤثر = هزینه upstream معلوم/تخمینی + هزینه Gateway + GPU/ذخیره/شبکه؛ در نبود داده، unknown. انتخاب خودکار ارزان‌ترین route فقط میان مسیرهای مجاز و با رضایت کاربر و قابلیت هم‌ارز. برای مسیر هزینه نامعلوم، سقف تعداد درخواست و هم‌زمانی اعمال شود؛ بودجه پولی سخت نباید بر تخمین نامطمئن تکیه کند.

### مشخصات دو Provider اولیه

| ویژگی | Gemini | DeepSeek |
|---|---|---|
| مسیر رسمی | Google GenAI Async / API key | HTTPX Async یا SDK سازگار رسمی / API key |
| مسیر Web research | HanaokaYuzu/Gemini-API | boykopovar/aiodeepseek |
| قرارداد اولیه | text, stream, usage در صورت گزارش | text, stream, usage در صورت گزارش |
| قابلیت آتی | vision، فایل، OCR و تصویر با مدل مجاز | متن و استدلال؛ سایر قابلیت‌ها فقط با سند و تست |
| وضعیت Web | research/disabled | research/disabled |
| تست | smoke مجاز متن، SSE، error و isolation | smoke مجاز متن، SSE، error و isolation |

شناسه عمومی مدل نمونه `gemini/<model-id>` یا `deepseek/<model-id>` است؛ نام واقعی از catalog تأییدشده می‌آید. شناسه اتصال و route از context هویت و policy تعیین می‌شود. هیچ endpoint خصوصی یا دستور استخراج کوکی/رمز در قرارداد عمومی وجود ندارد. Gate شامل بررسی مجوز استفاده در SaaS، مجوز تجاری کتابخانه و وابستگی، review تغییر داده/حریم خصوصی، تأیید اتصال امن برنامه، smoke و امکان kill switch است. اگر مسیر رد شود، نتیجه تحقیق ثبت و مسیر رسمی حفظ می‌شود.


## ۴. الزامات عملکردی و معیار پذیرش

تمام Mustهای مراحل ۱ تا ۴ برای MVP لازم‌اند. Should/Could در مراحل بعدی قرار دارند. شناسه‌ها پایدارند. هر خطا باید request_id و code استاندارد داشته باشد.

| ID | اولویت/مرحله | رفتار/ورودی و خروجی | معیار پذیرش | وابستگی |
| --- | --- | --- | --- | --- |
| FR-001 ثبت‌نام و تأیید هویت | Must / 1 | ایمیل canonical، رمز با Argon2id، لینک یک‌بارمصرف، پیام خطای عمومی، ثبت workspace شخصی در یک transaction. | ایمیل تکراری حساب دوم نسازد؛ توکن تأیید منقضی یا مصرف‌شده رد شود؛ هیچ رمز plaintext ذخیره نشود | SEC-001 |
| FR-002 ورود، خروج و بازیابی | Must / 1 | نشست مرورگر HttpOnly/Secure/SameSite، rotation، CSRF، خروج یک دستگاه یا همه، بازیابی بدون افشای وجود حساب. | پس از خروج درخواست محافظت‌شده 401 شود؛ رمز بازیابی‌شده نشست‌های قبلی را لغو کند؛ تکرار تلاش از حد مقرر 429 شود | FR-001 |
| FR-003 RBAC و Workspace | Must / 1 | عضویت و نقش صریح، tenant از هویت سرور نه body؛ کاربر شخصی و امکان توسعه تیمی. | شناسه شیء tenant دیگر 404 شود؛ کلید developer به عملیات admin دسترسی نداشته باشد؛ مدیر بدون MFA نتواند وارد پنل مدیر شود | FR-002 |
| FR-004 مدیریت اتصال چند حساب | Must / 2 | هر کاربر چند اتصال نام‌دار برای یک Provider، انتخاب پیش‌فرض و وضعیت مستقل. ورودی فقط مجوز صادرشده برای برنامه یا API key شخصی؛ رمز و کوکی خام دریافت نشود. | دو اتصال یک Provider جدا بمانند؛ اتصال مالک دیگر انتخاب نشود؛ قطع اتصال استفاده آینده را متوقف کند | FR-003, SEC-002 |
| FR-005 Registry و capability matrix | Must / 2 | Provider، transport، مدل، قابلیت، سیاست مجوز، حالت health و قیمت/نوع مصرف؛ ثبت مدل از allowlist و discovery مجاز. | مدل غیرفعال یا قابلیت پشتیبانی‌نشده 422/503 ساختاریافته دهد؛ ثبت mock provider بدون تغییر route عمومی ممکن باشد | FR-003 |
| FR-006 گیت اتصال وب | Must / 2 | ارزیابی Gemini-API و aiodeepseek از نظر مجوز، license، وابستگی و داده، صرفاً در آزمایشگاه مجاز؛ feature flag خاموش پیش‌فرض. فقط مسیر تأییدشده برای اتصال/استفاده واسط قابل فعال‌سازی است. | بدون مدرک مجوز و تست قرارداد، Web route غیرفعال بماند؛ خطای CAPTCHA/MFA/403/429 به توقف و اقدام مجاز کاربر منجر شود نه دور زدن؛ پنل وضعیت واقعی و دلیل عدم دسترسی را نشان دهد | FR-005, SEC-006 |
| FR-007 اتصال Gemini رسمی | Must / 2 | Adapter مستقل با Google GenAI یا REST رسمی Async؛ verify credential، مدل/قابلیت و mapping خطا؛ free tier در صورت صلاحیت. | با کلید آزمایشی مجاز یک پاسخ زنده و SSE موفق؛ کلید نامعتبر upstream_auth_failed؛ کلید دیگر tenant استفاده نشود | FR-004, FR-005 |
| FR-008 اتصال DeepSeek رسمی | Must / 2 | Adapter مستقل با SDK سازگار یا HTTPX Async؛ مدل‌ها از مستندات/فهرست مجاز؛ ثبت usage و finish_reason. | چت و SSE زنده با حساب آزمایشی؛ 429 و timeout کد استاندارد بگیرند؛ مصرف ناموجود unknown ثبت شود | FR-004, FR-005 |
| FR-009 موتور routing | Must / 2 | ترتیب وب مجاز، API رسمی و محلی فقط بر اساس policy انتخاب کاربر، قابلیت و بودجه؛ هیچ fallback پنهان. | route غیرمجاز انتخاب نشود؛ تغییر provider پولی بدون opt-in رخ ندهد؛ route انتخاب‌شده در پاسخ و usage ثبت شود | FR-005, FR-006 |
| FR-010 Chat و تاریخچه | Must / 3 | گفتگوی جدید، rename، archive، حذف، پیام چندمرحله‌ای، markdown/code امن، انتخاب اتصال و مدل، regenerate/stop. | گفتگو پس از refresh حفظ شود؛ کاربر فقط پیام خود را ببیند؛ HTML فعال اجرا نشود | FR-003, FR-007, FR-008 |
| FR-011 Streaming و لغو | Must / 3 | SSE متن، finish/error و request_id؛ backpressure و لغو client؛ تمایز پاسخ ناقص و نهایی. | قطع مرورگر lease را آزاد کند؛ پاسخ قطع‌شده partial ثبت شود؛ در هر جریان موفق فقط یک پایان وجود داشته باشد | FR-009, FR-010 |
| FR-012 مدیریت کلید API واسط | Must / 3 | کلید opaque نام‌دار با prefix، HMAC/hash، scope، allowlist مدل/اتصال، expiry، quota و rotation؛ نمایش فقط یک‌بار. | لیست فقط prefix نشان دهد؛ کلید لغوشده بلافاصله برای درخواست جدید 401 شود؛ کلید read-only اجازه inference ندهد؛ کلید منقضی رد شود | FR-003, SEC-002 |
| FR-013 API سازگار OpenAI | Must / 3 | GET models و POST chat/completions متن و SSE؛ ورودی دقیق، request_id و error استاندارد؛ قابلیت‌های ناموجود رد شوند. | SDK رسمی با base_url سفارشی متن و stream دریافت کند؛ پارامتر پشتیبانی‌نشده 422 شود؛ عدم احراز هویت 401 | FR-009, FR-011, FR-012 |
| FR-014 سهمیه و هزینه | Must / 3 | رزرو اتمیک بودجه قبل از درخواست، ledger مصرف، هزینه قطعی/برآوردی/نامعلوم، نرخ و concurrency per tenant/key/account. | دو درخواست همزمان از سقف عبور نکنند؛ retry یک درخواست ledger دوباره نسازد؛ مصرف نامعلوم صفر نمایش داده نشود | FR-012 |
| FR-015 پنل کاربر | Must / 3 | overview، اتصال‌ها، گفتگو، کلیدها، usage، تنظیمات امنیت، جلسات و فایل؛ RTL و responsive. | مسیر ثبت‌نام تا چت و صدور کلید با Playwright کامل شود؛ حالت خالی/خطا/loading قابل استفاده باشد | FR-001, FR-010, FR-012 |
| FR-016 داشبورد مدیر | Must / 4 | KPI کاربر فعال، درخواست، هزینه معلوم، latency p95، error rate، health، صف و رخداد امنیتی؛ فیلتر بازه و provider؛ مدیریت disable و quota. | نمودار با داده fixture و aggregate DB تطابق داشته باشد؛ مدیر نتواند کلید یا متن خصوصی ببیند؛ تغییر policy audit شود | FR-003, FR-014 |
| FR-017 Audit و گزارش مصرف | Must / 4 | لاگ ساختاریافته بدون prompt/secret؛ usage روزانه، خروجی CSV محدود به tenant؛ audit append-only و فیلتر. | export tenant دیگر ممنوع؛ لاگ نمونه فاقد توکن و prompt؛ رخداد کلید و تغییر نقش با actor و زمان ثبت شود | FR-012, FR-014 |
| FR-018 فایل و Vision | Should / 5 | upload محدود، فایل quarantine، MIME sniff، scan، مالکیت object storage؛ تصویر به مدل دارای vision. | فایل آلوده یا oversize رد شود؛ URL امضاشده منقضی شود؛ مدل text-only تصویر را رد کند | FR-005, SEC-005 |
| FR-019 OCR و تحلیل سند | Should / 5 | قرارداد job و خروجی صفحات/متن؛ Gemini مجاز یا OCR محلی بعدی؛ برچسب روش و confidence در صورت ارائه. | نمونه فارسی و انگلیسی با متن مرجع benchmark شود؛ حذف فایل خروجی مرتبط را طبق retention پاک کند | FR-018 |
| FR-020 استودیو تصویر | Should / 5 | تولید و ویرایش تصویر فقط مدل دارای قابلیت؛ job، progress، cancel و gallery خصوصی. | job مالک دیگر قابل مشاهده نباشد؛ مدل فاقد image_gen فعال نباشد؛ خروجی ناقص success نشود | FR-018, FR-023 |
| FR-021 OpenRouter | Should / 6 | اولین provider جدید بعد از MVP؛ BYOK و OAuth PKCE مجاز برنامه با رضایت، state و callback کنترل‌شده. | اکانت تست یک اتصال مستقل و پاسخ موفق؛ callback replay یا state mismatch رد شود | FR-004, FR-005, FR-013 |
| FR-022 OpenAI و دیگر API رسمی | Should / 6 | OpenAI سپس توسعه اتصال رسمی Gemini و افزودن Claude، Qwen، Kimi، Z.ai و دیگران به صورت مستقل. | هر adapter contract suite و live smoke مجاز و manifest capability را بگذراند | FR-005, FR-021 |
| FR-023 پردازش غیرهم‌زمان job | Should / 5 | صف Taskiq/Redis، status queued/running/succeeded/failed/canceled، lease، retry محدود و dead-letter. | restart worker job را گم نکند؛ درخواست تکراری job دوم ایجاد نکند؛ cancel وضعیت واقعی را نشان دهد | FR-014 |
| FR-024 Local GPU node | Should / 7 | Agent خصوصی روی RTX4090، احراز هویت سرویس، outbound اتصال امن، Ollama اول و ComfyUI بعد؛ concurrency محدود و workflow allowlist. | مدل محلی از اینترنت عمومی مستقیم قابل دسترسی نباشد؛ OOM به خطای قابل فهم و آزادسازی slot منجر شود؛ job tenantها جدا باشد | FR-005, FR-023 |
| FR-025 صوت و ویدئو | Could / 8 | ASR/TTS/video بر پایه قابلیت مجاز Provider و GPU؛ فایل صوتی، زمان‌بندی، job و API تخصصی. | فایل تست مجاز ASR خروجی بدهد؛ در job طولانی status و timeout و مالکیت صحیح باشند | FR-018, FR-023, FR-024 |
| FR-026 چرخه داده و حریم خصوصی | Must / 4 | export داده شخصی، حذف حساب/اتصال و گفتگو، retention قابل تنظیم، رضایت ارسال به Provider، توضیح سیاست داده. | حذف حساب ورود و کلیدها را متوقف کند؛ job پاکسازی قابل پیگیری؛ کاربر پیش از انتقال محتوا به سرویس جدید مطلع شود | FR-003, SEC-003 |
| FR-027 قابلیت مقایسه مدل‌ها | Could / 8 | ارسال پیام به چند مدل با opt-in جداگانه و سقف هزینه، نمایش نتیجه کنار هم. | برای دو مدل دو usage مستقل ثبت شود؛ خطای یکی پاسخ دیگر را از بین نبرد | FR-011, FR-014 |
| FR-028 پلن و تجاری‌سازی | Could / 8 | تعرفه Gateway از هزینه upstream جدا؛ اشتراک، صورتحساب و پرداخت پس از تصمیم تجاری. | صورت حساب به ledger قابل تطبیق باشد؛ بدون رضایت تراکنش یا شارژ رخ ندهد | FR-014, FR-017 |



## ۵. الزامات کیفی و امنیتی

| ID | مرحله | الزام | پذیرش |
| --- | --- | --- | --- |
| NFR-001 کارایی Gateway | 4 | پیشنهاد staging: 50 کاربر همزمان و 20 rps درخواست سبک؛ زمان upstream جدا اندازه‌گیری شود. | p95 overhead درخواست mock زیر 300ms، نرخ خطای داخلی کمتر از 1% در تست 10 دقیقه‌ای |
| NFR-002 Async واقعی | 3 | Async HTTP pool و async DB؛ عملیات CPU و فایل سنگین در worker؛ semaphore و timeout. | تست بار جریان همزمان event loop را مسدود نکند؛اندازه pool و زمان timeout قابل تنظیم باشد |
| NFR-003 دسترس‌پذیری و ظاهر | 4 | WCAG 2.2 AA هدف مسیرهای اصلی؛ RTL/LTR، keyboard، focus، contrast، reduced motion. | تست axe بدون خطای critical و مرور دستی سه breakpoint؛ GSAP در reduced-motion متوقف یا ساده شود |
| NFR-004 قابلیت نگهداری | 4 | typing، TS strict، lint، dependency pin، تست قرارداد Adapter. | CI lint/typecheck/unit/integration/build موفق و افزودن mock adapter بدون تغییر هسته |
| NFR-005 بازیابی | 4 | پیشنهاد RPO 24h و RTO 4h برای پایلوت؛ backup رمزنگاری و جدا از DB. | تمرین restore در staging و گزارش زمان و تطابق تعداد رکوردها |
| SEC-001 هویت و نشست | 1 | Argon2id، MFA مدیر، CSRF، rate limit، rotation و session revocation. | تست brute force محدود، CSRF مردود و نقش مدیر بدون MFA غیرقابل استفاده |
| SEC-002 Vault و کلیدها | 3 | کلیدهای upstream رمزنگاری envelope با DEK و KEK خارج DB؛ HMAC کلید Hub با pepper جدا؛ log redaction. | اسکن dump/log/browser storage فاقد plaintext، تست rotation بدون از دست رفتن اتصال و لغو کلید |
| SEC-003 Tenant isolation | 1 | مالکیت در query و FK مرکب؛ RLS دفاع ثانویه روی جداول tenant-owned. | تست خواندن/نوشتن/export/stream با ID tenant دیگر شکست بخورد |
| SEC-004 شبکه و SSRF | 2 | مقصدهای ثابت allowlist، TLS verify، منع redirect نامجاز و user-supplied endpoint؛ local node شبکه خصوصی. | تلاش به metadata/private IP یا redirect خارج allowlist رد شود |
| SEC-005 محتوا و فایل | 5 | sanitize markdown، CSP، upload scan، size/timeout limit، object ACL، لینک امضاشده. | XSS تستی اجرا نشود، فایل نامجاز رد و object مالک دیگر غیرقابل دسترسی |
| SEC-006 مجوز Provider | 2 | ثبت شواهد شرایط، کاربرد مجاز، license، تاریخ بررسی و feature flag؛ عدم دریافت رمز ثالث یا دور زدن امنیت/سهمیه. | Provider web بدون approval غیرفعال؛ محدودیت upstream رعایت شود و fallback پولی بدون رضایت انجام نشود |
| DATA-001 یکپارچگی داده | 1 | UTC، constraints، migration نسخه‌دار، transaction، unique idempotency. | تست race و rollback بدون رکورد orphan یا مصرف دوباره |
| OPS-001 آمادگی عملیات | 4 | health/live و ready، metrics، alert، deploy غیر root، staging/prod مجزا و rollback. | خرابی DB در readiness منعکس شود؛ تمرین rollback و restore پیش از انتشار |



## ۶. معماری و تصمیم‌های فنی

```mermaid
flowchart TD
 U[React user app] --> G[FastAPI gateway]
 D[Developer SDK] --> G
 A[React admin] --> G
 G --> I[Identity and authorization]
 G --> Q[Routing and quota]
 Q --> V[Vault by account]
 Q --> P[Provider adapter registry]
 P --> GM[Gemini official / approved routes]
 P --> DS[DeepSeek official / approved routes]
 P --> F[Future providers]
 Q --> DB[(PostgreSQL)]
 G --> R[(Redis rate and queue)]
 R --> W[Async workers]
 W --> O[(Private object storage)]
 W --> N[Private RTX4090 node - later]
 G --> M[Metrics and audit]
```

مرز اعتماد: Browser/SDK عمومی، API داخلی، vault، upstream خارجی و GPU node خصوصی. Identity و policy قبل از routing؛ route فقط پس از رزرو سهمیه؛ credential در لحظه dispatch و در حافظه worker مجاز؛ نتیجه normalize و ledger نهایی. برای SSE، transaction طولانی نگه داشته نشود و lease جدا مدیریت شود.


### ADR

| ID | تصمیم | دلیل و گزینه جایگزین |
| --- | --- | --- |
| ADR-001 | Modular monolith + worker | پیچیدگی کمتر و transaction واحد؛ گزینه microservices پس از اثبات bottleneck؛ worker فقط عملیات طولانی. |
| ADR-002 | PostgreSQL + SQLAlchemy Async + Alembic | FK مرکب، transaction، RLS و locking؛ SQLite فقط نمونه محلی قبلی؛ Redis فقط rate/cache/queue، نه ledger. |
| ADR-003 | React/Vite + TypeScript strict | SPA جدا، Tailwind و shadcn/ui + primitive accessible، TanStack Query/Table، Recharts، Lucide و GSAP؛ گزینه Next.js فقط اگر SSR لازم شود. |
| ADR-004 | Provider ports/adapters | HTTPX pool، Google GenAI و SDK رسمی؛ موتور اختصاصی؛ LiteLLM SDK درون برنامه؛ Portkey جایگزین اختیاری؛ فقط G4F در runtime ممنوع. |
| ADR-005 | کلید Hub opaque و نشست مستقل | ابطال فوری و scope؛ JWT بلندعمر در مرورگر رد می‌شود. Vault upstream مستقل از کلید Hub. |
| ADR-006 | Web route opt-in and gated | اولویت تحقیق وب حفظ می‌شود؛ نبود مجوز یا تست مسیر را غیرفعال می‌کند؛ رسمی/آزاد با رضایت جایگزین. |
| ADR-007 | Gateway عمومی + GPU node خصوصی | اتصال outbound با mTLS/VPN خصوصی، هیچ port inference عمومی؛ محدودیت VRAM و job queue. |
| ADR-008 | SSE برای متن، jobs برای رسانه | WebSocket فقط نیاز دوطرفه واقعی؛ retry جریان پس از اولین chunk ممنوع؛ کاهش هزینه و پیچیدگی. |



### ماژول‌ها

| ماژول | مسئولیت |
| --- | --- |
| identity | کاربر، نشست، MFA، workspace و policy |
| connections | چرخه اتصال و رضایت، account lifecycle |
| vault | envelope encryption، secret reference و rotation |
| providers | manifest، capability registry، adapters و contract tests |
| routing | انتخاب route و account، policy و بودجه |
| gateway | OpenAI-compatible protocol، SSE، normalization |
| conversations | گفتگو، پیام، فایل، cancellation |
| usage | ledger، quota reservation و reconciliation |
| jobs | صف پایدار، lease، retry و cancel |
| admin | RBAC، health، metrics و configuration |
| observability | audit، tracing و redaction |
| gpu_agent | فاز بعد: node خصوصی و allowlisted workflows |



### ساختار مخزن پیشنهادی

```text
ai-hub-gateway/
  apps/
    backend/app/
      core/              # config, errors, logging, security
      identity/          # domain, application, infrastructure, api
      connections/
      vault/
      providers/
        contracts.py
        registry.py
        gemini/official.py
        deepseek/official.py
        research/README.md  # no enabled private routes
      routing/
      gateway/
      conversations/
      usage/
      jobs/
      admin/
    web/src/
      app/ features/ components/ layouts/ design-system/
      api/ hooks/ locales/ styles/
    gpu-agent/           # stage 7
  migrations/
  tests/unit/ integration/ contract/ e2e/ security/
  docs/adr/ openapi/ runbooks/
  infra/compose/ nginx/
  .github/workflows/
  .env.example
```

ساختار داخلی هر domain: domain models/ports بدون وابستگی framework، application use cases و authorization، infrastructure repositories/adapters، API DTO و route. DB session در مرز use case؛ dependency injection؛ تست fake ports. Provider contract نمونه (شبه‌کد طراحی، نه کد اجرا):

```python
class ProviderPort(Protocol):
    async def verify(self, ctx: AccountContext) -> ConnectionStatus: ...
    async def models(self, ctx: AccountContext) -> list[ModelSpec]: ...
    async def complete(self, ctx: AccountContext, req: ChatRequest) -> ChatResult: ...
    def stream(self, ctx: AccountContext, req: ChatRequest) -> AsyncIterator[StreamEvent]: ...
    async def cancel(self, ctx: AccountContext, request_id: str) -> CancelResult: ...
```

چرخه OAuth مجاز در ConnectionAuthPort جدا از inference. Adapter فقط reference scoped دریافت می‌کند؛ secret resolver داخلی و مقصد ثابت. قابلیت‌های رسانه در MediaPort و job worker؛ مدل فاقد قابلیت خطای unsupported_capability. Manifest شامل provider_id، route_id، version، auth_modes، operations، model IDs، limits، usage_kind، approval_ref و health. برای اضافه‌کردن Provider: manifest → adapter → contract tests → license/security review → live smoke → enable در staging → تأیید release.


## ۷. طراحی داده و یکپارچگی

```mermaid
erDiagram
 USERS ||--o{ MEMBERSHIPS : has
 WORKSPACES ||--o{ MEMBERSHIPS : includes
 MEMBERSHIPS ||--o{ CONNECTED_ACCOUNTS : owns
 PROVIDERS ||--o{ PROVIDER_ROUTES : offers
 PROVIDER_ROUTES ||--o{ PROVIDER_MODELS : lists
 PROVIDER_ROUTES ||--o{ CONNECTED_ACCOUNTS : links
 CONNECTED_ACCOUNTS ||--o{ VAULT_SECRETS : stores
 MEMBERSHIPS ||--o{ API_KEYS : issues
 API_KEYS ||--o{ API_KEY_RULES : restricts
 MEMBERSHIPS ||--o{ CONVERSATIONS : owns
 CONVERSATIONS ||--o{ MESSAGES : contains
 MESSAGES ||--o{ MESSAGE_ATTACHMENTS : references
 ATTACHMENTS ||--o{ MESSAGE_ATTACHMENTS : links
 CONNECTED_ACCOUNTS ||--o{ REQUESTS : executes
 REQUESTS ||--o| USAGE_EVENTS : records
 REQUESTS ||--o{ QUOTA_RESERVATIONS : reserves
 REQUESTS ||--o| JOBS : schedules
```

### دیکشنری داده

نوع پیش‌فرض شناسه‌ها UUID، زمان UTC timestamptz، فیلدهای بدون علامت ? اجباری؛ `=` مقدار پیش‌فرض. برای هر FK سیاست حذف صریح (RESTRICT برای مالی و audit؛ پاکسازی کنترل‌شده برای محتوا). ستون tenant-owned همواره workspace_id و مالکیت user در سطح policy دارد. RLS با SET LOCAL tenant و نقش DB بدون BYPASSRLS؛ آزمایش cross-tenant و connection pool. مدل اولیه 3NF، JSONB فقط payload متنوع/manifest و audit metadata پاکسازی‌شده.


#### `users`

`id:uuid`، `email:citext`، `password_hash:text`، `status:text=active`، `locale:text=fa`، `created_at:timestamptz=now()`، `verified_at:timestamptz?`، `deleted_at:timestamptz?`


قیود: PK id؛ UNIQUE email؛ CHECK status in pending/active/suspended/deleted  
روابط:   
نگهداری: PII؛ حذف یا ناشناس‌سازی پس از دوره مصوب


#### `workspaces`

`id:uuid`، `owner_id:uuid`، `name:text`، `kind:text=personal`، `status:text=active`، `created_at:timestamptz=now()`


قیود: PK id؛ FK owner_id users؛ UNIQUE personal owner (partial index)  
روابط: users 1:N workspaces  
نگهداری: تا حذف مالک طبق سیاست retention


#### `memberships`

`workspace_id:uuid`، `user_id:uuid`، `role:text`، `created_at:timestamptz=now()`


قیود: PK(workspace_id,user_id)؛ FK workspace/users؛ CHECK role owner/member/developer  
روابط: workspaces N:M users  
نگهداری: تا حذف مالک طبق سیاست retention


#### `sessions`

`id:uuid`، `user_id:uuid`، `token_hash:bytea`، `expires_at:timestamptz`، `revoked_at:timestamptz?`، `created_at:timestamptz=now()`


قیود: PK id؛ UNIQUE token_hash؛ FK user؛ INDEX(user_id,expires_at)  
روابط: users 1:N sessions  
نگهداری: پیشنهاد حذف 30 روز پس از انقضا


#### `identity_challenges`

`id:uuid`، `user_id:uuid`، `purpose:text`، `token_hash:bytea`، `expires_at:timestamptz`، `used_at:timestamptz?`


قیود: PK id؛ UNIQUE token_hash؛ FK user؛ CHECK purpose verify/reset  
روابط: users 1:N identity_challenges  
نگهداری: پیشنهاد 7 روز پس از انقضا


#### `mfa_factors`

`id:uuid`، `user_id:uuid`، `kind:text`، `secret_ref:uuid?`، `credential_public:bytea?`، `verified_at:timestamptz?`، `revoked_at:timestamptz?`


قیود: PK id؛ FK user؛ CHECK kind totp/webauthn  
روابط: users 1:N mfa_factors  
نگهداری: تا لغو؛ secret پاک شود


#### `providers`

`id:text`، `display_name:text`، `status:text`، `manifest_version:text`، `created_at:timestamptz=now()`


قیود: PK id؛ CHECK status enabled/disabled/research  
روابط: providers 1:N provider_routes  
نگهداری: تا حذف کاتالوگ


#### `provider_routes`

`id:uuid`، `provider_id:text`، `kind:text`، `approval_status:text=research`، `approval_ref:text?`، `reviewed_at:timestamptz?`، `enabled:bool=false`


قیود: PK id؛ FK provider؛ UNIQUE(provider_id,kind)؛ CHECK enabled implies approval_status=approved  
روابط: providers 1:N provider_routes  
نگهداری: شواهد مجوز نسخه‌دار


#### `provider_models`

`id:uuid`، `route_id:uuid`، `upstream_model:text`، `public_model:text`، `capabilities:jsonb`، `enabled:bool=false`، `pricing_version:text?`


قیود: PK id؛ FK route؛ UNIQUE(route_id,upstream_model)؛ INDEX(public_model,enabled)  
روابط: routes 1:N models  
نگهداری: تا بازنشستگی


#### `connected_accounts`

`id:uuid`، `workspace_id:uuid`، `user_id:uuid`، `route_id:uuid`، `label:text`، `status:text`، `default_for_route:bool=false`، `verified_at:timestamptz?`، `expires_at:timestamptz?`، `created_at:timestamptz=now()`


قیود: PK id؛ UNIQUE(workspace_id,id)؛ FK membership(workspace_id,user_id)؛ FK route؛ partial UNIQUE(workspace_id,user_id,route_id) WHERE default_for_route؛ INDEX(workspace_id,user_id,status)  
روابط: memberships 1:N accounts؛ routes 1:N accounts  
نگهداری: تا حذف مالک طبق سیاست retention


#### `vault_secrets`

`id:uuid`، `workspace_id:uuid`، `account_id:uuid`، `ciphertext:bytea`، `wrapped_dek:bytea`، `key_version:text`، `nonce:bytea`، `created_at:timestamptz=now()`، `revoked_at:timestamptz?`


قیود: PK id؛ FK(workspace_id,account_id) accounts؛ UNIQUE active secret per account؛ nonce unique per key  
روابط: accounts 1:N vault_secrets  
نگهداری: حذف رمز پس از لغو؛ نسخه قبلی فقط دوره rotation


#### `oauth_flows`

`id:uuid`، `workspace_id:uuid`، `user_id:uuid`، `route_id:uuid`، `state_hash:bytea`، `verifier_secret_ref:text`، `expires_at:timestamptz`، `consumed_at:timestamptz?`


قیود: PK id؛ UNIQUE state_hash؛ FK membership/route؛ state یکبار مصرف  
روابط: memberships 1:N oauth_flows  
نگهداری: پاکسازی پس از انقضا؛ verifier در vault موقت


#### `api_keys`

`id:uuid`، `workspace_id:uuid`، `user_id:uuid`، `name:text`، `prefix:text`، `digest:bytea`، `scopes:text[]`، `expires_at:timestamptz?`، `revoked_at:timestamptz?`، `last_used_at:timestamptz?`، `created_at:timestamptz=now()`


قیود: PK id؛ UNIQUE digest؛ UNIQUE(workspace_id,id)؛ FK membership؛ INDEX(workspace_id,user_id)  
روابط: memberships 1:N api_keys  
نگهداری: digest و متادیتا تا دوره audit؛ مقدار خام هرگز


#### `api_key_rules`

`id:uuid`، `workspace_id:uuid`، `key_id:uuid`، `model_id:uuid?`، `account_id:uuid?`، `rpm:int?`، `daily_budget_micros:bigint?`، `max_concurrency:int?`


قیود: PK id؛ FK(workspace_id,key_id) api_keys؛ FK(workspace_id,account_id) accounts؛ FK model؛ CHECK nonnegative limits  
روابط: api_keys 1:N api_key_rules  
نگهداری: تا حذف مالک طبق سیاست retention


#### `conversations`

`id:uuid`، `workspace_id:uuid`، `user_id:uuid`، `title:text`، `status:text=active`، `created_at:timestamptz=now()`، `updated_at:timestamptz=now()`


قیود: PK id؛ UNIQUE(workspace_id,id)؛ FK membership؛ INDEX(workspace_id,user_id,updated_at)  
روابط: memberships 1:N conversations  
نگهداری: تا حذف مالک طبق سیاست retention


#### `messages`

`id:uuid`، `workspace_id:uuid`، `conversation_id:uuid`، `seq:int`، `role:text`، `content:jsonb`، `status:text`، `request_id:uuid?`، `created_at:timestamptz=now()`


قیود: PK id؛ UNIQUE(workspace_id,id)؛ FK(workspace_id,conversation_id) conversations؛ UNIQUE(conversation_id,seq)؛ CHECK role system/user/assistant/tool  
روابط: conversations 1:N messages  
نگهداری: تا حذف مالک طبق سیاست retention


#### `attachments`

`id:uuid`، `workspace_id:uuid`، `user_id:uuid`، `object_key:text`، `mime:text`، `bytes:bigint`، `sha256:text`، `status:text`، `created_at:timestamptz=now()`


قیود: PK id؛ UNIQUE(workspace_id,id)؛ UNIQUE object_key؛ FK membership؛ CHECK bytes>=0  
روابط: memberships 1:N attachments  
نگهداری: تا حذف مالک طبق سیاست retention


#### `message_attachments`

`workspace_id:uuid`، `message_id:uuid`، `attachment_id:uuid`


قیود: PK(message_id,attachment_id)؛ FK(workspace_id,message_id) messages؛ FK(workspace_id,attachment_id) attachments  
روابط: messages N:M attachments  
نگهداری: تا حذف مالک طبق سیاست retention


#### `requests`

`id:uuid`، `workspace_id:uuid`، `user_id:uuid`، `key_id:uuid?`، `account_id:uuid`، `model_id:uuid`، `operation:text`، `idempotency_key:text?`، `payload_hash:text?`، `status:text`، `started_at:timestamptz=now()`، `finished_at:timestamptz?`، `error_code:text?`


قیود: PK id؛ UNIQUE(workspace_id,id)؛ FK membership؛ FK workspace+key/account؛ FK model؛ UNIQUE(workspace_id,user_id,operation,idempotency_key) WHERE key not null؛ INDEX(workspace_id,started_at)  
روابط: accounts 1:N requests  
نگهداری: تا حذف مالک طبق سیاست retention


#### `usage_events`

`id:uuid`، `workspace_id:uuid`، `request_id:uuid`، `input_tokens:bigint?`، `output_tokens:bigint?`، `cost_micros:bigint?`، `currency:text?`، `cost_kind:text`، `pricing_version:text?`، `created_at:timestamptz=now()`


قیود: PK id؛ FK(workspace_id,request_id) requests؛ UNIQUE request_id؛ CHECK cost_kind exact/estimated/unknown؛ CHECK counts>=0  
روابط: requests 1:0..1 usage_events  
نگهداری: پیشنهاد 12 ماه؛ داده مالی واقعی طبق قانون


#### `quota_buckets`

`id:uuid`، `workspace_id:uuid`، `key_id:uuid?`، `scope_ref:text`، `window_start:timestamptz`، `window_end:timestamptz`، `limit_micros:bigint`، `reserved_micros:bigint=0`، `spent_micros:bigint=0`


قیود: PK id؛ FK workspace+key؛ UNIQUE(workspace_id,scope_ref,window_start)؛ CHECK counters>=0  
روابط: workspaces 1:N quota_buckets  
نگهداری: پیشنهاد 90 روز


#### `quota_reservations`

`id:uuid`، `workspace_id:uuid`، `request_id:uuid`، `bucket_id:uuid`، `amount_micros:bigint`، `status:text`، `expires_at:timestamptz`


قیود: PK id؛ FK workspace+request؛ FK bucket با tenant match؛ UNIQUE(request_id,bucket_id)  
روابط: requests 1:N quota_reservations  
نگهداری: همراه ledger و reconciliation


#### `jobs`

`id:uuid`، `workspace_id:uuid`، `request_id:uuid`، `kind:text`، `status:text`، `attempt:int=0`، `lease_until:timestamptz?`، `result_ref:uuid?`، `error_code:text?`، `created_at:timestamptz=now()`


قیود: PK id؛ FK workspace+request؛ UNIQUE request_id؛ INDEX(status,lease_until)  
روابط: requests 1:0..1 jobs  
نگهداری: طبق فایل و ledger


#### `audit_events`

`id:uuid`، `workspace_id:uuid?`، `actor_id:uuid?`، `action:text`، `target_type:text`، `target_id:text?`، `request_id:uuid?`، `metadata:jsonb`، `created_at:timestamptz=now()`


قیود: PK id؛ INDEX(workspace_id,created_at)؛ append-only دسترسی اپلیکیشن  
روابط: actor/tenant nullable برای رخداد سیستم  
نگهداری: پیشنهاد 180 روز، بدون اسرار و متن پیام


#### `gpu_nodes`

`id:uuid`، `label:text`، `status:text`، `capabilities:jsonb`، `certificate_ref:text`، `last_seen_at:timestamptz?`، `enabled:bool=false`


قیود: PK id؛ UNIQUE certificate_ref؛ INDEX(status,last_seen_at)  
روابط: nodes 1:N job assignments آینده  
نگهداری: تا لغو نود


### تراکنش‌ها و migration

- ثبت کاربر و Workspace شخصی در یک transaction.
- اتصال: ذخیره secret ciphertext و metadata اتمیک؛ verify خارج transaction؛ update با optimistic lock/version یا status compare-and-set.
- کلید API: تولید تصادفی حداقل 256 بیت، prefix برای نمایش و HMAC-SHA256 با pepper خارج DB؛ digest unique، lookup constant-time در مرز مناسب؛ rotation با دوره grace صفر پیش‌فرض و audit.
- رزرو سهمیه: row lock روی bucketها به ترتیب ثابت، بررسی سقف و ثبت reservation اتمیک؛ پس از تکمیل reconcile مقدار واقعی؛ timeout/لغو هزینه واقعی را اگر معلوم نیست unknown نگه دارد. عملیات provider بیرون transaction؛ expiry/reaper برای رزرو رهاشده؛ ledger بدون duplicate.
- idempotency: namespace بر اساس workspace/user/operation، hash payload، تکرار همان payload نتیجه قبلی یا 409 in-progress، payload متفاوت 409.
- index برای history بر updated_at، usage بر started_at، API keys بر digest و user، job بر status/lease. cursor پایدار (timestamp,id)؛ limit پیش‌فرض 30، حداکثر 100.
- Alembic versioned، expand/contract برای تغییرات تولیدی، migration در staging و backup پیش از deploy؛ حذف ستون تنها پس از دوره سازگاری.
- Stage1: SQLite و schema قدیم نمونه‌اند؛ حفظ zip به‌عنوان baseline، import اختیاری با dry-run و count؛ password hash با rehash هنگام login در صورت سازگاری؛ session/key قدیم لغو؛ اتصال مجدد Provider به‌جای انتقال plaintext. هیچ داده واقعی در Git.
- backup روزانه رمزنگاری‌شده، نگهداری پیشنهادی 30 روز، restore drill؛ key backup جدا و تست recovery. اعداد با بودجه و سیاست حقوقی بازبینی شوند.


## ۸. قرارداد API

API کاربر و مدیریت از API توسعه‌دهندگان جداست: `/app/v1` و `/admin/v1` با cookie و CSRF؛ `/v1` با Bearer hub key. هیچ کلید upstream در پاسخ یا frontend بازگردانده نشود. `X-Request-ID` در همه پاسخ‌ها. OpenAPI از DTO واقعی تولید، نسخه قرارداد v1 پایدار، تغییر شکستن قرارداد در v2.


| Method / path | Auth | Request | Response | Error HTTP | Stage |
| --- | --- | --- | --- | --- | --- |
| POST `/auth/register` | public | email,password,locale | 201 user status pending | 400/409/429 | 1 |
| POST `/auth/verify` | public | one-time token | 204 | 400/410/429 | 1 |
| POST `/auth/login` | public | email,password; MFA if required | 200 session cookie or MFA challenge | 401/429 | 1 |
| POST `/auth/logout` | session+CSRF | current/all | 204 | 401/403 | 1 |
| POST `/auth/password/reset/request` | public | email | 202 generic | 429 | 1 |
| POST `/auth/password/reset/confirm` | public | token,new_password | 204 | 400/410/429 | 1 |
| GET `/app/v1/me` | session | — | user,workspace,roles | 401 | 1 |
| GET `/app/v1/sessions` | session | cursor,limit | sessions[] | 401 | 1 |
| DELETE `/app/v1/sessions/{id}` | session+CSRF | — | 204 | 401/404 | 1 |
| GET `/app/v1/providers` | session | capability,status | routes[],models[],eligibility | 401 | 2 |
| GET `/app/v1/connections` | session | cursor,limit | masked metadata[] | 401 | 2 |
| POST `/app/v1/connections` | session+CSRF | route_id,label,authorized_api_key | 201 masked account status | 401/403/422/429 | 2 |
| POST `/app/v1/connections/{id}/verify` | session+CSRF | — | 200 status,verified_at | 404/424/429/504 | 2 |
| PATCH `/app/v1/connections/{id}` | session+CSRF | label,default_for_route | 200 masked metadata | 404/409/422 | 2 |
| DELETE `/app/v1/connections/{id}` | session+CSRF | — | 204 | 404/409 | 2 |
| POST `/app/v1/oauth/{route}/start` | session+CSRF | — | authorization_url,expires_at | 403/422/503 | 6 |
| GET `/app/v1/oauth/{route}/callback` | state+session | code,state | 303 fixed internal redirect | 400/410/422 | 6 |
| POST `/app/v1/api-keys` | session+CSRF | name,scopes,model_ids,account_ids,expiry,limits | 201 key once,metadata | 403/409/422 | 3 |
| GET `/app/v1/api-keys` | session | cursor,limit | masked keys[] | 401 | 3 |
| DELETE `/app/v1/api-keys/{id}` | session+CSRF | — | 204 | 404 | 3 |
| POST `/app/v1/api-keys/{id}/rotate` | session+CSRF | grace_seconds (default 0) | 201 new key once | 404/409/422 | 3 |
| POST `/app/v1/conversations` | session+CSRF | title | 201 conversation | 422 | 3 |
| GET `/app/v1/conversations` | session | cursor,limit | items,next_cursor | 401 | 3 |
| GET `/app/v1/conversations/{id}/messages` | session | cursor,limit | items,next_cursor | 404 | 3 |
| PATCH `/app/v1/conversations/{id}` | session+CSRF | title,status | 200 metadata | 404/422 | 3 |
| DELETE `/app/v1/conversations/{id}` | session+CSRF | — | 204 | 404 | 3 |
| POST `/app/v1/conversations/{id}/messages` | session+CSRF | content,model,connection_id,stream | 200 message or SSE | 404/409/422/429/503 | 3 |
| POST `/app/v1/requests/{id}/cancel` | session+CSRF | — | 202 cancel requested | 404/409 | 3 |
| GET `/v1/models` | Bearer hub key (models:read) | — | OpenAI-like list | 401/403/429 | 3 |
| POST `/v1/chat/completions` | Bearer hub key (chat:write) | model,messages,stream,max_tokens; optional approved parameters | OpenAI-compatible subset JSON or SSE | 400/401/403/409/413/422/424/429/502/503/504 | 3 |
| GET `/app/v1/usage` | session | from,to,provider,cursor | usage rows,totals,cost_kind | 422/429 | 4 |
| GET `/app/v1/usage/export` | session | from,to | CSV or signed export job | 422/429 | 4 |
| GET `/admin/v1/overview` | admin+MFA | from,to,provider | aggregated metrics | 401/403/422 | 4 |
| GET `/admin/v1/users` | admin+MFA | cursor,limit,search | redacted users[] | 401/403 | 4 |
| PATCH `/admin/v1/users/{id}` | admin+MFA+CSRF | status,reason | 200 metadata | 403/404/409 | 4 |
| PATCH `/admin/v1/routes/{id}` | admin+MFA+CSRF | enabled,approval_ref,reason | 200 route | 403/409/422 | 4 |
| GET `/admin/v1/audit` | admin+MFA | cursor,limit,action | redacted events[] | 403 | 4 |
| POST `/app/v1/data/export` | session+CSRF | — | 202 job | 429 | 4 |
| DELETE `/app/v1/me` | session+CSRF+reauth | confirmation | 202 deletion | 401/409 | 4 |
| POST `/v1/files` | Bearer (files:write) | multipart file | 201 file id/status | 413/415/422/429 | 5 |
| POST `/v1/ocr` | Bearer (ocr:write) | file_id,language,model | 202 job | 404/422/429/503 | 5 |
| POST `/v1/images/generations` | Bearer (images:write) | model,prompt,parameters | 202 job (custom async extension) | 422/429/503 | 5 |
| GET `/v1/jobs/{id}` | Bearer (jobs:read) | — | status,result,error | 404/429 | 5 |
| POST `/v1/jobs/{id}/cancel` | Bearer (jobs:write) | — | 202 | 404/409 | 5 |
| POST `/v1/audio/transcriptions` | Bearer (audio:write) | file,model,language | 202 job extension | 413/415/422/429 | 8 |
| POST `/v1/audio/speech` | Bearer (audio:write) | input,model,voice | 202 job extension | 422/429/503 | 8 |
| POST `/v1/videos/generations` | Bearer (video:write) | model,prompt,file_ids | 202 job extension | 422/429/503 | 8 |
| GET `/health/live` | internal | — | 200 | 503 | 1 |
| GET `/health/ready` | internal | — | 200 readiness | 503 | 4 |



### نمونه قرارداد توسعه‌دهنده

```http
POST /v1/chat/completions
Authorization: Bearer <HUB_KEY>
Content-Type: application/json
Idempotency-Key: <unique-request-key>

{"model":"gemini/<approved-model-id>","messages":[{"role":"user","content":"سلام"}],"stream":false}
```

```json
{"id":"chatcmpl_example","object":"chat.completion","created":0,"model":"gemini/<approved-model-id>","choices":[{"index":0,"message":{"role":"assistant","content":"سلام"},"finish_reason":"stop"}],"usage":{"prompt_tokens":null,"completion_tokens":null,"total_tokens":null}}
```
نمونه صرفاً قرارداد است؛ `created` در اجرا timestamp واقعی، usage فقط در صورت گزارش معتبر یا به صورت unknown/حذف فیلد بر اساس تست SDK. SSE: Content-Type text/event-stream، chunkهای سازگار، پایان `[DONE]`، لغو ارتباط upstream و ثبت partial. اگر خطا پس از headers رخ داد event error مستند و پایان؛ retry خودکار پس از دریافت chunk ممنوع.

```json
{"error":{"message":"اتصال نیازمند بررسی مجدد است","type":"upstream_error","code":"upstream_auth_failed","param":null,"request_id":"example"}}
```

401: کلید Hub نامعتبر؛ 403: scope/role؛ 404: شیء غیرقابل دسترس؛ 409: conflict/connection needed؛ 413: حجم؛ 422: مدل/قابلیت/پارامتر؛ 424: upstream auth؛ 429: quota/rate (Retry-After اگر معلوم)؛ 502: upstream invalid؛ 503: route unavailable؛ 504: timeout. خطای خام upstream و secret حذف شود.

مدل API رسانه‌ای job-based است و به‌صراحت extension ماست؛ سازگاری کامل OpenAI برای media ادعا نمی‌شود. درخواست‌های فایل multipart و job دارای status و result signed URL. Webhook در مرحله بعد با HMAC timestamp و replay protection.


## ۹. امنیت و حریم خصوصی


| تهدید | مسیر سوءاستفاده | کنترل |
| --- | --- | --- |
| TH-01 | نشت کلید upstream یا Hub | SEC-002؛ جداسازی vault، redaction، rotation و least privilege |
| TH-02 | IDOR و نشت tenant | SEC-003؛ FK مرکب، policy، RLS و تست منفی |
| TH-03 | ربایش نشست، CSRF، brute-force | SEC-001؛ cookie امن، MFA، rate limit، challenge یک‌بارمصرف |
| TH-04 | SSRF/redirect و خروج secret | SEC-004؛ host allowlist ثابت، TLS، no arbitrary URL، egress filter |
| TH-05 | XSS و فایل مخرب | SEC-005؛ CSP، sanitize، upload quarantine، signed URL |
| TH-06 | سوءمصرف سهمیه و هزینه | FR-014؛ reservation اتمیک، RPM، concurrency و سقف سخت |
| TH-07 | شکستن مجوز یا تغییر سرویس وب | SEC-006؛ kill switch، review و عدم bypass؛ عدم اشتراک حساب |
| TH-08 | نشت prompt در لاگ و telemetry | FR-017؛ عدم ثبت محتوا به پیش‌فرض، redaction، audit |
| TH-09 | workflow مخرب و دسترسی GPU به فایل | FR-024؛ workflow allowlist، sandbox، no custom arbitrary nodes، محدودسازی شبکه |



### سیاست اجرایی

- password Argon2id با پارامتر benchmark؛ session opaque server-side، secure cookie، CSRF، MFA مدیر و احراز مجدد برای تغییر رمز/حذف/rotation حساس. rate limit IP+user، جلوگیری از enumeration، recovery token هش‌شده و یک‌بارمصرف.
- Provider credential فقط از مسیر مجاز؛ رمز حساب ثالث و کوکی خام دریافت/ذخیره نشود. KEK در secret manager جدا؛ DEK per secret/tenant مطابق طراحی AES-GCM و AAD شامل tenant/account/key version؛ rotation و audit بدون secret.
- همه دسترسی‌ها object-level + role؛ نقش پشتیبانی فقط متادیتا؛ مدیر امکان مشاهده plaintext prompt/credential ندارد؛ break-glass صرفاً با سیاست جدا و audit برای عملیات زیرساخت، نه UI.
- HTTPS، HSTS پس از بررسی دامنه، CSP، X-Content-Type-Options، frame-ancestors، CORS محدود، parameterized query، egress allowlist، منع redirect خارج allowlist، upload scan و file size limit.
- log و trace بدون محتوا/توکن؛ request_id، route، status، latency، cost_kind. داده confidential: پیام/فایل/ایمیل؛ secret: KEK/token/key. رضایت ارسال محتوا به provider و شرح privacy هر route؛ تاریخچه اختیاری در فاز بعد.
- پیشنهاد retention: گفتگو تا حذف کاربر، فایل job 30 روز پیش‌فرض، audit 180 روز، usage 12 ماه؛ حذف فیزیکی از storage و cache، backup طبق زمان نگهداری حذف شود. قوانین محل ارائه خدمت و شرایط Provider پیش از launch بررسی شود.
- OWASP ASVS و Top 10 به‌عنوان checklist، نه ادعای certification. قبل از انتشار pentest مجاز و review dependency/license.


## ۱۰. تجربه کاربری و Design System

هدف: محصول ممتاز و شکیل، نه قالب اداری بی‌رنگ. طراحی مستقل از backend، فارسی و انگلیسی، موبایل و دسکتاپ. پیشنهاد بصری (قابل بازبینی): dark graphite/navy با accent فیروزه‌ای و آبی الکتریکی، متن روشن، رنگ وضعیت semantic؛ تم روشن با سطح سفید گرم و کنتراست قوی. رنگ‌ها: `#0B1220` پس‌زمینه، `#121D30` سطح، `#1E2D45` مرز، `#22D3EE` accent، `#6366F1` secondary، `#F1F5F9` متن، `#94A3B8` متن فرعی. هشدار و موفقیت با آیکون و متن علاوه بر رنگ. فونت Vazirmatn فارسی و Inter/سیستم برای انگلیسی؛ grid 8px، radius 12–16px، shadow محدود.

### کتابخانه‌ها و رفتار

React + TypeScript + Vite، Tailwind، shadcn/ui با primitive دسترس‌پذیر، Lucide، TanStack Query/Table، React Hook Form + Zod، Recharts، GSAP + @gsap/react. GSAP برای ورود کارت‌ها، transition کوتاه sidebar، micro-interaction و عدد KPI؛ بدون scroll hijack، بدون انیمیشن در هر chunk SSE، cleanup با useGSAP، reduced motion. انیمیشن 120–300ms، transform/opacity، chart update ملایم. Component states: default/hover/focus/disabled/loading/empty/error.

### صفحات کاربر

| صفحه | چیدمان و اجزای اصلی |
|---|---|
| ورود/ثبت‌نام | دو ستون دسکتاپ، برند، فرم واضح، خطای inline، MFA/verify/recovery |
| داشبورد کاربر | کارت اتصال‌های فعال، مصرف، هزینه معلوم، آخرین گفتگوها و quick actions |
| Chat Workspace | sidebar گفتگو، header مدل/route/account و برچسب هزینه، پیام‌ها، composer sticky، markdown/code، stop/regenerate، فایل در مرحله ۵ |
| اتصال‌ها | کارت Provider، badge وضعیت واقعی، چند حساب، verify/disconnect، توضیح روش و هزینه؛ مسیر research فقط نمایش وضعیت |
| API Center | ساخت کلید wizard، نام، expiry، scope، allowlist، budget؛ نمایش یکباره با copy، جدول last used/revoke/rotate، snippet و docs |
| Usage | فیلتر تاریخ/model/key، نمودار درخواست و token، breakdown معلوم/نامعلوم، export |
| تنظیمات | پروفایل، locale، theme، دستگاه‌ها، MFA، حذف و export داده |

### داشبورد مدیر

Sidebar جمع‌شونده RTL، header جست‌وجو/بازه زمانی/health؛ KPI cards: کاربران فعال، درخواست‌ها، نرخ خطا، p95، هزینه معلوم، routeهای سالم. نمودار line درخواست و latency، stacked bar مصرف Provider، جدول health با last check، error categories، queue depth. منوی Users & Roles، Providers & Models، Route approval، API policies، Quotas، Usage، Audit، System health و Settings. تغییرات پرخطر modal تأیید با علت؛ جدول server-side pagination و filter؛ دکمه disable route فوری با audit، نه دسترسی به اسرار. شاخص‌های نمونه در طراحی UI باید با برچسب demo مشخص باشند؛ تولید metric ساختگی در محصول ممنوع.

موبایل 390px: sidebar به drawer، کارت‌ها یک ستون، composer ثابت، جدول با column priority و scroll محدود؛ 768px دو ستون و 1440px داشبورد سه/چهار ستونه. WCAG 2.2 AA هدف، focus visible، keyboard، aria labels، contrast و reduced motion. تست تصویری در هر breakpoint و هر دو زبان.


## ۱۱. کیفیت کد، CI/CD و استقرار


- Python typing + Ruff + mypy/pyright؛ TypeScript strict + ESLint/Prettier + runtime Zod
- Ports/adapters، domain بدون وابستگی به HTTP/DB، service layer، DTO، dependency injection، no dead code
- lockfile، pinned deps، Renovate/Dependabot و review license/SBOM



- pytest + async tests + HTTPX MockTransport + PostgreSQL/Redis integration
- Vitest + React Testing Library + Playwright + axe
- Contract suite per adapter + live opt-in smoke; load k6; security/restore drills



- format/lint → typecheck → unit → integration/contract → frontend build/E2E → dependency/SAST/container scan → staging → approved prod release



Branch strategy: main محافظت‌شده، feature branch و PR، review حداقل یک نفر در تیم؛ version SemVer و conventional commit، changelog، migration review. پوشش پیشنهادی هسته policy/vault/quota حداقل 85% branch و تمام مسیرهای منفی بحرانی؛ درصد به‌تنهایی معیار کافی نیست.

Dev: Windows/PowerShell یا WSL، Python محیط مجازی و Node نسخه LTS سازگار پس از بررسی؛ `uvicorn` و Vite محلی. Staging/Prod: یک Docker Compose project با non-root، frontend build داخل image برنامه همراه FastAPI/LiteLLM SDK، PostgreSQL و Redis داخلی و worker از همان image؛ object storage مرحله ۵؛ health/live و ready و timeout. TLS، log rotate، backup، metrics Prometheus/Grafana یا stack سبک، trace نمونه‌برداری بدون prompt. alert پیشنهادی: error rate>5% در 5 دقیقه، route failures، queue backlog، disk>80%، vault error. این آستانه‌ها پس از baseline تنظیم شوند.

GPU phase: Windows/WSL یا Linux با RTX4090، Ollama و ComfyUI در loopback/private network؛ agent outbound authenticated mTLS یا VPN مجاز، allowlist مدل و workflow، یک job سنگین همزمان پیش‌فرض، بررسی VRAM، timeout، cancellation و backpressure؛ مسیر public به GPU مستقیم ندارد. مدل‌ها و license وزن‌ها جدا بررسی شوند.

مخزن کد شامل source/test/docs؛ deployment-center فقط runbook و اسکریپت install/test/rollback پاکسازی‌شده پس از درخواست صریح. env واقعی، DB و key خارج Git. Domain و server این پروژه هنوز تعیین نشده؛ هیچ تغییر تولیدی انجام نشده است.


## ۱۲. برنامه آزمون و پذیرش

- Unit: policy، role، model mapping، quota math، crypto envelope، error normalization، parser SSE و idempotency.
- Integration: PostgreSQL واقعی تستی، Redis، migrations، race رزرو، revocation، transaction rollback، RLS و file ACL.
- Contract: برای هر Provider متن و stream، error 401/403/429/5xx/timeout، usage absent، cancel، unsupported capability و secret redaction؛ mock مستقل از شبکه.
- Live smoke: فقط حساب آزمایشی مجاز و بودجه محدود با تأیید؛ Gemini و DeepSeek هر یک یک چت غیرstream و SSE؛ ثبت request_id و latency بدون محتوا/secret.
- E2E: ثبت‌نام→verify→اتصال→چت→ساخت API key→SDK→usage→revoke؛ admin MFA و disable route؛ RTL/LTR و viewport.
- Security: cross-tenant IDs، CSRF، XSS، SSRF، key expiry، brute force، log leakage، quota race، upload و callback replay.
- Load: k6، mock upstream، 50 concurrent/20 rps پیشنهادی، 10 دقیقه؛ تفکیک latency upstream، SSE و overhead.
- Ops: restore backup، rollback release، worker crash/retry، DB down readiness و rotate KEK.

### جدول ردگیری


| Requirement | Test ID | Stage | تحویل |
| --- | --- | --- | --- |
| FR-001 | T-FR-001 | 1 | هسته هویت و زیرساخت |
| FR-002 | T-FR-002 | 1 | هسته هویت و زیرساخت |
| FR-003 | T-FR-003 | 1 | هسته هویت و زیرساخت |
| FR-004 | T-FR-004 | 2 | دو Provider اولیه |
| FR-005 | T-FR-005 | 2 | دو Provider اولیه |
| FR-006 | T-FR-006 | 2 | دو Provider اولیه |
| FR-007 | T-FR-007 | 2 | دو Provider اولیه |
| FR-008 | T-FR-008 | 2 | دو Provider اولیه |
| FR-009 | T-FR-009 | 2 | دو Provider اولیه |
| FR-010 | T-FR-010 | 3 | چت و API محصول |
| FR-011 | T-FR-011 | 3 | چت و API محصول |
| FR-012 | T-FR-012 | 3 | چت و API محصول |
| FR-013 | T-FR-013 | 3 | چت و API محصول |
| FR-014 | T-FR-014 | 3 | چت و API محصول |
| FR-015 | T-FR-015 | 3 | چت و API محصول |
| FR-016 | T-FR-016 | 4 | مدیریت و Production readiness |
| FR-017 | T-FR-017 | 4 | مدیریت و Production readiness |
| FR-018 | T-FR-018 | 5 | چندرسانه‌ای و فایل |
| FR-019 | T-FR-019 | 5 | چندرسانه‌ای و فایل |
| FR-020 | T-FR-020 | 5 | چندرسانه‌ای و فایل |
| FR-021 | T-FR-021 | 6 | افزودن Providerهای رسمی |
| FR-022 | T-FR-022 | 6 | افزودن Providerهای رسمی |
| FR-023 | T-FR-023 | 5 | چندرسانه‌ای و فایل |
| FR-024 | T-FR-024 | 7 | GPU محلی RTX4090 |
| FR-025 | T-FR-025 | 8 | صوت/ویدئو و توسعه تجاری |
| FR-026 | T-FR-026 | 4 | مدیریت و Production readiness |
| FR-027 | T-FR-027 | 8 | صوت/ویدئو و توسعه تجاری |
| FR-028 | T-FR-028 | 8 | صوت/ویدئو و توسعه تجاری |
| NFR-001 | T-NFR-001 | 4 | مدیریت و Production readiness |
| NFR-002 | T-NFR-002 | 3 | چت و API محصول |
| NFR-003 | T-NFR-003 | 4 | مدیریت و Production readiness |
| NFR-004 | T-NFR-004 | 4 | مدیریت و Production readiness |
| NFR-005 | T-NFR-005 | 4 | مدیریت و Production readiness |
| SEC-001 | T-SEC-001 | 1 | هسته هویت و زیرساخت |
| SEC-002 | T-SEC-002 | 3 | چت و API محصول |
| SEC-003 | T-SEC-003 | 1 | هسته هویت و زیرساخت |
| SEC-004 | T-SEC-004 | 2 | دو Provider اولیه |
| SEC-005 | T-SEC-005 | 5 | چندرسانه‌ای و فایل |
| SEC-006 | T-SEC-006 | 2 | دو Provider اولیه |
| DATA-001 | T-DATA-001 | 1 | هسته هویت و زیرساخت |
| OPS-001 | T-OPS-001 | 4 | مدیریت و Production readiness |



## ۱۳. ریسک‌ها

| ID | شدت | ریسک | راهکار | مالک |
| --- | --- | --- | --- | --- |
| R-01 | High | مجوز اتصال وب و بازعرضه API احراز نشده | مسیر پژوهشی غیرفعال؛ پذیرش MVP با رسمی مجاز؛ عدم وعده سهمیه وب | Product/Compliance |
| R-02 | High | تغییر ناگهانی API خصوصی/کلاینت غیررسمی | Adapter مستقل، feature flag، contract tests و kill switch | Backend |
| R-03 | High | هزینه واقعی و مصرف نامعلوم در بعضی routeها | برچسب unknown، quota درخواست، سقف هزینه و رضایت fallback | Product/Backend |
| R-04 | High | نشت credential یا cross-tenant | Vault، RLS، redaction، pentest مجاز و rotation | Security |
| R-05 | Medium | تراکم VRAM و خاموش بودن سیستم 4090 | صف، health، slot واحد اولیه، timeout و مدل سبک؛ عدم fallback پنهان | Ops |
| R-06 | Medium | پیچیدگی GSAP و افت کارایی RTL | motion tokens، useGSAP cleanup، reduced motion و performance budget | Frontend |
| R-07 | Medium | مجوز کتابخانه، مدل و workflow برای تجارت | SBOM و review مجوز هر release؛ مدل وزن‌دار جدا از مجوز کد | Compliance |
| R-08 | Medium | مهاجرت Stage1 و عدم دسترسی کلید قدیم | backup، import idempotent متادیتا، اتصال مجدد؛ عدم کپی secret plaintext | Backend |
| R-09 | Medium | محدودیت منطقه‌ای/دسترسی provider | نمایش availability، اتصال مجاز و عدم دور زدن محدودیت جغرافیایی | Product |



## ۱۴. استیج‌بندی و تحویل

| Stage | عنوان | خروجی | الزامات |
|---|---|---|---|
| 1 | هسته هویت و زیرساخت | PostgreSQL، migration، workspace، ثبت‌نام و امنیت پایه؛ بسته نصب یک‌مرحله‌ای، wizard، بررسی مجوز و lockfile | FR-001, FR-002, FR-003, SEC-001, SEC-003, DATA-001, FR-029, FR-038, FR-040, FR-043, NFR-006 |
| 2 | دو Provider اولیه | Registry، دو Adapter رسمی قابل آزمون، گزارش امکان Web route و gate، اتصال و vault؛ LiteLLM SDK in-process، contract و تست جداسازی | FR-004, FR-005, FR-006, FR-007, FR-008, FR-009, SEC-004, SEC-006, FR-030, FR-031, FR-032, FR-039 |
| 3 | چت و API محصول | React shell، SSE، API keys scoped، quota، history و SDK contract | FR-010, FR-011, FR-012, FR-013, FR-014, FR-015, NFR-002, SEC-002, FR-033, FR-034, FR-035 |
| 4 | مدیریت و Production readiness | داشبورد، audit، export/delete، monitoring، load/security/restore؛ پایلوت؛ backup/update/rollback، tracing داخلی | FR-016, FR-017, FR-026, NFR-001, NFR-003, NFR-004, NFR-005, OPS-001, FR-036, FR-041, FR-044, OPS-002 |
| 5 | چندرسانه‌ای و فایل | jobs، vision/OCR، تصویر و object storage؛ profile رسانه اختیاری | FR-018, FR-019, FR-020, FR-023, SEC-005, FR-042 |
| 6 | گسترش Providerها و APIهای رسمی | Backlog تحقیقاتی، افزودن مستقل مسیرهای وب مجاز؛ OpenRouter نخستین API رسمی جدید سپس OpenAI و سایرین | FR-021, FR-022, FR-037 |
| 7 | GPU محلی RTX4090 | Ollama، ComfyUI، node خصوصی و queue | FR-024 |
| 8 | صوت/ویدئو و توسعه تجاری | ASR/TTS، video، compare، پلن و پرداخت پس از تصمیم؛ Workflow و اجزای UI مجاز | FR-025, FR-027, FR-028, FR-045 |



پایان مرحله ۴، MVP دو Provider با مسیر رسمی معتبر، Web route فقط در صورت عبور از Gate، پنل کاربر/مدیر و API حرفه‌ای. Stage 1 این سند مرحله بازسازی پایه محصول است و با Stage1 v0.1.0 نمونه قبلی اشتباه نشود. تخمین زمانی و هزینه پس از تعیین ظرفیت تیم، دامنه، مجوز route و برآورد تسک‌ها توسط StagePlanner.


### Definition of Done

- هر Must مرحله با test ID و شواهد اجرا شده، نه صرفاً فایل موجود.
- lint/typecheck/unit/integration/contract/E2E/build/scan موفق؛ تست زنده فقط با حساب مجاز.
- هیچ secret/PII واقعی در Git/log/artifacts؛ review امنیت و license.
- مهاجرت و rollback/restore در staging؛ health و alert و runbook.
- رابط RTL/LTR responsive، reduced motion، دسترس‌پذیری و screenshot review.
- مستندات OpenAPI، README، changelog، release tag و PR؛ محدودیت‌های باقی‌مانده ثبت شود.
- Web route فقط پس از مجوز معتبر، تست و تأیید مستقل؛ بدون مدرک، disabled.



## ۱۵. منابع بررسی‌شده نسخه مبنا


- گفتگوی حاضر: تعریف محصول، سه گروه Provider، اولویت Gemini و DeepSeek، رابط React/GSAP و پنل مدیر
- AI-Hub-Gateway-Stage1-v0.1.0.zip؛ فهرست فایل‌ها، app/main.py، README و ROADMAP خوانده شدند؛ تست مجدد اجرا نشده است
- Gemini-API؛ کاندید ادغام مشروط، هنوز وابستگی تأییدشده نیست — https://github.com/HanaokaYuzu/Gemini-API
- aiodeepseek؛ کلاینت API خصوصی، مرجع تحقیق — https://github.com/boykopovar/aiodeepseek
- Gemini API، سهمیه و هزینه — https://ai.google.dev/gemini-api/docs/pricing
- DeepSeek API رسمی — https://api-docs.deepseek.com/
- شرایط استفاده DeepSeek — https://cdn.deepseek.com/policies/en-US/deepseek-terms-of-use.html
- OpenRouter PKCE — https://openrouter.ai/docs/api/api-reference/o-auth/exchange-auth-code-for-api-key
- GSAP — https://github.com/greensock/gsap
- shadcn/ui charts — https://ui.shadcn.com/docs/components/base/chart
- Ollama — https://github.com/ollama/ollama
- ComfyUI — https://github.com/Comfy-Org/ComfyUI



محدودیت شواهد: تنها گفتگوی حاضر و فایل نمونه در دسترس بررسی شد؛ ادعای خواندن تمام چت‌های Project، تست زنده Provider، بررسی کامل license یا استقرار وجود ندارد. این سند مبنای برنامه‌ریزی و توسعه است، نه محصول نهایی پیاده‌سازی‌شده.


## ۱۶. بازطراحی نسخه ۴ — قواعد حاکم بر کل سند
این بخش در صورت تعارض بر نسخه مبنا مقدم است. شناسه‌های قبلی FR/NFR/SEC حفظ شده‌اند. نمونه Stage 1 آرشیو می‌شود و داده واقعی تنها با migration آزمایشی منتقل می‌شود. یک Monorepo، یک release و یک محصول مستقل؛ Postgres و Redis زیرساخت‌اند و Ollama/ComfyUI سرویس inference اختیاری خارجی هستند. G4F در runtime ممنوع است؛ LiteLLM SDK و اجزای دیگر در صورت تأیید مجوز و سازگاری مجاز هستند. کلاینت رسمی یا کتابخانه عمومی مجاز پس از بررسی license و lockfile استفاده می‌شود. 

### انتخاب کتابخانه‌ها (پیشنهاد مهندسی، نه نسخه نهایی قفل‌شده)
| حوزه | انتخاب | دلیل | جایگزین/مرجع غیر اجرایی |
|---|---|---|---|
| Backend | FastAPI, Pydantic, HTTPX, AnyIO | async، اعتبارسنجی و HTTP pool | aiohttp برای نیاز اثبات‌شده |
| DB | PostgreSQL, SQLAlchemy Async, asyncpg, Alembic | تراکنش و migration | SQLite فقط توسعه نمونه |
| Identity | Authlib, argon2-cffi, cryptography | OAuth استاندارد و primitives امن | بدون پیاده‌سازی crypto دستی |
| Frontend | React, Vite, TS strict, Tailwind, shadcn/ui, Radix | رابط اختصاصی، accessibility | اجزای LibreChat/Open WebUI فقط پس از تأیید مجوز و سازگاری |
| UI داده | TanStack Query/Table/Virtual, React Hook Form, Zod, Recharts, Lucide | جدول، فرم، نمودار، validation | بدون داشبورد آماده |
| Motion | GSAP + useGSAP | انیمیشن هدفمند و cleanup | CSS برای micro-interactions |
| Jobs | Taskiq + Redis، transactional outbox | پردازش طولانی و idempotency | Celery در صورت نیاز مستند |
| Streaming | Starlette SSE / sse-starlette | backpressure و cancellation | WebSocket فقط دوطرفه |
| Testing | pytest, respx, Vitest, Playwright, axe, k6 | contract و regression | mock قبل از live |
| Media | Pillow, FFmpeg, faster-whisper, Docling/PaddleOCR | پردازش تخصصی، worker مجزا | ارزیابی دقت فارسی و مجوز |
| Observability | OpenTelemetry, Prometheus, structured logs | metrics و tracing بدون اسرار | Grafana اختیاری، نه پنل اصلی |
| Local | Ollama, ComfyUI | Adapter محلی با agent خصوصی | عدم انتشار مستقیم پورت |

### منابع معماری و ریپوها
G4F فقط مرجع تحقیقاتی؛ LiteLLM SDK منتخب؛ سایر اجزا پس از review مجاز؛ جدول ادغام نسخه ۴ مرجع تصمیم است. کتابخانه‌های پیشنهادی: https://github.com/fastapi/fastapi ، https://github.com/encode/httpx ، https://github.com/lepture/authlib ، https://github.com/sqlalchemy/sqlalchemy ، https://github.com/shadcn-ui/ui ، https://github.com/greensock/GSAP ، https://github.com/taskiq-python/taskiq ، https://github.com/googleapis/python-genai ، https://github.com/openai/openai-python ، https://github.com/ollama/ollama ، https://github.com/Comfy-Org/ComfyUI . متادیتای ۹ مخزن در این نوبت بررسی شد؛ نسخه، license و سازگاری دقیق باید در Stage 1 تأیید شوند.

### مرز ماژول‌ها و جریان اجرا
`apps/api` → identity/policy → gateway → registry/router → adapter → upstream مجاز. `apps/web` تنها API داخلی را فراخوانی می‌کند. `apps/worker` jobهای طولانی را از outbox دریافت می‌کند. `apps/gpu-agent` فقط outbound private channel؛ `packages/contracts` شامل OpenAPI/JSON Schema و client generated؛ `research/catalog` خارج runtime؛ `infra` شامل compose و migration. هیچ UI یا adapter مستقیماً به vault یا DB دیگر ماژول‌ها دسترسی ندارد. secret فقط از broker محدود و در حافظه زمان درخواست قابل دسترسی است.

قرارداد Adapter: manifest(), async validate_connection(), async discover_models(), async stream(request, context) → AsyncIterator[Event]، async submit_job(), async poll_job(), async cancel_job(), async health(). قابلیت‌های غیرپشتیبانی با CAPABILITY_UNSUPPORTED رد شوند. Context فقط tenant/account/route scoped و secret handle دارد. Adapter حق انتخاب حساب دیگر یا تغییر quota را ندارد. رویدادها request_id/seq/type/payload دارند؛ serializer عمومی مستقل است. 

### مسیریابی و سیاست هزینه
۱) احراز هویت و scope؛ ۲) resolve canonical ID؛ ۳) انتخاب route مجاز، مالک حساب و modality؛ ۴) بررسی سلامت و بودجه؛ ۵) reserve سهمیه اتمیک؛ ۶) اجرای async؛ ۷) settle/release و audit. fallback تنها بین مسیرهای مجاز با رضایت صریح کاربر و قبل از خروجی؛ مسیر گران‌تر و انتقال فایل به Provider دیگر نیاز به رضایت روشن دارد. خطای 429 به همان کاربر گزارش و Retry-After رعایت شود؛ گردش حساب برای عبور سهمیه ممنوع. تعرفه و quota نامعلوم با unknown نشان داده شود نه صفر. 

### چرخه بانک Provider
research_only → reviewed → tested → approved → enabled؛ stale/suspended/rejected/disabled قابل بازبینی. منبع، مدل، alias، تاریخ snapshot، مجوز استفاده و بازعرضه و تست مستقل ثبت می‌شوند. مدل‌های پویا صرفاً از API/manifest مجاز کشف می‌شوند. بانک همراه این بسته جزئی است و هیچ Provider صرف حضور در G4F فعال نمی‌شود. Gemini و DeepSeek در اولویت بررسی وب؛ تا اثبات مجوز، مسیر API رسمی با حساب اختصاصی و سهمیه مجاز مسیر عملی MVP است. سپس Providerهای وب مجاز، OpenRouter و OpenAI و دیگر APIها، سپس Ollama/ComfyUI. 

### طراحی UX نسخه ۴
Design tokens در CSS variables: سرمه‌ای عمیق، فیروزه‌ای و آبی، تم روشن و تیره، contrast AA، Vazirmatn و font fallback. Sidebar جمع‌شونده، command palette، breadcrumb، کارت KPI، نمودار واقعی، data table با filter/sort/pagination/export، skeleton، empty/error/retry states و toast قابل دسترس. کاربر: Chat، Studio، Connections، Models، API Keys، Usage، Settings. مدیر: Overview، Users/Workspaces، Provider Catalog/Reviews، Health، API usage، Quotas، Jobs، Audit، Policies؛ اطلاعات حساس مخفی. GSAP فقط transition و ورود عناصر و chart reveal؛ prefers-reduced-motion و cleanup اجباری، بدون انیمیشن مزاحم خواندن. تست 390/768/1440 و RTL/LTR، keyboard و focus management. هیچ آمار ساختگی در محصول.

### الزامات تکمیلی نسخه ۴
| ID | عنوان | مرحله | معیار پذیرش |
|---|---|---|---|
| FR-029 | استقلال از G4F و محصول یکپارچه؛ LiteLLM و اجزای مجاز قابل استفاده؛ یک مخزن و release. | 1 | CI وابستگی مستقیم و transitive G4F را در lockfile/SBOM رد کند؛ build و نصب یکپارچه موفق شود. |
| FR-030 | بانک مدل canonical و alias؛ مدل، شناسه upstream، route و alias جدا؛ شناسه canonical پایدار، تاریخ کشف، provenance و قابلیت ثبت شود. | 2 | دو route برای یک مدل بدون تداخل ثبت شوند؛ alias مبهم رد شود؛ رکورد تأییدنشده در models عمومی نمایش داده نشود. |
| FR-031 | کشف مدل و قابلیت؛ کشف از endpoint یا manifest مجاز با TTL؛ ثبت snapshot و diff؛ حذف upstream موجب غیرفعال‌سازی کنترل‌شده شود. | 2 | mock تغییر مدل، منقضی شدن snapshot و خطای discovery را پوشش دهد؛ آخرین داده با برچسب stale نمایش داده شود. |
| FR-032 | گیت تحقیق و onboarding Provider؛ وارد کردن بانک G4F صرفاً research؛ بازبینی مجوز اتصال، بازعرضه، منبع و تست پیش از فعال‌سازی. | 2 | رکورد research_only حتی با admin request بدون evidence و تایید مستقل route نشود. |
| FR-033 | مسیریابی سیاست‌محور؛ فیلتر مالکیت، مجوز، scope، modality، بودجه و سلامت؛ امتیازدهی قابل توضیح؛ انتخاب حساب مشخص و عدم گردش حساب برای دورزدن سهمیه. | 3 | mock route نامجاز، حساب tenant دیگر و fallback پولی بدون رضایت رد شوند؛ دلیل انتخاب ثبت شود. |
| FR-034 | مقاومت و کنترل جریان؛ timeout، circuit breaker، cancellation، bounded queue و retry محدود برای خطای گذرا قبل از اولین chunk؛ 429 با Retry-After و عدم دور زدن. | 3 | با fault injection breaker باز شود، پس از cooldown probe کنترل‌شده انجام شود؛ بعد از اولین chunk retry نشود. |
| FR-035 | پروتکل رویداد مشترک؛ eventهای start، delta، usage، error، done و media/job با sequence؛ serializer سازگار OpenAI جدا از adapter. | 3 | mock متن و خطا و لغو به خروجی معتبر SSE تبدیل شوند؛ upstream payload حساس به client منتقل نشود. |
| FR-036 | مدیریت Provider از داشبورد؛ نمایش حساب‌ها به صورت metadata، سلامت، قابلیت، قیمت با provenance، وضعیت research/approved/disabled و kill switch؛ بدون نمایش اسرار. | 4 | اپراتور secret نبیند؛ kill switch درخواست جدید را رد کند؛ تغییر وضعیت audit شود. |
| FR-037 | افزودن تدریجی کل بانک؛ پس از MVP هر کاندیدا در یک PR با manifest و contract tests و review مستقل؛ OpenRouter نخستین API رسمی جدید. | 6 | افزودن mock adapter بدون تغییر هسته؛ هر Provider فقط با قبولی گیت enabled شود؛ موارد غیرمجاز disabled یا rejected بمانند. |

### دیکشنری داده تکمیلی

#### canonical_models
`id` uuid NOT NULL, `slug` text NOT NULL, `display_name` text NOT NULL, `modality` jsonb NOT NULL, `created_at` timestamptz NOT NULL

PK id؛ UNIQUE slug

#### model_aliases
`id` uuid NOT NULL, `canonical_model_id` uuid NOT NULL, `alias` text NOT NULL, `namespace` text NOT NULL

PK id؛ UNIQUE(namespace,alias)؛ canonical_model_id → canonical_models.id

#### catalog_observations
`id` uuid NOT NULL, `provider_id` uuid NOT NULL, `upstream_model_id` text NOT NULL, `canonical_model_id` uuid NULL, `source_ref` text NOT NULL, `observed_at` timestamptz NOT NULL, `status` text NOT NULL, `capabilities` jsonb NOT NULL

PK id؛ INDEX(provider_id,observed_at)؛ CHECK status in research_only,verified,stale,rejected؛ provider_id → providers.id؛ canonical_model_id → canonical_models.id

#### provider_reviews
`id` uuid NOT NULL, `provider_id` uuid NOT NULL, `route_id` uuid NULL, `reviewer_id` uuid NOT NULL, `evidence_ref` text NOT NULL, `decision` text NOT NULL, `reviewed_at` timestamptz NOT NULL, `expires_at` timestamptz NULL

PK id؛ INDEX(provider_id,reviewed_at)؛ CHECK decision in approved,rejected,pending؛ provider_id → providers.id؛ route_id → provider_routes.id؛ reviewer_id → users.id

### قرارداد API تکمیلی
| Method | Path | Input | Output |
|---|---|---|---|
| GET | `/admin/catalog/observations` | cursor,provider,status | 200 paginated observations |
| POST | `/admin/catalog/discovery` | provider_id | 202 job |
| POST | `/admin/providers/{id}/reviews` | route_id,evidence_ref,decision,expiry | 201 review |
| POST | `/admin/providers/{id}/disable` | reason | 204 disabled |
| GET | `/admin/routing/health` | provider,cursor | 200 health metadata |

### استیج‌ها و ردگیری افزوده
- Stage 1: هسته هویت و زیرساخت — PostgreSQL، migration، workspace، ثبت‌نام و امنیت پایه — FR-001, FR-002, FR-003, SEC-001, SEC-003, DATA-001, FR-029.
- Stage 2: دو Provider اولیه — Registry، دو Adapter رسمی قابل آزمون، گزارش امکان Web route و gate، اتصال و vault — FR-004, FR-005, FR-006, FR-007, FR-008, FR-009, SEC-004, SEC-006, FR-030, FR-031, FR-032.
- Stage 3: چت و API محصول — React shell، SSE، API keys scoped، quota، history و SDK contract — FR-010, FR-011, FR-012, FR-013, FR-014, FR-015, NFR-002, SEC-002, FR-033, FR-034, FR-035.
- Stage 4: مدیریت و Production readiness — داشبورد، audit، export/delete، monitoring، load/security/restore؛ پایلوت — FR-016, FR-017, FR-026, NFR-001, NFR-003, NFR-004, NFR-005, OPS-001, FR-036.
- Stage 5: چندرسانه‌ای و فایل — jobs، vision/OCR، تصویر و object storage — FR-018, FR-019, FR-020, FR-023, SEC-005.
- Stage 6: گسترش Providerها و APIهای رسمی — Backlog تحقیقاتی، افزودن مستقل مسیرهای وب مجاز؛ OpenRouter نخستین API رسمی جدید سپس OpenAI و سایرین — FR-021, FR-022, FR-037.
- Stage 7: GPU محلی RTX4090 — Ollama، ComfyUI، node خصوصی و queue — FR-024.
- Stage 8: صوت/ویدئو و توسعه تجاری — ASR/TTS، video، compare، پلن و پرداخت پس از تصمیم — FR-025, FR-027, FR-028.

برای هر FR جدید تست T-FR با همان شناسه و artifact گزارش CI لازم است. هیچ مرحله‌ای در این سند انجام‌شده محسوب نمی‌شود. ProposalMaker در این نوبت در فهرست افزونه‌های قابل استفاده نبود؛ قالب از قرارداد نسخه پیشین حفظ شده است. همه چت‌های پروژه بازخوانی نشده‌اند؛ مبنا گفتگوی حاضر، پروپوزال قبلی و فایل‌های تحقیقاتی موجود است. هیچ مخزن یا سرور تغییر نکرده است.


## ۱۷. بسته‌بندی یکپارچه V4 و استفاده مجدد از کتابخانه‌ها

### قرارداد استقرار (طرح، نه فایل اجرایی تحویل‌شده)

| سرویس | image و نقش | اجرا | شبکه/داده |
|---|---|---|---|
| app | image اختصاصی `aihub:<release>`؛ build چندمرحله‌ای Node → static React و Python/FastAPI + LiteLLM SDK | پایه | تنها پورت app؛ در prod پشت reverse proxy/TLS |
| worker | همان image app، command متفاوت Taskiq | پایه پس از نیاز jobs | internal؛ job queue Redis، بدون public port |
| db | PostgreSQL نسخه/digest قفل‌شده | پایه | volume pgdata، بدون publish |
| redis | Redis نسخه/digest قفل‌شده | پایه | internal؛ cache/rate/queue؛ نه منبع ledger |
| migrate | همان image app، اجرای Alembic با قفل migration | job یک‌بار | فقط internal؛ شکست مانع readiness |
| media | ابزارهای OCR/FFmpeg و پردازش سنگین با image اختیاری | profile media | فایل private و ACL؛ محدودیت CPU/RAM |
| observability | Langfuse SDK در صورت انتخاب و backend کامل اختیاری با وابستگی‌های خودش | profile obs، خاموش پیش‌فرض | فقط internal و داده redacted؛ هیچ الزام برای core |
| routing-alt | Portkey فقط در صورت benchmark و review، جایگزین transport منتخب | profile اختیاری بعدی | internal، auth و budget مشترک؛ نه زنجیره retry دوم |
| gpu | Ollama و ComfyUI + agent | profile روی میزبان دارای GPU | اتصال خصوصی، بدون port عمومی؛ اگر میزبان جداست نصب همان بسته روی آن الزامی است |

بسته پایه فقط یک image اختصاصی app با frontend build و تمام کتابخانه‌های Python لازم دارد. استفاده از همان image برای migration و worker باعث عدم نیاز به build یا clone جداگانه می‌شود. DB و Redis از imageهای رسمی مدیریت‌شده با Compose می‌آیند. `compose.yml` واحد و فایل‌های include/profile نسخه‌دار (در صورت نیاز) در همان بسته قرار می‌گیرند. هیچ clone/install دستی LiteLLM، LibreChat، Langfuse یا سایر ریپوها لازم نیست. یک آدرس و یک UI؛ داشبورد خارجی اختیاری مستقیماً publish نشود.

### تجربه نصب مورد انتظار

- پیش‌نیاز: Docker Engine + Compose v2 روی Linux یا Docker Desktop روی Windows؛ شبکه برای دریافت image یا بسته image آفلاین؛ فضای کافی.
- فرمان پیشنهادی پس از ساخت محصول: `bash install.sh` در Linux یا `powershell -File .\install.ps1` در Windows. این فایل‌ها در استیج ۱ نوشته و تست می‌شوند و در این بسته پروپوزال وجود اجرایی ندارند.
- installer: preflight نسخه، پورت آزاد و دیسک؛ ثبت release؛ تولید secret/KEK فقط در نصب اول با دسترسی محدود؛ pull imageهای pin‌شده؛ migration با lock؛ `docker compose up -d --wait` با healthcheck؛ نمایش آدرس و نتیجه تست. اجرای مجدد بدون حذف volume یا تغییر secret.
- wizard: دسترسی اولیه loopback یا bootstrap token یک‌بارمصرف؛ ساخت مدیر بدون رمز ثابت، MFA، تنظیم زبان و SMTP/سیاست ثبت‌نام؛ بعد از موفقیت بسته شود.
- upgrade: backup رمزنگاری‌شده DB و KEK جداگانه و فایل‌ها، بررسی سازگاری schema، pull release، migrate، health؛ در شکست rollback image فقط در schema سازگار؛ در غیر این صورت restore تأییدشده با توقف writer.
- uninstall: توقف و حذف containerها، حفظ volume پیش‌فرض؛ حذف داده فقط با تأیید جداگانه. هیچ تغییر خودکار DNS/firewall یا دسترسی privileged.
- هدف اولیه منابع (فرض قابل اندازه‌گیری، نه benchmark): 4 vCPU، 8GB RAM و 30GB دیسک برای base بدون مدل محلی؛ ظرفیت واقعی با تست تعیین شود. GPU/model weights و profileهای سنگین جداگانه برآورد می‌شوند.

### ماتریس ادغام و مجوز

| پروژه | branch مشاهده‌شده | روش استفاده | گیت |
|---|---|---|---|
| [LiteLLM](https://github.com/BerriAI/litellm) | `main` | base / SDK Python | منتخب برای مسیر رسمی؛ بررسی مجوز بخش استفاده‌شده و pin |
| [Portkey](https://github.com/Portkey-AI/gateway) | `main` | optional / alternative | MIT در فایل بررسی‌شده؛ نه Gateway دوم اجباری |
| [LibreChat](https://github.com/LibreChat-AI/LibreChat) | `main` | selective components | بررسی license فایل/نسخه، وابستگی و attribution |
| [Open WebUI](https://github.com/open-webui/open-webui) | `main` | conditional components | محدودیت branding؛ بررسی قبل از ادغام |
| [LobeHub](https://github.com/lobehub/lobehub) | `canary` | conditional components | مجوز تجاری برای برخی آثار مشتق؛ پیش‌فرض مرجع |
| [Dify](https://github.com/langgenius/dify) | `main` | conditional future workflow | شروط اضافی چندمستاجری؛ نیازمند بررسی/مجوز مناسب |
| [Langfuse](https://github.com/langfuse/langfuse) | `main` | optional telemetry | SDK انتخابی؛ self-host کامل نیازمند سرویس‌های بیشتر؛ پیش‌فرض خاموش |
| [Gemini-API](https://github.com/HanaokaYuzu/Gemini-API) | `master` | gated research adapter | مجوز اتصال وب و بازعرضه و امنیت هنوز تأیید نشده |
| [aiodeepseek](https://github.com/boykopovar/aiodeepseek) | `main` | gated research adapter | مجوز اتصال وب و بازعرضه و امنیت هنوز تأیید نشده |

G4F در این جدول عمداً وابستگی نیست. بانک آن صرفاً research و جزئی است. برای تمام اجزای منتخب، commit/digest، SBOM، license و notices، compatibility matrix، vulnerability scan، نگهدارنده و kill switch ثبت شود. LibreChat اجزای مجاز و سازگار؛ Open WebUI و LobeHub و Dify محدودیت‌های اضافی دارند و در صورت عدم تأیید مجوز، پیاده‌سازی مستقل یا جایگزین مجاز انجام می‌شود. Langfuse کامل سرویس‌های بیشتری مانند ClickHouse و blob storage می‌خواهد و برای نصب پایه اجباری نیست. مستندات: https://docs.docker.com/compose/ ، https://www.litellm.ai/about ، https://github.com/open-webui/docs/blob/main/docs/license.mdx ، https://github.com/lobehub/lobehub/blob/canary/LICENSE ، https://github.com/langgenius/dify ، https://langfuse.com/self-hosting .

### مسیر داده و جلوگیری از سیستم‌های موازی

`Client → Hub auth/scope → ownership & entitlement → budget reserve → route selection → LiteLLM SDK (یا adapter مستقیم) → provider → normalize → SSE/response → Hub ledger settle → redacted trace`

LiteLLM هیچ کلید Hub را اعتبارسنجی نمی‌کند؛ Hub مسئول tenancy است. اعتبارنامه upstream صریحاً per-request به wrapper ارسال می‌شود؛ عدم استفاده از env/global مشترک برای حساب کاربر. streaming، لغو و retry فقط با بودجه و policy واحد؛ پس از نخستین chunk retry ممنوع؛ مدل و route واقعی در usage ثبت شوند؛ هزینه نامعلوم به صورت unknown، نه صفر. Portkey گزینه جایگزین transport است و نباید policy، fallback و حسابداری موازی اضافه کند. Langfuse منبع مالی نیست. UI واردشده به هیچ auth/DB مستقلی متصل نمی‌شود.

### الزام‌های جدید و اصلاح‌شده (همسان با JSON)

| شناسه | اولویت/مرحله | الزام | معیار پذیرش | آزمون |
|---|---|---|---|---|
| FR-007 | Must / 2 | اتصال Gemini رسمی — Adapter Gemini رسمی با LiteLLM SDK یا Google GenAI مستقیم در صورت نیاز؛ verify credential، مدل/قابلیت و mapping خطا؛ free tier در صورت صلاحیت. | با کلید آزمایشی مجاز یک پاسخ زنده و SSE موفق؛ کلید نامعتبر upstream_auth_failed؛ کلید دیگر tenant استفاده نشود | T-FR-007 |
| FR-008 | Must / 2 | اتصال DeepSeek رسمی — Adapter DeepSeek رسمی با LiteLLM SDK یا HTTPX Async مستقیم؛ مدل‌ها از مستندات/فهرست مجاز؛ ثبت usage و finish_reason. | چت و SSE زنده با حساب آزمایشی؛ 429 و timeout کد استاندارد بگیرند؛ مصرف ناموجود unknown ثبت شود | T-FR-008 |
| FR-029 | Must / 1 | استقلال از G4F و محصول یکپارچه — یک مخزن، یک release، یک سیستم حساب و UI؛ استفاده از LiteLLM و سایر اجزای مجاز؛ فقط G4F runtime ممنوع. | SBOM و lockfile فاقد G4F مستقیم یا transitive؛ build از monorepo و نصب پایه بدون نصب دستی پروژه ثالث موفق. | T-FR-029 |
| FR-034 | Must / 3 | مقاومت و کنترل جریان — timeout، circuit breaker، cancellation، bounded queue و retry محدود برای خطای گذرا قبل از اولین chunk؛ 429 با Retry-After و عدم دور زدن. مالک واحد retry: Hub؛ retry داخلی SDK غیرفعال یا محدود به همان بودجه؛ Portkey در صورت انتخاب جایگزین transport می‌شود، نه لایه retry دوم. | با fault injection breaker باز شود، پس از cooldown probe کنترل‌شده انجام شود؛ بعد از اولین chunk retry نشود. | T-FR-034 |
| FR-038 | Must / 1 | نصب یک‌مرحله‌ای Docker — نصب با install.sh یا install.ps1؛ preflight Docker/Compose، فضای دیسک و پورت؛ تولید اسرار در نخستین اجرا، pull image نسخه‌دار، migration و health؛ بدون نصب Python/Node/DB دستی. | روی میزبان تمیز Linux و Windows Docker Desktop با یک فرمان، صفحه wizard و readiness در دسترس؛ اجرای دوباره داده یا کلید را بازنویسی نکند. | T-FR-038 |
| FR-039 | Must / 2 | ادغام LiteLLM SDK — Wrapper async داخل app؛ دریافت credential متعلق به request از vault، normalize، timeout و telemetry؛ API عمومی و ledger مالکیت Hub؛ بدون proxy مستقل. | mock و live مجاز Gemini/DeepSeek؛ همزمانی دو tenant بدون نشت credential؛ retry دوبل و fallback بدون رضایت رخ ندهد. | T-FR-039 |
| FR-040 | Must / 1 | Wizard راه‌اندازی — bootstrap یکبارمصرف محدود به loopback یا token کوتاه‌عمر؛ ساخت اولین مدیر با MFA و تنظیم ثبت‌نام، زبان، اتصال؛ پس از پایان قفل شود. | از نصب تازه مدیر ساخته شود؛ درخواست bootstrap دوم و دسترسی غیرمجاز رد شوند؛ هیچ رمز پیش‌فرض مشترک نباشد. | T-FR-040 |
| FR-041 | Must / 4 | ارتقا و پشتیبان‌گیری یکپارچه — اسکریپت update/backup/restore/rollback با snapshot DB و metadata، نسخه image، migration سازگار و گزارش بدون اسرار. | upgrade آزمایشی از نسخه قبل، rollback با حفظ داده در حالت سازگار؛ restore در محیط جدا، کلید ثابت و داده قابل خواندن. | T-FR-041 |
| FR-042 | Should / 5 | پروفایل‌های اختیاری — base مستقل؛ media و observability فقط با flag؛ Langfuse یا Portkey در صورت تصویب به صورت داخلی، بدون نصب دستی؛ GPU روی میزبان دارای سخت‌افزار. | base بدون سرویس اختیاری سالم؛ روشن/خاموش کردن profile داده کاربران را تغییر ندهد؛ پورت داخلی عمومی نشود. | T-FR-042 |
| FR-043 | Must / 1 | دروازه ادغام و مجوز کتابخانه‌ها — ثبت نام، نسخه/commit، مجوز، notice، CVE، نحوه استفاده، مالک و گزینه جایگزین؛ بررسی اجزای LibreChat/Open WebUI/LobeHub/Dify/Langfuse/Portkey قبل از merge. | CI برای dependency یا کد vendor بدون review و notice لازم fail؛ G4F مسدود؛ اجزای دارای مجوز محدود بدون approval وارد release نشوند. | T-FR-043 |
| FR-044 | Must / 4 | گزارش و tracing داخلی — OpenTelemetry و گزارش مصرف از ledger؛ Langfuse SDK اختیاری و بدون prompt/secret به صورت پیش‌فرض؛ عدم وابستگی readiness به آن. | خاموش بودن telemetry چت را مختل نکند؛ request id بین audit و metrics مرتبط باشد؛ تست redaction موفق. | T-FR-044 |
| FR-045 | Could / 8 | ادغام انتخابی Workflow و UI — استفاده از اجزای مجاز UI/Workflow با همان identity و API؛ Dify تنها پس از مجوز مناسب؛ هیچ دیتابیس کاربران یا login موازی. | یک نشست و یک API key؛ عدم دسترسی بین tenantها؛ اگر مجوز/سازگاری تأیید نشد قابلیت مستقل پیاده یا به تعویق افتد. | T-FR-045 |
| NFR-006 | Must / 1 | نصب آسان و قابل تکرار — هدف پیشنهادی staging: حداکثر پنج دقیقه از آغاز اجرای imageهای از قبل دانلودشده تا readiness روی میزبان مرجع؛ زمان pull مستقل ثبت شود؛ نصب دستی وابستگی صفر. | نصب clean و reinstall idempotent، startup health و گزارش خطای پورت/دیسک؛ بدون تغییر غیرمجاز firewall یا root privileged. | T-NFR-006 |
| OPS-002 | Must / 4 | پایداری بسته Docker — پین digest، restart policy، volume پایدار، internal network، محدودیت منابع و عدم انتشار DB/Redis؛ secrets پایدار و backup رمزنگاری‌شده. | recreate app و worker بدون حذف داده، قطع DB در readiness، اسکن پورت و backup/restore موفق. | T-OPS-002 |

### ریسک‌های افزوده

| ID | ریسک | کنترل |
|---|---|---|
| R-11 | مجوز rebrand/چندمستاجری/اثر مشتق در Open WebUI، LobeHub و Dify | ثبت نسخه و license؛ مجوز مناسب یا جایگزین مستقل؛ خارج از نصب پایه |
| R-12 | مسیریابی/مصرف دوبل و نشت credential در SDK یا چند Gateway | Hub مالک policy/ledger؛ LiteLLM in-process، Portkey جایگزین فقط پس از تست؛ بدون global credential |
| R-13 | تورم Docker و ناسازگاری dependency/مصرف RAM | multi-stage build، profile اختیاری، قفل نسخه، نصب تمیز و بودجه منابع؛ Langfuse کامل اجباری نیست |

### تحویل و ردگیری نهایی

- Stage 1: هسته هویت و زیرساخت — PostgreSQL، migration، workspace، ثبت‌نام و امنیت پایه؛ بسته نصب یک‌مرحله‌ای، wizard، بررسی مجوز و lockfile — FR-001, FR-002, FR-003, SEC-001, SEC-003, DATA-001, FR-029, FR-038, FR-040, FR-043, NFR-006.
- Stage 2: دو Provider اولیه — Registry، دو Adapter رسمی قابل آزمون، گزارش امکان Web route و gate، اتصال و vault؛ LiteLLM SDK in-process، contract و تست جداسازی — FR-004, FR-005, FR-006, FR-007, FR-008, FR-009, SEC-004, SEC-006, FR-030, FR-031, FR-032, FR-039.
- Stage 3: چت و API محصول — React shell، SSE، API keys scoped، quota، history و SDK contract — FR-010, FR-011, FR-012, FR-013, FR-014, FR-015, NFR-002, SEC-002, FR-033, FR-034, FR-035.
- Stage 4: مدیریت و Production readiness — داشبورد، audit، export/delete، monitoring، load/security/restore؛ پایلوت؛ backup/update/rollback، tracing داخلی — FR-016, FR-017, FR-026, NFR-001, NFR-003, NFR-004, NFR-005, OPS-001, FR-036, FR-041, FR-044, OPS-002.
- Stage 5: چندرسانه‌ای و فایل — jobs، vision/OCR، تصویر و object storage؛ profile رسانه اختیاری — FR-018, FR-019, FR-020, FR-023, SEC-005, FR-042.
- Stage 6: گسترش Providerها و APIهای رسمی — Backlog تحقیقاتی، افزودن مستقل مسیرهای وب مجاز؛ OpenRouter نخستین API رسمی جدید سپس OpenAI و سایرین — FR-021, FR-022, FR-037.
- Stage 7: GPU محلی RTX4090 — Ollama، ComfyUI، node خصوصی و queue — FR-024.
- Stage 8: صوت/ویدئو و توسعه تجاری — ASR/TTS، video، compare، پلن و پرداخت پس از تصمیم؛ Workflow و اجزای UI مجاز — FR-025, FR-027, FR-028, FR-045.

### محدودیت شواهد
نسخه V3 و بانک پژوهشی موجود مبنا بوده‌اند. متادیتای ۹ مخزن با GitHub و مستندات عمومی بررسی شد؛ build یا بررسی کامل license/امنیت انجام نشده است. این فایل‌ها طرح مهندسی‌اند نه نرم‌افزار نصب‌شده. هیچ repo یا سروری تغییر نکرده؛ مدل‌های بانک G4F هنوز کامل یا زنده تأیید نشده‌اند. یک Compose project انتخاب مهندسی است؛ اگر الزام واقعی یک کانتینر فیزیکی باشد، نیازمند ADR جدید است.
