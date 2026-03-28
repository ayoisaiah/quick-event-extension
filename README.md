# Quick Event

A Chrome extension that uses the Gemini API to instantly create Google Calendar
events from any text you select on a web page.

Highlight an event description, right-click, and your calendar event is ready —
no copy-pasting, no tab-switching.

## How It Works

1. Select any text describing an event on a web page
2. Right-click → **Create Calendar Event**
3. The Gemini API extracts the title, date, time, location, and description
4. Google Calendar opens with everything pre-filled

## Getting Started

### Prerequisites

- Google Chrome 138 or later
- A Gemini API key (free from
  [Google AI Studio](https://aistudio.google.com/apikey))

### Installation

1. Clone this repository:

   ```bash
   git clone https://github.com/user/quick-event-extension.git
   ```

2. Open Chrome and go to `chrome://extensions`
3. Enable **Developer mode** (toggle in the top right)
4. Click **Load unpacked** and select the project folder
5. Click the extension icon → right-click → **Options**
6. Enter your Gemini API key and click **Save**

### Try It

Highlight event details on any web page and right-click → **Create Calendar
Event**:

## How It's Built

The extension uses a simple architecture with no build step, no frameworks, and
no server:

- **Context menu** captures user-selected text via `chrome.contextMenus`
- **Gemini REST API** (`gemini-2.5-flash`) extracts structured event data as
  JSON
- **`responseMimeType: 'application/json'`** guarantees valid JSON output — no
  parsing hacks needed
- **JavaScript** constructs a Google Calendar URL from the extracted data
- **`chrome.storage.sync`** stores the API key securely in the browser

The core principle: let the AI handle language understanding and extraction, let
code handle formatting and URL construction.

## Codelab

This extension is the companion project for the **"Building Browser Extensions
with AI"** workshop. The full step-by-step codelab is available at:

👉
[building-extensions-with-ai codelab](https://ayoisaiah.github.io/codelab/building-extensions-with-ai)

## License

MIT
