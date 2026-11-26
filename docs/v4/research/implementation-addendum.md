# الحاقیه پروپوزال AI Hub Gateway — Provider Research

## تصمیم قطعی کاربر
G4F فقط مرجع پژوهش است. هیچ وابستگی اجرایی، import، استفاده از سرور G4F، پراکسی G4F یا کپی مستقیم Adapterهای آن در محصول پذیرفته نیست. Adapter مستقل با قرارداد داخلی و مجوز استفاده معتبر توسعه یابد. نخست Gemini و DeepSeek؛ سپس Providerهای دیگر مطابق اولویت وب مجاز، API رسمی و GPU محلی. اولویت وب به معنی مجاز بودن انتقال سهمیه یا دور زدن محدودیت نیست.

## وضعیت شواهد
- Registry در `g4f/Provider/__init__.py`: 68 نام اصلی و 18 اضافی. 3 شناسه فقط در نگاشت مدل‌های مشاهده‌شده دیده شده‌اند.
- `provider_models.csv`: 132 مشاهده با 118 زوج یکتای Provider/Model؛ بعضی مدل‌ها هم در نگاشت سراسری و هم در تعریف کلاس ظاهر می‌شوند. این جدول کامل نیست و به معنای دسترسی زنده یا رایگان بودن نیست.
- 30 شناسه دارای حداقل یک مشاهده مدل هستند (شامل شناسه‌های خارج Registry). وضعیت بقیه `not_extracted` است، نه بدون مدل.
- منابع از snapshotهای کش‌شده وب با زمان‌های متفاوت است؛ commit ثابت در دسترس نبود. مدل‌های Gemini/DeepSeek ادعای سورس G4F هستند، نه تأیید رسمی سازنده.
- صفحه مدل‌های آنلاین داده پویا دارد و API متادیتای آن در این محیط قابل بازیابی نبود. clone و خواندن از GitHub connector نیز موفق نبود.

## الزامات تکمیلی قابل ردگیری
| ID | الزام | معیار پذیرش |
|---|---|---|
| FR-G4F-001 | بانک Provider مستقل با منشأ، نوع، اولویت و وضعیت | همه شناسه‌های Registry یک‌بار ثبت؛ موارد ابزار و Gateway تفکیک؛ پیش‌فرض disabled |
| FR-G4F-002 | بانک مدل‌ها با نگاشت چندبه‌چند، alias و مدل واقعی | alias مدل مستقل شمرده نشود؛ رابطه دارای منبع، تاریخ، account scope و وضعیت verification باشد |
| FR-G4F-003 | کشف مدل پویا از مسیرهای مجاز | هر مدل کشف‌شده timestamp و provenance داشته باشد؛ نبود دسترسی به معنی حذف مدل نیست |
| FR-G4F-004 | قرارداد Adapter مستقل | contract tests برای discovery، chat، stream، cancel و خطا؛ عدم import g4f در کد و lockfile |
| FR-G4F-005 | قابلیت‌های اختیاری مدل | Vision/OCR/TTS/ASR/image/video/tools/embedding بر اساس تست واقعی؛ unsupported صریح |
| SEC-G4F-001 | جداسازی حساب و نشست | درخواست کاربر A نتواند به اعتبارنامه و cache کاربر B دسترسی پیدا کند |
| SEC-G4F-002 | کنترل مجوز و مصرف | مسیر وب تنها پس از بررسی مجوز واسطه‌گری؛ رعایت 429، سقف و عدم دورزدن کنترل دسترسی؛ fallback پولی تنها با رضایت |
| OPS-G4F-001 | سلامت و چرخه عمر | وضعیت research/approved/implemented/verified/disabled/deprecated؛ تست و rollback مستقل هر Adapter |

## طرح داده پیشنهادی
`providers`, `provider_routes`, `models`, `model_aliases`, `provider_models`, `model_capabilities`, `catalog_snapshots`, `connected_accounts`, `provider_health`, `usage_events`. کلید یکتا برای route/model؛ جداسازی account scope از public catalog؛ عدم درج secret در snapshot. `provider_routes` مسیر وب، API رسمی و GPU را جدا می‌کند.

## مرحله تکمیل استخراج
در صورت دسترسی به یک نسخه محلی از سورس G4F، `extract_static.py` فقط با AST و کتابخانه استاندارد Python متادیتا را استخراج می‌کند؛ هیچ import یا اجرای کد upstream و هیچ درخواست شبکه انجام نمی‌دهد. فیلدهای محاسباتی، وراثت پیچیده، aliasهای پویا و catalogهای زنده باید جداگانه بررسی شوند. فایل خروجی با SHA نسخه ثبت شود. سپس با مستندات رسمی و آزمون مجاز هر Provider تطبیق شود. مدل ناشناخته یا هزینه نامشخص به عنوان رایگان معرفی نشود.

## منابع
- https://github.com/xtekky/gpt4free/blob/main/g4f/Provider/__init__.py
- https://github.com/xtekky/gpt4free/blob/main/g4f/models.py
- https://github.com/xtekky/gpt4free/blob/main/g4f/Provider/needs_auth/Gemini.py
- https://github.com/xtekky/gpt4free/blob/main/g4f/Provider/needs_auth/DeepSeek.py
- https://github.com/xtekky/gpt4free/blob/main/g4f/Provider/local/Ollama.py
- https://g4f.dev/docs/providers-and-models
- https://g4f.dev/docs/backend_api_documentation.html
