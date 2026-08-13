# 🐕 التصميم الميكانيكي للكلب الروبوتي (Quadruped Robot Dog)
### 🏢 المهمة التدريبية - شركة الأساليب الذكية (Smart Methods)

[![Onshape CAD](https://img.shields.io/badge/CAD_Platform-Onshape-0066FF.svg?logo=onshape&logoColor=white)](https://cad.onshape.com)
[![Robot Type](https://img.shields.io/badge/Kinematics-8--DoF_Quadruped-4CAF50.svg)](#-نظام-المفاصل-ودرجات-الحرية-kinematics--degrees-of-freedom)
[![Status](https://img.shields.io/badge/Status-Completed-success.svg)](#)
[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Organization](https://img.shields.io/badge/Sponsored_by-Smart_Methods-FF6F00.svg)](https://s-m.com.sa/)

---

## 📖 جدول المحتويات (Table of Contents)
- [نظرة عامة على المشروع (Overview)](#-نظرة-عامة-على-المشروع-overview)
- [معاينة التصميم ثلاثي الأبعاد (3D Model Preview)](#-معاينة-التصميم-ثلاثي-الأبعاد-3d-model-preview)
- [المواصفات الميكانيكية وتشريح الأجزاء (Mechanical BOM & Anatomy)](#-المواصفات-الميكانيكية-وتشريح-الأجزاء-mechanical-bom--anatomy)
- [نظام المفاصل ودرجات الحرية (Kinematics & Degrees of Freedom)](#-نظام-المفاصل-ودرجات-الحرية-kinematics--degrees-of-freedom)
- [إرشادات الطباعة ثلاثية الأبعاد (3D Printing Guidelines)](#-إرشادات-الطباعة-ثلاثية-الأبعاد-3d-printing-guidelines)
- [هيكلية المستودع (Repository Structure)](#-هيكلية-المستودع-repository-structure)
- [طريقة فتح والتعديل على التصميم (Onshape Workflow)](#-طريقة-فتح-والتعديل-على-التصميم-onshape-workflow)
- [معلومات المهندس والمشرف (Author & Credits)](#-معلومات-المهندس-والمشرف-author--credits)

---

## 🌟 نظرة عامة على المشروع (Overview)

يقدم هذا المستودع نموذج التصميم الميكانيكي الأولي والشامل لروبوت رباعي الأرجل (**Quadruped Robot Dog**) تم تصميمه وتجميعه بالكامل باستخدام منصة السحابة الهندسية **Onshape CAD** كجزء من مهام التدريب الميداني الصيفي لدى **شركة الأساليب الذكية (Smart Methods)**.

### 🎯 أهداف التصميم:
1. **البساطة الهندسية (Parametric Simplicity)**: تصميم موديولر يسهل تصنيعه وتجميعه عبر تقنيات الطباعة ثلاثية الأبعاد.
2. **محاكاة الحركة الحركية (Kinematics Simulation)**: تطبيق 8 مفاصل دورانية (**Revolute Mates**) تتيح حركة متقدمة ومستقرة للأرجل الأربعة لمحاكاة المشي الواقعي.
3. **توزيع الأحمال والاتزان**: مراعاة مركز الثقل (**Center of Mass**) في الهيكل الأوسط لدعم تثبيت البطارية ووحدات التحكم والمحركات السيرفو (Servos/Actuators).

---

## 📸 معاينة التصميم ثلاثي الأبعاد (3D Model Preview)

<div align="center">
  <img src="robot_dog_preview.png" alt="Robot Dog 3D Assembly Preview" width="850px" style="border-radius: 12px; box-shadow: 0 4px 20px rgba(0,0,0,0.15);" />
  <p><em>الشكل (1): التجميع الميكانيكي الكامل للكلب الروبوتي (Assembly 1) مع توضيح وضعية الوقوف وتوزيع الأطراف الأربعة.</em></p>
</div>

---

## 🔩 المواصفات الميكانيكية وتشريح الأجزاء (Mechanical BOM & Anatomy)

يتكون الروبوت من 3 أجزاء رئيسية تم تكرارها وتجميعها لتشكيل الهيكل الكامل:

| الجزء (Part) | المعرف في Onshape | الكمية (Qty) | اللون التمييزي | الوظيفة الميكانيكية |
| :--- | :--- | :---: | :---: | :--- |
| **الهيكل الرئيسي (Main Chassis / Torso)** | `Part 1 <1>` | 1 | 🔵 سماوي (Cyan) | الشاسيه المركزي الحامل للبطارية، اللوحة الرئيسية، ونقاط ارتكاز الأوراك الأربعة. |
| **الفخذ / الساق العلوية (Upper Leg / Thigh)** | `Part 2 <1..4>` | 4 | ⚪ رمادي (Grey) | ذراع التوصيل العلوي الذي يربط مفصل الورك بمفصل الركبة. |
| **الساق السفلية / القدم (Lower Leg / Shin)** | `Part 3 <1..4>` | 4 | 🔷 أزرق داكن (Dark Blue) | الطرف النهائي الملامس لسطح الأرض والمتحكم بمدى الارتفاع والخطو. |

---

## ⚙️ نظام المفاصل ودرجات الحرية (Kinematics & Degrees of Freedom)

يتميز الروبوت بـ **8 درجات حرية (8-DoF)** موزعة بواقع **2 DoF لكل طرف**، وتم بناؤها في بيئة التجميع باستخدام مفاصل دورانية محددة:

```mermaid
graph TD
    Chassis["🏛️ الهيكل الرئيسي (Part 1 - Torso)"]
    
    Chassis -->|"Revolute 1 (Hip Front-Right)"| FL_Upper["الجزء العلوي (Part 2 - FR)"]
    Chassis -->|"Revolute 2 (Hip Front-Left)"| FR_Upper["الجزء العلوي (Part 2 - FL)"]
    Chassis -->|"Revolute 3 (Hip Rear-Right)"| RL_Upper["الجزء العلوي (Part 2 - RR)"]
    Chassis -->|"Revolute 4 (Hip Rear-Left)"| RR_Upper["الجزء العلوي (Part 2 - RL)"]

    FL_Upper -->|"Revolute 5 (Knee Front-Right)"| FL_Lower["الساق السفلية (Part 3 - FR)"]
    FR_Upper -->|"Revolute 6 (Knee Front-Left)"| FR_Lower["الساق السفلية (Part 3 - FL)"]
    RL_Upper -->|"Revolute 7 (Knee Rear-Right)"| RL_Lower["الساق السفلية (Part 3 - RR)"]
    RR_Upper -->|"Revolute 8 (Knee Rear-Left)"| RR_Lower["الساق السفلية (Part 3 - RL)"]

    classDef torso fill:#5bc0de,stroke:#0275d8,stroke-width:2px,color:#fff;
    classDef upper fill:#777,stroke:#333,stroke-width:2px,color:#fff;
    classDef lower fill:#1e40af,stroke:#0f172a,stroke-width:2px,color:#fff;

    class Chassis torso;
    class FL_Upper,FR_Upper,RL_Upper,RR_Upper upper;
    class FL_Lower,FR_Lower,RL_Lower,RR_Lower lower;
```

### 📋 جدول المفاصل الحركية (Mate Features):
- **مفاصل الورك (Hip Revolute Mates 1-4)**: تتيح زاوية دوران على محور `Y/Z` للتأرجح الأمامي والخلفي للأرجل.
- **مفاصل الركبة (Knee Revolute Mates 5-8)**: تتيح ثني وبسط الساق السفلية لامتصاص الصدمات وتحقيق خطوة المشي.

---

## 🖨️ إرشادات الطباعة ثلاثية الأبعاد (3D Printing Guidelines)

تمت تهيئة ملفات الـ `STL` لتكون جاهزة للتصنيع عبر طابعات الـ FDM:

| المعيار (Parameter) | القيمة الموصى بها (Recommended Value) |
| :--- | :--- |
| **نوع المادة (Filament)** | `PLA+` أو `PETG` (لتحمل إجهاد المفاصل الميكانيكية) |
| **ارتفاع الطبقة (Layer Height)** | `0.20 mm` (دقة قياسية متوازنة بين السرعة والصلابة) |
| **كثافة الملء الداخلي (Infill)** | `30% - 40%` (نمط **Gyroid** أو **Grid** لصلابة الالتواء) |
| **عدد الجدران الخارجية (Wall Loops)** | `3 إلى 4 جدران` (Wall perimeters) |
| **الدعامات (Supports)** | يُفضل تفعيل Tree Supports عند مفاصل التثبيت الثنائية |

---

## 📁 هيكلية المستودع (Repository Structure)

```text
3D-dog-design/
├── README.md                     # التوثيق الشامل ودليل المشروع
├── robot_dog_preview.png         # لقطة الشاشة والصورة التوضيحية للتصميم
├── Part Studio 1 - Part 2.stl    # ملف STL للجزء العلوي من الأرجل (Upper Leg / Thigh)
└── Part Studio 1 - Part 3.stl    # ملف STL للجزء السفلي من الأرجل (Lower Leg / Shin)
```

---

## 🛠️ طريقة فتح والتعديل على التصميم (Onshape Workflow)

1. تسجيل الدخول إلى منصة [Onshape CAD](https://cad.onshape.com).
2. فتح المستند باسم المشروع: **`3d dog`**.
3. الانتقال إلى تبويب **`Part Studio 1`** لتعديل أبعاد القطع أو نمذجة مسارات مسامير التثبيت.
4. الانتقال إلى تبويب **`Assembly 1`** لمراجعة حركة المفاصل (**Animate Mates**) والتحقق من درجات الحرية ونطاق الحركة الميكانيكية.

---

## 👤 معلومات المهندس والمشرف (Author & Credits)

- **إعداد وتصميم المهندس**: خالد الغزواني (**Khalid Al-Ghazwani**) — [@alghzwanik9](https://github.com/alghzwanik9)
- **الجهة المشرفة**: شركة **الأساليب الذكية (Smart Methods)** — التدريب الصيفي للهندسة والذكاء الاصطناعي والروبوتات.

---
<div align="center">
  <sub>تم تطوير وتوثيق هذا المشروع وفق أعلى معايير التصميم الهندسي الميكانيكي 🚀</sub>
</div>
