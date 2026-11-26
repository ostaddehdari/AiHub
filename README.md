# AiHub — AI Hub Gateway

مخزن اصلی پروژه AiHub، سامانه یکپارچه خدمات هوش مصنوعی و API Gateway.

## مستندات نسخه ۴

- [فهرست بسته V4](docs/v4/README.md)
- [پروپوزال جامع](docs/v4/proposal.md)
- [قرارداد ساختاریافته StagePlanner](docs/v4/proposal.json)
- [ماتریس ادغام کتابخانه‌ها](docs/v4/integration-catalog.json)
- [بانک Providerها](docs/v4/research/providers.csv)
- [بانک مدل‌ها](docs/v4/research/provider_models.csv)
- [کاتالوگ تحقیقاتی JSON](docs/v4/research/catalog.json)
- [الحاقیه تحقیقاتی](docs/v4/research/implementation-addendum.md)

## مبنای توسعه

نسخه V4: یک محصول، یک Monorepo، یک Docker Compose Project و نصب خودکار Linux/Windows؛ React و GSAP، FastAPI و LiteLLM SDK. دو Provider اولیه Gemini و DeepSeek. اتصال حساب‌های وب فقط در صورت احراز مجوز و سازگاری؛ سپس APIهای رسمی و GPU محلی. G4F صرفاً مرجع تحقیقاتی است و وابستگی اجرایی نیست.

مخزن واقعی مقصد: `ostaddehdari/AiHub`. نام مخزن پیشنهادی قدیمی در اسناد V4 صرفاً سابقه طراحی است؛ برای توسعه کد از این مخزن استفاده شود. مرکز مدیریت پیشنهادی همچنان `ostaddehdari/deployment-center/projects/ai-hub-gateway/` است.

وضعیت: مستندات طراحی، نه محصول اجراشده. بانک مدل‌ها جزئی است و دسترسی زنده یا مجوز بهره‌برداری از Providerها هنوز تأیید نشده است.
