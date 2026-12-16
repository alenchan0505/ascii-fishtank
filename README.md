# ASCII Neon Fish Tank

**English** | [廣東話](#廣東話)

▶ **Play:** https://momocosmd.github.io/ascii-fishtank/

A tiny neon aquarium drawn entirely with ASCII characters. The whole game is one `index.html` file — open it in any browser, phone included.

## How to play

- `.*.*.` — feeding mode on/off. When it's on (lit up), tapping the water drops food there
- **Tap a fish** (feeding mode off) to pet it: it shows a `<3` and cheers up. Tap it three times quickly and it gets tickled and wriggles away; shy fish dart off
- **Tap empty water** (feeding mode off) to get the fish's attention: curious ones come to look
- **Press and hold, or drag**, to lead the fish with your finger: curious, calm and social fish follow if they aren't hungry, shy ones keep away
- `+ ><>` — opens a row of ASCII buttons to choose what to add: a regular fish, or a pair of any race
- `+ ~(_>` — add a shrimp (shrimp clean up food that sinks to the floor)
- **Tap a pest** to remove it
- `♂ ♀` — show each fish's sex
- `24:00` / `12:00` / `--:--` — background clock: 24-hour, 12-hour or hidden

The tank saves itself in your browser and picks up where you left off. While the page is closed, time stands still.

## Life cycle

Egg `o` → fry `-°>` → adult → old (colours fade) → dead `x` (floats to the surface)

A fish gets hungry after about 10 minutes without food (a `?` blinks above it) and starves after about 25. One pellet keeps a fish going for about 12 minutes, so feeding every few minutes is enough. Lifespan is roughly 40–60 minutes of open-page time.

The tank starts empty except for two shrimp: add fish yourself with `+ ><>` and breed them. If the tank has no fish at all for about 10 minutes, a wild pair (one male, one female) swims in.

The tank sizes itself to your screen: about 20 creatures on a phone, more on a computer.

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
| Albino | pure white, strong glow | 2% mutation |
| Ghost | translucent, fades in and out | 2% mutation |
| Giant / Mini | 1.6× size / tiny | 2% / 3% mutation |
| Aurora | leaves a trail of colour-cycling dots | 25% when both parents are rainbow |
| Starlight | sparkles where it swims | 50% when one parent is albino and the other ghost; 5% when only one parent is albino or ghost; 0.5% otherwise |

Each trait a parent has is passed on with a 50% chance.

## Races

Each race only breeds with its own kind. Add a pair with `+ ><>`.

| Race | Look | Notes |
|---|---|---|
| Sacabambaspis | `~<=[°▽°]` | Jawless ancient fish with a triangle mouth; sometimes turns to stare at you `(°▽°)`; also eats food on the floor |
| Pufferfish | `~<(::°)>` | Inflates to `(#°O°#)` when startled |
| Eel | `~~~~~~°>` | Long and wavy, stays near the bottom |
| Lanternfish | `~<(((o>` | Carries a lamp that shines brightest at night |
| Seahorse | three rows tall | Clings to weeds; the father carries the eggs |
| Angelfish | three rows tall, with fins | Glides through mid-water |
| Goldfish | `}}<(((°>` | Big, exaggerated tail wag |

## Shrimp

Shrimp come in red, orange, yellow, green, blue and purple, and pass their colour genes on the same way fish do. A female carries her eggs under her body `~(:>` for a while, then releases baby shrimp `,>`. Shrimp grow old and die too; if fewer than two are left, a wild pair wanders in.

## Pests

Leftover food on the floor attracts pests. **Hydra** `Y` clings to weeds and eats nearby eggs and fry; **planaria** `~=°°` crawls the sand eating food and eggs. Tap one to remove it.

## Fish with feelings

- **Mood**: a well-fed, young fish in an uncrowded tank is happy and now and then sings `♪` or blows a `<3`; a hungry or old one swims slower and sighs `...`.
- **Dreams**: at night, sleeping fish drift little dreams above their heads, like `°o(*)` or `°o(<3)`.
- **Partners**: after a pair breeds, the two swim together for a while.
- **Your spot**: curious fish learn where you usually tap and sometimes wait there for you.
- **Welcome back**: after you've been away for 6 hours or more, the fish crowd to the front of the glass to greet you.

## Desk decoration

A big, dim LED-style clock sits behind the fish, with a blinking colon; it turns from cyan by day to violet at night. On a computer the buttons hide after 20 seconds without input and come back when you move the mouse, so the tank can sit on your desk like a clock.

## Day and night

Follows your device's clock. From 8 pm to 5 am the tank dims, stars twinkle, fish sleep (`z`), and the jellyfish and lanternfish glow brighter.

## Tweaking

At the top of the `<script>` in `index.html` there is a block of numbers you can change — lifespan, hunger timers, breeding chance, population caps. Save and reload the page.

---

# 廣東話

[English](#ascii-neon-fish-tank) | **廣東話**

▶ **玩：** https://momocosmd.github.io/ascii-fishtank/

一個用 ASCII 字元畫嘅螢光魚缸小遊戲。成個遊戲就係一個 `index.html`，用瀏覽器打開就玩得，手機都得。

## 玩法

- `.*.*.`：餵魚模式開關。開咗（亮起）嗰陣，撳水面就喺嗰度落飼料
- **撳魚**（餵魚模式閂咗）：摸魚，佢會彈 `<3`、心情變好；快快撳三下就係搔癢，佢會扭兩扭游走；膽細嘅會逃走
- **撳空水位**（餵魚模式閂咗）：吸引注意，好奇嘅魚會游埋嚟睇
- **撳住或者拖動**：手指引路，唔肚餓嘅好奇、平常、埋堆魚會跟住你手指，膽細嘅會避開
- `+ ><>`：打開一行 ASCII 掣，揀要加普通魚，定係一對某個種族
- `+ ~(_>`：加一隻蝦（蝦會食沉咗底嘅飼料）
- **撳中害蟲**：捉走佢
- `♂ ♀`：顯示每條魚嘅性別
- `24:00`／`12:00`／`--:--`：背景時鐘，24 小時制、12 小時制或者收埋

個缸會自動儲存喺你部機嘅瀏覽器，關咗再開會繼續；你唔喺度嗰陣個缸會暫停。

## 生命周期

魚卵 `o` → 魚苗 `-°>` → 成魚 → 老魚（顏色變暗）→ 死魚 `x`（浮上水面）

大約 10 分鐘冇食會肚餓（頭頂閃 `?`），25 分鐘冇食會餓死。一粒飼料頂大約 12 分鐘，隔幾分鐘餵一次就夠。壽命大約 40 至 60 分鐘（以打開咗嘅時間計）。

個缸一開始只有兩隻蝦，冇魚：你用 `+ ><>` 自己加魚、慢慢繁殖。如果成個缸冇魚大約 10 分鐘，會有一對（一公一乸）野生魚游入嚟。

數量會跟畫面大細自動調：電話大約 20 隻，電腦多啲。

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
| 白化 | 純白、強光 | 2% 突變 |
| 幽靈 | 半透明、一光一暗 | 2% 突變 |
| 巨型 / 迷你 | 大 1.6 倍 / 細細條 | 2% / 3% 突變 |
| 極光 | 拖住一串轉色光點 | 父母都係彩虹，25% |
| 星光 | 游過嘅地方會閃 | 父母一白化一幽靈，50%；得一邊係白化或者幽靈，5%；其他情況 0.5% |

父母有嘅特徵，每樣有一半機會傳落魚仔。

## 種族

每個種族只會同同類生仔。用 `+ ><>` 可以加一對。

| 種族 | 樣 | 特點 |
|---|---|---|
| Sacabambaspis | `~<=[°▽°]` | 冇顎古代魚，三角嘴，間唔中轉正面望住你 `(°▽°)`，沉底飼料都食 |
| 河豚 | `~<(::°)>` | 嚇親會脹成 `(#°O°#)` |
| 鰻魚 | `~~~~~~°>` | 長條、波浪咁郁，鍾意喺底層 |
| 燈籠魚 | `~<(((o>` | 頭頂有盞燈，夜晚特別光 |
| 海馬 | 三行高 | 會捲住水草；由海馬爸爸孵卵 |
| 神仙魚 | 三行高、有上下鰭 | 中層滑行 |
| 金魚 | `}}<(((°>` | 擺尾特別誇張 |

## 蝦

蝦有紅、橙、黃、綠、藍、紫幾種顏色，顏色基因同魚一樣會遺傳。乸蝦會抱卵 `~(:>` 一段時間，之後生出 BB 蝦 `,>`。蝦都會老死；少過兩隻嘅話，會有一對野生蝦行入嚟。

## 害蟲

沉底嘅剩飼料會引嚟害蟲。**水螅** `Y` 黐喺水草，會食附近嘅魚卵同魚苗；**渦蟲** `~=°°` 喺沙面爬，偷食飼料同魚卵。撳中就捉走。

## 有感情嘅魚

- **心情**：食飽、後生、個缸唔擠迫就開心，間唔中會唱歌 `♪` 或者吹心心 `<3`；肚餓或者老咗就游得慢，仲會嘆氣 `...`。
- **發夢**：夜晚瞓覺嘅魚，頭頂會飄出細細嘅夢，例如 `°o(*)`、`°o(<3)`。
- **伴侶**：一齊生過仔嘅公乸魚，之後一段時間會結伴游。
- **你嘅位置**：好奇嘅魚會記住你成日撳嘅位置，間唔中喺嗰度等你。
- **好耐冇見**：你離開 6 個鐘或以上再返嚟，啲魚會一齊游埋嚟玻璃前面望你。

## 桌面擺設

魚後面有一個大大個、暗暗哋嘅 LED 款時鐘，中間嘅冒號會閃，日頭係青色，夜晚轉紫色。喺電腦上 20 秒冇郁，控制掣會自動收埋，郁一郁滑鼠就返嚟，可以當時鐘擺喺枱面。

## 日夜

跟住部機嘅時間：晚上 8 點至凌晨 5 點係夜晚，個缸會暗落嚟，有星閃，魚會瞓覺（頭頂出 `z`），水母同燈籠魚會特別光。

## 改設定

`index.html` 入面 `<script>` 開頭有一段「可以自己改嘅數字」，例如壽命、幾耐會餓、生卵機會、上限，改完重新整理頁面就得。
