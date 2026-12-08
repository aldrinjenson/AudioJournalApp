# AudioDiary

A voice journal you can search by what you said. Record a note and the app transcribes it as you speak. Later, type any word and it finds every recording where you said it.

**Live:** https://audio-diary.netlify.app/ (use Chrome, see [Browser support](#browser-support))

![Recording a note, editing its transcript, saving it and finding it again with search](output.gif)

## Why I built it

In March 2020, during my first year of college, someone on Twitter asked for a way to search old voice notes by the words in them. I suggested Evernote's audio notes, checked, and found that Evernote couldn't search inside them either. So I built a rough version that evening and [posted the demo](https://x.com/aldrinjenson/status/1236765406951387136).

It's a small app, but the idea stuck with me: voice is the fastest way to capture a thought, and it's only useful later if you can find it again. I came back to it in [Memoraide](https://github.com/aldrinjenson/memoraide) (2023), [Mind Castle](https://github.com/aldrinjenson/mind-castle) (2024) and [pendant-sync](https://github.com/aldrinjenson/pendant-sync) (2026).

## What it does

- **Record and transcribe together.** One button starts both the audio recording and live speech-to-text. The transcript appears as you talk, with a waveform underneath.
- **Fix the transcript before saving.** Speech recognition gets words wrong, so the transcript is editable. Whatever you correct is what search will match.
- **Search by spoken words.** The search box filters your notes by transcript text, so typing "football" finds the note where you said it.
- **Play back or delete** each saved note.

## How it works

It's a React app with no backend:

| Piece | What it uses |
| --- | --- |
| Speech-to-text | The browser's built-in [Web Speech API](https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API), via [`react-speech-recognition`](https://github.com/JamesBrill/react-speech-recognition) |
| Audio recording + waveform | [`react-mic`](https://github.com/hackingbeauty/react-mic), which gives a playable blob URL |
| Search | A case-insensitive filter over each note's transcript |
| UI | Materialize CSS |

This was 2020, more than two years before OpenAI's Whisper, so the browser's own recognizer was the only free option for live transcription.

## Browser support

The Web Speech API works in **Chrome** and other Chromium browsers (Edge, Brave), but not in Firefox. If the browser can't do speech recognition, the app tells you.

## Limitations

It was built in an evening, and it shows:

- **Notes live only in memory.** Refreshing the page clears them, because nothing is saved to `localStorage` or a server.
- Speech recognition needs an internet connection, because Chrome sends the audio to Google's servers to transcribe it.

## Run it locally

```sh
git clone https://github.com/aldrinjenson/AudioJournalApp.git
cd AudioJournalApp
npm install
npx react-scripts start          # dev server at http://localhost:3000
```

It uses `react-scripts` 3.4, from 2020. On Node 17 or newer, put `NODE_OPTIONS=--openssl-legacy-provider` in front of the start command. For a production build, `npm run build && npm start` serves `build/` through the small Express server in `server.js`.
