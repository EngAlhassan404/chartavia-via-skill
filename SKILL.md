---
name: via-language
description: >-
  Write, review, translate (Arabic/English), and debug indicators and automated
  trading experts in Chartavia's Via (ڤيا) scripting language. Use whenever the
  user mentions Via, ڤيا, Chartavia, شارتاڤيا, or asks to build or fix a
  Chartavia indicator or expert.
---

# Chartavia Via Language (لغة ڤيا)

Via is Chartavia's domain-specific scripting language for technical indicators
and automated backtested strategies (experts). Scripts execute bar-by-bar from
oldest to newest, and every keyword has both an English and an Arabic spelling.

## Core Rules & Conventions

1. **Header First**:
   - Indicator on price pane: `indicator "Name" overlay` (or `مؤشر "الاسم" على_السعر`)
   - Indicator in separate pane: `indicator "Name"` (or `مؤشر "الاسم"`)
   - Automated strategy: `expert "Name"` (or `خبير "الاسم"`)
2. **Strict Separation (Indicator vs Expert)**:
   - `indicator` scripts **cannot** use `buy`, `sell`, `exit`, `stop`, `target`, or `option`.
   - `expert` scripts always run on the price pane, execute orders on the next bar's open, and check `stop`/`target` intrabar.
3. **State & Series**:
   - `let x = expr` (`اجعل`) recomputes every bar.
   - `keep x = expr` (`احفظ`) initializes once and persists across bars; update with `x := new_expr`.
   - `input n = 14 "Label" 1..200` (`مدخل`) exposes user settings.
   - `fn name(a, b) = expr` (`دالة`) defines pure helper functions (cannot draw or trade).
4. **Safety & Engine Limits**:
   - Max 5,000 loop iterations per bar (`repeat ... end`), 5M operations, 1.5s runtime.
   - Max 16 `draw`, 8 `level`, 500 `mark`, 500 `new_line` objects; `panel`/`cell` grid is 30 rows (0–29) x 12 cols (0–11).
   - Comparing with `none` (`لاشيء`) returns `no` (`لا`); division by zero returns `none`.
   - Use `htf(field, minutes, back=0)` for non-repainting higher-timeframe data.

## Reference & Examples

For the complete function catalog (Averages, Window Stats, Studies, Via 0.2 Lists,
Chart Objects & Panels, Text/Time/HTF, Math), full English–Arabic keyword mapping,
and 10 complete runnable examples, read:
- [via-reference.md](./references/via-reference.md)
