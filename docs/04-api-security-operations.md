# وَصْلة — واجهات التطبيقات والأمن والتشغيل

## قواعد API
- المسار: `/v1/{resource}`، JSON، UTC ISO-8601، عملة ISO-4217.
- كل طلب كتابة يحمل `Idempotency-Key`، وكل رد مشكلة يتبع RFC 9457 بصيغة `application/problem+json`.
- الهوية عبر OAuth 2.1/OIDC؛ رموز قصيرة العمر، refresh rotation، وMFA إلزامي للأدوار ذات المخاطر.
- التفويض يطبق على الخادم عبر RBAC + ABAC: الدور، المستأجر، المؤسسة/الفرع، ملكية المورد، وحالة الحساب.

## واجهات أولية

| العملية | العقد |
|---|---|
| بدء جلسة وتحقق | `POST /v1/auth/otp/challenges`, `POST /v1/auth/otp/verifications` |
| ملف متعدد الأدوار | `GET /v1/me`, `POST /v1/me/role-applications` |
| طلب عرض/طلب | `POST /v1/orders/quotes`, `POST /v1/orders`, `GET /v1/orders/{id}` |
| تقدم السائق | `POST /v1/driver/orders/{id}/arrive`, `/pickup`, `/deliver` |
| عروض الإسناد | `GET /v1/driver/offers`, `POST /v1/driver/offers/{id}/accept` |
| الموقع | `POST /v1/driver/location-pings`, `GET /v1/orders/{id}/tracking` |
| الاشتراك | `GET /v1/plans`, `POST /v1/subscriptions`, `POST /v1/payment-webhooks/{provider}` |
| الإدارة | `GET /v1/admin/orders`, `POST /v1/admin/orders/{id}/actions` |

## نموذج حدث
الأحداث أسماء بصيغة `orders.order.submitted.v1` وتحتوي `event_id`, `occurred_at`, `tenant_id`, `correlation_id`, `actor`, `data`. لا توضع PII أو أسرار في broker؛ يستخدم المستهلك مرجع المورد ويطلب البيانات المصرح بها عند الحاجة.

## Webhooks للشركاء
- تسجيل endpoint بعد تحقق ملكية.
- توقيع HMAC على الجسم الخام مع timestamp وnonce، حد زمني ضد إعادة التشغيل.
- إعادة محاولة بتأخير متزايد وDLQ مرئي في لوحة الشريك.
- لا يرسل سوى أحداث tenant الشريك وبمخطط إصدار واضح.

## الأمن والخصوصية

| مجال | ضابط إلزامي |
|---|---|
| الأسرار | KMS/Vault، تدوير، حسابات خدمة أقل صلاحية؛ لا أسرار في Git أو سجلات. |
| البيانات | TLS 1.3 بالنقل وتشفير مفاتيح مدارة للتخزين؛ فصل PII عن بيانات التحليل متى أمكن. |
| الخصوصية | سجل موافقة، تقليل جمع الموقع، مدة احتفاظ قابلة للضبط، تصدير/حذف مراجع ضمن PDPL بعد مراجعة الالتزامات القانونية. |
| المدفوعات | رمز من مزود متوافق PCI؛ لا تخزن المنصة PAN أو CVV. |
| الملفات | فحص نوع/حجم ومكافحة برمجيات ضارة، روابط موقعة قصيرة، وصول مقيّد بالمورد. |
| التدقيق | سجل append-only لكل تغيير إداري/مالي/صلاحية مع correlation ID. |
| الإساءة | Rate limits، CAPTCHA متكيف عند حدود الهوية، وقواعد احتيال قابلة للمراجعة لا قرارات سوداء صامتة. |

لا يمكن إعلان امتثال PDPL أو PCI أو متطلبات النقل السعودية بمجرد التصميم؛ يلزم تدقيق قانوني وتشغيلي واختبارات إثبات مستقلة قبل الإطلاق.

## المراقبة والاختبار
- OpenTelemetry للـ traces والمقاييس والسجلات المنظمة، مع `correlation_id` و`tenant_id` بعد تنقيح PII.
- لوحات: نجاح الإسناد، زمن الحالات، أخطاء الدفع، تأخر Outbox، DLQ، محاولات تفويض مرفوضة.
- تنبيه SLO قائم على أثر المستخدم لا CPU وحده.
- اختبارات وحدة لتدفق الحالات وقواعد التسعير/الاستحقاق، تكامل للمعاملات وwebhooks، عقود OpenAPI/events، وE2E للسيناريوهات العشرة.
- حمل: k6 يركز على إنشاء الطلب، قبول العرض، وتحديثات الموقع؛ لا اختبارات ضغط على مزودات طرف ثالث في بيئة حية.

## CI/CD والتعافي
- فحص تنسيق وأنواع واختبارات ووثائق OpenAPI ثم SAST وفحص الاعتماديات وصورة الحاوية قبل النشر.
- ترقية dev → staging → production مع migrations متوافقة للخلف، canary، وrollback تلقائي عند إخفاق مؤشرات السلامة.
- نسخ احتياطي مشفر واختبارات استعادة منتظمة؛ خطة DR تحدد المالك وخطوات الاتصال وقيم RTO/RPO المعتمدة.

## متغيرات البيئة المقترحة

```env
APP_ENV=development
DATABASE_URL=
REDIS_URL=
OIDC_ISSUER=
OIDC_AUDIENCE=
OBJECT_STORAGE_BUCKET=
KMS_KEY_ID=
MAPS_PROVIDER=
MAPS_API_KEY=
PAYMENT_PROVIDER=
PAYMENT_WEBHOOK_SECRET=
OTEL_EXPORTER_OTLP_ENDPOINT=
```

تُدخل القيم الحقيقية عبر مدير أسرار وبيئة النشر فقط. لا يُنشأ ملف مفاتيح محلي أو قيمة افتراضية سرية.
