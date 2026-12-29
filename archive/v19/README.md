# أرشيف النسخة v19 — char108 (النسخة اللي يوسف وافق عليها)

اتأرشف: 30 ديسمبر 2026

| الملف | مكانه في اللعبة | md5 | الحجم |
|---|---|---|---|
| `archive/v19/index.html` | `index.html` في جذر الريبو | `20735080b7fe9d0f7918697c0764ee27` | 711,632 بايت |
| `archive/v19/player_new.glb` | `models/people/player_new.glb` | `e61c58e04013c46a4c4932f56e787a7f` | 6,332,588 بايت |

رابط الموديل جوه النسخة دي: `?v=19`.

## إزاي ترجع للنسخة دي (نسخ فوق الملفين، مفيش أي حاجة تتحذف)

1. نزّل الملفين من `archive/v19/` (زرار Download من GitHub).
2. GitHub → Add file → Upload files → branch `main` → حط `index.html` في جذر الريبو (يستبدل اللي هناك) → Commit.
3. نفس الخطوة على المسار `models/people/` → حط `player_new.glb` (يستبدل اللي هناك) → Commit.
4. لو رقم `?v=` في `index.html` اتغيّر في نسخة أحدث، غيّره لرقم جديد (مثلاً `?v=20`) عشان كاش الموبايل.
5. اتأكد بعد النشر (GitHub Pages بيأخد حوالي دقيقة):
   - `curl -s https://shekokhater.github.io/mansoura-3d/ | md5sum` = `20735080b7fe9d0f7918697c0764ee27`
   - `curl -s https://shekokhater.github.io/mansoura-3d/models/people/player_new.glb | md5sum` = `e61c58e04013c46a4c4932f56e787a7f`

## ملاحظة

`archive/v19/index.html` مش بيتلعب لوحده من `/archive/v19/` لأنه بيقرأ `models/people/player_new.glb` بمسار نسبي. الغرض منه إنه يتحط فوق الجذر بس.
