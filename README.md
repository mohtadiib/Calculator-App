# 📱 Calculator – Kotlin + Jetpack Compose

آلة حاسبة Android حديثة مبنية بـ Kotlin و Jetpack Compose.

---

## هيكل المشروع

```
CalculatorApp/
├── app/
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/example/calculator/
│       │   ├── MainActivity.kt          ← الكود الرئيسي (Activity + ViewModel + UI)
│       │   └── ui/theme/
│       │       └── Theme.kt             ← الثيم الداكن
│       └── res/
│           └── values/
│               ├── strings.xml
│               └── themes.xml
├── gradle/
│   └── libs.versions.toml              ← Version Catalog
├── build.gradle.kts
└── settings.gradle.kts
```

---

## المتطلبات

| الأداة | الإصدار |
|--------|---------|
| Android Studio | Ladybug 2024.2+ |
| Kotlin | 2.0.21 |
| AGP | 8.5.2 |
| minSdk | 26 (Android 8) |
| targetSdk | 35 |

---

## خطوات التشغيل

1. **افتح Android Studio**
2. اختر **Open** → اختر مجلد `CalculatorApp`
3. انتظر حتى يكتمل **Gradle Sync**
4. اضغط **Run ▶** على محاكي أو هاتف حقيقي

---

## التقنيات المستخدمة

- **Jetpack Compose** – واجهة المستخدم
- **ViewModel** – إدارة الحالة وعمليات الحساب
- **Material 3** – التصميم
- **BigDecimal** – دقة الحسابات
- **Edge-to-Edge** – الشاشة الكاملة
- **Ripple Effect** – تأثير الضغط على الأزرار

---

## الميزات

- ✅ تصميم داكن أنيق بألوان برتقالية
- ✅ عرض التعبير الحسابي فوق النتيجة
- ✅ دعم الأعداد العشرية
- ✅ النسبة المئوية وتغيير الإشارة
- ✅ حساب دقيق بـ BigDecimal
- ✅ دعم الشاشات بالحواف (Edge-to-Edge)
