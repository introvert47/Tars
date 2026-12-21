# TARS

A voice-and-text AI assistant in a single HTML file, modeled on the TARS robot from Interstellar. Dry, blunt, loyal. It runs entirely in your browser and talks directly to Google's Gemini API.

## Live site

https://tarz01.vercel.app/

## Quick start

1. Open the live site above, or open `tars.html` locally in a browser. Chrome or Edge works best for voice.
2. Paste a free Gemini API key when prompted. Get one at https://aistudio.google.com/apikey (sign in, create an API key).
3. Type or tap the mic and talk.

Your key, settings, memory and chat log are stored in this browser only (localStorage). Nothing goes anywhere except Google's API.

## Features

- **Streaming replies:** answers appear as they are generated.
- **Adjustable persona:** humor and honesty sliders from 0 to 100, plus three presets (Standard, Diplomat, Unfiltered).
- **Memory:** TARS remembers facts you give it and uses them in later chats.
- **Voice:** speech input via the mic key and spoken replies in a low robotic voice (toggle in settings).
- **Model choice:** Flash Lite (fast) or Flash (smarter).
- **Export and clear:** download the log as text, clear the log, or erase everything.
- **Retry on errors:** failed requests show what went wrong and a Retry button.

## Chat commands

| Command | What it does |
| --- | --- |
| `/help` | List commands |
| `/remember <fact>` | Store a fact (also: "remember that I work nights") |
| `/memory` | Show stored facts |
| `/forget <number or all>` | Remove one fact or all |
| `/export` | Download the log as `tars-log.txt` |
| `/clear` | Clear the conversation log (memory is kept) |

You can also change the persona in plain language: "set humor to 40", "make honesty 100 percent".

## Settings

Open the gear icon. From there you can adjust humor and honesty, switch voice output, review or delete memories, pick the model, change the API key, and export or erase data.

## Install on a phone

Open https://tarz01.vercel.app/ on your phone, then use your browser's "Add to Home Screen". The slab icon is embedded in the page. `tars-icon.png` (512px) and `tars-icon.svg` are the same icon as standalone files.

## Troubleshooting

| Message | Fix |
| --- | --- |
| Key rejected / request rejected | Re-paste the key in settings |
| Rate limit reached (429) | Wait a minute or switch model |
| Model not found (404) | Pick the other model in settings |
| Microphone blocked | Allow mic access in browser site settings |
| No voice input button | Your browser lacks speech recognition; use Chrome or Edge |
| No spoken reply | Check that voice output is on and the device volume is up |

## Notes

- The API key is sent straight from your browser to Google. Anyone with access to this browser profile can read it, so do not use this on a shared computer.
- Fonts load from Google Fonts. Offline, the interface falls back to system fonts.
- Replies are written for speech: plain prose, short by default, longer when the task needs it.
