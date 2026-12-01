# Earn Station BD

বাংলা-প্রথম, মোবাইল-উপযোগী স্বচ্ছ অ্যাফিলিয়েট আয়ের প্ল্যাটফর্মের ভিত্তি।

## বর্তমান অবস্থা
- প্রাথমিক responsive homepage তৈরি হয়েছে।
- কোনো ডিপোজিট, VIP প্যাকেজ বা নিশ্চিত আয়ের দাবি নেই।
- পার্টনার অনুমোদন, কনভার্সন ট্র্যাকিং এবং বৈধ পেমেন্ট ব্যবস্থা যাচাই না হওয়া পর্যন্ত আয়/উত্তোলন চালু নয়।

## ফাইল
- `index.html` — হোমপেজ
- `auth.html` — লগইন/নিবন্ধন সংযোগের অপেক্ষমাণ পৃষ্ঠা
- `dashboard.html` — সদস্য ড্যাশবোর্ডের কাঠামো
- `admin.html` — অ্যাডমিন প্যানেলের কাঠামো
- `supabase/schema.sql` — নিরাপদ ডেটাবেস স্কিমা ও RLS নীতি
- `style.css` — মোবাইল-উপযোগী ডিজাইন
- `app.js` — ছোট স্ক্রিপ্ট

## পরবর্তী ধাপ
1. অনুমোদিত অ্যাফিলিয়েট আয়ের উৎস ও অনুমোদিত ট্রাফিক পদ্ধতি নিশ্চিত করা।
2. নিরাপদ নিবন্ধন, লগইন ও প্রকৃত কমিশন লেজার তৈরি।
3. অ্যাডমিন-পর্যালোচিত উত্তোলন আবেদন ও বৈধ bKash/Nagad পেমেন্ট ব্যবস্থা।
4. হোস্টিং ও প্রোডাকশন কনফিগারেশন।

API key, bot token, password বা payment credential কখনো Git repository-তে commit করবেন না।

## Cloudflare Pages — secure withdrawal API

For the Pages project, configure these runtime variables under **Settings → Variables and Secrets** for both Preview and Production (use the same names in each environment):

- `SUPABASE_URL` — Text; the project URL, for example `https://YOUR_PROJECT_REF.supabase.co`.
- `SUPABASE_PUBLISHABLE_KEY` — Text; the project's Supabase publishable key (`sb_publishable_...`). The legacy `SUPABASE_ANON_KEY` is accepted as a compatibility fallback.
- `PAYOUT_ENCRYPTION_KEY` — Secret; a base64-encoded 32-byte random key used only by the server to encrypt payout account numbers.

Never set `SUPABASE_SERVICE_ROLE_KEY` for this member withdrawal endpoint and never expose a Supabase secret/service-role key in browser code. After changing variables, create a fresh Pages deployment and verify the Preview endpoint before Production use. A missing Supabase publishable/anon key or payout encryption key causes the endpoint to return HTTP 503.

The database RPC `public.request_withdrawal` is the authoritative enforcement point for the configured `platform_settings.minimum_withdrawal` (defaults to ৳100 when no setting row is found). Browser-side checks are only for user experience and are not a security boundary.
