# 🛡️ JobScam Shield

**A free, private scam checker for fake job and internship offers.**
Paste a message, a link, or a screenshot. Get a plain-language verdict, the exact risky phrases highlighted, and what to do next.

**Live app:** https://abito1629.github.io/jobscam-shield/

| Home | Tools | Link check | Message check |
|---|---|---|---|
| ![Home](screenshot-1-home.png) | ![Tools](screenshot-2-tools.png) | ![Link check](screenshot-3-link-check.png) | ![Message check](screenshot-4-message-check.png) |

## Why I built it
Students and job seekers are losing money to fake offers on LinkedIn, Indeed, WhatsApp and e-mail: "training fees", "registration fees", "refundable deposits", fake internships. I started from real scam messages I received myself, and built a tool that explains *why* something is risky instead of only giving a score.

## What it does
- **Check a message**: ~25 weighted scam signals (fees, "you are selected" without applying, Telegram-only interviews, urgency, secrecy, free e-mail senders, sender / reply-to mismatch…). Risky text is highlighted.
- **Check a link**: catches look-alike brands, fake domains, the `@` trick, IP addresses, link shorteners, free-form hosts, cheap domain endings and hidden redirects.
- **Check a screenshot**: reads the text on your own phone (OCR) and checks it.
- **Ask**: a guided chat for situations like "they asked me to pay a training fee".
- **I already paid**: step-by-step recovery plan with real helplines (India 1930 / cybercrime.gov.in, UAE 901 / 999, US ReportFraud).
- **Company check**: ready-made searches for a company, its domain, and official registries.
- **Report writer**: generates a ready-to-paste report for the cyber-crime portal, police or LinkedIn.
- **Installable** on a phone (PWA), works offline after the first visit.

## Privacy
Everything runs in your browser. Your text, links and pictures are **never uploaded**. The only thing downloaded from the internet is the open-source OCR library (Tesseract.js, from jsDelivr), once. It never says a message is "safe": it can only say "no major red flags found".

## How accurate is it? (honest numbers)
| Test | Result |
|---|---|
| 50 scam messages I wrote (used while building, so optimistic) | 50 / 50 caught, 0 / 33 genuine flagged |
| 20 fresh messages I wrote afterwards | first run 7 / 10 scams caught, 1 / 10 false alarm; after fixing the gaps 10 / 10 and 0 / 10 |
| 40 test links | all 24 fake links flagged; 1 genuine site not recognised |
| Optional second-opinion model (trained on a public job-ad dataset, held-out by job title) | 59 / 75 fake ads, 1 / 87 genuine flagged |
| 8 real scam e-mails / messages I received (as phone screenshots) | 6 / 8 flagged |

**Limits:** these are small tests, mostly written by me, so real-world accuracy is unknown. The second-opinion model learned from US-style job ads and contains no fee scams, so it is only a second opinion and does not change the main score. Screenshots that show only part of an e-mail score lower than the full text.

## Tech
Plain HTML, CSS and JavaScript in one file, no framework, no server. Rule engine with negation handling, a link analyser (registrable-domain logic, Levenshtein typosquat detection, homoglyphs), a small TF-IDF + logistic regression model exported as JSON, Tesseract.js OCR, a service worker and web manifest. Hosted on GitHub Pages.

## Run the tests
```
node tests/run.js          # 83 messages + 40 links
node tests/run_blind.js    # second, fresh set
node tests/eval_file.js my_examples.txt   # your own examples (see my_examples_TEMPLATE.txt)
```
The training dataset is not included; only the trained weights are embedded.

## Not legal or financial advice
JobScam Shield is a guide, not a guarantee. If in doubt, don't pay, don't share documents, and ask the company through its official website.
