> ℹ️ أداة بسيطة لأغراض تعليمية وتجريبية. | A simple tool for educational and demo purposes.

# 🔍 أداة فحص المواقع المتقدمة

> أداة متكاملة لفحص المواقع الإلكترونية وجمع المعلومات وتحليل النظام وعرض المواقع في نافذة مدمجة

<div align="center">
  
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Font Awesome](https://img.shields.io/badge/Font_Awesome-339AF0?style=for-the-badge&logo=fontawesome&logoColor=white)

</div>

---

## 📖 عن المشروع

**أداة فحص المواقع المتقدمة** هي تطبيق ويب تفاعلي باللغة العربية يسمح للمستخدمين بفحص وتحليل المواقع الإلكترونية، وجمع معلومات شاملة عن النظام والموقع والشبكة والأمان، مع إمكانية عرض الموقع في نافذة مدمجة.

### 🎯 المميزات الرئيسية

| الميزة | الوصف |
|--------|-------|
| 📊 معلومات النظام | عرض IP، اسم الجهاز، نظام التشغيل، المتصفح، دقة الشاشة |
| 🔍 فحص المواقع | تحليل شامل للمواقع الإلكترونية |
| 🛡️ فحص الأمان | تحليل SSL، HSTS، CSP، حماية XSS |
| 🌐 معلومات الشبكة | عرض CDN، الخادم، المنافذ، الرؤوس |
| 🖥️ عرض الموقع | عرض الموقع في نافذة مدمجة (iframe) |
| ⚙️ خيارات متقدمة | تخصيص الفحص حسب الاحتياج |

---

## 🚀 طريقة الاستخدام

### الخطوات الأساسية

1. **فتح التطبيق**
   - افتح ملف `index.html` في أي متصفح حديث

2. **إدخال رابط الموقع**
3. **اختيار خيارات الفحص**
   - ☑️ عرض الموقع في نافذة مدمجة
   - ☑️ جمع معلومات الـ IP والاستضافة
   - ☑️ فحص البروتوكولات
   - ☑️ فحص الأمان
   - ☑️ فحص رؤوس الاستجابة

4. **تنفيذ الفحص**
   - 🔍 **فحص الموقع المتقدم**: فحص عادي سريع
   - 📡 **فحص عميق**: فحص شامل يستغرق وقت أطول
   - 🔄 **تحديث معلومات النظام**: تحديث بيانات النظام

### عرض النتائج

تظهر النتائج في **4 علامات تبويب**:

| التبويب | المحتوى |
|---------|---------|
| 🖥️ عرض الموقع | عرض الموقع في iframe مع أدوات التحكم |
| 📄 معلومات الموقع | الرابط، IP، الاستضافة، SSL، وقت الاستجابة |
| 🌐 معلومات الشبكة | CDN، الخادم، المنافذ، الرؤوس، الكوكيز |
| 🔒 معلومات الأمان | HTTPS، HSTS، CSP، حماية XSS، الثغرات |

---

## 🛠️ التقنيات المستخدمة

| التقنية | الإصدار | الاستخدام |
|---------|---------|-----------|
| HTML5 | - | هيكل الصفحة |
| CSS3 | - | التصميم والتجاوب |
| JavaScript | ES6+ | المنطق والتفاعلات |
| Font Awesome | 6.4.0 | الأيقونات |

### المتطلبات
- ✅ متصفح حديث (Chrome 90+، Firefox 88+، Safari 14+، Edge 90+)
- ✅ اتصال بالإنترنت (لتحميل Font Awesome)
- ✅ تفعيل JavaScript

---

## 📁 هيكل المشروع



### محتويات index.html

```html
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أداة فحص المواقع المتقدمة</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>/* جميع أنماط CSS */</style>
</head>
<body>
    <div class="container">
        <!-- معلومات النظام -->
        <!-- قسم فحص الموقع -->
        <!-- عرض النتائج -->
    </div>
    <script>/* جميع أكواد JavaScript */</script>
</body>
</html>
