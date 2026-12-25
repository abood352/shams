<div align="center">

# شمس · Shams

**Home solar monitor: live power flow, load scheduling and panel health**

[![Live demo](https://img.shields.io/badge/Live%20demo-Open-1f4d3a?style=for-the-badge)](https://abdulhadi.review/#demo/shams) [![Portfolio](https://img.shields.io/badge/Portfolio-abdulhadi.review-b9a779?style=for-the-badge)](https://abdulhadi.review)

`React 19` · `TypeScript` · `Vite` · `CSS Modules` · `SVG`

<img src="docs/cover.webp" alt="Shams screenshot" width="900" />

</div>

---

<div dir="rtl" align="right">

## عن المشروع

**مراقبة الطاقة الشمسية** · 2026

نموذج تفاعلي لمراقبة نظام شمسي منزلي بمحاكاة يوم كامل قابلة للإيقاف، مع جدولة الأحمال وخريطة صحة الألواح وتقدير التوفير وإدخال بيانات نظامك وقراءاتك.

**المشكلة:** صاحب النظام الشمسي يرى أرقاماً متفرقة ولا يعرف أين تذهب طاقته ولا أي لوح يخفض الإنتاج.

**الحل:** مخطط حي لتدفق الطاقة يشرح اللحظة بجملة واضحة، وتنبيهات تقود مباشرة إلى اللوح المتأثر أو إلى إعادة جدولة الأحمال.

### أبرز المزايا

- مخطط متحرك لتدفق الطاقة مع إيقاف المحاكاة واختيار أي وقت من اليوم
- منحنى الإنتاج مقابل الاستهلاك مع جدولة الأحمال ونقلها إلى ساعات الشمس
- خريطة صحة الألواح مع حجز زيارة تنظيف ترفع الإنتاج بعد إتمامها
- تقدير التوفير بتعرفة قابلة للتعديل وإدخال قراءات العداد وتصديرها CSV
- تنبيهات تتغير حسب حالة النظام مع إخفائها وضبط احتياط البطارية

</div>

---

## Run locally

```bash
npm install
npm run dev        # http://localhost:5173
npm run build      # type-check and build to dist/
```

An interactive prototype from my portfolio. Demo data is generated in the browser and saved to localStorage only.


---

Designed and built by **Abdulhadi Almohammad** ([@abood352](https://github.com/abood352)) · [abdulhadi.review](https://abdulhadi.review)
