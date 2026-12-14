# ASCII Neon Fish Tank

**English** | [廣東話](#廣東話)

A tiny neon aquarium drawn entirely with ASCII characters. The whole game is one `index.html` file — open it in any browser, phone included.

## How to play

- **Tap the water** to drop food there
- `.*.*.` — sprinkle food at the surface
- `+ ><>` — add a fish
- `+ ~(_>` — add a shrimp (shrimp clean up food that sinks to the floor)
- `♂ ♀` — show each fish's sex

The tank saves itself in your browser and picks up where you left off. While the page is closed, time stands still.

## Life cycle

Egg `o` → fry `-°>` → adult → old (colours fade) → dead `x` (floats to the surface)

A fish gets hungry after about 2 minutes without food (a `?` blinks above it) and starves after about 4. Lifespan is roughly 6–10 minutes of open-page time.

## Genetics

- **Sex**: a well-fed female pairs with the nearest well-fed male of her own kind and lays 1–3 eggs.
- **Colour**: every fish carries two colour genes. Only the dominant one shows; the other stays hidden. If the two are about equally strong, the colours blend. Each baby gets one gene from each parent, so two red fish can have a blue baby. A baby that looks like neither parent sparkles with a `+` while it is an egg and a fry.
- **Shape**: tail, body, body length (1–4 segments) and eye are inherited separately, with a 6% mutation chance per part.
- **Personality**: calm, shy (flees from taps), curious (swims to where you tap) or social (schools with similar colours). Also inherited.

## Rare traits

| Trait | Look | How it appears |
|---|---|---|
| Rainbow | colour keeps cycling | 2% mutation |
| Two-tone | head and tail differ; the tail shows the hidden gene | 5% mutation |
| Albino | pure white, strong glow | 1% mutation |
| Ghost | translucent, fades in and out | 1% mutation |
| Giant / Mini | 1.6× size / tiny | 2% / 3% mutation |
| Aurora | leaves a trail of colour-cycling dots | 25% when both parents are rainbow |
| Starlight | sparkles where it swims | 25% when one parent is albino and the other ghost |

Each trait a parent has is passed on with a 50% chance.

## Races

Each race only breeds with its own kind. They arrive as a wild pair.

| Race | Look | Notes |
|---|---|---|
| Sacabambaspis | `~<=[°▽°]` | Jawless ancient fish with a triangle mouth; sometimes turns to stare at you `(°▽°)`; also eats food on the floor |
| Pufferfish | `~<(::°)>` | Inflates to `(#°O°#)` when startled |
| Eel | `~~~~~~°>` | Long and wavy, stays near the bottom |
| Lanternfish | `~<(((o>` | Carries a lamp that shines brightest at night |
| Seahorse | three rows tall | Clings to weeds; the father carries the eggs |
| Angelfish | three rows tall, with fins | Glides through mid-water |
| Goldfish | `}}<(((°>` | Big, exaggerated tail wag |

## Day and night

Follows your device's clock. From 8 pm to 5 am the tank dims, stars twinkle, fish sleep (`z`), and the jellyfish and lanternfish glow brighter.

## Tweaking

At the top of the `<script>` in `index.html` there is a block of numbers you can change — lifespan, hunger timers, breeding chance, population caps. Save and reload the page.

---

# 廣東話

[English](#ascii-neon-fish-tank) | **廣東話**

一個用 ASCII 字元畫嘅螢光魚缸小遊戲。成個遊戲就係一個 `index.html`，用瀏覽器打開就玩得，手機都得。

## 玩法

- **撳水面**：喺嗰個位落飼料
- `.*.*.`：喺水面隨機灑飼料
- `+ ><>`：加一條魚
- `+ ~(_>`：加一隻蝦（蝦會食沉咗底嘅飼料）
- `♂ ♀`：顯示每條魚嘅性別

個缸會自動儲存喺你部機嘅瀏覽器，關咗再開會繼續；你唔喺度嗰陣個缸會暫停。

## 生命周期

魚卵 `o` → 魚苗 `-°>` → 成魚 → 老魚（顏色變暗）→ 死魚 `x`（浮上水面）

大約 2 分鐘冇食會肚餓（頭頂閃 `?`），4 分鐘冇食會餓死。壽命大約 6 至 10 分鐘（以打開咗嘅時間計）。

## 遺傳

- **性別**：乸魚食飽之後，會同最近一條食飽嘅同類公魚生 1 至 3 粒卵。
- **顏色**：每條魚有兩個顏色基因，只顯示顯性嗰個，另一個收埋；兩個強度差唔多就會溝色。魚仔由父母各攞一個，所以兩條紅魚都可能生出藍魚。同父母都唔似嘅魚仔，做卵同魚苗時頭頂會閃 `+`。
- **外形**：魚尾、身、身長（1–4 節）、眼各自遺傳，每部位有 6% 機會突變。
- **性格**：平常、膽細（會逃走）、好奇（會游埋嚟你撳嘅位）、埋堆（跟同色魚游），都會遺傳。

## 稀有特徵

| 特徵 | 樣子 | 點樣出現 |
|---|---|---|
| 彩虹 | 顏色不停轉 | 2% 突變 |
| 雙色 | 頭尾唔同色，魚尾露出隱性基因 | 5% 突變 |
| 白化 | 純白、強光 | 1% 突變 |
| 幽靈 | 半透明、一光一暗 | 1% 突變 |
| 巨型 / 迷你 | 大 1.6 倍 / 細細條 | 2% / 3% 突變 |
| 極光 | 拖住一串轉色光點 | 父母都係彩虹，25% |
| 星光 | 游過嘅地方會閃 | 父母一白化一幽靈，25% |

父母有嘅特徵，每樣有一半機會傳落魚仔。

## 種族

每個種族只會同同類生仔，會以一對野生魚嘅形式游入缸。

| 種族 | 樣 | 特點 |
|---|---|---|
| Sacabambaspis | `~<=[°▽°]` | 冇顎古代魚，三角嘴，間唔中轉正面望住你 `(°▽°)`，沉底飼料都食 |
| 河豚 | `~<(::°)>` | 嚇親會脹成 `(#°O°#)` |
| 鰻魚 | `~~~~~~°>` | 長條、波浪咁郁，鍾意喺底層 |
| 燈籠魚 | `~<(((o>` | 頭頂有盞燈，夜晚特別光 |
| 海馬 | 三行高 | 會捲住水草；由海馬爸爸孵卵 |
| 神仙魚 | 三行高、有上下鰭 | 中層滑行 |
| 金魚 | `}}<(((°>` | 擺尾特別誇張 |

## 日夜

跟住部機嘅時間：晚上 8 點至凌晨 5 點係夜晚，個缸會暗落嚟，有星閃，魚會瞓覺（頭頂出 `z`），水母同燈籠魚會特別光。

## 改設定

`index.html` 入面 `<script>` 開頭有一段「可以自己改嘅數字」，例如壽命、幾耐會餓、生卵機會、上限，改完重新整理頁面就得。
