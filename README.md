# مهارة لغة ڤيا (Chartavia Via Language Skill)

مهارة مفتوحة بصيغة `SKILL.md` القياسية تمنح **أي وكيل أو نموذج ذكاء اصطناعي** (مثل: **Gemini / Antigravity، Claude / Claude Code، ChatGPT / Codex، Qwen، Cursor** وغيرها) المعرفة الكاملة بلغة البرمجة **ڤيا (Via)** الخاصة بمنصة **شارتاڤيا (Chartavia)** لكتابة ومراجعة وترجمة وتصحيح المؤشرات الفنية وخبراء التداول الآلي (Experts) باللغتين **العربية والإنجليزية**.

- **المستودع:** `https://github.com/EngAlhassan404/chartavia-via-skill`
- **المصدر الرسمي للغة:** `https://chartavia.com/docs/via`

## المحتويات

```text
chartavia-via-skill/
├── SKILL.md                      # ملف تعريف المهارة والقواعد الأساسية وحدود التنفيذ
├── references/
│   └── via-reference.md          # المرجع الكامل: الدوال، ميزات Via 0.2، القاموس العربي، و10 أمثلة جاهزة
└── README.md                     # هذا الملف
```

## خطوات التثبيت والاستخدام

### 1. التثبيت المباشر (استنساخ عام)
```bash
git clone https://github.com/EngAlhassan404/chartavia-via-skill.git
```
بعد الاستنساخ، يمكنك استخدام المهارة مع أي وكيل ذكاء اصطناعي بأي من الطرق التالية:

### 2. التثبيت على مستوى المشروع (معيار `.agents/skills` المشترك)
يعمل هذا المسار مباشرة مع معظم وكلاء البرمجة الحديثة (Gemini / Antigravity / Codex / Cursor وغيرها):
```bash
git clone https://github.com/EngAlhassan404/chartavia-via-skill.git .agents/skills/via-language
```

### 3. التثبيت العام على مستوى الجهاز (حسب الوكيل المستخدم)
انسخ أو استنسخ المهارة في مجلد المهارات الخاص بالوكيل الذي تستخدمه:
- **Gemini / Antigravity:** `~/.gemini/config/skills/via-language`
- **Claude Code:** `~/.claude/skills/via-language` (أو `.claude/skills/via-language` داخل المشروع)
- **OpenAI Codex:** `~/.codex/skills/via-language`
- **Qwen / الوكلاء الأخرى:** ضعه في مجلد المهارات المعتمد للوكيل أو أرفق ملفات المهارة في المحادثة.

## كيفية الاستدعاء والاستخدام

- **في الوكلاء الداعمة للمهارات (`SKILL.md`):** يكتشف الوكيل المهارة تلقائياً، وتُفعَّل فور ذكرك لكلمات مثل **ڤيا**، **Via**، **شارتاڤيا**، **Chartavia**، أو عند طلب كتابة أو تعديل مؤشر أو خبير تداول.
- **في أي محادثة أو نموذج ذكاء اصطناعي آخر:** يمكنك تمرير ملفي `SKILL.md` و `references/via-reference.md` كمرفقات أو في سياق المحادثة ليصبح النموذج قادراً على البرمجة بلغة ڤيا بدقة.

### أمثلة للاستدعاء
- `"اكتب لي مؤشر ڤيا (Via) يرسم تقاطع متوسطين أسيين مع تنبيهات بالعربي"`
- `"حوّل هذا المؤشر في لغة ڤيا إلى خبير تداول (expert) مع وقف خسارة بالـ ATR"`
- `"راجع كود Via التالي وتأكد من التزامه بحدود المحرك وعدم إعادة الرسم"`

## الإضافة الرسمية لـ Claude Code (خيار إضافي)

توفر منصة شارتاڤيا أيضاً إضافة رسمية خاصة ببيئة **Claude Code** عبر مستودع `mohamadmahdy9/chartavia-plugin`:

```text
/plugin marketplace add mohamadmahdy9/chartavia-plugin
/plugin install chartavia@chartavia
```

---

# Chartavia Via Language Skill

An open, agent-agnostic `SKILL.md` package that equips **any AI coding agent or LLM** (**Gemini / Antigravity, Claude / Claude Code, ChatGPT / Codex, Qwen, Cursor**, and others) with complete knowledge of **Chartavia's Via (ڤيا)** scripting language for writing, reviewing, translating (Arabic/English), and debugging technical indicators and automated trading experts.

- **Repository:** `https://github.com/EngAlhassan404/chartavia-via-skill`
- **Official Language Docs:** `https://chartavia.com/docs/via`

## Structure

```text
chartavia-via-skill/
├── SKILL.md                      # Core skill definition, syntax rules, and engine limits
├── references/
│   └── via-reference.md          # Complete reference: functions, Via 0.2 APIs, Arabic keywords, 10 examples
└── README.md                     # This file
```

## Installation & Setup

### 1. Direct Clone
```bash
git clone https://github.com/EngAlhassan404/chartavia-via-skill.git
```

### 2. Project-Level Installation (Shared `.agents/skills` Standard)
Works out of the box with most modern AI coding agents (Gemini, Antigravity, Codex, Cursor, etc.):
```bash
git clone https://github.com/EngAlhassan404/chartavia-via-skill.git .agents/skills/via-language
```

### 3. Global Installation (By Agent)
Clone into your preferred agent's global skills directory:
- **Gemini / Antigravity:** `~/.gemini/config/skills/via-language`
- **Claude Code:** `~/.claude/skills/via-language` (or `.claude/skills/via-language` per project)
- **OpenAI Codex:** `~/.codex/skills/via-language`
- **Qwen / Other Agents:** Place in your agent's skills directory or attach `SKILL.md` and `references/via-reference.md` directly in context.

## How to Invoke and Use

- **Skill-capable agents (`SKILL.md`):** Discovered automatically and activated whenever you mention **Via**, **ڤيا**, **Chartavia**, **شارتاڤيا**, or ask to write, translate, or debug a Chartavia indicator or expert.
- **Any LLM chat:** Attach or paste `SKILL.md` and `references/via-reference.md` into your prompt/context.

### Example Prompts
- `"Write a Via indicator using htf() and a dashboard panel() to track daily high/low"`
- `"Convert this Via indicator into an expert with ATR stop and target"`
- `"Translate this Via script to Arabic keywords"`

## Official Claude Code Plugin (Optional)

Chartavia also provides an official **Claude Code** plugin (`mohamadmahdy9/chartavia-plugin`):

```text
/plugin marketplace add mohamadmahdy9/chartavia-plugin
/plugin install chartavia@chartavia
```
