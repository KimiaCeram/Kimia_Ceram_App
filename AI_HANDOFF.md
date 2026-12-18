# ادامه کار

سامانه گردش دیجیتال حواله کیمیا سرام.

فایل‌های اصلی: `src/lib/app/model.ts`، `src/components/kimia-app.tsx`، `src/lib/cloud/*`، `src/lib/weighbridge/*`، `src/lib/export-xlsx.ts`، `supabase/schema.sql`.

**امنیت:** RPCهای case_* + trigger قفل گردش کار + insert_notice

**باسکول:** `src/lib/weighbridge/use-weighbridge.ts` — Web Serial و شبیه‌ساز. پارسر در `parser.ts`.

schema را یک‌بار در Supabase SQL Editor اجرا کنید. `npm install` برای پکیج xlsx.

`src/routes/__root.tsx` و `startup.sh` را بی‌دلیل عوض نکن.
