# WhatsApp Manager — SaaS רב-לקוחות לניהול עסקים דרך WhatsApp

פלטפורמה אחת. מפתח OpenAI אחד (שלך). הרבה עסקים-לקוחות. הלקוח **לא נרשם לשום כלי AI** — אתה מגדיר אותו במערכת אחרי שהוא משלם, וזה פשוט עובד.

## איך זה עובד עסקית

1. לקוח (בעל עסק) משלם — Stripe / העברה / כל דרך.
2. נוצר אצלך `Business` במערכת (אוטומטי דרך Stripe webhook או ידני דרך `/admin`).
3. אתה מחבר לו את ה-WhatsApp Business שלו (phone_number_id + token של Meta).
4. הוא מקבל בוט שעונה לו ללקוחות, קובע תורים ושומר CRM — בלי לדעת שיש בכלל OpenAI.

המפתח של OpenAI יושב רק אצלך ב-`.env` (`OPENAI_API_KEY`). אף לקוח לא רואה אותו, ואין לו חשבון נפרד בשום מקום.

## Stack
- FastAPI + SQLAlchemy (multi-tenant scoping לפי `business_id`)
- SQLite (dev) / PostgreSQL (prod)
- OpenAI function calling (מפתח אחד, פלטפורמתי)
- WhatsApp Cloud API (webhook יחיד, ניתוב לפי `phone_number_id`)
- Stripe webhook (stub) — provisioning אוטומטי על תשלום

## הרצה מקומית

```powershell
cd C:\Users\c0548\Projects\WhatsAppManager
python -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# ערוך .env: OPENAI_API_KEY, ADMIN_API_KEY
uvicorn app.main:app --reload
```

## תהליך onboarding ללקוח חדש (ידני / סקריפט)

כל הקריאות דורשות `X-Admin-Key: <ADMIN_API_KEY>`.

```powershell
# 1) פתיחת לקוח חדש
curl -X POST http://localhost:8000/admin/businesses `
  -H "X-Admin-Key: change-me-admin-key" -H "Content-Type: application/json" `
  -d '{\"name\":\"קליניקת דנה\",\"owner_email\":\"dana@example.com\",\"plan\":\"starter\",\"industry\":\"cosmetics\"}'

# 2) חיבור WhatsApp שלו
curl -X POST http://localhost:8000/admin/businesses/1/whatsapp `
  -H "X-Admin-Key: change-me-admin-key" -H "Content-Type: application/json" `
  -d '{\"phone_number_id\":\"123456789\",\"token\":\"EAA...\",\"display_number\":\"+972500000000\"}'

# 3) שירותים ומחירים
curl -X PUT http://localhost:8000/admin/businesses/1/services `
  -H "X-Admin-Key: change-me-admin-key" -H "Content-Type: application/json" `
  -d '{\"services\":[{\"name\":\"לק ג׳ל\",\"price_ils\":120,\"length_min\":60},{\"name\":\"מניקור רגיל\",\"price_ils\":80,\"length_min\":45}]}'

# 4) הגדרות עסק (שעות, הוראות מיוחדות לבוט)
curl -X PATCH http://localhost:8000/admin/businesses/1/config `
  -H "X-Admin-Key: change-me-admin-key" -H "Content-Type: application/json" `
  -d '{\"hours_start\":\"10:00\",\"hours_end\":\"20:00\",\"extra_instructions\":\"אם לקוח מבקש הנחה — תפני אותו לבעלת העסק.\"}'

# 5) הפעלה (סיום trial)
curl -X POST "http://localhost:8000/admin/businesses/1/activate?plan=pro" `
  -H "X-Admin-Key: change-me-admin-key"
```

זהו. מאותו רגע, כל הודעה שתגיע ל-WhatsApp של אותו עסק תקבל מענה אוטומטי בעברית.

## בדיקה ללא WhatsApp (סימולציה)

```powershell
curl -X POST http://localhost:8000/simulate `
  -H "Content-Type: application/json" `
  -d '{\"business_id\":1,\"phone\":\"+972500000001\",\"name\":\"דנה\",\"text\":\"היי, אפשר תור לשבוע הבא?\"}'
```

## חיבור WhatsApp Cloud API ברמת הפלטפורמה

1. [Meta for Developers](https://developers.facebook.com) → אפליקציה אחת לפלטפורמה שלך.
2. הוסף מוצר WhatsApp.
3. **Webhook יחיד** לכל הלקוחות: `https://<your-domain>/webhook` + `WHATSAPP_VERIFY_TOKEN` שזהה ל-`.env`.
4. הירשם ל-field `messages`.
5. לכל לקוח חדש: הוא נותן לך את `phone_number_id` ו-token (או שאתה משתמש ב-Embedded Signup ומקבל system-user token אחד שמכסה הכל ב-`WHATSAPP_PLATFORM_TOKEN`).

ה-webhook יקבל הודעות מכל מספרי הלקוחות — ניתוב פנימי לפי `metadata.phone_number_id`.

## Provisioning אוטומטי דרך Stripe

ב-Stripe Dashboard → Webhooks → הוסף endpoint: `https://<your-domain>/billing/stripe/webhook`.

אירועים שמטופלים:
- `checkout.session.completed` → יוצר/מפעיל `Business` (משתמש ב-`customer` כ-`external_customer_id`, וב-`metadata.business_name` / `metadata.plan`).
- `invoice.payment_failed`, `customer.subscription.deleted` → משעה את הלקוח (הבוט מפסיק לענות).

חתימת Stripe — ה-stub כרגע לא מאמת חתימה. לפני prod, להחליף את `_parse_event` ב-`app/billing.py` ל-`stripe.Webhook.construct_event(...)`.

## ארכיטקטורה

- `app/main.py` — FastAPI, webhook משותף, ניתוב tenant
- `app/admin.py` — provisioning API (`/admin/businesses/*`)
- `app/billing.py` — Stripe webhook → provisioning אוטומטי
- `app/tenancy.py` — יצירה/הפעלה/השעיה של לקוחות
- `app/whatsapp.py` — שליחה לפי credentials של כל לקוח
- `app/ai.py` — system prompt דינמי לפי העסק, tools scoped לפי `business_id`
- `app/scheduler.py` — לוח תורים לכל עסק
- `app/crm.py` — לקוחות והודעות, scoped לפי עסק
- `app/models.py` — `Business`, `Service`, `Customer`, `Message`, `Appointment`

## מה הלקוח הסופי רואה

- מספר WhatsApp שלו עונה אוטומטית.
- אם הוא מבקש: יש לו URL ל-dashboard שלו (`/b/{business_id}/customers`, `/b/{business_id}/appointments`) — לעטוף בעמוד front-end נחמד.

## הצעדים הבאים
- Dashboard ל-end-user (Next.js / HTML פשוט) במקום API גולמי
- תזכורות אוטומטיות 24h ו-1h לפני תור (cron / APScheduler)
- אימות חתימת Stripe ופאנל ניהול לבילינג
- Meta Embedded Signup → אפס חיכוך ב-onboarding
- Per-business rate limiting + מעקב שימוש (טוקנים) לחיוב לפי plan
