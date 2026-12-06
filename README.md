# Everyday English 每日英文

A small website + Anki decks for teaching English to a Traditional-Chinese (Taiwan) speaker.
Focus: **pronunciation** and **everyday conversation**. Works on phone and laptop.

**Live site:** GitHub Pages serves the `docs/` folder.

## What's on the site

| Page | For | What it does |
|---|---|---|
| 首頁 Home | her | Today's checklist, 🔥 streak, this week's homework |
| 卡片 Decks | her | Download Anki decks (one "Everything" bundle + one per unit, plus optional topic decks) |
| 測驗 Quiz | her | 6 modes: EN→中, 中→EN, listen, fill-in, spelling, say-it (speech recognition); review missed words; fix-your-mistakes |
| 發音 Sounds | her | 9 problem sounds for Mandarin speakers: how-to in Chinese, practice words, mic check, record & compare, minimal-pair listening game |
| 跟讀 Shadow | her | 45 sentences in 3 levels, slow mode, auto-shadow ×5, word-by-word mic check |
| 程度測驗 Level test | both | 8 parts alternating computer parts and teacher-run speaking/listening parts, adaptive, gives a level + plan |
| 老師 Teacher | you | 2-hour session timer with the day's content, all 18 lesson plans, mistake logger, test results, weekly guide |

## Weekly workflow

1. Edit `content/week.json` — add the next unit to `released_units`, update homework / `sound_of_week`.
2. Paste new mistakes (Teacher → ✍️ Mistakes → Copy rows) into `content/mistakes.csv`.
3. Double-click **`update-site.cmd`** (builds, commits, pushes).

## Content files (edit these)

```
content/
  week.json                  what's released + this week's homework
  vocab/unit-01..18.csv      18 units × 20 items (open in Excel/Sheets)
  lessons/unit-01..18.json   lesson plans for the teacher page
  pronunciation/sounds.json  the 9 sounds
  pronunciation/minimal-pairs.csv
  shadowing/sentences.csv
  level-test.json            the placement test
  mistakes.csv               her mistakes → "My Mistakes" deck
  topics/index.json          extra topic decks (titles, "publish": true/false)
  topics/*.csv               one CSV per topic deck
```

## Topic decks

Extra decks that aren't tied to the weekly unit release. They're published straight away and live under
**English 英文 › Topics 主題** in Anki. They are left out of "Everything" on purpose: Anki shows new cards
deck by deck in name order, so they would jump ahead of the units. "All topic decks" bundles them instead.

| Deck | Notes | Type |
|---|---|---|
| Survival phrases 救命句 | 24 | vocab: *I didn't catch that.*, *What's this called in English?* |
| Reactions & replies 聊天回應 | 24 | vocab: *Me neither.*, *Sounds good.*, *I'm sorry to hear that.* |
| Common Chinglish fixes 中式英文改正 | 30 | fix-it: ❌ *Open the light.* → ✅ *Turn on the light.* |
| Everyday phrasal verbs 動詞片語 | 24 | vocab: *turn on*, *find out*, *run out of* |
| Life in Taiwan 台灣生活 | 24 | vocab: *night market*, *EasyCard*, *garbage truck* |
| Holidays & celebrations 節日 | 25 | vocab: *red envelope*, *Mid-Autumn Festival*, *New Year's resolution* |
| Shadowing sentences 跟讀句子 | 45 | built from `shadowing/sentences.csv`: listen & repeat, 中文 → English |

To add a topic: add a CSV to `content/topics/` (vocab columns: `id,english,chinese,ipa,sounds_like,example,example_zh,tip_zh`;
fix-it columns: `id,wrong,correct,chinese,note`), list it in `topics/index.json`, and build. IDs must be unique.

Everything in `docs/data`, `docs/audio` and `docs/decks` is generated — don't edit by hand.

## Build manually

```
python -m pip install -r tools/requirements.txt
python tools/build.py            # full build (needs internet for new audio)
python tools/build.py --no-audio # skip new audio
```

Preview locally: `python -m http.server 8781 --directory docs` → http://localhost:8781

Audio is Microsoft's free neural voice (via `edge-tts`), generated once and cached. Card IDs are stable,
so re-importing a deck updates cards without duplicating them or resetting her progress.
