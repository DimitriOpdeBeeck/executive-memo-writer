# Executive Memo Writer

A lightweight, browser-based AI tool that turns rough notes and context into clear, decision-ready executive memos for senior leadership.

Built with plain HTML, CSS and JavaScript — no frameworks, no installation, no server required.

## Live app

[https://DimitriOpdeBeeck.github.io/executive-memo-writer/executive-memo-writer.html](https://DimitriOpdeBeeck.github.io/executive-memo-writer/executive-memo-writer.html)

## What it does

Paste in your rough notes, emails, context or bullet points and the app produces a structured executive decision memo including:

- Executive summary
- Background and current situation
- Options considered
- Comparison table against decision criteria
- Recommendation with rationale
- Risks and mitigations
- Next steps and decision statement

## Features

- **Custom memo types** — choose from 7 built-in types (Approval, Strategic, Investment, Operational, Risk, Go/No-go, Option comparison) or add your own via the dropdown
- **Custom audiences** — choose from Board, Management team, MD/CEO, Director, Investors or add your own
- **Variant outputs** — one-click buttons to generate a one-page version, board-ready polish, or executive summary (max 150 words)
- **Copy to clipboard** — copy the full memo with one click
- **Dark mode** — automatically follows your system preference
- **No data stored** — your API key and content never leave your browser

## Requirements

You need an Anthropic API key to use this app. Get one at [console.anthropic.com](https://console.anthropic.com).

Your API key is entered directly in the app and is never stored or sent anywhere other than the Anthropic API.

## How to use

1. Open the [live app](https://DimitriOpdeBeeck.github.io/executive-memo-writer/executive-memo-writer.html)
2. Enter your Anthropic API key
3. Select a memo type and target audience (or add a custom one)
4. Fill in the decision required and paste your context notes
5. Optionally add a preferred recommendation
6. Click **Generate memo**
7. Use the variant buttons to refine the output, or copy and paste into your document

## Run locally

No build step needed. Just clone the repo and open the file in your browser:

```bash
git clone https://github.com/DimitriOpdeBeeck/executive-memo-writer.git
cd executive-memo-writer
open executive-memo-writer.html
```

On Windows, replace the last line with:

```bash
start executive-memo-writer.html
```

## Powered by

- [Claude](https://anthropic.com) by Anthropic (claude-sonnet-4 model)
- [Tabler Icons](https://tabler.io/icons)

## License

MIT
