# مهارة لغة ڤيا (Chartavia Via Language Skill)

مهارة مخصصة لوكيل **Antigravity** تمنحه المعرفة الكاملة بلغة البرمجة **ڤيا (Via)** الخاصة بمنصة **شارتاڤيا (Chartavia)** لكتابة ومراجعة وترجمة وتصحيح المؤشرات الفنية وخبراء التداول الآلي (Experts) باللغتين **العربية والإنجليزية**.

- **المستودع:** `https://github.com/EngAlhassan404/chartavia-via-skill`
- **المصدر الرسمي للغة:** `https://chartavia.com/docs/via`

## المحتويات

```text
via-language/
├── SKILL.md                      # ملف تعريف المهارة والقواعد الأساسية وحدود التنفيذ
├── references/
│   └── via-reference.md          # المرجع الكامل: الدوال، ميزات Via 0.2، القاموس العربي، و10 أمثلة جاهزة
└── README.md                     # هذا الملف
```

## خطوات التثبيت في Antigravity

### 1. التثبيت العام (متاح في جميع المشاريع)
- **Linux / macOS:**
  ```bash
  git clone https://github.com/EngAlhassan404/chartavia-via-skill.git ~/.gemini/config/skills/via-language
  ```
- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/EngAlhassan404/chartavia-via-skill.git "$env:USERPROFILE\.gemini\config\skills\via-language"
  ```

### 2. التثبيت على مستوى مشروع محدد
```bash
git clone https://github.com/EngAlhassan404/chartavia-via-skill.git .agents/skills/via-language
```

## كيفية الاستدعاء والاستخدام

تعمل المهارة بنظام **التحميل التدريجي (Progressive Disclosure)** في Antigravity؛ بمجرد وجود مجلد `via-language` في مسار المهارات، يقرأ الوكيل وصفها تلقائياً ويستدعيها فور ذكرك لكلمات مثل: **ڤيا**، **Via**، **شارتاڤيا**، **Chartavia**، أو عند طلب كتابة أو تعديل مؤشر أو خبير تداول.

### أمثلة للاستدعاء في المحادثة
- `"اكتب لي مؤشر ڤيا (Via) يرسم تقاطع متوسطين أسيين مع تنبيهات بالعربي"`
- `"حوّل هذا المؤشر في لغة ڤيا إلى خبير تداول (expert) مع وقف خسارة بالـ ATR"`
- `"راجع كود Via التالي وتأكد من التزامه بحدود المحرك وعدم إعادة الرسم"`

## الإضافة الرسمية لـ Claude Code (للمرجعية)

توفر منصة شارتاڤيا أيضاً إضافة رسمية خاصة ببيئة **Claude Code** عبر مستودع `mohamadmahdy9/chartavia-plugin`، ويمكن تثبيتها داخل Claude Code بالأوامر التالية:

```text
/plugin marketplace add mohamadmahdy9/chartavia-plugin
/plugin install chartavia@chartavia
```

> **ملاحظة:** أوامر `/plugin` أعلاه مخصصة لـ **Claude Code**، بينما هذا المستودع مصمم ومهيأ مباشرة بصيغة **Antigravity Skill** (`SKILL.md` + `references/`).

---

# Chartavia Via Language Skill

An **Antigravity** skill that equips the agent with full knowledge of **Chartavia's Via (ڤيا)** scripting language for writing, reviewing, translating (Arabic/English), and debugging technical indicators and automated trading experts.

- **Repository:** `https://github.com/EngAlhassan404/chartavia-via-skill`
- **Official Language Docs:** `https://chartavia.com/docs/via`

## Structure

```text
via-language/
├── SKILL.md                      # Core skill definition, syntax rules, and engine limits
├── references/
│   └── via-reference.md          # Complete reference: functions, Via 0.2 APIs, Arabic keywords, 10 examples
└── README.md                     # This file
```

## Installation in Antigravity

### 1. Global Installation (Available Across All Workspaces)
- **Linux / macOS:**
  ```bash
  git clone https://github.com/EngAlhassan404/chartavia-via-skill.git ~/.gemini/config/skills/via-language
  ```
- **Windows (PowerShell):**
  ```powershell
  git clone https://github.com/EngAlhassan404/chartavia-via-skill.git "$env:USERPROFILE\.gemini\config\skills\via-language"
  ```

### 2. Project-Local Installation
```bash
git clone https://github.com/EngAlhassan404/chartavia-via-skill.git .agents/skills/via-language
```

## How to Invoke and Use

Antigravity discovers `SKILL.md` automatically via **Progressive Disclosure**. Whenever you mention **Via**, **ڤيا**, **Chartavia**, **شارتاڤيا**, or ask to build, translate, or debug a Chartavia indicator or expert, the agent activates this skill and loads `references/via-reference.md` on demand.

### Example Prompts
- `"Write a Via indicator using htf() and a dashboard panel() to track daily high/low"`
- `"Convert this Via indicator into an expert with ATR stop and target"`
- `"Translate this Via script to Arabic keywords"`

## Official Claude Code Plugin (Reference)

Chartavia also provides an official **Claude Code** plugin (`mohamadmahdy9/chartavia-plugin`), which can be installed inside Claude Code using:

```text
/plugin marketplace add mohamadmahdy9/chartavia-plugin
/plugin install chartavia@chartavia
```

> **Note:** The `/plugin` commands above are for **Claude Code**. This repository is packaged natively as an **Antigravity Skill** (`SKILL.md` + `references/`).
