# Nihongo Writer

Make flashcards that teach you how to write Japanese words.

Nihongo Writer is a free web page for people learning Japanese. You give it the words you want to learn. It builds a deck for [Anki](https://apps.ankiweb.net/), the free flashcard app, and every card lets you practice writing the word.

A web browser is enough to make the deck. Install Anki when you are ready to study.

**Open the page:** https://joistad.github.io/nihongo-writer/

![Making a deck: the page draws 日本語 stroke by stroke, the deck gets a name, five words go in, the previews fill in with readings, pitch-accent labels and meanings, and Download Anki Deck builds the file.](docs/demo.gif)

## What you get

A file whose name ends in `.apkg`. In Anki on a computer, choose **File → Import** and pick that file. On a phone, use Anki’s import option and choose the same file.

Each word becomes one card:

- You write the word yourself, one stroke at a time, in the proper order. A light outline guides your hand. On the card, the hand button plays the stroke order, and the arrow moves you on to the next character.
- When the word is finished, the card shows the reading in kana, the kind of word (noun, verb, and so on), and an English meaning.
- The word is colored by its pitch accent, the rise and fall of the voice. The same color is used for the strokes. The label under the word in the preview is the pattern: **平板** (flat), **頭高** (drops right away), **中高** (drops in the middle), or **尾高** (drops at the end).
- Spoken audio is optional. If you add it, the card can say the word out loud.

The page follows your computer’s light or dark setting. The cards also work in Anki’s night mode, on a computer or a phone.

## How to make a deck

1. Open the [live page](https://joistad.github.io/nihongo-writer/).
2. Type a name for the deck, or keep “My Japanese Anki Deck”.
3. Type or paste your words in the big box. Put a space or a new line between words. `学校 先生 雨 花 友達` becomes five cards.
4. Or open **Browse suggested word lists** and tap a list. The words and the deck name fill in for you.
   - **JLPT**, from N5 (the starting level) through N1.
   - **Joyo kanji**, the characters taught in Japanese schools, from grade 1 through junior high.
   - **Frequency**, common words in real Japanese: Kaishi 1.5k, Core 2k, and Core 6k.
   - **Kanken**, the kanji test taken in Japan, from level 10 (the easiest) through level 2.
   - **Geography**: all 47 prefectures, plus major cities.
   - **Names**: common family names and given names.
5. Look at the preview. Readings and meanings fill in on their own. A green line means the page is ready.
6. Click **Download Anki Deck**. Your browser saves the file.
7. Import that file into Anki, then study it like any other deck.

![Suggested word lists open on the JLPT tab, with N5 through N1 ready to load into the word box.](docs/word-lists.png)

A long list still works. The file is built in your browser, so a few thousand words can take a moment. The preview shows the first 30 words and says how many more are included.

Writing practice covers hiragana, katakana, and the 2,136 everyday kanji taught in Japanese schools (the jōyō kanji). If a character sits outside that set, the page shows a warning. The card is still created from the characters it does know.

If a word is missing from the built-in dictionary, the card still downloads. The reading is filled in from the individual characters when that is possible.

## A few choices, all optional

**Spoken audio.** Open “Want to add word audio?” and paste a [Google Cloud speech key](https://console.cloud.google.com/apis/library/texttospeech.googleapis.com). Pick a male or female voice. The page notes that this is free for small decks. The key stays saved in your browser. Leave this closed if you only want the writing cards. Audio for a very long list is slower, because each word is spoken one at a time.

**What the card shows.** Open “Card fields”. You can put the reading, the word type, the definition, or the audio on the front, the back, or both. The writing exercise always stays on the back. The outline is on by default. Many people put the English meaning on the front, so the card asks them to write the word from the meaning. Your choices apply to the next file you download.

**Light or dark.** Use the moon button in the corner, or leave the page to follow your system.

## Who made this

[Jon H. Øistad](https://github.com/joistad/nihongo-writer). The writing cards are based on [Write-Kanji](https://github.com/krmanik/Write-Kanji) by krmanik.

## For developers

The site is static. There is no build step and nothing to install.

```bash
python3 -m http.server
```

Then open http://localhost:8000. Everything the learner sees lives in `index.html`: the page, the suggested word lists, the card templates, and the code that builds the deck.

Two data files sit beside it:

- `words.json` — a bundled JMdict dictionary, 23,143 words. Each entry is `[reading, English meaning, part of speech]`. Lookups happen in the browser.
- `pitch.json` — Kanjium pitch-accent numbers (107,116 word and reading keys). A missing entry is treated as heiban (平板, flat).

Both files are requested from `https://joistad.github.io/nihongo-writer/`, including when you open a local copy, so that address has to be reachable. GitHub Pages publishes this repository from the root. The live app is https://joistad.github.io/nihongo-writer/.

Stroke shapes come from [HanziWriter](https://hanziwriter.org/) and the `hanzi-writer-data-jp` data set. `index.html` also embeds readings for the 2,136 jōyō kanji, used when a word is absent from `words.json`. Hiragana and katakana are included. Other characters are left out of the writing field.

The `.apkg` file is assembled in the browser. [sql.js](https://sql.js.org/) writes Anki’s SQLite collection, and [JSZip](https://stuk.github.io/jszip/) packs it. If the user pasted a Google Cloud Text-to-Speech key, the spoken MP3s go into the same package. The key is stored in a cookie on their machine.
