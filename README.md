# Home Security Audit

**A 33-point security checkup for your household's accounts and devices,** scored the way a quality engineer scores a supplier audit. Free, offline, one file.

**[Try it in your browser](https://qualitysupport.github.io/home-security-audit/)** · [Download the app](index.html) · [Printable PDF](Home-Security-Audit-Checklist.pdf)

![Overview page showing a score, results by area and a fix-first list](screenshot.png)

*Screenshot uses sample answers.*

**33 checks across 10 areas:** primary email, passwords, banking and credit, cloud storage, home router and Wi-Fi, computers and phone, backups, social media, VPN and public Wi-Fi, and phishing habits.

> **For research and educational purposes only.** This is a self-assessment aid, not professional security advice, a penetration test or a guarantee of security. See [Disclaimer](#disclaimer).

## Features

- **Pass / Fail / Don't know / N/A** for each item, with "how to check" and "how to fix" steps.
- **Fix list with due dates.** Critical failures are due in 7 days, others in 30, and "don't know" items in 14.
- **Score by area** and a "fix first" list. Scores appear once every item is marked, so a half-finished audit never looks like a pass.
- **Snapshots and history,** so you can track your score at each quarterly re-check.
- **Export / Import** a backup file.

## Prefer paper?

**[Home-Security-Audit-Checklist.pdf](Home-Security-Audit-Checklist.pdf)** is a printable version of the same 33 checks for people who'd rather use a pen. It has tick boxes, fix-by dates, a score page, a fix list, a 3-month re-check log and a plain-language glossary. Print it single- or double-sided on US Letter paper.

## Privacy: your data never leaves your computer

- It's one HTML file with no server, no account, no tracking and no outside fonts or scripts.
- The app makes no network requests. A strict Content-Security-Policy also blocks background connections and outside scripts, styles, fonts and images.
- The online demo is hosted on GitHub Pages, so GitHub sees your visit like any website does, but not your answers. To avoid even that, download the file and open it offline.
- Answers are saved in your browser's local storage on your machine.
- Nothing is uploaded anywhere. You can check this yourself: the whole app is one readable file.

## How to use it

Use the [online demo](https://qualitysupport.github.io/home-security-audit/), or run your own copy:

1. Download `index.html`, or clone this repo.
2. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, Safari). It works offline.
3. Start with **Primary email**. It protects every other account.
4. When you finish your baseline audit, click **Save audit snapshot**. Re-check every 90 days.

**Tip:** bookmark the file, and always open it in the same browser. Each browser keeps its own separate storage.

## Back up your answers

Your answers live in that one browser. They're **lost** if you clear browsing data, and they don't show up in a private window, a different browser or another computer.

- Click **Export backup** regularly. It saves a `security-audit-backup-YYYY-MM-DD.json` file.
- To restore, or move to another computer, click **Import** and choose the file.
- **Treat the backup file as sensitive.** It lists your security weak spots. Don't commit it to a public repo; the included `.gitignore` blocks `.json` files for this reason.

## Customizing

The checklist is plain data near the top of the `<script>` block: the `A` list for areas and the `I` list for items.
Each item is:

```js
["id", "area", "Critical|High|Medium", "Question", "How to check", "How to fix"]
```

Add, remove or reword items and save the file. Keep each `id` unique and don't reuse an old `id` for a different question.

## Disclaimer

This project is provided for **research and educational purposes only**. It is a general checklist, not professional security advice, and it cannot detect whether your accounts or devices are compromised. Menu paths for third-party services change often; check each provider's current documentation. You are responsible for any changes you make to your own accounts and devices. The software is provided "as is", without warranty of any kind (see [LICENSE](LICENSE)).

Product and service names mentioned in the checklist are trademarks of their respective owners and are used only to describe where a setting is found. This project is not affiliated with or endorsed by any of them.

## License

[MIT](LICENSE). Free to use, copy, modify and share.
