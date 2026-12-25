# لازم مونتاج

محرّر فيديو بسيط يشتغل في المتصفح، بدون تثبيت أي حاجة وبدون رفع أي ملف لأي سيرفر.
كل المقاطع بتتعالج على جهازك نفسه.

**افتح الموقع:** https://hazemyt55.github.io/Lazem-Montage/

## إزاي تستخدمه

1. **استيراد مقاطع**: اختار مقطع أو أكتر من جهازك.
2. **رتّب**: بأسهم ▲ ▼ في قايمة المقاطع، والخط الزمني فوق بيوريك الترتيب والأطوال.
3. **اقصّ**: خانة «من» و«إلى» لكل مقطع، أو وقّف المؤشر على اللحظة اللي عايزها واضغط «قص عند المؤشر».
4. **صوت كل مقطع**: سلايدر تحت كل مقطع، تقدر تسكّت صوت اللعبة وتسيب الموسيقى.
5. **نص**: من تاب «النص»، اكتب النص وحدّد وقته وحجمه ولونه وموضعه.
6. **موسيقى**: من تاب «الموسيقى»، اختار ملف صوت واحد واضبط مستواه والتكرار.
7. **تصدير**: اختار الأبعاد (9:16 أو 16:9 أو 1:1) واضغط «تصدير»، وبعد ما يخلص نزّل الفيديو.

المعاينة والتصدير بيخرجوا من نفس الصورة، يعني اللي شايفه هو اللي بيتصدّر.

## صيغة التصدير

- **MP4** بصوت Opus، أو **WebM** لو المتصفح مش بيدعم تسجيل MP4.
- الأبعاد: **720×1280** (9:16 ريلز)، **1280×720** (16:9 يوتيوب)، **720×720** (مربع)، **540×960** (9:16 خفيف للأجهزة الضعيفة).
- 30 فريم في الثانية، والفيديو بيتصدّر بزمنه: دقيقتين فيديو = دقيقتين تصدير تقريبًا.
- كروم على أندرويد وعلى الكمبيوتر هو الأضمن. سفاري على الآيفون مش دايمًا بيدعم التسجيل.

## لسه ناقص

- مفيش انتقالات (fade) ولا مؤثرات ولا فلاتر.
- مفيش حفظ مشروع: لو قفلت الصفحة بترجع من الأول.
- مفيش Undo، والترتيب بالأسهم مش بالسحب.
- موسيقى واحدة بس، ومفيش waveforms.

---

# Lazem Montage (English)

A video editor that runs in the browser. Nothing to install, nothing uploaded: every clip is
processed on the device.

Open https://hazemyt55.github.io/Lazem-Montage/

Import clips, reorder them, trim each one or split at the playhead, set a volume per clip,
add Arabic text overlays with timing, add one music track, then export.

Export is MP4 (Opus audio) with WebM as a fallback, at 720x1280, 1280x720, 720x720 or
540x960, 30 fps. Export runs in realtime. Chrome on Android and desktop is the safest
browser; Safari recording is unreliable.

Not there yet: transitions, effects, project saving, undo, drag ordering, more than one
music track.

`index.html` is the whole app in one file: HTML, CSS and JavaScript inlined, no libraries,
no build step, and it also works offline by double-clicking it.
