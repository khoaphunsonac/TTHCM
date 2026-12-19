# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

One student (the owner) preparing for the final exam of **Tư tưởng Hồ Chí Minh (SP1037)** at Trường Đại học Bách khoa – ĐHQG-HCM. It is a personal study tool: others may open the public link, but serving them is not a goal and no decision should be made for an imagined wider audience.

Use situations: reading through the six chapters to build understanding, then drilling multiple-choice questions repeatedly in the days before the exam, on both laptop and phone.

## Product Purpose

Help the owner pass the SP1037 final exam (40 multiple-choice questions, 50 minutes, closed book) by:

- condensing the textbook into a review page that highlights the exact phrasings and distractor traps exams use;
- drilling the questions from past exams until the wrong ones are fixed.

Success means the owner can recognise the correct wording under exam conditions and has no remaining questions saved in the "wrong answers" list.

## Positioning

Built from the owner's own collection of past exams (HK203, HK222, HK231, HK232, plus HK241 review material) and checked against the textbook, with every disagreement between sources made visible instead of hidden.

## Operating Context

- Source material lives locally: `GIAO TRINH TU TUONG HO CHI MINH.pdf` (Giáo trình Bộ GD&ĐT, 2021) and the `Đề mẫu/` folder of past exams and review sets.
- Three static pages: `index.html` (entry), `on-tap-kien-thuc.html` (chapter review, read mode), `on-tap-cau-hoi.html` (quiz: past exams, random mix, wrong-answer review, flashcards, question-bank search).
- Progress (best scores, wrong answers, settings, chapters marked done, theme) is stored in the browser's localStorage under `tthcm:*` keys; there is no account or server.
- Hosted on GitHub Pages from `khoaphunsonac/TTHCM`, branch `main`, root.

## Capabilities and Constraints

- Plain static HTML/CSS/JS, no build step; fonts and decor are self-hosted in the repo (`fonts/`, `assets/`). The only runtime third party is the YouTube player, loaded when the visitor turns music on.
- Exam: 13:00 on 21/12/2026 (UTC+7), set as `EXAM` in `assets/doom-clock.js`.
- Background music is the official YouTube video `_e2zsZGYQ_g`, looped, off by default, played in a visible embedded player. Never store the audio file in the repo.
- **Grading authority: the reference answer key that came with the exam.** Where a key exists (currently only HK232, mã 4858), the quiz grades by that key; where the textbook disagrees, the explanation notes the textbook's answer. Exams without a key fall back to answers derived from the textbook, flagged "Chưa chắc" when the textbook is not explicit.
  - HK232: 26/40 questions where the key differs from the textbook are graded by the key; each shows a "Giáo trình chọn …" tag with the textbook's evidence. Data keeps the textbook answer in column 3 and the key as flag `k:X`.
- The copyrighted textbook PDF and the exam files must never be published; `.gitignore` excludes `*.pdf` and `Đề mẫu/`.
- Content is Vietnamese; all type and UI must render Vietnamese diacritics correctly, including uppercase.

## Brand Commitments

- A long-term, binding "Doomsday" atmosphere chosen by the owner: inspired by the 2026 film *Avengers: Doomsday* (dark default, emerald energy, forged metal, arcane sigil, embers), with a light variant behind a toggle.
- It is inspiration only. Never use the film's or Marvel's logos, posters, character likenesses (including Doctor Doom's mask), titles or other copyrighted imagery; every asset is original.

## Evidence on Hand

- 160 past-exam questions across 4 exams (embedded in `on-tap-cau-hoi.html`), and 64 flashcards from the HK232 and HK241 review sets.
- The textbook text (OCR, no diacritics) used to verify answers.
- No answer key exists for HK203, HK222 or HK231; do not present derived answers as official.

## Product Principles

1. Exam wording over paraphrase: keep the textbook's and exam's exact phrases, because questions test exact clusters of words.
2. Show disagreements, never hide them: when the key and the textbook differ, the learner sees both.
3. Drill loops beat reading: every surface should lead back to practising and to fixing wrong answers.
4. Zero friction: opens instantly on any device, works without login, remembers progress locally.
5. The atmosphere serves study: decoration never reduces reading comfort or answer clarity.
