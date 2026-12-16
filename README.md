# مطعم الحاج صبحي | Haj Sobhi Restaurant

موقع منيو لمطعم مصري (مثال تخيّلي): واجهة عربية RTL مع زرار للإنجليزي، منيو بأقسام وصور أطباق حقيقية، ومواعيد وعنوان.

A single-page menu site for a fictional Egyptian restaurant. Arabic RTL first, English toggle, categorised menu with real food photos, opening hours and location.

## تشغيل المشروع
افتح `index.html` في المتصفح مباشرة. مفيش أي أدوات بناء. الخطوط بتتحمّل من Google Fonts (محتاجة إنترنت).

## تعديل المحتوى
كل النصوص والأسعار في أول `index.html` داخل المصفوفات `INFO` و`CATS` و`MENU` و`FAVS` و`T`. الأسعار بالجنيه المصري.

المحتوى الأساسي والمنيو كامل مكتوبين كمان كنص ثابت (عربي) داخل HTML نفسه، عشان الصفحة تظهر حتى لو JavaScript مقفول أو لسه بيحمّل؛ وJavaScript بيبدّل بين العربي والإنجليزي ويفلتر المنيو بالأقسام. لو عدّلت نص أو سعر في المصفوفات، عدّل نفس القيمة في النص الثابت اللي في HTML.

## حاجات تتغيّر قبل الاستخدام الحقيقي
- رقم الحجز في `INFO.phone` (حاليًا رقم وهمي).
- العنوان والمواعيد.
- مكان الخريطة (حاليًا مربع فاضي).
- أسماء الأطباق والأسعار والوصف.

## مصدر الصور
الصور في فولدر `images/` مأخوذة من مصادر مجانية، وبعضها بيطلب ذكر المصدر:

| الملف | المصدر | الترخيص |
|---|---|---|
| hero.jpg | Dina Said، [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Egyptian_food_Koshary.jpg) | CC BY-SA 4.0 |
| koshari.jpg | Basma، [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Egyptian_Koshari.jpg) | CC BY-SA 4.0 |
| ful.jpg | avlxyz، [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Foul_Medamas.jpg) | CC BY-SA 2.0 |
| molokhia.jpg | Yosi I، [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Molokheya_hi_res.JPG) | CC BY 2.5 |
| omali.jpg | Miansari66، [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Umm_Ali.JPG) | CC0 |
| taameya.jpg | [Pexels 31610388](https://www.pexels.com/photo/delicious-falafel-plate-with-fresh-greens-31610388/) | Pexels License |
| mahshi.jpg | [Pexels 34759479](https://www.pexels.com/photo/dolma-stuffed-vine-leaves-with-pomegranate-34759479/) | Pexels License |
| grill.jpg | [Pexels 15058850](https://www.pexels.com/photo/a-plate-of-kebabs-with-vegetables-and-herbs-15058850/) | Pexels License |
| chicken.jpg | [Pexels 32986472](https://www.pexels.com/photo/delicious-grilled-chicken-with-saffron-rice-on-plate-32986472/) | Pexels License |
| bread.jpg | [Pexels 28010165](https://www.pexels.com/photo/local-bread-from-egypt-28010165/) | Pexels License |

الصور المعدّلة بس بالقص وتصغير الحجم. ملفات CC BY-SA لازم أي شغل مبني عليها يحتفظ بنفس الترخيص مع ذكر صاحب الصورة.

> بعض صور Pexels (طعمية، مشاوي، فرخة) مش مصرية بالضرورة، وهي هنا للعرض. استبدلها بصور أطباقك الحقيقية.

## صور من الموقع

| الرئيسية | اللي مفيش زيه | المنيو |
|---|---|---|
| ![الرئيسية](screenshots/1-home.png) | ![اللي مفيش زيه](screenshots/2-favourites.png) | ![المنيو](screenshots/3-menu.png) |

| حكايتنا | مواعيدنا | الجوال |
|---|---|---|
| ![حكايتنا](screenshots/4-story.png) | ![مواعيدنا](screenshots/5-visit.png) | ![الجوال](screenshots/6-mobile.png) |

---

إعداد: عبدالعليم جمال — Junior Full-Stack Developer، المنصورة، مصر.
GitHub: https://github.com/Abdelaleem26
