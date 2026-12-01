# DESIGN.md — نظام التصميم (Design System)

## 1. استراتيجية الألوان (Dominant Hue + Tight Accent)
- **اللون الأساسي المهيمن (Dominant Emerald/Teal)**:
  - `--primary-color: #37A69C;` (الزمردي النقي - التفاعل، الأيقونات، الروابط)
  - `--primary-dark: #21756e;` (الزمردي العميق - الهيدر، الخلفيات المتدرجة، التدرج)
  - `--primary-light: #4FB3A1;` (إشراقة خفيفة)
- **لون التمييز (Signal & Accent Gold)**:
  - `--secondary-color: #FDBB2D;` (الذهبي الدافئ للخطوط العريضة والميزات الخاصة)
  - `--accent-color: #E67E22;` (العنبر للتمييز والزر المتدرج)
- **المحايدات (Neutrals)**:
  - `--dark-bg: #1e293b;` / `#2C3E50;` (الفوتر، النصوص الداكنة)
  - `--light-bg: #F8FAFC;` (خلفية الصفحات النظيفة)
  - `--text-dark: #1E293B;`
  - `--text-light: #64748B;`
  - `--white: #FFFFFF;`
- **التدرجات (Gradients)**:
  - `--gradient-primary: linear-gradient(135deg, #37A69C, #21756e);`
  - `--gradient-gold: linear-gradient(135deg, #FDBB2D, #E67E22);`

## 2. نظام الخطوط والطباعة (Typography)
- **الخط الأساسي**: `'Cairo', system-ui, -apple-system, sans-serif`
- **مقياس الخطوط التجاوبي**:
  - H1 (Desktop): `clamp(2rem, 5vw, 3.25rem)` (32px - 52px)
  - H2 (Desktop): `clamp(1.6rem, 3.5vw, 2.25rem)` (26px - 36px)
  - H3: `clamp(1.3rem, 2.5vw, 1.75rem)` (21px - 28px)
  - H4: `clamp(1.15rem, 2vw, 1.4rem)`
  - Body: `1rem` (16px) بارتفاع سطر مريح `line-height: 1.8`
  - Small: `0.875rem` (14px)

## 3. مقياس المسافات والشبكة (Spacing & Layout)
- **التباعد**:
  - Micro: `4px`, `8px`, `12px`, `16px`
  - Macro: `24px`, `32px`, `48px`, `64px`, `80px`
- **الحاويات ونقاط التجاوب (Breakpoints)**:
  - Mobile Small: `< 400px` (أجهزة الهواتف المدمجة مثل iPhone SE)
  - Mobile Standard: `400px - 767px`
  - Tablet: `768px - 991px`
  - Desktop: `992px - 1199px`
  - Large Desktop: `1200px+`

## 4. مؤشرات التصميم (The Three Dials)
- **Variance: Low-Mid**: هيكلية واضحة مستقرة تعزز الثقة والراحة النفسية لمستخدمي خدمات الحج والعمرة.
- **Motion: Mid**: انتقالات ناعمة عند التمرير (AOS fade/zoom)، هوفر ثلاثي الأبعاد خفيف بدون تشتيت، مراعاة تامة لـ `prefers-reduced-motion`.
- **Density: Balanced**: تباعد كريم ومريح للعين، وبطاقات ذات حواف ناعمة (`border-radius: 20px - 24px`) وظلال خفيفة ناعمة.

## 5. معايير التجاوب وسهولة الاستخدام (Responsive & Usability Laws)
1. ممنوع ظهور أي شريط تمرير أفقي (Horizontal Overflow) على الإطلاق.
2. عناصر الضغط واللمس (أزرار، روابط النافبار، حقول الإدخال) بارتفاع لا يقل عن `44px`.
3. القائمة في الموبايل (Navbar Collapse) تفتح بسلاسة وتغلق تلقائياً عند الضغط على الروابط.
4. كروت الخدمات تتناسب بشكل متساوٍ في الارتفاع والأزرار مع الحفاظ على وضوح الأسعار.
5. الهيرو سكشن في الموبايل يعرض صورة التطبيق بشكل متناسق ومضبوط بدون قطع أو خروج عن حدود الشاشة.
6. توافق تام مع الاتجاه العربي RTL بدون أخطاء في الـ paddings أو الـ margins المعكوسة.
