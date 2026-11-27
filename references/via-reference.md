# Via (ڤيا) — Complete Language Reference

Source: `https://chartavia.com/docs/via` (Chartavia)

Via is a small, sandboxed scripting language for writing technical indicators and automated strategies (experts) and testing them on real data inside Chartavia. A script runs once per bar, oldest to newest, and every keyword has both an English and an Arabic spelling (which can be mixed in one script).

---

## 1. Getting Started & Script Headers

First line declares script type and name:

```via
indicator "My average" overlay   # overlay = draw on the price pane
expert "My strategy"              # an expert can place orders (always on price pane)
```

One statement per line; `#` starts a comment; long lines can continue after a comma, open bracket, or operator.

### Package Metadata (`info`)
Optional metadata lines after the header for sharing/publishing in the Chartavia marketplace/library:

```via
info version "1.2.0"
info author "nour"
info description "Trend filter with two averages"
info license "commercial"
info id "nour.trend-filter"
```

---

## 2. Basics: Values & Names

### Values
- `number`: `14`, `0.5`, `2e3`, `1_000`
- `bool`: `yes`, `no` (or `true` / `false`; Arabic `نعم` / `لا`)
- `text`: `"Fast"` (for names, labels, and alerts)
- `color`: `blue`, `#7480ff`, `#7480ff80`
- `empty`: `none` (no value on this bar; Arabic `لاشيء`)

### Names
- `let x = expr` (`اجعل`) — series recomputed on every bar.
- `keep x = expr` (`احفظ`) — persists across bars; evaluated once, mutated with `x := ...`.
- `input n = 14 "Label" 1..200` (`مدخل`) — user-configurable input.
- `fn mid(a, b) = (a + b) / 2` (`دالة`) — pure user function (cannot draw or trade).
- `let (a, b, c) = macd(close, 12, 26, 9)` — tuple unpacking.
- Arabic identifiers are supported (e.g. `اجعل المتوسط = متوسط(إغلاق, 20)`).

---

## 3. Bar Data (Built-in Series)

| English | Arabic | Description |
| :--- | :--- | :--- |
| `open` | `افتتاح` | Bar open price |
| `high` | `أعلى` | Bar high price |
| `low` | `أدنى` | Bar low price |
| `close` | `إغلاق` | Bar close price |
| `volume` | `حجم` | Bar volume |
| `time` | `وقت` | Bar open time (UTC ms) |
| `bar` | `شمعة` | Bar index (`0` = oldest) |
| `median` | — | `(high + low) / 2` |
| `typical` | — | `(high + low + close) / 3` |
| `last` | `أخيرة` | `yes` on newest bar only |

**Expert-only built-ins:**
- `position`: `1` (long), `-1` (short), `0` (flat)
- `entry_price`, `bars_in_trade`, `equity`, `profit`

Access past bars with `prev(close, 3)` (`سابق`).

---

## 4. Operators & Control Flow

### Operators
- Ternary: `x ? a : b`
- Logic: `or`, `and`, `not`
- Comparisons: `== != < <= > >=` (comparing with `none` yields `no`)
- Arithmetic: `+ - * / % ^` (`^` = power; division by zero yields `none`)

### Conditions & Loops
- Multi-line: `if ... then ... elif ... then ... else ... end`
- Single-line: `if cond then stmt`
- Loop: `repeat i from 1 to 10 ... end` (capped at **5,000** iterations per bar)

---

## 5. Functions

Functions with a length `n` return `none` until enough bars exist.

### Averages and Smoothing
- `avg(x, n)` — Simple average of the last `n` values.
- `ema(x, n)` — Exponential average, weight `2/(n+1)`, seeded with the simple average.
- `wma(x, n)` — Linearly weighted average (newest weighs most).
- `smooth(x, n)` — Wilder smoothing, weight `1/n`.
- `hull(x, n)` — Fast, low-lag Hull-style average.
- `vwap()` — Volume-weighted average price, resets every UTC day.

### Window Statistics
- `sum(x, n)` — Sum of the last `n` values.
- `highest(x, n)` — Highest of the last `n` values.
- `lowest(x, n)` — Lowest of the last `n` values.
- `stdev(x, n)` — Standard deviation of the last `n` values.
- `median_of(x, n)` — Median of the last `n` values.
- `since_high(x, n)` — Bars since the highest value in the window (`0` = this bar).
- `since_low(x, n)` — Bars since the lowest value in the window.

### Bar to Bar
- `prev(x, k = 1)` — Value of `x` `k` bars ago.
- `change(x, k = 1)` — `x` minus its value `k` bars ago.
- `pct(x, k = 1)` — Percent change over `k` bars.
- `crossup(a, b)` — `yes` on the bar where `a` goes from `<= b` to `> b`.
- `crossdown(a, b)` — `yes` on the bar where `a` goes from `>= b` to `< b`.
- `rising(x, n)` — `x` grew on each of the last `n` bars.
- `falling(x, n)` — `x` dropped on each of the last `n` bars.
- `bars_since(cond)` — Bars since `cond` was last `yes` (`none` if never).
- `either(x, fallback)` — `x`, or `fallback` when `x` is `none`.

### Ready-made Studies
- `rsi(x, n)` — Relative strength index, `0` to `100`.
- `atr(n)` — Average true range (Wilder).
- `true_range()` — True range of this bar.
- `macd(x, fast, slow, signal)` — Returns `(line, signal, hist)`.
- `bands(x, n, k)` — Standard deviation bands. Returns `(upper, middle, lower)`.
- `stoch(n, k_smooth, d_smooth)` — Stochastic oscillator. Returns `(k, d)`.
- `adx(n)` — Trend strength. Returns `(adx, plus, minus)`.
- `cci(n)` — Commodity channel index.
- `mfi(n)` — Money flow index, `0` to `100`.
- `obv()` — On-balance volume.
- `willr(n)` — Williams range, `-100` to `0`.
- `momentum(x, n)` — `x` minus `x` `n` bars ago.

### Lists (Via 0.2)
- `list(a, b, ...)` — New list, empty or with items. Use `keep` to persist across bars.
- `push(xs, v)` — Add `v` at the end; returns new length.
- `push_front(xs, v)` — Add `v` at the start.
- `pop(xs)` — Remove and return the last item.
- `pop_front(xs)` — Remove and return the first item.
- `get(xs, i)` — Item `i` (`0` = first, `-1` = last), or `none`.
- `put(xs, i, v)` — Replace item `i`.
- `remove(xs, i)` — Remove item `i` and return it.
- `clear(xs)` — Empty the list.
- `len(xs)` — Number of items.
- `list_max(xs)` / `list_min(xs)` / `list_sum(xs)` — Max / Min / Sum of numbers in the list.

### Chart Objects and Panel (Via 0.2)
- `new_line(bar1, price1, bar2, price2, color?, width?, style?, extend?)` — Draw line and return id. `style`: `"solid"`, `"dashed"`, `"dotted"`; `extend`: `"none"`, `"right"`, `"left"`, `"both"`. Max **500** lines (oldest removed first).
- `new_box(bar1, top, bar2, bottom, color?, fill?, text?)` — Draw filled rectangle and return id.
- `new_label(bar, price, text, color?, where?, text_color?)` — Write text at a point; `where`: `"above"`, `"below"`, `"center"`, `"right"`, `"left"`.
- `move(id, bar1, price1, bar2?, price2?)` — Move an object's points.
- `stretch(id, bar2)` — Move only the right end (e.g. keep a box running to `bar`).
- `retext(id, text)` — Change a label's or box's text.
- `recolor(id, color, fill?)` — Change an object's colors.
- `erase(id)` — Delete an object.
- `exists(id)` — `yes` while the object is on the chart.
- `x1_of(id)` / `y1_of(id)` / `x2_of(id)` / `y2_of(id)` — Coordinates of object endpoints.
- `cell(row, col, text, color?, background?)` — Write dashboard panel cell (`row` `0..29`, `col` `0..11`). Shows values from newest bar.
- `panel(where)` — Panel position: `"top_right"` (default), `"top_left"`, `"bottom_right"`, `"bottom_left"`.

### Text, Time and Higher Timeframes (Via 0.2)
- `to_text(x, digits?)` — Convert number to text. `+` joins text (`"RSI " + to_text(r, 1)`).
- `hour(tz?)` / `minute(tz?)` / `weekday(tz?)` (`1`=Mon..`7`=Sun) / `monthday(tz?)` / `month(tz?)` / `year(tz?)` — Bar open time components (`tz` = hours from UTC).
- `in_session(start, end, tz?)` — `yes` when bar opens inside `hhmm` daily window (may cross midnight).
- `bar_minutes()` — Chart timeframe in minutes.
- `htf(field, minutes, back = 0)` — Non-repainting higher-timeframe `"open"|"high"|"low"|"close"` built from chart bars (`back = 0` forming bar, `1` last finished bar).

### Math
- `abs(x)`, `min(a, b, ...)`, `max(a, b, ...)`, `round(x, digits = 0)`, `floor(x)`, `ceil(x)`, `sqrt(x)`, `log(x)`, `exp(x)`, `pow(a, b)`, `clamp(x, lo, hi)`, `sign(x)`, `fade(color, alpha)` (`alpha` `0..1`).

---

## 6. Drawing, Colors & Alerts

```via
draw <value> [name "label"] [as line|columns|dots|area|steps] [color <color>] [width 1..4]
level <number> [name "label"] [color <color>] [dashed]
mark above|below "text" [color <color>]
paint <color>          # colors this bar
```

- `draw` and `level` go at the top level only (not inside `if`). Use `cond ? x : none` to draw selectively.
- Limits: **16** draws, **8** levels, **500** marks.
- **Named Colors** (theme-adaptive): `blue` (`#7480ff`), `white` (`#f3efe7`), `ink` (`#17161a`), `gray` (`#8c8578`), `sky` (`#6fa8ff`), `gold` (`#ffb547`), `sand` (`#c9b48a`), `rose` (`#ff6a8c`), `mint` (`#5fc9a8`), `violet` (`#a08cff`).
- **Alerts**: `alert "RSI back above 30 at {close}"` (`{name}` interpolates variable values).

---

## 7. Experts & Backtests (Indicator vs Expert)

- **Indicators** (`indicator`) only analyze and draw; they **cannot** place orders or use `option`.
- **Experts** (`expert`) always run on the price pane, execute orders on the **next bar's open**, and check `stop`/`target` intrabar.

### Trading Statements
- `buy [size]` — Go long (closes a short first). `size` is % of equity.
- `sell [size]` — Go short (closes a long first).
- `exit` — Close any open position.
- `stop price` — Protective stop for the position.
- `target price` — Take-profit for the position.

### Expert Options
- `option capital = 10000` (default `10000`) — Starting cash.
- `option fee = 0.1` (default `0`) — Fee % per fill.
- `option size = 100` (default `100`) — Default order size, % of equity.
- `option shorts = no` (default `yes`) — When `no`, `sell` only closes longs.

---

## 8. Limits & Safety

- Sandboxed execution (no network, file, or page access).
- Max **5,000** loop iterations per bar, **5 million** operations, **1.5s** runtime.
- Errors report line & column with "Did you mean...?" suggestions in both English and Arabic.

---

## 9. Arabic Keywords & Function Names

### Keywords

| English | العربية | English | العربية |
| :--- | :--- | :--- | :--- |
| `indicator` | `مؤشر` | `mark` | `علامة` |
| `expert` | `خبير` | `above` | `فوق` |
| `overlay` | `على_السعر` | `below` | `تحت` |
| `input` | `مدخل` | `paint` | `لوّن` \| `لون` |
| `option` | `خيار` | `alert` | `نبّه` \| `نبه` |
| `info` | `معلومة` | `buy` | `اشتر` \| `اشتري` |
| `let` | `اجعل` | `sell` | `بع` \| `بيع` |
| `keep` | `احفظ` | `exit` | `اخرج` |
| `fn` | `دالة` | `stop` | `وقف` |
| `if` | `إذا` \| `اذا` | `target` | `هدف` |
| `then` | `إذن` \| `اذن` | `name` | `باسم` |
| `elif` | `وإلا_إذا` \| `والا_اذا` | `color` | `بلون` |
| `else` | `وإلا` \| `والا` | `width` | `بسمك` |
| `end` | `نهاية` | `as` | `كـ` |
| `repeat` | `كرر` | `dashed` | `متقطع` |
| `from` | `من` | `and` | `و` |
| `to` | `إلى` \| `الى` | `or` | `أو` \| `او` |
| `draw` | `ارسم` | `not` | `ليس` |
| `level` | `مستوى` | `yes` / `no` / `none` | `نعم` / `لا` / `لاشيء` |

### Arabic Function Names
`متوسط = avg`, `متوسط_أسي = ema`, `سابق = prev`, `تقاطع_صاعد = crossup`, `تقاطع_هابط = crossdown`, `أعلى_قيمة = highest`, `أدنى_قيمة = lowest`, `مجموع = sum`, `انحراف = stdev`, `قوة_نسبية = rsi`, `مدى_حقيقي = atr`, `قيمة_مطلقة = abs`, `تقريب = round`, `أكبر = max`, `أصغر = min`, `قائمة = list`, `أضف = push`, `اسحب = pop`, `عنصر = get`, `عدد = len`, `خط_جديد = new_line`, `صندوق_جديد = new_box`, `لافتة_جديدة = new_label`, `حرّك = move`, `امسح = erase`, `خلية = cell`, `لوحة = panel`, `نص = to_text`, `ساعة = hour`, `فريم_أعلى = htf`.

---

## 10. Official Runnable Examples (10 Examples)

### 1. Two moving averages with cross marks (`#ex-two-averages`)
```via
indicator "Two averages" overlay

input fast = 9  "Fast period"  1..200
input slow = 21 "Slow period"  1..400

let a = ema(close, fast)
let b = ema(close, slow)

draw a name "Fast" color blue
draw b name "Slow" color white width 2

if crossup(a, b) then
  mark below "▲" color blue
  alert "Fast average crossed above slow at {close}"
end
if crossdown(a, b) then
  mark above "▼" color gray
  alert "Fast average crossed below slow at {close}"
end
```

### 2. RSI with zones and colored line (`#ex-rsi-zones`)
```via
indicator "RSI zones"

input length = 14 "Length" 2..100
input upper = 70 "Overbought" 50..100
input lower = 30 "Oversold" 0..50

let r = rsi(close, length)

draw r name "RSI" color r > upper ? rose : r < lower ? mint : blue width 2
level upper name "Overbought" color gray dashed
level 50 color fade(gray, 0.4)
level lower name "Oversold" color gray dashed

if crossdown(r, upper) then alert "RSI left the overbought zone: {r}"
if crossup(r, lower) then alert "RSI left the oversold zone: {r}"
```

### 3. Volatility bands with squeeze highlight (`#ex-bands-squeeze`)
```via
indicator "Bands squeeze" overlay

input length = 20 "Length" 5..200
input dev = 2 "Width (deviations)"

let (up, mid, dn) = bands(close, length, dev)
let spread = (up - dn) / mid * 100
let tight = spread < lowest(spread, 120) * 1.1

draw up name "Upper" color fade(blue, 0.8)
draw mid name "Middle" color gray
draw dn name "Lower" color fade(blue, 0.8)

if tight then paint fade(gold, 0.35)
if tight and not prev(tight) then mark above "squeeze" color gold
```

### 4. MACD with colored histogram (`#ex-macd-columns`)
```via
indicator "MACD columns"

input fast = 12
input slow = 26
input signal = 9

let (line, sig, hist) = macd(close, fast, slow, signal)
let growing = hist > prev(hist)

draw hist name "Histogram" as columns color hist >= 0 ? (growing ? blue : fade(blue, 0.5)) : (growing ? fade(rose, 0.5) : rose)
draw line name "MACD" color white
draw sig name "Signal" color gold
level 0 color fade(gray, 0.5)
```

### 5. ATR trailing trend line using `keep` (`#ex-trailing-trend`)
```via
indicator "Trailing trend" overlay

input length = 10 "ATR length" 1..100
input mult = 3 "Multiplier"

let band = atr(length) * mult
keep trail = close
keep dir = 1

if dir == 1 then
  trail := max(trail, close - band)
  if close < trail then
    dir := -1
    trail := close + band
    mark above "▼" color rose
  end
else
  trail := min(trail, close + band)
  if close > trail then
    dir := 1
    trail := close - band
    mark below "▲" color blue
  end
end

draw bar > length ? trail : none name "Trail" as steps color dir == 1 ? blue : rose width 2
```

### 6. Full script written in Arabic (`#ex-arabic`)
```via
مؤشر "اتجاه السعر" على_السعر

مدخل الفترة = 50 "فترة المتوسط" 5..400

اجعل المتوسط = متوسط(إغلاق, الفترة)
اجعل فوقه = إغلاق > المتوسط

ارسم المتوسط باسم "المتوسط" بلون فوقه ? أزرق : رمادي بسمك 2

إذا تقاطع_صاعد(إغلاق, المتوسط) إذن
  علامة تحت "صعود" بلون أزرق
  نبّه "السعر عدّى فوق المتوسط عند {إغلاق}"
نهاية
```

### 7. Swing structure with zones and a panel — Via 0.2 (`#ex-swing-structure`)
```via
indicator "Swing structure" overlay

input n = 5 "Swing strength" 2..30
input maxZones = 5 "Zones to keep" 1..20

# a swing high is the highest high of 2n+1 bars, found n bars after it happened
let ph = prev(high, n)
let pl = prev(low, n)
let bodyLow = prev(min(open, close), n)
let isHigh = bar >= 2 * n and highest(high, 2 * n + 1) == ph
let isLow = bar >= 2 * n and lowest(low, 2 * n + 1) == pl

keep lastHigh = none
keep lastLow = none
keep highLine = none
keep lowLine = none
keep trend = 0
keep zones = list()

if isHigh then
  new_label(bar - n, ph, ph > either(lastHigh, ph) ? "HH" : "LH", ph > either(lastHigh, ph) ? white : gray, "above")
  lastHigh := ph
  erase(highLine)
  highLine := new_line(bar - n, ph, bar, ph, gray, 1, "dashed", "right")
end

if isLow then
  new_label(bar - n, pl, pl < either(lastLow, pl) ? "LL" : "HL", pl < either(lastLow, pl) ? rose : blue, "below")
  lastLow := pl
  erase(lowLine)
  lowLine := new_line(bar - n, pl, bar, pl, gray, 1, "dashed", "right")
  # demand zone: from the swing low up to that candle's body
  push(zones, new_box(bar - n, bodyLow, bar, pl, blue, fade(blue, 0.12)))
  if len(zones) > maxZones then erase(pop_front(zones))
end

# keep zones running to the current bar until price closes below them
if len(zones) > 0 then
  repeat k from len(zones) - 1 to 0
    if close < y2_of(get(zones, k)) then
      erase(remove(zones, k))
    else
      stretch(get(zones, k), bar)
    end
  end
end

if close > lastHigh and trend != 1 then
  trend := 1
  mark below "▲" color white
  alert "Broke above the last swing high at {close}"
end
if close < lastLow and trend != -1 then
  trend := -1
  mark above "▼" color rose
  alert "Broke below the last swing low at {close}"
end

cell(0, 0, "Trend", gray)
cell(0, 1, trend == 1 ? "Up" : trend == -1 ? "Down" : "-", white, trend == 1 ? fade(blue, 0.5) : trend == -1 ? fade(rose, 0.5) : none)
cell(1, 0, "Last high", gray)
cell(1, 1, to_text(lastHigh, 2))
cell(2, 0, "Last low", gray)
cell(2, 1, to_text(lastLow, 2))
cell(3, 0, "Zones", gray)
cell(3, 1, len(zones))
```

### 8. Expert: trade the average cross (`#ex-expert-average-cross`)
```via
expert "Average cross"

option capital = 10000
option fee = 0.1
option size = 100

input fast = 9 "Fast" 1..200
input slow = 21 "Slow" 2..400

let a = ema(close, fast)
let b = ema(close, slow)
draw a name "Fast" color blue
draw b name "Slow" color white

if crossup(a, b) then buy
if crossdown(a, b) then sell
```

### 9. Expert: RSI mean reversion with stop and target (`#ex-expert-rsi-reversion`)
```via
expert "RSI reversion"

option capital = 10000
option fee = 0.1
option shorts = no

input length = 14
input entry = 30 "Buy below" 5..50
input stop_pct = 3 "Stop %" 0.5..20
input target_pct = 6 "Target %" 0.5..50

let r = rsi(close, length)

if position == 0 and crossup(r, entry) then
  buy
  stop close * (1 - stop_pct / 100)
  target close * (1 + target_pct / 100)
  mark below "buy" color blue
end

if position == 1 and r > 70 then exit
```

### 10. Expert: channel breakout with ATR stop (`#ex-expert-breakout`)
```via
expert "Channel breakout"

option capital = 10000
option fee = 0.1

input length = 20 "Channel length" 5..200
input risk = 2 "ATR stop multiple"

let top = prev(highest(high, length))
let bottom = prev(lowest(low, length))
let range = atr(14)

draw top name "Top" color fade(blue, 0.7) as steps
draw bottom name "Bottom" color fade(rose, 0.7) as steps

if close > top and position <= 0 then
  buy
  stop close - range * risk
end
if close < bottom and position >= 0 then
  sell
  stop close + range * risk
end
```
