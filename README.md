# inkdrill.koplugin

Offline contextual Cloze flashcard trainer and semicolon-delimited CSV exporter powered by KOReader's ocabulary_builder.sqlite3. Built for the universal Kindle compatibility floor (600x800 167 PPI non-touch D-pad / 256 MB RAM up to 300 PPI touch).

## Features
- **Vocabulary Builder Reader:** Lazily queries ocabulary_builder.sqlite3 in bounded batches, prioritizing repeat lookups and low-streak words (All Books or Current Book).
- **Contextual Cloze Drill:** Reconstructs prev_context .. word .. next_context with [ ________ ] blanks, **Reveal Word**, and **Again / Good / Mastered** tracking (inkdrill_progress.lua).
- **Semicolon CSV Exporter:** Writes strict 1-semicolon Anki-ready rows (Cloze; Word | Full Sentence | Book) to <home>/inkdrill_vocab_export.csv.
- **QR Beam & D-Pad Support:** Beams top 5 hard words (<= 420 bytes) and supports both touch and physical 5-way D-pad navigation.

## Installation
1. Copy _meta.lua and main.lua into koreader/plugins/inkdrill.koplugin/.
2. Restart KOReader and open **Tools -> InkDrill Vocab Trainer**.

Made by **Vijay Prakash** (@thevijayprakash).
