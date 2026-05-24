# 语录 · Quote Journal

A personal quote journal with AI-powered reflections. Save meaningful quotes from your daily reading — Chinese, English, or both — and let AI help you find patterns, deeper meaning, and real-world actions.

## Features

- **Save quotes** in Chinese, English, or mixed — with source, notes, and tags
- **AI reflections** — click Reflect on any quote to get a philosophical interpretation, a deeper thread, and one concrete action for the day
- **Connect the dots** — analyze your whole collection to surface patterns across everything you've saved
- **Search & filter** — find quotes instantly by text or tag
- **Export / Import** — back up your quotes as a JSON file and restore on any device
- **Dark mode** — easy on the eyes for late-night reading
- **Free** — runs on Google Gemini's free API tier (1,500 requests/day)

## Setup

### 1. Get a free Gemini API key
Go to [aistudio.google.com/apikey](https://aistudio.google.com/apikey) and create a free API key. No billing required.

### 2. Open the app
Visit your GitHub Pages URL:
```
https://zhx140.github.io/book_quote
```

### 3. Enter your API key
In the 语录库 (Library) tab, click **设置密钥** in the banner and paste your Gemini key. It is saved only in your browser's local storage — never sent anywhere except Google's API.

## Accessing across devices

Your quotes are stored in each browser's `localStorage`. To move them between devices:

1. Click **导出** (Export) to download a `.json` backup
2. Open the app on your other device
3. Click **导入** (Import) and paste the backup content

## Tech

Plain HTML, CSS, and JavaScript — no frameworks, no build step, no server. One file. Works offline except for AI features.

AI powered by [Google Gemini 2.0 Flash](https://ai.google.dev/).
