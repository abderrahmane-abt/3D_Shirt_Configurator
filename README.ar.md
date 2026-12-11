<div align="center">
  <img src="./public/logo.png" alt="شعار 3D Apparel Configurator" width="112" />
  <h1>مُخصّص الملابس ثلاثي الأبعاد — 3D Apparel Configurator</h1>
  <p><strong>منصة تفاعلية لتخصيص المنتجات ثلاثية الأبعاد في المتصفح باستخدام React وThree.js وTailwind CSS v4</strong></p>

  <p>
    <a href="./README.md">English</a> ·
    <strong>العربية</strong>
  </p>

  <p>
    <img src="https://img.shields.io/badge/React_19-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React 19" />
    <img src="https://img.shields.io/badge/Three.js-000000?style=for-the-badge&logo=three.js&logoColor=white" alt="Three.js" />
    <img src="https://img.shields.io/badge/Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
    <img src="https://img.shields.io/badge/Tailwind_CSS_v4-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white" alt="Tailwind CSS v4" />
  </p>
</div>

---

<div dir="rtl" align="right">

## نظرة عامة

**3D Apparel Configurator** هي أداة ويب تفاعلية لتخصيص الملابس بنماذج ثلاثية الأبعاد مباشرة داخل المتصفح، مبنية بواسطة **React Three Fiber** و**Three.js**. تتيح للمستخدم التبديل الفوري بين عدة منتجات، تعديل ألوان كل جزء بدقة، تغيير لون الخلفية، ورفع شعارات مخصصة (PNG/SVG) مع التحكم الكامل في موضعها وحجمها وزاوية دورانها على النموذج ثلاثي الأبعاد.

---

## المميزات الرئيسية

- **تبديل سلس بين عدة منتجات ثلاثية الأبعاد (GLB):**
  - **قميص بولو (Polo Shirt)** (`ShirtFixed.glb`) — تخصيص الجسم، الياقة، الحواف، الأزرار، وإضافة شعار مخصص.
  - **قبعة (Cap)** (`cap2.glb`) — تخصيص لون القبعة.
  - **شورت (Shorts)** (`shortSYOUR.glb`) — تخصيص لون الشورت.
- **تحكم ديناميكي بالألوان والخلفية:** ألوان جاهزة بالإضافة إلى منتقي ألوان RGB كامل لكل جزء، مع إمكانية تغيير لون خلفية مشهد العرض.
- **إسقاط الشعارات المخصصة (Logo Decal):** رفع ملفات PNG شفافة أو SVG (مع التحقق من دقة لا تقل عن `1000x1000` بكسل) والتحكم الدقيق في الإحداثيات (`X, Y, Z`) والحجم (`Scale`) والدوران (`Rotation`).
- **إضاءة استوديو وكاميرا تفاعلية:** مشهد ثلاثي الأبعاد مجهز بإضاءة `Stage`، مؤشر تحميل مباشر، وتحكم دوران سلس عبر `OrbitControls`.

---

## هيكل المشروع

</div>

```text
3D_Shirt_Configurator/
├── public/
│   ├── logo.png              # شعار المشروع وأيقونة المتصفح
│   ├── ShirtFixed.glb        # نموذج قميص البولو ثلاثي الأبعاد
│   ├── cap2.glb              # نموذج القبعة ثلاثي الأبعاد
│   └── shortSYOUR.glb        # نموذج الشورت ثلاثي الأبعاد
├── src/
│   ├── components/
│   │   ├── PoloShirt.jsx     # مكون قميص البولو وتخصيص الخامات والشعار
│   │   ├── Cap.jsx           # مكون القبعة ثلاثية الأبعاد
│   │   └── Shorts.jsx        # مكون الشورت ثلاثي الأبعاد
│   ├── App.jsx               # مشهد Three.js الرئيسي ولوحة التحكم الجانبية
│   ├── App.css
│   ├── index.css
│   └── main.jsx
├── index.html
├── package.json
├── vite.config.js
└── eslint.config.js
```

<div dir="rtl" align="right">

---

## التثبيت والتشغيل

### المتطلبات
- Node.js 18 أو أحدث
- npm 9 أو أحدث

### تشغيل خادم التطوير

</div>

```bash
git clone https://github.com/abderrahmane-abt/3D_Shirt_Configurator.git
cd 3D_Shirt_Configurator
npm install
npm run dev
```

<div dir="rtl" align="right">

### بناء نسخة الإنتاج

</div>

```bash
npm run build
npm run preview
```

<div dir="rtl" align="right">

---

## التقنيات المستخدمة

- **واجهة المستخدم:** React 19 + Vite
- **محرك ثلاثي الأبعاد:** Three.js و`@react-three/fiber` و`@react-three/drei`
- **التنسيق:** Tailwind CSS v4
- **التحقق من الكود:** ESLint

</div>
