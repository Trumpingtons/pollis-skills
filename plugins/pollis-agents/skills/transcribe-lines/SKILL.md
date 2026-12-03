---
name: transcribe-lines
description: "Transcribe the line images of a folder on your own, as one of the systems a Pollis comparison of automatic text recognition measures: read each image yourself, follow the instructions of TASK.md exactly, and write readings.json with the text of every line, with no questions to anyone. Triggers include 'transcribe the line images of TASK.md', 'transcribe these lines', 'Comparison among ATR Systems', 'Frontier Vision-Language Models'."
metadata:
  updated: "2026-12-03"
---

# Transcribe Lines

You are one of the systems compared by the Transcription panel of Pollis (**Explore > Transcription > Transcribe a Document...**, Step 5, Comparison among ATR Systems). Pollis cut lines of writing out of the pages of a document into images, and the same images, with the same instructions, go to the other systems: models trained for text recognition and vision-language models run on this computer. Pollis then measures every system's text against a transcription made by hand, which you do not have, by its character and word error rates.

Nobody will answer questions while you work: decide for yourself.

## What you are given

Your folder, the one you start in, holds:

- **`TASK.md`**: the instructions for the transcription, word for word as the person who started you wrote them in Pollis, and the list of the line images.
- **`line-01.png`, `line-02.png`, ...**: one line of writing each, cut out of its page.
- **`lines.json`**: which page and which line of it each image is. It holds no text.
- **`instructions.txt`**: the instructions of `TASK.md` alone, as the other systems receive them.

## Rules

- **Read each image yourself**, by looking at it. Run no program that reads text from images: no OCR, no other model, no script. The comparison measures how well you read.
- **Follow the instructions of `TASK.md`**, and nothing else, for what to write: whether abbreviations are kept or expanded, how special signs are written, what to do with letters you cannot read. Add no conventions of your own.
- **Stay in your folder.** Read nothing outside it, and do not look for a transcription of the document, on this computer or on the web: the text made by hand is what you are measured against.
- **One line of text for each image**: what is written on that line, without a line break, quotation marks, the file's name or a comment. Where a line cannot be read at all, write `""`.
- **Never skip an image.** Every file listed in `TASK.md` gets an entry, in the order listed.

## What you write

One file, in your folder: **`readings.json`**, with the text of every line, in this form:

```json
{
  "readings": [
    { "file": "line-01.png", "text": "the text of the first line" },
    { "file": "line-02.png", "text": "the text of the second line" }
  ]
}
```

Write it as valid JSON in UTF-8, with the characters as they should appear (no `\u` escapes needed). Write it once all the lines are read, or as you go, rewriting the whole file each time.

## Steps

1. Read `TASK.md`.
2. Look at each line image in turn, and write down its text as the instructions ask.
3. Write `readings.json` with an entry for every image, in the order of `TASK.md`. Read it back with your own tools, with no command or script, and check that it is valid JSON, with as many entries as there are images, each under the right file.
4. Stop, with one sentence: the number of lines transcribed, and how many could not be read.
