# Hóa Sinh · Ôn tập lâm sàng

A lightweight, static Vietnamese quiz website for the PNT 2024 clinical biochemistry notes PDF.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static web server. No build step or account is required.

## Study features

- Browse all 100 numbered entries and search question/option text.
- Quiz mode records a selected answer as attempted. Flashcard mode supports selection before checking.
- Save review flags and progress in browser local storage.
- Use keyboard 1–4 to select, arrow keys to navigate, and Ctrl/Cmd+K to search.
- Progress is local to this browser and is not synced between devices.

## Source and verification

The provided PDF contains 15 pages and 100 numbered entries. Its `@` marker occurs after every option, so it does not identify correct answers. No separate answer key was provided. The site therefore does not claim to score answers as right or wrong and does not invent explanations. Entries with missing stems, options, or case context remain present and are flagged.

See [REPORT.md](REPORT.md) for extraction counts and limitations. `data/questions.json` preserves extracted question text and options in source order.

## GitHub Pages

After pushing this folder to a GitHub repository, enable Pages from the repository's `main` branch and root folder. The site is static and can run on GitHub Pages.

