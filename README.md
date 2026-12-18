# عيد ميلاد — صفحة فخمة

صفحة عيد ميلاد بسيطة وفخمة، عربي RTL، ملف واحد `index.html` من غير أي مكتبات.

## الاسم والتاريخ

كل حاجة في مكان واحد: أول `<script>` في `index.html`.

```js
const CONFIG = {
  name: "اسم صاحبك",   // ← الاسم هنا
  birthday: "",        // ← "1999-05-14" أو "05-14" — سيبها "" لو مش عايز عدّاد
  signature: "محمود",
  photosFolder: "images/photos/",
  photoPrefix: "photo-",
  photoCount: 12
};
```

## الصور

حط صورك في `images/photos/` بالأسماء دي:

```
images/photos/photo-1.jpg
images/photos/photo-2.jpg
...
images/photos/photo-12.jpg
```

يقبل `.jpg` و `.jpeg` و `.png` و `.webp`. قسم «لحظاتنا» مخفي وهو فاضي،
وبيظهر لوحده أول ما أول صورة تتوفر.

## النشر

GitHub Pages — الفرع `main`، المجلد الجذر.
