# AI File Renamer Guide: Real Prices, Free Tiers, Local vs Cloud, and the Right Pick for Mac and Windows

An AI file renamer opens your files before naming them. A PDF scan stops being `scan0001.pdf` and becomes `acme-invoice-march-2026.pdf`; a photo off your camera stops being `IMG_4821.jpg` and becomes `golden-retriever-in-park.jpg`. Classic batch renamers — Finder's rename, PowerRename, Bulk Rename Utility — can't do this, because they apply one shared rule to every file and never look inside. AI renamers read the text of the PDF, the scene in the photo, even the frames of a video, then propose a name you'd have typed yourself if you had the time.

This guide covers the five serious paid options — Zush, AI Renamer, Renamer.ai, NameQuick and FilesDesk — plus the free open-source route. Every price and term below comes from the vendors' own pages as of December 22, 2026. One money note up front: none of these five pays me anything, so the comparison stays clean. My single commission link sits in the last section and points somewhere else entirely, explained there.

## The short version

- **Occasional use, mixed files** → AI Renamer's pay-per-file credits are the cheapest honest deal in the category.
- **Huge messy folders, every format imaginable, want it once and done** → Zush's $48 lifetime license.
- **Invoices, receipts, scans, bookkeeping** → NameQuick, which refuses to invent a date it can't read.
- **Ongoing automation, new files named on arrival** → Renamer.ai's Magic Folders or FilesDesk's monitored folders.
- **Tinkerer who wants it free and local** → an Ollama-based command-line tool, not a paid app.

## The five at a glance

| Tool | Platforms | Free to try | Paid starts at | Local AI |
| --- | --- | --- | --- | --- |
| Zush | Mac, Windows | 50 renames, no signup | $10/mo unlimited, or $48 once | Ollama, LM Studio, own API key |
| AI Renamer | Mac, Windows, Linux | 10 files (Google sign-in) | $10 per 200 files, or $19 once | Ollama, LM Studio, own API key |
| Renamer.ai | Mac, Windows, web | 25 files/month | $9.95/mo for 200 files | Local mode in its plan table; BYOK top tier only |
| NameQuick | Mac, Windows | 30 renames, no card or email | $69 once (self-managed) | MLX built in, Ollama, LM Studio |
| FilesDesk | Mac, Windows | 15 files | $8/mo for 500 files | $40 license: Ollama, LM Studio, vLLM |

All five can run with files staying on your machine or going to a cloud model, but the local paths cost very different amounts. Here's the detail per tool.

## Zush — the widest net, and a real lifetime option

Zush handles 114 formats, which is the broadest coverage in this group: RAW and HEIC photos, EPUB and FB2 ebooks, Office and iWork documents, audio, video, even Figma, Sketch and PSD design files. Its naming system is built from 145-plus "Naming Blocks" — dates, file metadata, camera data, finance fields, client names — that you combine into reusable templates, so `scan_001.pdf` becomes `Acme_Invoice_1042.pdf` the same way every month. It sorts renamed files into folders, monitors folders for new arrivals, and keeps a rename history you can undo.

You get 50 free renames with no registration and no card, across every AI mode including Ollama and LM Studio. Paid plans remove the rename limit: **$10/month covering 3 devices, or $48 once for lifetime access**. The lifetime math is simple — it breaks even in under five months against the monthly plan, which is why the maker advertises it that way. Eligible purchases carry a 14-day refund period. Requires macOS Sequoia or newer, or Windows 10 or newer. Its site cites a 4.5/5 Softpedia review and a 5.0 Microsoft Store rating.

One honest caveat from independent testing coverage: one reviewer's hands-on runs suggest keeping review mode on until you've confirmed your naming rule works on a real batch — a wrong field can repeat across an entire monitored folder before you notice.

## AI Renamer — pay pennies, or pay $19 once

This is the app whose example screenshots tell the story best: `IMG_4821.jpg` to `golden-retriever-in-park.jpg`, `scan0001.pdf` to `acme-invoice-march-2026.pdf`, `Screenshot 2026-11-12 at 10.42.13.png` to `login-error-dialog.png`. You drag in a folder, each file gets read in a few seconds, you check the names, done.

Pricing is where it quietly wins. Cloud credits cost **$10 for 200 renames — 5 cents a file — and credits never expire**. If you rename 40 files a month, $10 lasts you five months. Every subscription competitor charges more than that for the same volume, and none of their allowances roll over the way these credits do. Sign-up gives you 10 free credits, no card.

Its custom instructions are plain sentences, up to 1,000 characters in cloud mode: "Start invoices with the invoice number," "Keep the photo number from the old name," "Name receipts by the shop and the total." Name templates like `{date}_{company}_{amount}_{currency}_{number}` go further — the AI fills each field, and any field the file doesn't contain is simply omitted, so you never get a name with a hole in it. The research-paper template even produced `vaswani2017_attention-is-all-you-need.pdf` from a bare arXiv filename in the product's own demo. Version 1.11.0, released December 13, 2026, added subfolder sorting by type, date or AI-suggested category.

The **local package is a one-time $19** — the cheapest local unlock among these five. It runs Ollama or LM Studio fully offline, or connects to your own OpenAI, Google AI Studio or OpenRouter key. Know the hardware catch before you buy: Ollama and LM Studio need 16 GB of RAM for good names, and photos and scans need a vision-capable model such as llava. The Watch Folder feature (still beta) only renames while the app is open and only touches new files — fine for a Downloads folder you keep an eye on, not a set-and-forget background service. Two warnings before you buy credits: the pricing page advertises no refund, so treat credit purchases as final. And don't confuse this app with the free open-source command-line tool of the same name on GitHub — they're unrelated projects.

## Renamer.ai — built for files that keep arriving

Renamer.ai works as a Mac and Windows desktop app plus a web interface, and its template builder uses variables the same way AI Renamer's templates do. The standout is **Magic Folders**: point it at a folder once, and every file that lands there is read and renamed within seconds — the maker quotes 2 to 5 seconds per simple document. Files up to 100 MB are processed, not stored, encrypted in transit and at rest, and never used to train models. It reads 30-plus formats, treats scanned PDFs as images, and detects among 20-plus languages automatically, which matters if your files arrive in more than one language.

Plans are monthly file allowances: **free Starter at 25 files/month, $9.95 for 200, $29.95 for 1,000, $99.95 for 5,000**. Its plan table lists a local mode, and comparison coverage places local mode on every tier including the free one; bringing your own API key is reserved for the top tier. Its own FAQ puts accuracy at 95% or better for quality documents while admitting that handwriting and poor scans vary — refreshingly blunt for a vendor page. For jobs beyond software — one case study describes standardizing 50,000 consulting reports, another 100,000 legal documents — it sells custom reorganization services.

The trade-off against AI Renamer is the allowance model: rename less than your plan's quota in a given month and that capacity is gone. Heavy, steady monthly volume is where these subscriptions make sense.

## NameQuick — the one that won't make things up

NameQuick is aimed squarely at bookkeeping: invoices, receipts, scanned documents. It reads the vendor, the date, the amount and the document type, then writes the name — and its most valuable behavior is a negative one. **When it can't read a date or amount, it doesn't guess.** That file waits for you to fill in what's missing while everything legible gets renamed. If you've ever had an AI confidently invent an invoice date, you know why this matters.

Three AI modes. **Managed** sends the file's text or image, encrypted, to NameQuick's EU servers, used only to make the name, never for training, deleted about an hour after upload (two days at the latest). **Your own key** — OpenAI, Anthropic, Gemini, OpenRouter, Mistral, or a university AI gateway — sends files straight to that provider, never passing through NameQuick at all. **Local** runs MLX, which ships inside the app on Apple Silicon Macs with macOS 14 or later, so there's nothing to install; Ollama and LM Studio also work. Local isn't in the Mac App Store version, Intel Macs are much slower, and photos need a vision-capable model.

The trial is the friendliest here: **30 free renames with no email, no card and no time limit**. Add a card and you get 70 more plus 14 days of your plan. The self-managed license is **$69 once** for one computer with lifetime updates, and there's a 14-day no-questions refund on purchases. Read the fine print on counting, though: a rename counts when the suggestion is generated, whether you apply it or not — files it can't read don't count, and testing a preset is free. Unused monthly renames don't carry over. It also integrates with SharePoint Online on Mac (admin setup required, per-file approval) and plays nicely with Paperless, DEVONthink, iCloud Drive and OneDrive.

## FilesDesk — the cheapest entry point, with folder sorting

FilesDesk names files by content and moves them into the right folder — its own examples show `scan_0034.pdf` becoming `2026-09-30 Adobe Invoice $59.99.pdf` and landing in Invoices. Preview every change, undo in one click. Comparison coverage also credits it with a Watch Inbox that renames email attachments pulled from Gmail, iCloud or IMAP, which none of the others do.

At **$8/month for 500 files (or $20/month for 2,000)**, it has the lowest subscription floor of the five. Yearly billing ($80 or $200) adds all twelve months of credits on day one — 6,000 or 24,000 — though they expire when the year ends. One credit is one name suggestion, and re-running a file costs another. A detail worth liking: automatic renaming pauses at your last credit rather than billing overage. The **Self-Managed license is $40 one-time** — your own key or Ollama, LM Studio or vLLM, bound to one device, one year of updates, with a 3-day money-back window; subscriptions can be cancelled anytime but aren't refunded retroactively. It's on the Microsoft Store, and its site claims 1,030-plus users.

To sanity-check what any of this saves: renaming a file by hand takes about 30 seconds. At 240 files a month that's roughly four hours, which is the entire cost of FilesDesk's cheapest plan paid back many times over.

## The free route, if you don't mind a terminal

Search GitHub for **ai-rename-files** (by PedroLopes): a Python 3.9+ script that renames images, PDFs, DOCX, Markdown and text files using Ollama locally — llava-phi3 by default for images, a text model for documents, with optional EXIF and GPS metadata injected into the prompt via exiftool, custom prefixes, timestamps and fully overridable prompts. It costs nothing and nothing leaves your machine. You trade convenience for setup: installing Ollama, pulling models, running commands. For a one-time cleanup of a few hundred files on a machine you control, it's a genuinely good deal.

## Five questions before you pay

1. **List the actual extensions in your messiest folder.** If it's RAW photos, video, email or ebooks, cross off any tool that doesn't cover them — this single check eliminates more bad purchases than anything else.
2. **Can file content leave your device?** If not, all five have a local path, at very different prices: $19 (AI Renamer), $40 (FilesDesk), $48 (Zush works with Ollama on its standard plans), $69 (NameQuick). NameQuick's BYOK mode also guarantees files never touch its servers.
3. **Write your naming convention first** — date meaning, field order, separators, what to do when a field is missing. Test any tool against a representative batch in review mode before letting it loose on a watched folder.
4. **Rename only, or also sort into folders?** Zush, Renamer.ai, FilesDesk and NameQuick all move files; AI Renamer added it in v1.11.
5. **Do the trial on your real files, not the demo photos.** Every tool here has a free tier precisely for this, and the free tiers differ in generosity: NameQuick's 30 renames need no email at all, Zush's 50 need no signup, AI Renamer's 10 credits need a Google sign-in.

## Where my link actually goes

None of the five tools above pays me, and you won't find a checkout link for any of them in this article. The one link I earn from is different: 👉 [Creem's partner program](https://www.creem.io/affiliate?code=AFFPITIGS8RX). Creem is the payment platform behind a lot of indie software of exactly this kind, and the link signs you up for the partner program I belong to (Monitorable's program). If you join and the program's product sells through your referrals, it pays 30% of what Creem settles, recurring for the first 13 months, with payouts on the 1st and 15th of each month once you clear a $50 balance. Software programs on the platform commonly pay 20–50% per sale.

So that link is for two kinds of reader: people who write about or build software and want to earn from recommending it, and people curious how tools like the ones above actually get sold. If you're neither — you came here to rename files — ignore it, pick from the table, and use the free tier on your real files before spending a cent.
